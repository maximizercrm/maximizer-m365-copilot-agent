# Maximizer for Microsoft 365 Copilot

A Microsoft 365 Copilot declarative agent that connects Copilot to the
[Maximizer MCP Server](https://mcp.maximizer.com/mcp). People ask about their Maximizer CRM data
in plain language, and Copilot reads it and, when asked, creates or updates records through the
MCP Server's tools.

Customers do not build anything from this repository. Their Microsoft 365 administrator downloads
the agent from the [latest release](../../releases/latest) and uploads it to their tenant. The setup
guide is on the Maximizer developer portal, under **Maximizer MCP Server**, **Connect Microsoft 365
Copilot**.

## What is in the package

| File | Purpose |
| --- | --- |
| `appPackage/manifest.json` | App manifest: name, publisher, icons, version |
| `appPackage/declarativeAgent.json` | The agent: description, conversation starters, its one action |
| `appPackage/instruction.txt` | The agent's instructions |
| `appPackage/ai-plugin.json` | The action: the MCP Server address and its sign-in (`OAuthPluginVault`) |
| `appPackage/color.png`, `outline.png` | Icons, 192x192 colour and 32x32 white outline |
| `env/.env.prod` | Values filled into the files above when the package is built |

Sign-in goes through the Maximizer auth gateway as the pre-registered public client
`maximizer-m365-copilot` (authorization code with PKCE, scope `data`). Copilot does not store
those settings in the package: `ai-plugin.json` only names an OAuth client registration by
`OAUTH_REGISTRATION_ID`, and Microsoft keeps the registration itself in the Teams Developer Portal
of the tenant that created it.

## The OAuth client registration

Created once in the Teams Developer Portal of the Maximizer tenant (**Tools**, **OAuth client
registration**). Every installed copy of the agent depends on it, so it must stay in place for as
long as customers use the agent.

| Setting | Production value |
| --- | --- |
| Base URL | `https://mcp.maximizer.com/mcp` |
| Restrict usage by org | Any Microsoft 365 organization |
| Restrict usage by app | Any Teams app |
| Client ID | `maximizer-m365-copilot` |
| Client secret | any value of at least 10 characters (the gateway ignores it, but the field is required) |
| Client password authentication method | Request body parameters |
| Authorization endpoint | `https://auth.maximizer.com/v1/authorize` |
| Token endpoint | `https://auth.maximizer.com/v1/token` |
| Refresh endpoint | `https://auth.maximizer.com/v1/token` |
| Scope | `data` |
| PKCE | Enabled |

Without the refresh endpoint Copilot never refreshes and asks people to sign in again every ten
minutes. After creating it, put its registration id in `env/.env.prod` as `OAUTH_REGISTRATION_ID`.

## Building a package

With the [Microsoft 365 Agents Toolkit CLI](https://www.npmjs.com/package/@microsoft/m365agentstoolkit-cli):

```bash
npx @microsoft/m365agentstoolkit-cli package --env prod --output-package-file ./build/maximizer-copilot-agent.zip --output-folder ./build
npx @microsoft/m365agentstoolkit-cli validate --manifest-file ./appPackage/manifest.json --env prod
```

In Visual Studio Code, the Agents Toolkit's **Zip Teams App Package** and **Validate Application**
commands do the same.

Bump `APP_VERSION` in `env/.env.prod` for every new package. Microsoft 365 refuses an
upload whose version is not higher than the one already installed.

## Releasing

1. Build and validate the production package as above, with the new `APP_VERSION`.
2. Test it: upload it as a custom app in the Maximizer tenant and check sign-in, a few questions and
   one write.
3. Publish a GitHub release tagged `v<APP_VERSION>` with the zip attached as
   `maximizer-copilot-agent.zip`, so that
   `releases/latest/download/maximizer-copilot-agent.zip` always serves the newest version.
