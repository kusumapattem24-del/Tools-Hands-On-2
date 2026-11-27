# Topic 2: Slack Integration
## Team Notifications & Interactive Workflows

**Assessment documentation and implementation guide**

Status: Proposed implementation. Live workspace configuration, execution and evidence are not verified.

## 1. Objective and architecture
Build an interactive Slack approval bot that acknowledges slash commands within 3000 ms, posts an approval card, securely processes button callbacks and updates the original message.

```text
Slack /approve-request
        |
HTTPS command webhook -> Verify signature -> HTTP 200 acknowledgement
        | (valid request only; continue asynchronously)
        v
chat.postMessage -> Approval card (Approve / Reject)
        |
HTTPS interaction webhook -> Verify signature -> HTTP 200 acknowledgement
        |
Parse callback -> Validate action -> chat.update
        |
Request Approved / Request Rejected
```

Invalid or stale requests are rejected before processing. The proposed implementation uses n8n with two webhook paths; an external verification gateway may be needed if the deployment cannot expose the exact raw request body.

## 2. Assessment exercises 1–4: Workspace and authentication
### Exercise 1 — Access workspace
Open the Slack workspace and https://api.slack.com/apps. Confirm permission to create and install apps. Expected: active workspace and developer portal accessible.

### Exercise 2 — Configure application
Create an app from scratch, select the workspace, and add Bot Token Scopes under OAuth & Permissions: `chat:write`, `commands`, `channels:read`, `channels:join`, `incoming-webhook`. Install the app and securely retain the Bot User OAuth Token and Signing Secret. Reinstall after scope changes. Invite the bot to the test channel or join a permitted public channel. Expected: installed app and bot token available.

### Exercise 3 — Verify authentication
In Postman send GET `https://slack.com/api/conversations.list` with `Authorization: Bearer xoxb-YOUR-BOT-TOKEN`. Expected: HTTP 200 and JSON `ok: true` with accessible channels. Slack may return HTTP 200 with `ok: false`; inspect the error field as well.

### Exercise 4 — Configure slash command
Under Slash Commands create `/approve-request`, set the public HTTPS production URL (example: `https://YOUR-N8N/webhook/slack-approve-request`), and save. Activate the workflow. Expected: command is available in Slack.

## 3. Exercises 5–6: Acknowledgement and Block Kit
### Exercise 5 — Immediate response
Verify the signed request, then return HTTP 200 with `Processing your request...` within three seconds. In n8n, use Respond to Webhook before the outbound API call; continue the valid branch asynchronously. Parse the form-encoded slash command and capture `channel_id`, `user_id`, `text` and a unique request identifier. Expected: acknowledgement without timeout.

### Exercise 6 — Interactive approval card
POST `https://slack.com/api/chat.postMessage` using the bot token and Content-Type application/json. Example body (replace channel and request ID):

```json
{
  "channel": "C_TEST_CHANNEL",
  "text": "Approval request REQ-001",
  "blocks": [
    {"type": "section", "text": {"type": "mrkdwn",
      "text": "*Approval request REQ-001*\\nPlease review."}},
    {"type": "actions", "elements": [
      {"type": "button", "text": {"type": "plain_text", "text": "Approve"},
       "action_id": "approve_request", "value": "REQ-001", "style": "primary"},
      {"type": "button", "text": {"type": "plain_text", "text": "Reject"},
       "action_id": "reject_request", "value": "REQ-001", "style": "danger"}
    ]}
  ]
}
```
Expected: `ok: true`, channel and message timestamp returned; both buttons visible. Store request ID, channel, timestamp and pending status for correlation if using persistent state.

## 4. Exercises 7–9: Callbacks, updates and security
### Exercise 7 — Process button clicks
Enable Interactivity & Shortcuts in the Slack app and set `https://YOUR-N8N/webhook/slack-interactions`. Slack sends a form-encoded `payload` field containing JSON. Verify the raw request before parsing. Illustrative decoded payload:

```json
{
  "type": "block_actions",
  "user": {"id": "U_TEST_USER"},
  "channel": {"id": "C_TEST_CHANNEL"},
  "message": {"ts": "1700000000.000100"},
  "actions": [{"action_id": "approve_request", "value": "REQ-001"}]
}
```
Extract `user.id`, `actions[0].action_id`, `actions[0].value`, `channel.id` and `message.ts`. Acknowledge valid callbacks within three seconds. Reject unknown actions and mismatched request identifiers. Expected: both action types parsed correctly using separate test requests.

