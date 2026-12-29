# Toku

Connect Toku to check your organization, review pending HR changes, and see time off and leave balances. Available tools depend on your enabled Toku products and role permissions.

## MCP Server

This plugin connects to Toku's hosted remote MCP server:

- **Endpoint:** `https://api.toku.com/mcp`
- **Transport:** Streamable HTTP (`streamable-http`)
- **Authentication:** OAuth 2.0 (PKCE) with your Toku account at `https://app.toku.com`

No API keys or static secrets are stored in this plugin. When you connect Toku in Grok Bot or Cursor, you sign in with your own Toku account and grant scoped access.

## Resources

- **Website:** https://www.toku.com
- **Documentation:** https://docs.toku.com
- **Privacy Policy:** https://www.toku.com/privacy-policy
- **Terms of Use:** https://www.toku.com/terms-of-use

## License

MIT. See [LICENSE](LICENSE).
