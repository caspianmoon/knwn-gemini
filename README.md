<p align="center"><img src="assets/knwn-icon.svg" width="72" height="72" alt="KNWN"></p>

<h1 align="center">KNWN for Gemini CLI</h1>

<p align="center">See how ChatGPT, Perplexity, Gemini, Google AI Overviews and other AI engines mention and cite your brand, with the answers behind every number, from Gemini CLI.</p>

<p align="center"><a href="https://glama.ai/mcp/connectors/app.knwn/knwn"><img src="https://glama.ai/mcp/connectors/app.knwn/knwn/badges/score.svg" alt="KNWN MCP connector on Glama"></a></p>

```sh
gemini extensions install https://github.com/caspianmoon/knwn-gemini
```

The extension connects Gemini CLI to the hosted KNWN MCP server at `https://mcp.knwn.app` and adds two skills: an [AI visibility audit](skills/ai-visibility-audit/SKILL.md) and a [competitor gap report](skills/competitor-gap-report/SKILL.md). Gemini CLI opens the KNWN sign-in the first time it uses the server; run `/mcp auth knwn` to sign in again.

You need a [KNWN account](https://knwn.app/auth/signup) with at least one project you own. When you connect, you choose which projects Gemini CLI can see.

## What you can ask

- *How visible is my brand in AI answers this month, and which competitors are ahead?*
- *Which websites do AI engines cite for my topics, and where are competitors cited but we are not?*
- *Compare us with our top competitor across topics and engines.*

Tools, setup for other assistants and security details: [caspianmoon/knwn-mcp](https://github.com/caspianmoon/knwn-mcp) and the [MCP documentation](https://knwn.app/docs/mcp).

Support: [knwn.app/contact](https://knwn.app/contact) or support@knwn.app.
