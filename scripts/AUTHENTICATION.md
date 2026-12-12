# Account connection and permissions

## Connection recovery takes priority

If the account is disconnected, authentication is required, or a connection/startup
call (`plugin_connection_status`, `plugin_connection_check`, `get_profile` or
`studio_list`) returns `Unknown tool`, `Tool not found` or is unavailable, give the
user actionable connection guidance immediately. A host can remove a disconnected
connection from its tool routing while leaving cached tool descriptions visible.
This error alone does not establish a broken Eye.Photo backend. Do not finish with
only a technical error, a plain Connect label, or a claim that code must be fixed.
Do not repeatedly call missing connection tools or ask the user to reinstall.

Connection setup uses the host's built-in OAuth flow for the bundled `eye-photo`
MCP server at `https://eye.photo/mcp/plugin`. Never guess an authorization URL or
ask for passwords, developer tokens, API keys, or verification codes in chat.

Write the guidance in the user's language, followed by these concrete steps:

1. **Antigravity App / IDE:** Open **Customizations → Installed**, find **Eye.Photo**
   under **MCP Servers**, and click **Authenticate**. Complete Eye.Photo sign-in
   and studio approval in the browser, copy the authorization code, and paste it
   into the prompt.
2. **Antigravity CLI:** Run `/mcp`, select the **Eye.Photo** server, choose
   **Authenticate**, complete sign-in and studio approval in the browser, and
   paste the authorization code.
3. **Gemini CLI:** Run `/mcp auth eye-photo`, then complete Eye.Photo sign-in and
   studio approval in the browser.
4. Return to this chat and say **Connected**; then continue the original request.

For a studio-name question, use wording such as: “I need you to connect your
Eye.Photo account before I can check your studio name. In Antigravity, open
**Customizations → Installed → MCP Servers** and choose **Authenticate** next to
Eye.Photo (or run `/mcp` in Antigravity CLI, or `/mcp auth eye-photo` in Gemini CLI).
Sign in, approve your studio, then return here and say **Connected**, and I'll
check the name.” Keep the response brief and explain what will happen next.

When a native linking prompt is available, prefer it. If that prompt or its tools
cannot load, the host connection path above is the recovery path. Supplying the
instructions does not open a browser, sign in, grant access, or reconnect
automatically. Respect a deliberate disconnection and wait for the user to
reconnect. After connection, make a fresh permission check and resume the saved
task once.

## Normal account and permission flow

Use the bundled Eye.Photo MCP server (`https://eye.photo/mcp/plugin`) and the
host's native tool discovery. The host owns account selection, OAuth, saved
credentials and permission prompts. Never use a raw MCP/CLI login, a second
connector, an administrative connection, saved credential files or a website
session as a substitute for this plugin account.

Installation and public help are passive: do not start OAuth or show analytics.
For an explicit account/studio task, determine the scopes needed for that task
before the first protected call. Include `studio:read`. Add `templates:write` for
requested template drafting/rendering, `exports:create` for requested exports,
`feedback:write` for requested feature-request changes, `studio:write` for requested
management changes, and `emails:send` only for a requested approved email send.
Do not request every permission by default or request send permission for a preview.

Call `plugin_connection_status` once with this task's `required_scopes`. If
`permissions_ready` is `false` or `null`, call protected `plugin_connection_check`
with the task scopes and any validated `granted_scopes`. `null` means the status
request did not establish connection state; do not describe it as a disconnection.
This requests the host's native authorization UI; it does not grant consent or
perform the task. The user's task authorizes requesting consent. Do not add an
extra custom card, require the literal word Connect, send the user to settings,
or ask them to confirm a connection before allowing the host's consent prompt.
If the host cannot present the prompt or needs re-authentication for missing
scopes, use the connection recovery steps above. The user approves account/studio
access in the host/browser. Never approve it, enter credentials/codes, fabricate
URLs/buttons or claim a prompt appeared without evidence. Existing account scope
upgrades must retain current valid scopes.

After the host returns from authorization, a successful `plugin_connection_check`
for the same scopes verifies access even if quiet status is `null`. Then call
`get_profile` and `studio_list`. Resume the original task and selected studio; do
not restart onboarding or repeat analytics. Use the selected account's tools and
an explicit authorized `studio_id`. Treat missing OAuth scopes, missing studio
consent, and studio role restrictions as distinct errors. OAuth consent does not
approve sending, publishing, deleting or applying changes; follow the workflow's
concrete preview and action-approval requirements.

A missing model-visible tool is not evidence of disconnection. Search/discover
that named tool through the host. If the MCP server or native authorization entry
point is unavailable, use the connection recovery steps above and preserve the
task. Do not silently fall back to another connection, administrative endpoint or
raw credentials. Cancellation is not authorization: stop protected work without
claiming success. Avoid retry loops; retry once after verified authorization.
