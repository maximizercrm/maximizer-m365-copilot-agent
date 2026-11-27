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
