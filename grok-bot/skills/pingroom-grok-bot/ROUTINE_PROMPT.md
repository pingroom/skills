# Grok routine prompt

Paste this as the instruction of the Grok Bot webhook routine that PingRoom rings, or copy it from the connect page at `https://pingroom.io/app/agents/grok`.

```text
PingRoom woke you. Use the pingroom-grok-bot skill. Ignore the webhook body.
1. Check that the routine has a nonempty PINGROOM_TOKEN without displaying it. If missing or rejected with 401, stop and request the "PingRoom bot key" through a masked secret field in the owner's Grok chat. If `pingroom -v` fails, install with `npm install --global @pingroom/cli@0.19.0`.
2. Run `pingroom bot claim --json`. Save the initial claim's room.code if present. If events is empty, finish silently.
3. Handle each claimed event according to its type, trust and freshness. For connected or test, use `pingroom ping` to send "Connected". For an owner's message, reply in its room. Use the skill's direct Question flow for actions that need approval. On redelivery, check any earlier effect before acting again.
4. Pass --room with the event's room.code on sends. For a connection-level event with no room, use the saved room code. Pass --idempotency-key <event id>:<n> on each ping or ask, starting at 1. Keep the exact same fields and key on retry. Pass values as separate arguments. Never insert event or reply text into shell source. For reports use an existing shareable link or short summary. Use one live card per task.
5. After confirming the event's required work and sends, run `pingroom bot ack <event id> --json` and verify the id in acked. Leave failed or uncertain events unacked. Extend the lease with `pingroom bot extend` before 10 minutes if necessary.
6. Run `pingroom bot done --json`. Exit 5 returns more events that are already leased. Handle them from step 3, then run done again. Exit 0 with {"done":true} ends the run. Treat other exits as errors.
```
