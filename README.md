# Eye.Photo for Antigravity & Gemini CLI

Eye.Photo helps iris photography studios manage their work from a conversation. With this plugin you can get searchable product help, check your studio's plan and billing, retrieve any historical invoice and its PDF, find eligible downloads with local installation guidance, review studio activity, inspect customer photos and event exports, design iris art and report/email templates, manage supported studio settings, and submit feature requests.

This package works in both **Google Antigravity** (App, CLI, IDE, and Remote Agents via `.antigravity-plugin/plugin.json` and `mcp_config.json`) and **Gemini CLI** (via `gemini-extension.json`). It bundles the same seven studio workflows and remote MCP endpoint (`https://eye.photo/mcp/plugin`) as the Eye.Photo plugin, with no credentials or local executable code.

## Workflows included

- **get-started** — Product help, plan and billing summaries, historical invoices and PDFs, eligible desktop plugin downloads, and account/studio selection.
- **studio-insights** — Activity summaries, uploaded/completed photos, customers, and estimated savings for studio timezone periods.
- **customer-event-support** — Customer and photo search, processing/edit summaries, event readiness, artwork retrieval, and event exports.
- **art-designer** — Draft, duplicate, validate, and preview custom iris art templates using official authoring references and examples.
- **report-email-composer** — Draft iris-report and email templates, render sample report PDFs, preview emails, and send explicitly approved reports.
- **studio-management** — Preview and apply owner studio settings, team access, integrations, customer-email domains, and storage retention.
- **feature-requests** — Search requests, read official updates, submit approved requests/replies, and manage following.

## Connect your account

Public product-help questions work without signing in. For studio workflows, authenticate through your host's built-in OAuth flow:

### Google Antigravity

1. Install the plugin:
   ```bash
   agy plugin install https://github.com/eye-photo/eye-photo-antigravity-plugin
   ```
2. **Antigravity App / IDE:** Open **Customizations → Installed**, scroll to **MCP Servers**, click **Authenticate** next to **Eye.Photo**, sign in to Eye.Photo and approve your studios in the browser, then paste the authorization code when prompted.
3. **Antigravity CLI:** Run `/mcp`, select the **Eye.Photo** server, choose **Authenticate**, sign in and approve your studios, and paste the authorization code.

### Gemini CLI

1. Install this extension:
   ```bash
   gemini extensions install https://github.com/eye-photo/eye-photo-antigravity-plugin
   ```
2. Inside Gemini CLI, run `/mcp auth eye-photo`.
3. Sign in to your Eye.Photo account in the browser and approve the studios you want to use.

Access follows your Eye.Photo studio membership, role, plan, and approved permissions. Sending, publishing, deleting, and applying studio changes always require separate concrete previews and explicit approval. Payments and subscription changes stay on the Eye.Photo website.

## What data is sent

The plugin's skills and MCP connection send your requests to `https://eye.photo/mcp/plugin` using your approved studio access. Public product-help searches send only search keywords. Studio data is shared only for the studios and permissions you approve. Read the [Eye.Photo privacy policy](https://eye.photo/privacy-policy) for details.

## Support

Contact [Eye.Photo support](https://eye.photo/contact-us) or visit [eye.photo](https://eye.photo).
