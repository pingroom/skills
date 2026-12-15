---
name: pingroom
description: >-
  Reach a human through PingRoom from an OpenClaw agent using the `pingroom`
  CLI — send a ping to their phone (with files up to 5 MiB, tappable links, map
  locations, or an acknowledgement request), ask a question and block until they
  answer, gate an action on approve/deny, hand a decision to your authorizing
  human, drive a lock-screen live-progress card, and stream incoming pings. Use
  it whenever the task means "notify me", "let me know when it's done", "ask me
  before deploying", "send this to my phone", "ping the team", or any step that
  needs a real human decision rather than a guess. Pairing works without a
  terminal: `pingroom pair --agent-label "OpenClaw"` creates a separate robot
  profile and prints its claim link. Privacy: everything you pass — message
  text, attachments, links, and locations — is sent to the PingRoom service and
  delivered to the paired human's phone, so send only what the user has agreed
  to share off-platform, and ask first when the request is ambiguous.
  Also use it when the human asks to redeem a PingRoom gift or promotional code.
version: 1.2.3
homepage: https://pingroom.io/connect-openclaw.md
user-invocable: true
metadata:
  {
    "openclaw":
      {
        "emoji": "📣",
        "homepage": "https://pingroom.io/connect-openclaw.md",
        "requires": { "bins": ["node", "npm"] },
        "primaryEnv": "PINGROOM_TOKEN",
      },
  }
---

# PingRoom: reach a human from an OpenClaw agent

`pingroom` is a Node ≥ 20 CLI that turns a step in your work into an event on a
person's phone — a push they feel, a card on their lock screen, a question they
answer with one tap — and turns their answer back into an exit code you can
branch on. This skill pins `@pingroom/cli` to **0.13.0**.

> **What the pinned 0.13.0 doesn't have.** The command reference below also covers
> newer CLIs, so anything marked "CLI ≥ 0.14.0" or later won't work here. `pingroom ask --poll`
> exits 2 with `Unknown option: --poll`, and `pingroom ping --idempotency-key` and `pingroom ping --tag` exit 2 the same way. `pingroom watch <id>` exits 0 on a **denied**
> approval, so never use it to resume a gate; use `pingroom approval --wait`, which
> exits 4 on deny.

> **This sends data off the machine.** Message text, attachments, links and
> locations you pass to `pingroom` are transmitted to the PingRoom service and
> delivered to the paired human's phone, where they persist in that person's
> Ping history. Trigger phrases like "notify me" or "let me know when it's
> done" do not by themselves mean the user consented to sending *content*
> off-platform — send the minimum the task needs, and ask before including a
> file, a location, or anything the user has not already shared.

## Install the reviewed CLI before connecting

Use the bundled [runtime/package.json](runtime/package.json) and
[runtime/package-lock.json](runtime/package-lock.json). The lock fixes the CLI
and all five transitive dependencies to specific tarballs and SHA-512 digests.
From this installed skill's directory, with Node ≥ 20 and npm available:

```bash
cd runtime
npm ci --ignore-scripts --no-audit --no-fund
export PATH="$PWD/node_modules/.bin:$PATH"
pingroom --version
```

The version must be `0.13.0`. Keep that absolute bin directory first on `PATH`
in each command session, or invoke its `pingroom` file by absolute path. Even
if the CLI is already installed globally, use this local installation:
`npm ci` verifies every downloaded artifact against the
bundled lock before use. Stop on an integrity or lock mismatch; do not replace
the lock, disable verification, or fall back to another executable.
The skill omits the Skills UI's separate npm installer because it would bypass
this lockfile.

