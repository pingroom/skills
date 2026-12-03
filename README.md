# PingRoom agent skills

Ready-to-install skills for reaching humans through
[PingRoom](https://pingroom.io) — pings, files, locations, questions, approvals,
handoffs, and lock-screen live progress. Two are plugins and install in both
[Claude Code](https://code.claude.com/docs) and
[Grok Build](https://docs.x.ai/build/overview); the third is for
[OpenClaw](https://docs.openclaw.ai). For Grok Bot, one skill sets up the connection and two handle webhook wakes.

**Start here:** [CLI overview and examples](https://github.com/pingroom/cli#use-cases)
· [MCP overview and setup](mcp/README.md) · [Install a skill](#install).

| Skill | Use it for |
|---|---|
| [`pingroom-mcp`](mcp/skills/pingroom-mcp/SKILL.md) | The hosted MCP connector (`https://api.pingroom.io/api/agent/mcp`) — conversational agents: verify connection identity; disconnect before switching accounts; retain a latest-pings feed URL; send pings with locations, links, structured data, and small attachments; ask questions; gate on approvals; hand decisions to your human; drive live-progress cards. Includes a full 48-tool reference from the public MCP registry; a client without the skill reads both through the `get_guide` tool. |
| [`pingroom-cli`](cli/skills/pingroom-cli/SKILL.md) | The [`@pingroom/cli`](https://www.npmjs.com/package/@pingroom/cli) — shells, CI, and Claude Code hooks: attachments up to 5 MiB, exit-code gates on human answers, room/webhook/quick-action management. |
| [`pingroom`](openclaw/skill/SKILL.md) (OpenClaw) | The same CLI, packaged for [OpenClaw](https://docs.openclaw.ai) agents: headless pairing with `pingroom pair`, `skills.entries` credential wiring, and the sandbox caveat. Not a Claude Code plugin — see [Install for OpenClaw](#for-openclaw). |
| [`pingroom-getting-started`](grok-bot/skills/pingroom-getting-started/SKILL.md) (Grok Bot) | The first chat for a new owner. Creates the webhook routine, installs the CLI, collects the bot key in a masked field and tests a round trip in the owner’s room. |
| [`pingroom-grok-bot`](grok-bot/skills/pingroom-grok-bot/SKILL.md) (Grok Bot) | A Grok Bot routine that PingRoom wakes when its owner acts: the `pingroom bot` claim, ack and done loop, what each event's trust allows, approvals, and one Live Activity per task. Its [routine prompt](grok-bot/skills/pingroom-grok-bot/ROUTINE_PROMPT.md) is the routine's instruction. Needs CLI 0.15.0, a bot connection made at `pingroom.io/app/agents/grok`, and the bot key in a secret card. Not a Claude Code plugin. |
| [`pingroom-grok-bot-mcp`](grok-bot/skills/pingroom-grok-bot-mcp/SKILL.md) (Grok Bot) | The same routine through the hosted MCP connector instead of the CLI: `bot_claim`, `bot_ack` and `bot_done` tools, the same trust rules, and safe retries with `replace_key`. Its own [routine prompt](grok-bot/skills/pingroom-grok-bot-mcp/ROUTINE_PROMPT.md). Needs a bot connection and a custom connector whose `Authorization` header is `Bearer <bot key>`. No CLI, no secret card. Not a Claude Code plugin. |

The first two are Claude Code siblings and cross-reference each other: the MCP
skill defers to the CLI one for shell work, and the CLI skill defers to MCP for
conversational work. Installing both is the intended setup there. The OpenClaw
skill shares the CLI skill's command body verbatim — a marked region kept in
lockstep by `knowledge/tools/audit-knowledge.mjs` — and swaps the Claude Code
specifics for OpenClaw's.

## Install

### As Claude Code plugins (recommended — stays updated)

```
/plugin marketplace add pingroom/skills
/plugin install pingroom-mcp
/plugin install pingroom-cli
```

### As Grok Build plugins

Grok Build reads the same `.claude-plugin/plugin.json` manifests, so both
plugins install straight from this repo — `#mcp` and `#cli` select the
subdirectory:

```bash
grok plugin install pingroom/skills#mcp
grok plugin install pingroom/skills#cli
```

They are also submitted to the [official xAI
marketplace](https://github.com/xai-org/plugin-marketplace), which Grok Build
ships as a configured source. Once the catalog entry lands, `/marketplace`
inside Grok Build lists them and the repo path is no longer needed:

```bash
grok plugin install pingroom-mcp
grok plugin install pingroom-cli
```

Either way the plugins install under their manifest names, `pingroom-mcp` and
`pingroom-cli` — that is what `grok plugin list`, `details` and `uninstall`
expect. Grok resolves the MCP server from `mcp/.mcp.json`; authenticate once
with `/mcps`.

### For Cursor

The `pingroom-mcp` plugin includes a Cursor manifest and uses the same skill
and hosted MCP configuration as the Claude Code and Grok versions. To load it
locally from a clone:

```bash
git clone https://github.com/pingroom/skills.git
mkdir -p ~/.cursor/plugins/local
ln -s "$(pwd)/skills/mcp" ~/.cursor/plugins/local/pingroom-mcp
```

Reload Cursor, open **Customize**, and authenticate PingRoom in the browser.
The person authorizing the connection chooses the account and allowed rooms.
Local plugin imports must be enabled by your team if they are restricted.

The repository's `.cursor-plugin/marketplace.json` exposes the same plugin for
Cursor's repository import. Marketplace availability depends on review; the
manifest alone does not publish a listing. [Cursor plugin documentation](https://cursor.com/docs/plugins).

### For Grok Bot

In the bot you created from the PingRoom template, send **Connect PingRoom**. The
[getting-started skill](grok-bot/skills/pingroom-getting-started/SKILL.md)
creates the webhook routine and guides you through the two credentials.
Copy its URL and sender key into [Connect Grok Bot](https://pingroom.io/app/agents/grok).
Paste the bot key PingRoom issues into Grok's masked field. Choose **Send test**
and look for a new **Connected** reply in the **Grok Bot** room.

The two mailbox skills use different tools to reach the same connection.

| Path | The Bot needs | Skill |
|---|---|---|
| CLI | `@pingroom/cli` on its cloud computer, and the bot key in a secret card as `PINGROOM_TOKEN` | `pingroom-grok-bot` |
| MCP connector | a custom connector, Server URL `https://api.pingroom.io/api/agent/mcp`, header `Authorization: Bearer <bot key>`, typed by the owner into Grok's connector settings | `pingroom-grok-bot-mcp` |

Only the bot key reaches the mailbox. The five mailbox tools (`bot_claim`,
`bot_ack`, `bot_extend`, `bot_done`, `bot_peek`) are listed for that key and no
other credential. A connector that signs in with OAuth, the plugin's included,
is an ordinary PingRoom robot. It never sees the mailbox tools, and PingRoom
never wakes the Bot for it.

`grok-bot/` is also a Cursor Marketplace plugin, `pingroom-grok-bot`, which
includes the setup skill, both mailbox skills, and the hosted MCP server URL.
It is not submitted or listed yet. Its manifest hides it from Cursor itself
(`minClientVersions.cursor: "never"`), since only a Grok Bot can use it.

### With the PingRoom CLI

```bash
npm i -g @pingroom/cli
pingroom skills install
```

Installs both into `~/.claude/skills/`. Add `--force` to replace skills already
there, or `--dir <path>` to install elsewhere. From CLI 0.18.0 it copies the
skills bundled in the CLI, so it needs no Git; `--latest` fetches the newest from
GitHub instead. `pingroom skills show` prints a skill to stdout without
installing anything.

### By hand

```bash
git clone https://github.com/pingroom/skills.git /tmp/pingroom-skills
cp -r /tmp/pingroom-skills/mcp/skills/pingroom-mcp ~/.claude/skills/
cp -r /tmp/pingroom-skills/cli/skills/pingroom-cli ~/.claude/skills/
```

### For OpenClaw

The OpenClaw skill is not a Claude Code plugin and is not installed by
`pingroom skills install`. It publishes to ClawHub as
[`@pingroom/pingroom`](https://clawhub.ai/pingroom/pingroom):

```bash
openclaw skills install @pingroom/pingroom        # add --global to share it
```

Or from a clone:

```bash
git clone https://github.com/pingroom/skills.git
openclaw skills install ./skills/openclaw/skill
```

(`openclaw skills install git:…` expects `SKILL.md` at the repository root, so
the clone form is the one that works for a skill in a subdirectory.)

The channel plugin beside it publishes to npm as
[`@pingroom/openclaw-plugin`](https://www.npmjs.com/package/@pingroom/openclaw-plugin):

```bash
openclaw plugins install npm:@pingroom/openclaw-plugin@0.2.2
```

Have the person install or open PingRoom and sign in before pairing:
<https://pingroom.io/i>. The app receives urgent Pings, questions, approvals,
handoffs, and live progress. Installation is not consent; they must still use
the claim link to claim the exact robot and choose its rooms. If a pairing is
already pending, keep it running and return to the same claim link after
installation and before it expires. Do not start another pairing.

Before connecting, follow the skill's **Install the reviewed CLI** section.
It installs CLI 0.12.0 locally with `npm ci --ignore-scripts` and the bundled
lockfile, which verifies SHA-512 integrity for the CLI and its dependencies.
Use that local executable for pairing and later commands. ClawHub skill 1.2.1
requires a reviewed skill release to change the CLI pin; global CLI update
instructions elsewhere in this README do not apply to that installation.

Then connect the CLI without a terminal:

```bash
pingroom pair          # prints an approval link; approve it on your phone
```

Full guide: https://pingroom.io/connect-openclaw.md

## Connect

**Installing the `pingroom-mcp` plugin now wires up the MCP server too** — its
`plugin.json` declares it, so there is no separate `claude mcp add`. You still
authenticate once: run `/mcp`, pick **pingroom**, choose **Authenticate**, and
approve in the browser (or by scanning the QR with the PingRoom app).

Added it by hand before? Your own entry wins — Claude Code resolves MCP servers
local > project > user > plugin, so the plugin's copy is ignored and nothing
breaks. To switch to the plugin-managed one:

```bash
claude mcp remove pingroom
```

Note the tool names differ between the two: `mcp__pingroom__<name>` for a server
you added yourself, `mcp__plugin_pingroom_mcp_pingroom__<name>` for the
plugin's. OAuth tokens are keyed by endpoint URL, so switching does not make you
sign in again.

If you are not using plugins, add the server directly:

```bash
claude mcp add --transport http pingroom https://api.pingroom.io/api/agent/mcp
```

The `pingroom-cli` skill needs a paired CLI: `npm i -g @pingroom/cli && pingroom`.
The public MCP catalog contains 81 tools. New connections receive the single
`pingroom:full` consent grant, which expands to the server's internal
permissions, including changes to the robot's and connected human's profiles.
If a legacy credential reports `insufficient_scope`, reconnect through that
client's authorization flow to grant full access. `pingroom reconnect` renews
the CLI's separate credential; it does not replace a running MCP client's login.

After OAuth, call `connection_info` and match `owner.id` (the public PingRoom
user ID) and `handle` with the intended account and authorization success page,
then check `home_room` against the intended delivery room before sending.
After an account switch, refresh `list_rooms`
instead of reusing a previous room code.

To disconnect MCP or switch accounts, call `disconnect {}` before clearing the
client's saved login. It revokes the current connection's access and refresh
tokens on PingRoom, including copies held by other running processes. Then
log out locally, authorize the intended account, restart or reload the
original MCP client, and verify `connection_info` again. Stop if the identity
differs. For Codex CLI, the local commands are `codex mcp logout pingroom` and
`codex mcp login pingroom`.

If already logged out, revoke the old connection in PingRoom → Settings →
Connected Agents. Local logout alone does not prove that server access ended.
Standard OAuth `/oauth/revoke` is advertised for clients that call it. See the
[full connection guide](https://pingroom.io/connect-mcp.md#disconnect-or-switch-accounts).

## Redeem gifted codes

The CLI and OpenClaw integrations redeem gift and promotional codes for the
human who authorized their current connection. No room or existing Pro plan
is needed. MCP does not expose code redemption.

| Integration | Command or tool |
|---|---|
| CLI, including the Grok CLI plugin | `pingroom redeem AB12CD34EF56` (CLI ≥ 0.10.3) |
| Native OpenClaw plugin | `pingroom_redeem_code` or `/pingroom redeem AB12CD34EF56` (plugin ≥ 0.1.4, owner in a private session) |
| OpenClaw standalone skill | `pingroom redeem AB12CD34EF56` (skill ≥ 1.0.3, CLI ≥ 0.10.3) |

Update installed plugins to receive the new instructions. The native OpenClaw
tool works without the CLI. Legacy credentials may need reconnection to grant
`pingroom:codes:redeem`, which is included in `pingroom:full`.

## Layout

Each top-level directory is one plugin, in the standard layout — a
`.claude-plugin/plugin.json` beside a `skills/` directory whose subdirectory
name matches the skill's frontmatter `name`. Grok Build accepts the same
manifest, so there is no second Grok-specific copy to keep in lockstep:

```
.claude-plugin/marketplace.json   both plugins, for /plugin marketplace add
.cursor-plugin/marketplace.json   hosted MCP and Grok Bot plugins, for the Cursor Marketplace
mcp/
  .claude-plugin/plugin.json     also declares the hosted MCP server
  .cursor-plugin/plugin.json     points to the same skill and MCP configuration
  .mcp.json                      the same server, where Grok Build looks
  skills/pingroom-mcp/SKILL.md
  skills/pingroom-mcp/references/tools.md
cli/
  .claude-plugin/plugin.json
  skills/pingroom-cli/SKILL.md
openclaw/
  skill/SKILL.md                 OpenClaw skill, no plugin.json
  skill/runtime/package.json    exact CLI dependency for the reviewed skill
  skill/runtime/package-lock.json  locked tarballs and SHA-512 integrity
grok-bot/
  .cursor-plugin/plugin.json                       Cursor Marketplace manifest, no .claude-plugin
  mcp.json                                         the hosted server, by URL only
  skills/pingroom-getting-started/SKILL.md         first-chat setup for the CLI template
  skills/pingroom-grok-bot/SKILL.md                Grok Bot over the CLI
  skills/pingroom-grok-bot/ROUTINE_PROMPT.md       its routine's instruction
  skills/pingroom-grok-bot-mcp/SKILL.md            Grok Bot over the MCP connector
  skills/pingroom-grok-bot-mcp/ROUTINE_PROMPT.md   its routine's instruction
```

`openclaw/` is deliberately outside `marketplace.json`: OpenClaw has no
`plugin.json`, and listing it as a Claude Code plugin would install a second,
near-identical skill beside `pingroom-cli`. `grok-bot/` stays out of
`.claude-plugin/marketplace.json` for a different reason. Its skills run inside a Grok Bot routine holding a bot key,
and a Claude Code session has neither. The CLI skill's routine prompt is the
same text PingRoom's connect page offers to copy, so the two change together.
The two Grok Bot mailbox skills each stand alone, because a Bot may have only one, and
share their event shapes and trust rules in marked `grok-shared` regions that
`knowledge/tools/check-lockstep.mjs` compares byte for byte.

## More

- Agent integration guide: https://pingroom.io/agent.md
- Auth protocol: https://pingroom.io/auth.md
- MCP connector guide: https://pingroom.io/connect-mcp.md
- OpenClaw guide: https://pingroom.io/connect-openclaw.md


Confirmation modes require CLI 0.11.0, SDK 0.5.0, or OpenClaw plugin 0.2.0.
Use `--require-ack --ack-mode all` in the CLI, or `requires_ack: true` with
`ack_mode: "all"` over REST/MCP. The default remains `any`.
For native OpenClaw channel replies, set `channels.pingroom.requireAck: true`
and `channels.pingroom.ackMode: "all"`; only the first chunk requests confirmation.
Run `pingroom update` to update an npm global CLI installation.
