# Chatzyn MCP server


Chatzyn is a WhatsApp and Instagram CRM. Its remote MCP server lets an AI assistant read and act
on a Chatzyn workspace: the inbox, contacts, templates, flows and broadcasts.

- Endpoint: `https://chatzyn.com/api/mcp` (Streamable HTTP, stateless)
- Sign-in: OAuth 2.1 (dynamic client registration and client ID metadata documents), or a
  Chatzyn API key as a bearer token
- Docs and the full tool list: https://chatzyn.com/developers/mcp
- MCP Registry name: `com.chatzyn/chatzyn` (see `server.json`)

## Connect

Claude: open **Customize > Connectors**, press **+ Add**, choose **Add custom connector** and paste
`https://chatzyn.com/api/mcp`.
Gemini CLI: `gemini extensions install https://github.com/shabinas/chatzyn-mcp` (uses
`gemini-extension.json` in this repo), then sign in when it asks.
Other clients (ChatGPT, VS Code, Cursor): see https://chatzyn.com/developers/mcp.

## Support

https://chatzyn.com/developers/mcp