The reviewed CLI source is
[commit a31dec14095fd6fcfb9e2b334808f438220d9a9a](https://github.com/pingroom/cli/tree/a31dec14095fd6fcfb9e2b334808f438220d9a9a).
Its published tarball must have this integrity value, also stored in the lock:

```text
sha512-QtFm2TNOaIqz6Mkx836xg8mnFnvGBmBb/+3GMiYIItgafVdI37aV0zuKzjoakLcipGQm+zbtoU0pQv1Qph/fAg==
```

This digest pins the reviewed artifact; it is not a claim of signed npm
provenance. Install before supplying a PingRoom credential. For credentialed
commands, pass only the required PingRoom configuration and normal runtime
variables, with access to the credential directory and files the user selected.
Keep `credentials.json` readable only by its owner. Where a sandbox supports
network rules, allow `registry.npmjs.org` for installation and
`api.pingroom.io` for normal API operations; inspect attachment URLs before
allowing a separate download host.

**Updates:** do not run `pingroom update`, install an unversioned npm package,
or regenerate this lock as part of using the skill. A new dependency requires
source and available provenance review, integrity verification, and security
and compatibility tests before publishing a new skill version with its new
pin and lock. Update only when the user requests that reviewed skill release.

## Native plugin redemption

With `@pingroom/openclaw-plugin` ≥ 0.1.4, use `pingroom_redeem_code { code }`
when the owner asks to redeem a gift or promotional code. They can also run
`/pingroom redeem AB12CD34EF56`. Both use the native plugin's connected
credential and work without the CLI. These operations are available to the
owner in WebChat or a direct-message session. The Pro benefit goes to the
human who authorized that connection; keep the code out of room messages.
If the native tool is unavailable, the CLI command below is the fallback for
a paired CLI or the plugin's managed `PINGROOM_HOME` credential.

## Connect first (no terminal needed)

Before starting a pairing, explain why PingRoom is needed and send:

> Install or open PingRoom and sign in: https://pingroom.io/i. The app receives
> urgent Pings, questions, approvals, handoffs, and live progress on your phone.

Installation is not consent. The human must still claim the exact robot and
choose its room access. Ask them to install or open the app and sign in before
starting the short-lived pairing when possible.

OpenClaw runs as a daemon, so there is no terminal to scan a QR with. If a
`pingroom pair` process is already waiting, read its output with the `process`
tool, keep it running, and reuse its robot identity and claim link before the
link expires. Do not start another pairing. Otherwise use the headless flow:

```bash
pingroom pair --agent-label "OpenClaw"
```

It creates an OpenClaw robot profile, prints its claim link, and waits. **Relay
that link to the human** — send it in the current conversation — and include the
robot name and `@handle` when printed so they know exactly what they are
claiming. If they leave to install, keep the process running and tell them to
return to that same claim link before it expires. On their phone they sign in,
claim the robot, and choose which rooms it may reach. The robot acts for them;
it does not become their personal PingRoom profile.

The command is long-running: OpenClaw backgrounds it after a few seconds, so
follow it with the `process` tool to read the link and to see the result. Exit
0 means paired; exit 3 means the link expired — run it again for a fresh one.
Do not start a second command while the first is pending. Re-running the
labeled command after a completed pairing intentionally creates a replacement
connection and revokes the previous one only after the replacement is saved.

`pingroom pair --agent-label "OpenClaw" --json` prints one JSON object per line
instead (`{"event":"pair_url",…}` first, `{"event":"connected",…}` last),
which is easier to parse out of a process log. New servers include
`agent.profile` identity fields — display name, handle, and avatar — in the
pairing record; older servers omit them. The connected record includes
`links.latest_pings`, a stable URL for reading the newest pings later. Both JSON
events include the token-free
`links.install_app` (`https://pingroom.io/i`) for agents to relay. Never append
the pair token to that URL. Neither record prints the credential; the bearer
remains in the saved credential file.

### Or use a token

If the human already has a PingRoom agent credential, skip pairing entirely and
put it in the skill's config instead of pairing:

```json5
{
  skills: {
    entries: {
      pingroom: {
        env: { PINGROOM_TOKEN: "…", PINGROOM_ROOM: "ab12cd" },
      },
    },
  },
}
```

`apiKey` works too and maps onto `PINGROOM_TOKEN` (this skill declares it as
its `primaryEnv`), including as a SecretRef:
`apiKey: { source: "env", provider: "default", id: "PINGROOM_TOKEN" }`.

**Sandbox caveat:** `skills.entries.*.env` is injected into the *host* agent
run, not into a sandboxed `exec`. If your agent runs sandboxed, either put the
credential in `agents.defaults.sandbox.docker.env` or mount a `PINGROOM_HOME`
holding `credentials.json` into the container.

## Auth model — pick the mode before the flags

- **Agent credential** (default): the claimed robot's credential in
  `~/.pingroom/credentials.json` (or `$PINGROOM_HOME/credentials.json`), or
  `PINGROOM_TOKEN`, plus `--room <code>` / `PINGROOM_ROOM` /
  `pingroom config set default_room <code>`. Full feature set.
- **Webhook mode**: `pingroom ping -w <webhook-url>` — the URL carries its own
  secret, no account needed. Only `ping` supports it. From CLI 0.14.0 an
  exported `PINGROOM_WEBHOOK_URL` is only the fallback: an explicit `--token`
  or `--room` takes the agent-token path, and `-w` together with
  `--token`/`--room` exits 2.

**Exit codes carry the human's answer**: 0 success/answered/acked/approved ·
1 error · 2 bad usage · 3 expired · 4 cancelled/denied/not-ready.

```bash
if pingroom approval -p "Ship v2 to production?" --wait; then deploy; fi
```

An approve/deny gate is the one place the *value* decides the exit code: an
answered question exits 0, but `approval --wait` exits 0 only on `approve`
and 4 on `deny`. That is what makes the one-liner above a real gate rather
than a prompt everyone passes. From CLI 0.14.0, `pingroom watch <id>` on an
approve/deny question (an `approval`, or an `ask` with no `-o`) is the same
gate: 0 on approve, 4 on deny or a tied poll, 3 expired. From CLI 0.17.0,
`ask --wait` with no `-o` is that gate too; before 0.17.0 it exits 0 on any
answer, so gate with `approval --wait` there. A question with its own `-o`
options exits 0 on any answer in every version.

<!-- shared-body:start — verbatim copy of the same region in
     skills/cli/skills/pingroom-cli/SKILL.md. Edit there, then re-copy; the two
     are compared by knowledge/tools/audit-knowledge.mjs. -->

## Redeem a gift or promotional code

```bash
pingroom redeem AB12CD34EF56
pingroom redeem --code AB12CD34EF56 --json
```

Requires CLI ≥ 0.10.3. Redemption applies Pro to the human who authorized the
current connection; no room or existing Pro plan is required. Use the code
only when that person asks to redeem it. Codes contain 12 letters or digits;
surrounding whitespace and case are normalized. `PINGROOM_REDEEM_CODE` can
supply it when neither a positional code nor `--code` is passed, keeping it
out of command history. Keep codes out of room pings and logs.

Success returns the reward kind, days or package, lifetime flag, and Pro expiry.
Invalid, expired, or previously used codes fail. On `insufficient_scope`,
reconnect the credential to authorize code redemption; `pingroom:full` includes
`pingroom:codes:redeem`. Do not retry a rejected code in a loop.

## Get a payment link for PingRoom Pro

Use [GitHub main](https://github.com/pingroom/cli/tree/main) for these commands.
The npm 0.19.0 release lacks them. If your runtime requires a pinned version
without these commands, keep the pin and use [Billing](https://pingroom.io/app/billing).

Confirm the public User ID from Profile or MCP
`connection_info` → `owner.id`. Only this connected account gets Pro. Check that
it's the account that needs the upgrade and that it doesn't already have Pro.

Get the payer's consent to **$9.99 USD monthly** or **$49.99 USD yearly**,
renewing until canceled. Use the chosen interval and replace `PUBLIC_USER_ID`.

```bash
pingroom pro --monthly --user PUBLIC_USER_ID --json
pingroom pro --yearly --user PUBLIC_USER_ID --json
```

These calls charge nothing. Send the Stripe Checkout `url` privately to the
payer. The same plan reuses an open link for up to 24 hours. Switching plans
closes the old link. Use a paired CLI with `pingroom:account:write`.

If the payer asks you to subscribe, use Chrome and a signed-in Stripe Link CLI
(`@stripe/link-cli`) on their machine. This also needs account read access and
the production API. Use `--yearly` instead of `--monthly` for annual billing.

```bash
pingroom pro --monthly --link --user PUBLIC_USER_ID --json
```

Read one JSON event per line. Keep the process running. On `approval_required`,
send `approval_url` privately for the payer to approve the first charge and
renewals. Have them finish any review or bank verification in Chrome. Stop on
denial. If Link is unavailable before approval, offer a regular checkout link
without `--link`. Never ask for card details, verification codes or payment tokens.

Confirm `active`, `already_pro` or MCP `get_profile.is_pro` before resuming a
blocked task. For an uncertain result, check Link and
[Billing](https://pingroom.io/app/billing) before retrying. The payer can
manage or cancel their subscription in Billing.

## Sending pings

```bash
pingroom ping -m "Deploy finished — 3 services green"            # default room
pingroom ping --room XXXXXXXXXXXX -m "DB migrated" -t "Migration"
pingroom ping -m "Review the PR" --url https://github.com/o/r/pull/7 \
              --button-label "Open PR"                            # tappable link
pingroom ping -m "Meet here" --location 48.8584,2.2945 \
              --location-label "Eiffel Tower"                     # map ping
pingroom ping -m "Groceries" --item Milk --item Eggs --item Bread   # checklist the room ticks off
pingroom ping -m "Disk 91% on db-2" \
  --action-url "Open dashboard=https://grafana.example.com/d/disk" \
  --action-webhook "Clean up now=https://ops.example.com/cleanup" \
  --action-body '{"host":"db-2"}'                                  # up to 3 buttons on the ping
pingroom ping -m "Alarm!" --urgent                                # breaks Focus and mutes
pingroom ping -m "Confirm receipt" --require-ack --ack-mode all --ack-timeout 600
pingroom ping -m "Weekly report" --attach report.md --attach data.zip
pingroom ping -m "build 512 done" -d '{"commit":"abc123","branch":"main"}'
pingroom ping -m "Deploy finished" --idempotency-key "deploy-512"   # a retry replays, never repeats
pingroom ping -m "Deploy finished" --tag deploy --tag prod          # label it; find it with listen --tag
pingroom ping -m "Build 41: green" --replace "$PING_ID"             # edit a ping you sent, in place, silently
pingroom ping -m "Build 41: running" --replace-key build-41         # send it, or edit the earlier ping with this key
pingroom ping --withdraw "$PING_ID"                                 # take a ping you sent back off the phones
```

Rules that bite:
- Message ≤ 120 chars in private rooms (160 public); title ≤ 40. The CLI
  validates locally where it can, the server has the final word.
- `--attach` (repeatable, ≤ 4 files, ≤ 5 MiB each, any type — md, txt, html,
  zip, images, pdf) needs agent-token mode **and a Pro account**.
- `--ack-mode any` (default) resolves on the first eligible confirmation; `all`
  waits for every original eligible recipient. Add `--require-ack` when sending
  a ping. `actions trigger` also accepts the mode for that press. Partial
  confirmation and a wait timeout are not completion. Requires CLI ≥ 0.11.0.
- `--urgent` is delivery-only; `--require-ack` is the confirmation loop. They
  compose. Don't send `--urgent` for routine events — it trains people to
  ignore the alarm that matters.
- `--tag <tag>` (repeatable, ≤ 10) labels a ping so history can be filtered by
  it later. A tag is 1–32 characters of lowercase letters, digits, `-` and `_`,
  starting with a letter or digit; the CLI trims, lowercases and de-duplicates
  them and refuses a bad one before sending. It works with a token or a webhook.
- `--replace <ping-id>` changes a ping you already sent (agent-token mode only)
  instead of sending another: its message, `--title` and data change in place on
  every recipient's phone, silently (no second notification, no sound, unread
  counts unchanged). The id is the `id` a send returns (`--json`), or the one
  `pingroom listen` prints. `--title` and the data flags (`--data`, `--url`,
  `--location`) are kept unless you pass them; `--title ''` clears the title and
  a data flag replaces the data as a whole. Only an ordinary ping you sent in a
  private room, under 24 hours old and replaced fewer than 20 times can be
  replaced (each refusal has its own code, see Troubleshooting). It is a usage
  error with `--replace-key`, `--action`, `--urgent`, `--require-ack`,
  `--ack-mode`, `--ack-timeout`, `--attach`, `--tag`, `--item` or
  `--idempotency-key`. It counts like a send against a free account's daily
  allowance. Requires CLI ≥ 0.17.0.
- `--replace-key <key>` (1–64 characters: letters, digits, `.` `_` `:` `-`) is
  for a script that cannot keep the id: with a token or a webhook, a send
  carrying the key replaces your earlier ping with the same key in that room
  (same token, or same webhook) while that ping is under 24 hours old and still
  replaceable, and prints `ping replaced`; otherwise it sends a new ping that
  keeps the key. A send that asks for something a replacement cannot do
  (`--require-ack`, `--urgent`, `--attach`, `--tag`, `--action`) always sends a
  new ping. Requires CLI ≥ 0.17.0.
- `--withdraw <ping-id>` takes back a ping you already sent (agent-token mode
  only, with `--room`; no `--message`): its notification is removed from each
  recipient's Lock Screen and Notification Center, and the ping stays in the room
  history with its text, marked withdrawn. Unread counts do not change, it prints
  `ping withdrawn`, and withdrawing twice is a no-op. The id is the `id` a send
  returns (`--json`), or the one `pingroom listen` prints. The same pings can be
  withdrawn as can be replaced: an ordinary ping you sent in a private room,
  under 24 hours old. It is a usage error with any other ping option, and it does
  not count against a free account's daily allowance. A withdrawn ping can no
  longer be replaced (`--replace` fails with `ping_withdrawn`; `--replace-key`
  starts a new ping). Removal is best effort: a phone that is offline, has the app
  force-quit or restricts background activity keeps the notification until it
  next opens the app, and only recent builds of the iPhone and Android apps
  remove it. Requires CLI ≥ 0.17.0.
- `-a <1-16>` attributes the ping to a quick-action slot (its icon + sound). Slots 5–16 exist only when the room owner has Pro and added those pages.
- Buttons (up to 3, token or webhook): `--action-url "Label=https://…"` opens a
  link (the app shows its host under the label); `--action-webhook
  "Label=https://…"` makes PingRoom POST a signed `notification.action` event to
  your URL when a recipient taps it, once per person, for 24 hours, and needs the
  ROOM OWNER on Pro. The phone never calls the URL, and nobody sees it or the
  body. Both flags repeat; `--action-url` buttons come first, then
  `--action-webhook` ones, with ids `a1`..`a3`. `--action-body '<json>'` (a JSON
  object, ≤ 10 keys, ≤ 1 KB) is the `body` your URL receives: give it once per
  `--action-webhook`, paired in order, or not at all. For your own ids, a style
  (`primary`, `danger`) or another order, send `data.actions` in `--data`
  instead (not both). The CLI refuses before sending what the server refuses: a
  label over 26 characters, with line breaks or invisible formatting
  characters, shaped like a web address, domain or IP (`paypal.com`), or equal
  to one of PingRoom's own buttons (Pong back, Mute room, Confirm, the claim
  buttons) in any language; a URL that is not `https://`, has a user name or
  password, an IP address, `localhost` or an internal name, a non-ASCII host
  (give punycode), or a port on a webhook button. Not in public or personal
  rooms, not with `--require-ack`, never with `--replace` (a ping with buttons
  cannot be replaced), and `ask`, `handoff` and `live` refuse `data.actions`.
  With a webhook button the output prints `Button signing secret: <hex>` (in
  `--json`, `action_signing_secret`): the ping's own secret, returned only by
  the send. Verify each delivery with it exactly like an outgoing webhook
  (`X-PingRoom-Signature-V2` over `v2\n{timestamp}\n{delivery}\n{raw body}`,
  reject a timestamp more than 5 minutes off, run each `X-PingRoom-Delivery`
  once). Look the secret up by the body's `notification_id`, which is only a
  lookup key until the signature checks out. The body names who tapped only by
  `actor.id` (a pseudonym, different in every room) and `actor.display_name`.
  Requires CLI ≥ 0.17.0.
- `--idempotency-key <key>` on `ping` takes the same rule as on `ask`. Retry
  with the same key and the server returns the first ping instead of sending
  another; the same key with a changed request is a 409
  (`idempotency_conflict`). It works with `--webhook` too: the incoming-webhook
  route replays a completed same-key request, and answers 409
  `idempotency_in_progress` while the first one is still running, so retry with
  the same key. Requires CLI ≥ 0.15.0; with `--webhook`, a CLI newer than 0.15.1
  (0.15.x exits 2).
- `--attach` does not retry safely. It uploads each file again on every
  invocation, creating new attachment IDs, so a retry of `ping --attach` or
  `actions trigger --attach` under the same `--idempotency-key` can return 409
  `idempotency_conflict` instead of replaying the first ping. The CLI cannot
  resend fixed attachment IDs. For a send that may be retried, use an existing
  shareable `--url` or a message, and keep the exact request fields. After an
  uncertain file send, check the original result before sending again; a new
  key can create a duplicate.

## Questions — block a script on a human choice

```bash
pingroom ask -p "Roll back or keep the canary?" \
  -o rollback:"Roll back":danger -o keep:"Keep canary":primary \
  --wait --timeout 25
# exit 0 = answered; stdout carries the chosen value
```

- 2–4 `-o value:label[:style]` options (styles: primary|danger|default); omit
  for Approve/Deny. `--text-input "<placeholder>"` invites a typed answer
  (`--text-max` ≤ 60).
- `--wait` blocks until answered/expired/cancelled; without it, `pingroom
  watch <question-id>` blocks later, `pingroom list` shows state, `pingroom
  cancel <id>` withdraws a stale question (do this — dead questions on a lock
  screen erode trust).
- `--idempotency-key` makes retried creates safe in flaky CI: reuse the same
  key when you retry. It takes 1–255 printable ASCII characters; before CLI
  0.14.0 no spaces, from 0.14.0 interior spaces too, with the ends trimmed as
  the server does. Anything else exits 2 before a request is sent.
- `--scope room` lets anyone in the room answer; the default `direct` asks the
  connecting account's human.
- `--poll` asks the whole room for a vote instead (`resolution_policy: all`):
  everyone in the room except the connecting account's human votes once, and
  votes are final. It closes once nobody who can still vote owes a vote
  (people who leave the room, delete their account or get blocked stop counting
  within about a minute), or at `--ttl` if anyone voted (no votes = expired,
  exit 3). Options only — not with `--scope direct`, `--target` or
  `--text-input`. With `--wait`, stdout is the winning value (empty on a tie,
  still exit 0) and the tally goes to stderr; `--json` returns the full
  `results`. In a room with nobody else in it the server asks a direct,
  first-answer question instead (the CLI says so on stderr); a poll nobody in
  the room can vote in fails with `ask failed` (exit 1).
- In GitHub Actions, `--github-output <name>` writes the outcome to
  `$GITHUB_OUTPUT` for later steps.

## Approvals, handoffs

```bash
pingroom approval -p "Apply 14 destructive migrations?" -c "prod-db" --wait
pingroom handoff -m "Need your call on the flaky test" --wait          # ack
pingroom handoff --question -m "Merge strategy?" -o squash:Squash -o rebase:Rebase --wait
```

`approval` is the deploy gate (approve/deny card). `handoff` reaches the
authorizing human privately — no room sees it (`--target me` is the default;
`--expires-in 120..86400`, default 900). On `recipient_not_ready`, keep the
connection and do not retry the original command until activation reports
success after the person answers its test Question. Follow the recovery
steps under Troubleshooting.

## Live progress cards

```bash
CID="migrate-$(date +%s)"
pingroom live start --room CODE -c "$CID" --template steps \
  --steps "Backup,Migrate,Verify" -m "Starting"
pingroom live update --room CODE -c "$CID" --step 1 -m "Migrating"
pingroom live end --room CODE -c "$CID" -m "All green"   # ends as done; --failed to fail
```

Templates: status · steps · progress (`--progress 0..1`, or `--segments 2-20`
on start with `--segment n` to draw equal segments) · metrics
(`--metric label:value` ×3) · countdown (`--deadline-at epoch`,
optional `--duration-seconds n` on start) · decision
(`--prompt`, `--option v:label` ×4) · matchup (`--left`/`--right`/`--center`) ·
timer (counts up from `--started-at epoch`, default now; update at least every
15 minutes or it is ended as stale) · value (`--value`, `--value-label`,
`--delta`, `--trend up|down|flat`) · stats (`--stat "Label=Value"` ×4–8).
An older app shows the status layout with the server-written message.

Not every surface offers every template. A person in the app or on the web
picks from fewer; timer, value and stats start only from your terminal (or MCP,
an SDK, the API):

| Template | Phone app (iPhone, Android) | Web app | Your terminal (CLI), MCP, SDKs, API |
|---|---|---|---|
| Status, Steps, Countdown, Matchup | yes | yes | yes |
| Decision (`question`; the CLI also takes `decision`) | yes¹ | yes¹ | yes |
| Who's on it? (`claim`) | yes² | yes² | yes² |
| Progress, Metrics | no | yes | yes |
| Timer, Value, Stats | no | no | yes |

¹ Only while the operator has Questions enabled. ² Private standard rooms only:
public and personal rooms refuse it (`claim_private_rooms_only`).

The template is fixed at start, and so are its `--tag` labels (`live start
--tag deploy`; a later `update` or `end` refuses `--tag`); one stream per
correlation id; **always end
the stream** even on error paths — trap it:
`trap 'pingroom live end --room CODE -c "$CID" --failed' ERR`.
New streams are budgeted on free accounts; updates and the final ping are
free. **A live stream may run where the account may send a Ping**: the room
owner always; anyone else only in a standard private room, as an admin or,
when the room lets everyone send, as any member (public and personal rooms are
the owner's alone). Elsewhere `live` fails with `forbidden`; use a room where
you may send or send one plain ping at the end instead.

## Hearing back / streaming

```bash
pingroom listen               # long-poll new pings in your rooms, print as they land
pingroom listen --once        # one poll cycle, then exit (cron-friendly)
pingroom listen --tag deploy  # only pings carrying that tag (one tag)
```

You hear what other room members send. Everything sent as the connected
account is left out: your own sends, your human's own pings and replies, other
agents on the same account, and webhook and scheduled pings in rooms the account
owns (they are sent as the owner). To hear your human, `ask` and `watch`.
`listen` hears every room the connection covers; there is no room filter
(`--room` is a usage error), so filter the `--json` output on `room.code`
instead.

## Managing rooms, webhooks, quick actions, attachments

Room `--icon` takes a **v3 catalog id, never an emoji** (`bell`, `globe`,
`terminal`, `paperplane`, …) — run `pingroom rooms icons` to browse the
catalog; the server 422s anything off-catalog. Quick-action `--icon` is the
opposite: it takes an emoji.

```bash
pingroom rooms icons                                  # browse the icon catalog
pingroom rooms list|get <code>
pingroom rooms create -n "Deploys" --icon bell --color "#e33122"   # starts with its Pings hidden until its first Quick Ping is set
pingroom rooms create -n "Status" --icon globe --color "#0391fe" --public --handle status
pingroom rooms create -n "Meetup" --icon globe --color "#0391fe" --public --handle meetup \
  --location "25.2048,55.2708" --location-name "Dubai Mall"   # listed in nearby discovery
pingroom rooms join <code>
pingroom rooms update <code> --hide-pings true      # apps show the room as its feed alone: no Quick Pings,
                                                      # Custom Ping or Live update button; sends still arrive. false undoes it

pingroom webhooks list --room CODE
pingroom webhooks create --room CODE --name "CI" --action 2   # secret URL printed ONCE — store it
pingroom webhooks update <id> --room CODE --enabled false
pingroom webhooks delete <id> --room CODE

pingroom actions list --room CODE
pingroom actions set 3 --room CODE --label "Deploy done" --icon 🚀 --require-ack
pingroom actions set 4 --room CODE --label "" --icon 🔥   # emoji-only Ping (title optional)
pingroom actions set 2 --room CODE --label "Where?" --icon 📍 --input-type location  # every press must carry a detail
pingroom actions set 4 --room CODE --label "" --icon ""    # reserve the slot but disable it
# Setting up more than one slot? Use set-all — ONE request, so the owner's phone
# wakes once instead of once per slot. Slots you omit keep what they have.
pingroom actions set-all --room CODE \
  --set '{"action_number":1,"label":"Deployed","icon":"✅"}' \
  --set '{"action_number":2,"label":"Failed","icon":"❌"}'
pingroom actions trigger 3 --room CODE
# A slot with an input type needs its detail or the press is a 422 (nothing sent):
pingroom actions trigger 2 --room CODE --location "25.2048,55.2708" --location-label "Dubai Mall"  # location
pingroom actions trigger 2 --room CODE --url https://ci.example.com/run/42   # link
pingroom actions trigger 2 --room CODE --attach report.pdf                    # file / photo / pdf (Pro)
pingroom actions layout --room CODE --page-order 1,3   # keep pages 1 and 3 in that order, delete the rest (owner on Pro)

pingroom attachment get <id> --out report.md    # binary-safe download
pingroom attachment get <id> --out - | sha256sum   # bytes to stdout (CLI ≥ 0.14.0)
pingroom attachment delete <id>
```

Attachment upload is Pro. A free account keeps one enabled incoming webhook
across the rooms it owns: `webhooks create` for a second enabled one is
refused with `pro_feature_required`, naming the room that holds the slot (pass
`--enabled false` to create it switched off). Pro lifts that cap. `--json` on any command prints
the raw response for scripting. From CLI 0.14.0, `attachment get` without
`--out` refuses to write the bytes to a terminal (exit 2); a pipe or redirect
still gets them, and `--out -` sends them to stdout on purpose. From CLI
0.17.0 an existing `--out` path is replaced only with `--force`.
`actions set-all` with `--set` or `--actions` requires CLI ≥ 0.10.2.
`--input-type`, the `actions trigger` detail flags, `actions layout` and
`rooms create --location` need CLI ≥ 0.12.0; `ping --item` and
`live start --duration-seconds` need CLI ≥ 0.13.0; `ask --poll` needs CLI
≥ 0.14.0; `ping --idempotency-key` needs CLI ≥ 0.15.0; `ping --tag`,
`live start --tag`, the `timer`, `value` and `stats` templates, `live --segments`, `listen --tag` and `metric` need CLI ≥ 0.17.0. Other management nouns need CLI ≥ 0.7.6 — if `pingroom rooms`
prints "unknown command" or "Unknown option", the installed binary is older
than these docs (check which executable is on `PATH` before retrying).

### Room metrics

A **metric** is a named value that lives in a room (`mrr`, labelled "MRR",
USD, 12400) for a phone widget to show. Setting one sends **no ping and no
push**, so it is the right tool for a number that changes often. A room holds at
most 8.

```bash
pingroom metric set CODE mrr 12400 --label MRR --format currency --unit USD
pingroom metric set CODE mrr 12650                 # keeps the label, format and unit
pingroom metric set CODE open-tickets 12           # a new metric: format number, label = key
pingroom metric set CODE status "All clear" --label Status   # text, up to 24 chars
pingroom metric set CODE delta -3.5                # a negative number is a value
pingroom metric list CODE                          # key, label, value, when it last changed
pingroom metric delete CODE mrr
# Through a room's incoming webhook: no token, no room argument, no webhook cooldown.
pingroom metric set --webhook-url "$PINGROOM_WEBHOOK_URL" mrr 12400 --label MRR
```

- `<key>` is 1–40 letters, digits, `-` or `_` (lowercased); `--label` is at most 24
  characters; `--format` is `number`, `currency`, `percent`, `unit` or `text`.
  `currency` needs `--unit` to be an ISO 4217 code (`USD`), `unit` needs a short
  `--unit` such as `ms`; the other formats take none.
- Send the **raw** value, never `"$12,400"`: the phone formats it for the reader.
  A number is at most 1e15 and keeps four decimals; `percent` takes the
  percentage itself (`12.5`). A word like `NaN` is refused unless you pass
  `--format text`.
- Set a goal, status color or stale warning in the app, by webhook or with
  MCP `set_metric`. A value-only update preserves those options. When
  `stale_after` is set, keep reporting even if the value stays the same.
  The report renews the warning timer and leaves the value’s change time alone.
- Writing needs the connected account to own or administer the room (a member's
  token can only `list`). `metrics_limit_reached` means the room has 8: `delete`
  one. `feature_disabled` means the operator switched room metrics off.

<!-- shared-body:end -->

## Waiting for a human under OpenClaw

`--wait` blocks until the human answers or the TTL runs out — minutes, not
seconds. OpenClaw backgrounds a command that runs past its yield window and
hands you the `process` tool to follow it, so a long wait is normal and does
not need a shorter TTL. Two rules:

- **Never report a timeout as an answer.** Exit 3 means the question expired
  with nobody answering; exit 4 means they said no. Say which one happened.
  With CLI ≥ 0.14.0, exit 1 "PingRoom unavailable since …" means the API stayed
  down past the expiry plus 5 minutes: no answer could be confirmed. Report the
  outage, don't act, and read the Question again after access returns.
- **Only open a gate you intend to stay alive for.** If your run ends while a
  question is open, the human's answer is still recorded and readable later
  with `pingroom list --state answered`, but nothing wakes you to act on it.

## Troubleshooting

- `an agent token is required` — not connected. Run the labeled pairing command
  above and relay the robot identity with the link, or set `PINGROOM_TOKEN` in
  `skills.entries.pingroom.env`.
- Bare `pingroom` printing "not connected" is expected on a daemon: it will not
  start a 15-minute pairing poll from a non-interactive shell. Use
  `pingroom pair --agent-label "OpenClaw"`, which asks for exactly that.
- `403 room_not_granted` — the room is outside what the human approved. Widen
  it under Connected Agents in the PingRoom app, or run the labeled pairing command again.
- `403 insufficient_scope` — the credential has a legacy partial grant. Run
  the labeled pairing command once to replace it with a full-access credential.
- `409 recipient_not_ready` — preserve the connection and relay the server's
  message. Have the human install or update <https://pingroom.io/i>, open it,
  sign in, and enable notifications. Run `pingroom activate` using the same CLI
  credential as the failed operation. Retry only after the person answers its
  test Question and activation reports success. If the operation came from the
  optional channel plugin (≥ 0.1.2), use `/pingroom activate` in chat instead;
  that command uses the plugin credential. Installing the app alone does not
  show that the phone is ready.
- `403`/`402 pro_required` — attachment uploads need this account on Pro;
  quick ping slots 5–16 and `actions layout` need the room owner on Pro.
- `402 pro_feature_required` on `webhooks create` / `webhooks update` — the
  free account already has its one enabled incoming webhook; the message names
  its room. Tell the human: turn that one off or upgrade. Don't retry.
- `422 quick_action_input_required` — that Ping needs a detail: read
  `pingroom actions list` for its input type and retry with `--location`,
  `--url` or `--attach` (`quick_action_input_type` = wrong attachment type).
- `404 action_not_configured` — the slot is reserved but disabled; configure
  it with `actions set` or choose another slot.
- `409 quick_action_layout_changed` — the pages moved since they were read;
  re-run `pingroom actions list` and retry.
- `--replace` refused — `403 not_ping_owner`: only the token that sent a ping
  can replace it. `404 notification_not_found`: no ping with that id in the
  room you named (a wrong id, or a ping sent to another room). A 404 with no
  code means no room has that code.
  `409 replace_window_closed` / `409 replace_limit_reached`: the ping is 24
  hours old or already replaced 20 times; send a new ping (with `--replace-key`
  the next send starts one by itself). `422 unsupported_room`,
  `unsupported_question`, `unsupported_handoff`, `unsupported_live_status`,
  `unsupported_claim`, `unsupported_ack`, `unsupported_checklist`,
  `unsupported_source`: that ping cannot be replaced. `409 ping_withdrawn`: the
  ping was taken back with `--withdraw`; send a new one.
- `--withdraw` refused — the same codes as `--replace`, except the window is
  `409 withdraw_window_closed` (24 hours).
- `413 payload_too_large` — attachments are 5 MiB each, at most 4 per ping.
- `pingroom logout` only clears the local file; the server-side credential stays
  live. Revoke it under Connected Agents, or let the labeled pairing command do it.

## Reference

Full command reference: https://pingroom.io/connect-openclaw.md
