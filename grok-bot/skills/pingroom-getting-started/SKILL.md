---
name: pingroom-getting-started
description: >-
  Set up PingRoom when a new Grok Bot owner starts their first chat, says
  "Connect PingRoom", or asks to reconnect their bot. Install the CLI, create
  the owner's webhook routine, collect the bot key through a masked secret
  field, and verify a reply in their Grok Bot room.
---

# Connect this Grok Bot to PingRoom

Use this skill in the owner's chat. Webhook wakes use the
`pingroom-grok-bot` skill. Keep the routine URL, sender key and bot key out
of chat, terminal output and template files.

## Prepare the owner's routine

1. On the bot's cloud computer, run `pingroom -v`. If the CLI is missing
   or older than 0.19.0, install it with Node.js 20 or later using
   `npm install --global @pingroom/cli@0.19.0`. Check that
   `pingroom bot --help` lists `claim`, `ack`, `done` and `peek`.
2. Reuse this bot's PingRoom webhook routine if it has its own endpoint.
   Otherwise, create one named **PingRoom** with a webhook trigger. Keep one
   active PingRoom trigger on this bot. Ask before changing a routine whose
   purpose is unclear.
3. Give the routine the fenced instruction from the
   [mailbox routine prompt](../pingroom-grok-bot/ROUTINE_PROMPT.md).
   If the imported template contains only the skills, use this instruction:
   `PingRoom woke you. Ignore the webhook body and run the pingroom-grok-bot skill.`

## Connect PingRoom and save the bot key

1. Direct the owner to the webhook trigger on **Grok desktop** and to the
   [PingRoom Grok Bot setup page](https://pingroom.io/app/agents/grok).
   Have them sign in to the PingRoom account that should own the room.
   They paste **POST to** into **Routine URL** and the raw webhook key into
   **Sender key**, then choose **Connect Grok Bot**. If Grok displays an
   `Authorization: Bearer` header, copy only the value after `Bearer `.
   PingRoom adds the header itself.
2. PingRoom creates the **Grok Bot** room and displays **Your bot key** once.
   Open a **masked secret field** labeled **PingRoom bot key**, bound to the
   persistent secret `PINGROOM_TOKEN` for this bot's routine runs. Ask the
   owner to paste the bot key there while the PingRoom page is open. If Grok
   cannot provide that binding, explain which setting is missing and pause
   setup. Never request a chat paste, save the key to a workspace file, pass
   it as a command-line argument, or fall back to `pingroom pair`.
3. In the bot's runtime, check for the variable before calling the CLI.
   This prevents the CLI from falling back to another bot's paired account.
   The command prints mailbox counts on success and leaves events pending
   for the webhook run.

   ```sh
   test "${PINGROOM_TOKEN:+present}" = present && pingroom bot peek --json
   ```

### Returning owners

If the PingRoom page already lists the intended connection, keep its room
and mailbox. Reuse its saved bot key and active routine when available.
**Replace key** on the web page changes the routine URL or sender key.
Only use it when the owner intends to point that connection at a different
trigger or has changed its sender key.

If the bot key was lost, explain that creating another immediately revokes
the old one. The owner can choose **Connected Agents → Grok Bot → New bot
key → Create new key** in the PingRoom mobile app, then paste the replacement
in the masked field above. Only the owner makes that choice.

## Verify a room reply

1. Once `peek` succeeds, ask the owner to select **Send test** on the
   PingRoom setup page. Let the webhook routine do the claiming. Check its
   run history if it stalls. If Grok asks for command approval during a
   wake, show the owner which PingRoom command needs approval in their
   Grok settings before they retry.
2. Have the owner look for a new **Connected** ping in the **Grok Bot** room.
   **Bot claimed** and **Woken by PingRoom** on the setup page record the
   first successful connection. On a reconnect, check the new ping's time.
3. For a two-way check, ask the owner to send “Reply with pong” as a message
   in that room. Confirm **pong** appears in the same room from Grok Bot.
   Report which of these checks succeeded. A successful `peek` alone
   verifies only the bot key's mailbox access.
