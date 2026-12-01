# Finudy MCP integration

Connect your Finudy account to an AI assistant to keep receipts, review purchases and spending, check budgets and compare observed shop prices. Family and business tools follow the permissions of the connected account.

Server: **https://api.finudy.com/mcp** (Streamable HTTP with OAuth 2.0 and PKCE).

## Claude Code

Add the remote server:

```sh
claude mcp add --transport http --scope user finudy https://api.finudy.com/mcp
```

Run `/mcp` inside Claude Code and authenticate Finudy. The `.claude-plugin/` manifest and `.mcp.json` also provide a plugin package for directory submission.

## Claude

In Settings, open Connectors and add a custom connector named Finudy with the server URL above. Choose OAuth with automatic client registration and sign in to your Finudy account. An official directory listing requires a separate submission and approval.

## ChatGPT and Codex

`plugin.json`, `mcp.json` and `assets/` form the portable OpenAI plugin package. A public directory listing requires developer verification, a dedicated review account, tested review cases and a demo recording. These files alone do not mean the integration is listed or approved.

## Gemini CLI

This repository root contains `gemini-extension.json`. Install the published extension repository with `gemini extensions install <repository-url>`, restart Gemini CLI and run `/mcp auth finudy` to sign in when prompted. Automatic OAuth discovery registers a client and uses the Finudy login page; no API key is needed.

## Try it

- Show my private purchases this month.
- How much did I spend by category this month?
- Give me a link to upload a receipt.
- Show my budget for this month without changing it.

An upload link expires in 15 minutes and accepts receipt photos or one PDF. Review the extracted receipt before asking the assistant to save it. Amounts remain in their original currency. Price comparisons use observed prices and do not promise stock or future savings.

## Account access and limits

A Finudy account is required. Choose Continue with Google, Continue with Apple, or sign in with email on the Finudy connection page, then review and allow the assistant's access. Your normal second-step verification still applies. OAuth allows the assistant to read and change the connected account's receipts, purchases, budgets and permitted shared data. Grant access only to an assistant you trust.

Deleting an account, full account exports and signing out other devices stay in the Finudy app. Finudy does not transfer money or execute reimbursements.

## Privacy and support

Finudy sends the data requested through its tools to the assistant you connect. The assistant provider handles that data under its own terms. Finudy's [privacy notice](https://finudy.com/legal/privacy/) explains collection, use, sharing, retention and your rights. The [terms of use](https://finudy.com/legal/terms/) apply. For setup help, see [AI assistants](https://finudy.com/ai/) and [Help](https://finudy.com/help/), or contact info@finudy.com. Publisher details are in the [imprint](https://finudy.com/legal/imprint/).

This integration package contains connection manifests and branding, not the Finudy backend or user data. Finudy branding remains the property of its owner.
