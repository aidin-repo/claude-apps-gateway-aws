# Deploy the Claude apps gateway on AWS: Claude Code on Amazon Bedrock with SSO, VPN, and spend caps

Say you want your developers using [Claude Code](https://code.claude.com), but backed by **Amazon Bedrock** in your own account instead of a consumer plan. You want SSO sign-in, per-user spend limits, and control over which models people can call. And you'd very much prefer that no long-lived AWS credentials ever land on a laptop.

This repo is a working, end-to-end answer to that. It deploys Anthropic's [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway) on **ECS Fargate**, in front of Bedrock, behind an **internal load balancer**, with OIDC login and spend caps. Developers reach it over **AWS Client VPN**. The AWS credential lives in one place (the gateway), and each laptop holds nothing but a short-lived SSO token.

Below is the whole story: the one constraint that shapes the design, how a request actually flows, what each piece is for, and how to stand it up, run it, and tear it down.

> **A quick honesty note.** This is a proof of concept with sound defaults (private ALB, short-lived SSO tokens, server-side model enforcement, Secrets Manager, encryption in transit and at rest, mutual-cert VPN). Before production you'll still want multi-AZ, cert and secret rotation, an IAM least-privilege pass, alerting, backups, and your usual change management.

## The one constraint that shapes everything

Here's the design decision that everything else follows from: **Claude Code's CLI will only talk to a gateway whose hostname resolves to a private IP** (RFC 1918 like `10.x`/`172.16.x`/`192.168.x`, carrier-grade NAT, IPv6 ULA, or loopback).

That's not an oversight you can flag your way around. A trusted gateway can push *managed settings* that run shell commands on the client, so Anthropic deliberately refuses to treat a public endpoint as trusted. There's no override.

Once you accept that, the rest of the shape is forced: the load balancer has to be **internal**, and laptops need a **private network path** to reach it. That path is the Client VPN. If the design looks heavier than "just put it behind HTTPS," this is why.

## What's in the box, and what each piece is for

- **ECS Fargate task** runs the `claude gateway` binary, the proxy that authenticates users and forwards their requests to Bedrock. Riding alongside it is an **ADOT collector** sidecar (AWS Distro for OpenTelemetry), which ships all three OpenTelemetry signals to AWS: metrics to CloudWatch, events to CloudWatch Logs, and traces to X-Ray.
- **Internal ALB** is an HTTPS-only load balancer (443, wildcard cert) reachable *only* from inside your VPC. A Route 53 alias points the gateway hostname at its private IP.
- **RDS Postgres 16** keeps gateway state: sessions and spend counters.
- **Secrets Manager** holds the JWT signing key, database password, OIDC client secret, and admin API key. They're injected into the task at runtime, so nothing sensitive is baked into the container image.
- **S3-hosted `gateway.yaml`** is the live config (versioned, TLS-only). Change your models, access rules, or spend caps by editing and re-uploading. No image rebuild.
- **CloudWatch Coding Agent Insights** is AWS's built-in dashboard set (console: GenAI Observability > Coding Agent Insights > Claude Code). It populates automatically from the OTLP metrics the collector ships and shows per-user cost, token usage, activity, and productivity. There's no custom dashboard to build or maintain.
- **CloudWatch Logs and X-Ray** hold the richer signals: the identity-stamped event stream (prompts, tool calls and results, permission decisions) lands in a CloudWatch Logs group, and per-turn traces (interaction → LLM request → tool execution spans) land in X-Ray. These are the audit trail and latency view that complement the metrics dashboards.
- **Client VPN endpoint** is a mutual-TLS VPN that gives laptops their private path to the internal ALB.

## How it fits together

[![Claude Apps Gateway AWS architecture and request flow](docs/claude-apps-gateway-architecture.png)](docs/claude-apps-gateway-architecture.drawio)

> **Editable source:** Open [`docs/claude-apps-gateway-architecture.drawio`](docs/claude-apps-gateway-architecture.drawio) in draw.io. The PNG above is generated from that file.

Following a single request makes the diagram concrete. A developer connects the VPN, runs `claude`, and signs in. The CLI opens their browser to your identity provider for SSO; the gateway validates that OIDC login and mints a short-lived bearer token. From then on every `claude` request travels laptop → VPN → internal ALB → gateway. The gateway checks the token, applies your model and spend-cap policy, and only then calls Bedrock using the *gateway's* IAM role. The credential never leaves the gateway; the laptop only ever holds a temporary token.

> **What it costs.** Sitting idle, this runs about **$115/month**: roughly $72 for the Client VPN endpoint (billed per hour, regardless of traffic), $18 for the internal ALB, $15 for RDS `db.t4g.micro`, plus small Fargate and CloudWatch charges. Tear it down between demos to keep spend near zero. If your subnets don't already have outbound access, a NAT gateway adds to this, and production would also add Multi-AZ RDS. There's a full breakdown near the end.

## How telemetry reaches CloudWatch

Telemetry follows a separate path from inference, and it's built so developers configure nothing on their laptops. Because `gateway.yaml` sets `telemetry.forward_to` (alongside `listen.public_url`), the gateway pushes `OTEL_*` environment variables to every signed-in client, which then emits all three OpenTelemetry signals — metrics, events (logs), and traces — back to the gateway automatically.

```
Claude Code CLI (laptop)
      │  OTLP/HTTP: metrics + events + traces
      ▼
Gateway container  (telemetry.forward_to -> localhost:4318)
      │  OTLP over the shared task network namespace
      ▼
ADOT collector sidecar  (same Fargate task), fans out over SigV4:
      ├── metrics -> CloudWatch OTLP endpoint (monitoring.<region>.amazonaws.com)  [PromQL; Coding Agent Insights]
      ├── events  -> CloudWatch Logs OTLP endpoint (logs.<region>.amazonaws.com)   [audit trail; <prefix>-events group]
      └── traces  -> X-Ray (awsxray exporter)                                       [per-turn spans]
```

The pieces, in order:

1. **The gateway relays to the sidecar over loopback.** Client telemetry is forwarded to `http://localhost:4318`, the ADOT collector in the same Fargate task. This works only because the stack sets `CLAUDE_GATEWAY_ALLOW_LOOPBACK=1`; the gateway's SSRF guard blocks loopback by default (link-local and metadata addresses stay blocked). All three signals are relayed (`metrics`, `logs`, `traces` are all `true` in `forward_to`).
2. **The collector fans out over SigV4** through three independent pipelines, so one failing export can't stall another. Metrics go to the CloudWatch OTLP endpoint (PromQL-queryable, feeding Coding Agent Insights). Events go to the CloudWatch Logs OTLP endpoint, into the `<prefix>-events` log group. Traces go to X-Ray via the `awsxray` exporter. The sidecar is non-essential, so if it crashes, inference keeps flowing.
3. **Content capture is opt-in and gated.** Events and spans redact prompt text, tool arguments, and tool I/O by default. This stack turns them on (`OTEL_LOG_USER_PROMPTS`, `OTEL_LOG_ASSISTANT_RESPONSES`, `OTEL_LOG_TOOL_DETAILS`, `OTEL_LOG_TOOL_CONTENT`) through the managed `cli.env` block, and enables tracing with the beta gate `CLAUDE_CODE_ENHANCED_TELEMETRY_BETA=1` (the gateway doesn't push that one). This content goes only to your AWS account, never to Anthropic. `OTEL_LOG_RAW_API_BODIES` (full request/response JSON) is intentionally left off — it's large and overlaps with Bedrock model-invocation logging.
4. **The ECS task role authorizes it with SigV4** (no long-lived credentials): `cloudwatch:PutMetricData` for metrics — left un-scoped by a `cloudwatch:namespace` condition, since OTLP metric ingestion carries no custom namespace and a condition would 403 and silently drop every metric — plus `logs:PutLogEvents` on the events log group and `xray:PutTraceSegments`/`PutTelemetryRecords` for traces.

> **One-time approval on each laptop.** The pushed OTLP endpoint and the `OTEL_LOG_*` / beta env vars are not on the CLI's environment safe-list, so each interactive client sees a one-time security approval dialog on its next startup after a telemetry change. That's expected; accepting it once is what lets the client send telemetry.

> **A note on the log stream.** The CloudWatch Logs OTLP endpoint does not auto-create the log stream (it 400s with "log stream does not exist"), so the template pre-creates both the `<prefix>-events` log group and its `gateway` stream. No manual setup.

**Where to view it.** Metrics: CloudWatch console > GenAI Observability > Coding Agent Insights > Claude Code (populates within minutes; also PromQL-queryable against `monitoring.<region>.amazonaws.com`). Events: CloudWatch Logs, the `/aws/claude-code/<prefix>-events` log group. Traces: the X-Ray section of the CloudWatch console.

## Before you start

You'll need a few things already in place. This template deliberately doesn't create your network or your DNS, it plugs into them.

- An existing **VPC** with **two private subnets in different AZs** (the ALB, tasks, and RDS subnet group use them). The tasks get no public IP, so these subnets need outbound access to Okta or your IdP, ECR, S3, Secrets Manager, Bedrock, and CloudWatch. Give them a default route through a NAT gateway, or add VPC endpoints for the AWS services and a path to your IdP. This template doesn't create subnets or a NAT gateway. If your account has VPC Block Public Access turned on, direct outbound traffic through an internet gateway is blocked, so NAT egress is the only option. To change the subnets of an existing deployment, see [Moving a deployed gateway to different subnets](#moving-a-deployed-gateway-to-different-subnets).
- A **Route 53 private hosted zone** for the gateway hostname. `deploy.sh preflight` refuses public zones by default, because a public zone would leak your internal ALB's private IP to the world's DNS. There's an escape hatch if you truly can't avoid one.
- An **ACM certificate** covering the gateway hostname. The next section walks through the three ways to get one.
- **Amazon Bedrock model access** enabled for the Claude models in your region (a one-time console opt-in per model).
- An **OIDC identity provider** (Okta, Entra, Auth0, Google Workspace, Keycloak, and so on): a confidential web app with a client secret, whose issuer serves `/.well-known/openid-configuration`.
- **Claude Code v2.1.195+** on both the gateway image and every developer laptop. The image pins its own version in the `Dockerfile` (`ARG CLAUDE_VERSION`).
- Local tools: **aws CLI**, **curl**, **envsubst** (`brew install gettext` / `apt install gettext-base`), and **OpenSSL >= 1.1.1**. Note that macOS ships LibreSSL at `/usr/bin/openssl`, which AWS rejects for cert import, so `brew install openssl` and put it ahead on your PATH.

## Sorting out a domain and cert

`deploy.sh` won't create your domain, zone, or cert; you hand it an ARN and a zone id. Three arrangements work, in ascending order of pain:

| Path | Public domain? | Cost | Setup effort |
|---|---|---|---|
| **A. Public ACM cert on a domain you own** | Yes, for cert validation only | $0-$15/yr (registration) | Low |
| **B. ACM Private CA** | No | ~$400/mo per CA | Medium |
| **C. Self-signed cert imported to ACM** | No | $0 | High (distribute root CA via MDM) |

**Path A is the one to reach for.** The trick is that a public cert doesn't force a public endpoint:

1. Own or delegate any real domain (any registrar, any TLD; a $10/yr one is fine).
2. Request the cert: `aws acm request-certificate --domain-name '*.internal.mycompany.com' --validation-method DNS`, and complete DNS validation in your public zone.
3. Create a **private** Route 53 hosted zone for `internal.mycompany.com` and associate it with your VPC. The gateway's A-record lives here, so public DNS never sees the internal ALB's private IP.
4. Put the cert ARN, the private zone id, and `HOSTNAME_FQDN=claude-gateway.internal.mycompany.com` into `deploy.env`.

Path B skips public DNS entirely but costs $400/mo for the Private CA. Path C only makes sense if your org already pushes a corporate root CA through MDM.

## Building and pushing the gateway image

The gateway is the `claude gateway` command in the Claude Code binary, so the image pins a Claude Code version (`ARG CLAUDE_VERSION` in the `Dockerfile`) and the container fetches `gateway.yaml` from S3 at startup. Fixes reach your deployment only when you bump that pin, rebuild, and roll out. Always push a **new tag** (never overwrite an existing one) so rollback is just a parameter change. Create the ECR repository first if it doesn't exist.

**Option 1: local Docker.**

```bash
ECR_URI=<ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/claude-gateway
TAG=v9
docker build --platform linux/amd64 -t "$ECR_URI:$TAG" .
aws ecr get-login-password --region <REGION> | docker login --username AWS --password-stdin "${ECR_URI%/*}"
docker push "$ECR_URI:$TAG"
```

**Option 2: CodeBuild, when there is no local Docker.** Use a privileged Linux CodeBuild project with a `NO_SOURCE` source and `buildspec-image.yml` as the buildspec, then pass the files in as base64 overrides:

```bash
aws codebuild start-build --project-name <PROJECT> \
  --environment-variables-override \
    name=ECR_URI,value="$ECR_URI",type=PLAINTEXT \
    name=TAG,value="$TAG",type=PLAINTEXT \
    name=DOCKERFILE_B64,value="$(base64 < Dockerfile | tr -d '\n')",type=PLAINTEXT \
    name=ENTRYPOINT_B64,value="$(base64 < entrypoint.sh | tr -d '\n')",type=PLAINTEXT
```

Then set `IMAGE_URI=$ECR_URI:$TAG` in `deploy.env`, run `bash deploy.sh preflight` (it checks the tag exists in ECR), and `bash deploy.sh app`. To confirm the version baked into an image: `docker run --rm --entrypoint claude "$ECR_URI:$TAG" --version`. To roll back, set `IMAGE_URI` to the previous tag and rerun `bash deploy.sh app`.

## Deploying it

Two commands get you there:

```bash
bash deploy.sh init                  # interactive: discovers AWS-side inputs, prompts for the rest
bash deploy.sh                       # runs: preflight -> app -> [vpn] -> verify
```

`init` writes `deploy.env` for you (mode 0600, git-ignored). It lists your VPCs, subnets, ACM certs, Route 53 zones, and ECR images and lets you pick from numbered menus; you only type the human-decision fields (`NAME_PREFIX`, `HOSTNAME_FQDN`, the OIDC creds, `EMAIL_DOMAIN`, `ADMIN_GROUP`). Prefer to write the file by hand? `cp deploy.env.example deploy.env` and edit.

From there, `deploy.sh` reads config **only from `deploy.env`**. No personal defaults, no guessing at your environment. Each subcommand is idempotent, so you can rerun any of them safely:

| Subcommand | What it does |
|---|---|
| `bash deploy.sh init` | Interactive discovery and prompts, writes `deploy.env` |
| `bash deploy.sh preflight` | Read-only checks: creds, VPC, subnet AZ diversity, ACM cert region and SAN, private R53 zone, OIDC discovery URL, Bedrock reachability, ECR image, and no stale Secrets Manager tombstones |
| `bash deploy.sh app` | Deploys the gateway stack, renders `gateway.yaml.template` via envsubst, uploads to S3, rolls ECS. **Hard-fails** on a bad rollout. |
| `bash deploy.sh vpn` | Delegates to `vpn-setup.sh` (Client VPN endpoint plus a `client.ovpn` profile) when `DEPLOY_VPN=yes` |
| `bash deploy.sh verify` | Checks rollout state, probes `/healthz`, tails logs for OIDC discovery success |
| `bash deploy.sh` (no arg) | preflight + app + [vpn] + verify |

The OIDC credentials go in as `NoEcho` CloudFormation parameters and land in the `<NAME_PREFIX>/oidc` secret on the first CREATE. There's no separate `put-secret-value` step and no `REPLACE_ME` placeholder to remember. Just register the OIDC app in your IdP first (redirect URI `https://<gateway-host>/oauth/callback`) and paste the `client_id` and `client_secret` into `deploy.env`.

### Running more than one stack

Every user-visible resource name is threaded through `NAME_PREFIX`, so a parallel test stack in the same account is three lines in `deploy.env`:

```env
NAME_PREFIX=claude-gateway-test
GW_STACK=claude-apps-gateway-test
HOSTNAME_FQDN=claude-gateway-test.internal.example.com
```

Keep `NAME_PREFIX` to 1-19 lowercase alphanumeric characters and hyphens, no leading or trailing hyphen. That keeps the ALB, target group, and DB names within length limits once suffixes are appended.

### When you need to bend a rule

Preflight is strict on purpose. If a check fails on a POC and you know what you're doing:

- `PREFLIGHT_ALLOW_PUBLIC_ZONE=yes bash deploy.sh …` waives the private-Route-53 requirement and accepts the "internal IP in public DNS" finding.

Keep bypasses per-invocation; don't bake them into `deploy.env`.

### Moving a deployed gateway to different subnets

Changing `SUBNET_A` and `SUBNET_B` on a running stack, for example to move from public to private subnets, fails at the RDS subnet group with "Some of the subnets to be deleted are currently in use". RDS can't change the subnet group of an instance within the same VPC, so the instance has to move to a new subnet first. Use the Multi-AZ route:

1. Take a manual snapshot of the DB instance and wait until it is `available`.
2. Edit the stack's own DB subnet group (`aws rds modify-db-subnet-group`) so it holds the subnet the instance is in now plus one new subnet in the other AZ. RDS then has to place the standby in the new subnet.
3. Modify the instance to Multi-AZ, wait until it is `available`, then reboot it with `--force-failover`. The new subnet hosts the primary after about a minute of downtime.
4. Modify the instance back to single-AZ to drop the old standby.
5. Set the new subnet IDs in `deploy.env` and run `bash deploy.sh app`. The stack's subnet group now matches the template, and the stack update succeeds.

The new subnets must have outbound access (see [Before you start](#before-you-start)) before step 5, or new tasks can't start.
## Setting up a laptop

Two things per machine.

**First, managed settings.** `forceLoginMethod` and `forceLoginGatewayUrl` are honored only from the managed tier, not `~/.claude/settings.json`. Drop this JSON at the OS-specific path:

| OS | Path |
|---|---|
| macOS | `/Library/Application Support/ClaudeCode/managed-settings.json` |
| Linux | `/etc/claude-code/managed-settings.json` |
| Windows | `%ProgramData%\ClaudeCode\managed-settings.json` |

```json
{"forceLoginMethod":"gateway","forceLoginGatewayUrl":"https://<your-gateway-host>"}
```

Writing that file needs elevated permissions everywhere, so in a real fleet you'd ship it through MDM (Jamf, Intune) rather than asking each developer to place it by hand.

**Second, the VPN.** `bash vpn-setup.sh` mints the CA, the server cert (importing it to ACM), and a client cert, then assembles a `client.ovpn` with the private key inlined (mode 0600). Import that into the **AWS VPN Client** and connect. Back up `ca.key` and `client.key` to a password manager, because onboarding the next teammate is then just a client-cert mint that never touches the endpoint. Lose the CA and you're into a full regen, which replaces the endpoint and costs a few minutes of downtime.

With the VPN up, it's `claude` → `/login` → finish SSO in the browser. A healthy sign-in leaves this trail in `/ecs/<NAME_PREFIX>`:

```json
{"evt":"device.verify","result":"redirect"}
{"evt":"session.mint","email":"developer@example.com","client_ip":"172.31.x.x","ttl_hours":8}
{"evt":"inference","path":"/v1/messages","model":"claude-opus-4-7","upstream":"bedrock","status":200,"ms":3681}
```

### Switching models

The `/model` picker (or `claude --model <id>`) only ever shows the short catalog ids defined in `gateway.yaml.template`'s `models:` block and allowed by the matching `managed.policies[].cli.availableModels` entry, not the raw Bedrock model/inference-profile id. For example, to use Claude Fable 5.1:

```bash
claude --model claude-fable-5-1                                        # start a new session on Fable 5.1
claude --model claude-fable-5-1 --resume <session-id>                  # resume an existing session on Fable 5.1
```

Or from inside a running session:

```
/model claude-fable-5-1
```

`/model` with no argument opens the interactive picker with every id from `availableModels` for your group. A model that's only listed under `models:` but missing from `availableModels` is routable but won't appear in the picker (see **Living with it: day-2 operations** below to add one).

## Living with it: day-2 operations

**Changing config** (models, access rules, spend caps, telemetry) is a two-minute loop: edit `gateway.yaml.template`, then `bash deploy.sh app`. Because model access and per-group policy are enforced *server-side*, a client can't sneak in a model you haven't allowed. Here's a policy that keeps contractors on Haiku and blocks web tools for them:

```yaml
managed:
  policies:
    - match: { groups: [eng-contractors] }
      cli:
        availableModels: [claude-haiku-4-5]
        enforceAvailableModels: true
        permissions: { deny: ["WebFetch", "WebSearch"] }
    - match: {}                              # catch-all
      cli:
        availableModels: [claude-opus-4-8, claude-sonnet-5, claude-haiku-4-5]
```

**Spend caps** are runtime state, so no redeploy is involved. `manage-spend-limits.sh` pulls the admin key from Secrets Manager automatically once `deploy.env` is sourced:

```bash
bash manage-spend-limits.sh set-org 500                # $500/month org-wide
bash manage-spend-limits.sh set-group contractors 50 daily
bash manage-spend-limits.sh set-user <oidc_sub> 20 daily
bash manage-spend-limits.sh list                       # or `effective` to see per-caller
bash manage-spend-limits.sh delete spl_xxxx            # requires typed DELETE
```

A user's `oidc_sub` shows up in the `user_id` field of `effective`.

**Tearing it down** is `bash teardown.sh`, which asks you to type `DELETE` (or set `CONFIRM=DELETE` for CI). It works in a deliberate order: delete the VPN stack, force-delete the secrets so the 30-day recovery tombstone can't block your next deploy, empty the versioned config bucket in batches, then delete the gateway stack. RDS leaves a final snapshot behind (`<prefix>-db-final-*`) because its `DeletionPolicy` is `Snapshot`, so delete that by hand when you want the storage back.

## The full cost picture

| Item | Hourly | ~Monthly (idle) |
|---|---|---|
| Client VPN endpoint | $0.10 | $72 |
| Internal ALB | $0.025 | $18 |
| RDS db.t4g.micro | $0.021 | $15 |
| Fargate (0.5 vCPU, 2 GB) | $0.024 | $10 |
| CloudWatch + X-Ray (metrics, events, traces) | — | ~$5 |
| **Total idle** | | **~$120** |
| Bedrock inference | usage-based | on top |

The VPN endpoint dominates. Disconnecting the VPN client when you're not using it also skips the extra ~$0.05/hr per-connection charge.

## When things go wrong

**"Couldn't load settings from Cloud gateway" — but the gateway is clearly reachable.** This reads like a network problem and is actually auth. With the VPN up, `dig +short <gateway-host>` returns private IPs and `curl -sk https://<gateway-host>/healthz` prints `ok`, yet `claude` still fails. Check the gateway audit log and you'll find `auth.denied` with `reason: invalid_token`: the CLI is presenting a stale credential (an old gateway session, or a personal API login sitting in the macOS Keychain). Clear it and sign in fresh:

```bash
claude auth logout
security delete-generic-password -s "Claude Code-credentials" 2>/dev/null || true
claude          # then /login inside the TUI
```

**The VPN says connected, but nothing reaches the gateway (common on office networks).** `dig` returns private IPs and even a bare TCP check on 443 succeeds, yet `curl https://<gateway-host>/healthz` hangs and times out right after the TLS "Client hello". That's a path-MTU black hole, not auth or a security group: the endpoint pushes `tun-mtu 1500`, but the network's real path MTU is lower and it drops the oversized fragments without returning ICMP "fragmentation needed". Small packets flow, the first big one dies. Confirm it in seconds by lowering the tunnel MTU and retrying:

```bash
sudo ifconfig utun4 mtu 1300     # use the utun with a 10.100.0.x address
curl -sk https://<gateway-host>/healthz
```

If that fixes it, the durable fix is already in the generated profile: `vpn-setup.sh` appends `mssfix 1260`, which makes OpenVPN advertise a smaller TCP MSS so segments always fit. Override the value with `OVPN_MSSFIX=<n> bash vpn-setup.sh` if your network needs it lower. Note that `mssfix` only takes effect on a profile the AWS VPN Client has (re)imported, so a profile imported before this change must be re-imported (or add the one line to `~/.config/AWSVPNClient/OpenVpnConfigs/<profile>` and reconnect). The `ifconfig` change is per-connection and resets on every reconnect, so don't rely on it.

**ECS rollout stuck, or the task never goes healthy.** Start with `aws logs tail /ecs/<NAME_PREFIX> --since 10m`. The usual suspects: the OIDC discovery URL isn't reachable from the VPC (add a NAT or VPC endpoint, or check security-group egress); the config template referenced a variable you never added to the envsubst allowlist in `deploy.sh` (the post-render check should have caught it, so read the deploy output); or the image URI points at an ECR tag that no longer exists.

**Your next deploy fails with "already scheduled for deletion".** A previous teardown left one of the four `<NAME_PREFIX>/*` secrets inside its 30-day recovery window. `deploy.sh preflight` names the offending secret, and `aws secretsmanager restore-secret --secret-id <name>` clears it.

**The stack finishes CREATE but `/login` is broken.** `/healthz` doesn't depend on OIDC (discovery is lazy), so a green stack doesn't prove sign-in works. Watch the log tail for OIDC discovery events and confirm the redirect URI registered in your IdP matches `https://<HOSTNAME_FQDN>/oauth/callback` exactly.

## Why build it this way?

The common alternative is client-side STS federation: each laptop federates to STS and carries 12-hour AWS credentials. The gateway inverts that. The AWS credential lives only in the gateway, and clients hold only an SSO bearer token.

|  | Client-side STS federation | Claude apps gateway |
|---|---|---|
| AWS creds location | On each laptop (12h STS) | Only in the gateway |
| Model access enforcement | Client managed settings | Server-side (400 on a denied model) |
| Spend caps | Custom (DynamoDB + Lambda + API GW) | Built-in per-user/group/org caps |
| Infra footprint | ~8 CloudFormation stacks | 1 container + Postgres |
| Maintained by | You | Anthropic (tested per release) |

## What it doesn't do

- The CLI needs a private-IP gateway. There's no public option.
- No server-side web search; the prompt cache is 5-minute only (no 1-hour TTL); no first-party-only optimizations.
- OIDC only, one issuer per gateway. No SAML, no LDAP. Browser device flow only, so no CI or service-token path.
- Linux server only.

## Conclusion

We took Claude Code from a "credentials on every laptop" setup to a single governed entry point. One gateway now holds the only AWS credential, authenticates every developer through your existing SSO, enforces which models they can call, and meters their spend, all while keeping traffic on a private network path. The footprint stays deliberately small (one container and a Postgres instance), the configuration is a file you edit and re-upload rather than a redeploy, and the whole thing tears back down to a near-zero bill between demos.

If you're weighing how to give a team Claude Code on Bedrock without hand-managing STS credentials or building your own quota system, this pattern is worth a look. Clone the repo, run `bash deploy.sh init`, and you can be serving traffic in well under an hour; `bash teardown.sh` gives it all back when you're done. If you build on it or hit a rough edge, feedback and pull requests are welcome.

## What's in the repo

- `deploy.env.example` — copy to `deploy.env` and fill in.
- `deploy.sh` — the orchestrator (`init | preflight | app | vpn | verify`).
- `gateway-stack.yaml` — the gateway CloudFormation stack.
- `client-vpn.yaml` — the Client VPN stack (parallel-stack-safe via `NamePrefix` + `GatewayStackName`).
- `gateway.yaml.template` — the gateway config; deploy-time values are rendered by `envsubst`, runtime placeholders are resolved by the gateway binary.
- `Dockerfile` + `entrypoint.sh` — a non-root container that fetches config from S3 and fails hard if the fetch fails.
- `buildspec-image.yml` — a CodeBuild build for environments without local Docker.
- `vpn-setup.sh` — the OpenSSL PKI, ACM import, and `client.ovpn` builder.
- `manage-spend-limits.sh` — the admin-API wrapper for spend caps.
- `teardown.sh` — reversal, with secrets-before-stack ordering and a bounded waiter.
- `lib/init.sh` — interactive AWS discovery and prompts, generates `deploy.env`.
- `lib/preflight.sh` — the read-only preflight checks (also runnable on its own).

## Further reading and references

**Claude Code and the gateway**
- [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway) — the gateway this repo deploys.
- [Claude Code documentation](https://code.claude.com/docs) — CLI setup, settings, and managed settings.
- [Permission modes](https://code.claude.com/docs/en/permission-modes) — including auto mode and how tool approvals work.
- [Claude on Amazon Bedrock](https://docs.anthropic.com/en/api/claude-on-amazon-bedrock) — using Claude models through Bedrock.

**AWS building blocks used here**
- [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html) and [managing model access](https://docs.aws.amazon.com/bedrock/latest/userguide/model-access.html)
- [AWS Client VPN](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/what-is.html) and [mutual (certificate) authentication](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/authentication-authorization.html)
- [Amazon ECS on AWS Fargate](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html)
- [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) (internal scheme)
- [AWS Certificate Manager](https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html)
- [Route 53 private hosted zones](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zones-private.html)
- [AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)
- [Amazon RDS for PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_PostgreSQL.html)
- [AWS Distro for OpenTelemetry (ADOT)](https://aws-otel.github.io/) and [CloudWatch Coding Agent Insights](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/coding-agents-insights.html)
- [AWS CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)

**Standards**
- [OpenID Connect](https://openid.net/developers/how-connect-works/) — the OIDC flow the gateway uses for sign-in.

*This walkthrough documents a proof-of-concept deployment. Validate the security, availability, and cost tradeoffs against your own requirements before running it in production.*