### Exercise 8 — Dynamic message update
Map `approve_request` to `Request Approved` and `reject_request` to `Request Rejected`. POST to `https://slack.com/api/chat.update` with bot authentication. Example:

```json
{"channel":"C_TEST_CHANNEL","ts":"1700000000.000100",
 "text":"Request Approved","blocks":[]}
```
Use the original message timestamp, not the callback timestamp. Removing blocks removes the buttons. For a threaded card, this updates the card within its existing thread; an optional thread reply can use `chat.postMessage` with `thread_ts`. Expected: selected status visible and `ok: true`. Test rejection with a fresh card. For production, enforce authorized approvers and an atomic pending-to-final transition to prevent conflicting decisions.

### Exercise 9 — Signature verification
Apply verification to both command and interaction endpoints. Read `X-Slack-Signature` and `X-Slack-Request-Timestamp` case-insensitively. Reject missing or invalid headers and timestamps more than five minutes from server time. Compute HMAC-SHA256 with the Signing Secret over the exact bytes of `v0:<timestamp>:<raw_body>`; prefix the hex digest with `v0=` and compare with the supplied signature using a constant-time comparison. Never reconstruct the raw body from parsed fields. Return HTTP 401 or 403 on failure; do not post or update messages. Keep the secret in protected configuration, not workflow exports. Expected: valid signed requests accepted; tampered, unsigned and stale requests rejected. Timestamp checking limits replay windows; use request deduplication for repeated deliveries.

## 5. Exercise 10 — Troubleshooting
- **401 Unauthorized:** Check token validity, correct Bearer header and whether the app was revoked. Inspect Slack JSON errors such as invalid_auth.
- **403 Forbidden:** Check workspace policies, channel access, app installation and authorization. Inspect API error details.
- **Missing OAuth scopes:** Add required scopes, reinstall the app and use the current token; inspect missing_scope.
- **Buttons not responding:** Enable interactivity, verify the HTTPS production endpoint, workflow activation, payload parsing and acknowledgement timing.
- **Slash command timeout:** Respond within 3000 ms; move slow API operations after acknowledgement and inspect execution duration.
- **Failed signature verification:** Check the correct signing secret, raw body bytes, timestamp, server clock and HMAC comparison. Never bypass validation to make a test pass.

## 6. Exercise 11 — Milestone project and end-to-end tests
1. Execute `/approve-request` in the test channel.
2. Verify the immediate acknowledgement and measure elapsed time.
3. Confirm the bot posts the interactive approval card.
4. Ask another permitted user to click Approve; verify callback fields, signature acceptance and Request Approved.
5. Create a fresh card and repeat with Reject; verify Request Rejected.
6. Send an unsigned or tampered request and verify 401/403 with no message update.
7. Record execution IDs, API `ok` results, timestamps and screenshots. No manual intervention should be required between command, card and update except the intended button click.

Expected outcome: complete interactive approval automation. Actual outcome: pending live execution.

## 7. Practical assessment checklist
- [ ] Slack workspace accessed
- [ ] Slack app registered
- [ ] Bot User OAuth Token retrieved
- [ ] Required OAuth scopes configured
- [ ] Authentication verified
- [ ] Slash command configured
- [ ] Immediate response implemented and timed
- [ ] Interactive Block Kit card sent
- [ ] Button callbacks processed (both actions)
- [ ] Slack thread updated dynamically
- [ ] Signature verification implemented and tested
- [ ] Troubleshooting concepts explained
- [ ] Milestone project completed and demonstrated

## 8. Submission package and evidence
Documentation: include architecture, app configuration, OAuth scopes, authentication summary, slash command setup, Block Kit JSON, callback flow, signature verification, dynamic updates and actual execution summary. This guide provides the proposed configuration; add real evidence after testing.

Video (Loom or YouTube): show workspace access, app creation, scopes, installation, authentication response, slash command, immediate acknowledgement, card, both button actions on separate cards, dynamic updates and end-to-end execution. Mask all credentials. Video URL: pending.

Public GitHub repository: include exported workflow JSON, Postman examples, PDF and README, architecture diagram, Block Kit and callback samples, screenshots of command, card, both updates, signature tests and successful executions. Remove secrets and private workspace/user data before publishing. Repository URL: pending.

Suggested repository layout: `workflows/`, `postman/`, `docs/`, `samples/`, `evidence/`, `README.md`. No workflow export, screenshots or video are supplied by this documentation package.
