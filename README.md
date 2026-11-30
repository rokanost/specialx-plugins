# SpecialX plugins

Social media scheduling, AI content creation, Facebook and Instagram ads, and online stores from your AI assistant. Plan a content calendar, schedule and publish posts to Instagram, Facebook, TikTok, YouTube, X (Twitter), LinkedIn and Threads, run Meta ad campaigns, track analytics, and build stores, landing pages and quiz funnels.

Two plugins, both connecting to SpecialX's hosted MCP server. You sign in with your SpecialX account the first time; nothing to install or configure.

- `specialx-marketing`: social posting from your own media, websites and stores, ads, analytics and scheduled agents. Server `https://specialx.ai/api/mcp/claude`.
- `specialx`: everything above plus image, video and voiceover generation and workflows. Server `https://specialx.ai/api/mcp/apps`.

## Claude

```
/plugin marketplace add rokanost/specialx-plugins
/plugin install specialx-marketing@specialx
```

Or add SpecialX from the Claude connectors directory. To use generation in Claude, add `https://specialx.ai/api/mcp/apps` as a custom connector.

## Grok Build

Install `specialx` from the Grok plugin marketplace.

## Any other MCP client

Add a remote MCP server with the URL `https://specialx.ai/api/mcp/apps`. It uses OAuth, so your client will open a SpecialX sign-in page.

## Support

support@specialx.ai · [Privacy policy](https://specialx.ai/privacy-policy) · [Terms](https://specialx.ai/terms-of-use-agreement)
