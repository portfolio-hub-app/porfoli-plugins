# Porfoli Plugin

**The smartest way to manage your money.** Connect your **Porfoli** account directly to **Antigravity**, **Claude Code / claude.ai**, **OpenAI Codex / ChatGPT**, and **Cursor** over the hosted Porfoli MCP server (`https://mcp.porfoli.com/mcp`) using OAuth 2.1 with PKCE.

Connect your brokerage account, discover top investors and open due-diligence research, invest in and stay synced with other people's verified portfolios, or run your own transparent portfolio like a fund manager so others can see your holdings, read your research, and follow your updates.

## What You Can Do

- **Connect & Analyze Your Brokerage Portfolio:** Inspect connected holdings, cash allocation, concentration risk, benchmark performance, and upcoming earnings.
- **Discover Top Verified Portfolios & Open Research:** Explore top investors, compare verified portfolios, and pull fundamentals, ratios, earnings schedules, and community due diligence.
- **Invest & Stay Synced with Verified Portfolios:** Preview buy/sell allocations and create approval-gated investment requests to follow verified portfolios.
- **Run Your Own Transparent Portfolio:** Simulate rebalance legs and draft open portfolio updates (`draft_commit`) with clear research notes so followers can inspect your holdings and thesis — always requiring your explicit approval before merging.

## Authentication (OAuth 2.1 + PKCE)

No API keys or manual JSON edits are required. On first use, your client discovers Porfoli's OAuth 2.1 authorization server (`https://api.porfoli.com`) from `https://mcp.porfoli.com/.well-known/oauth-protected-resource` and opens a browser window to sign in and grant scoped access.

- **Read scopes** (`read`, `read:portfolios`, `read:market`) enable portfolio inspection, discovery, market data, and read-only buy/sell previews.
- **Draft write scopes** (`portfolio:write`, `write:draft_changes`) enable drafting open portfolio updates and preparing approval-gated investment requests.
- **Confirmation-gated actions** (`merge_commit`, `delete_commit`, investment-request actions) fail closed until you approve them via a Porfoli approval link (`https://porfoli.com/approve/...`).
- **Live brokerage order execution** is disabled externally.

## Installing

### Antigravity
Install from the Agent Marketplace or via CLI:

```bash
agy plugin install https://github.com/portfolio-hub-app/porfoli-plugins
```

### Claude Code & claude.ai
- **claude.ai / Claude Desktop:** Enable the **Porfoli** connector in the Connectors Directory.
- **Claude Code:** Install the Porfoli plugin from the Claude Code Plugin Directory or add this repository as a plugin source.

### OpenAI Codex & ChatGPT
Install the **Porfoli** app/plugin from the OpenAI Apps & Plugin Directory or upload the packaged Codex bundle (`porfoli-codex.zip`).

### Cursor
- **Cursor Marketplace:** Install the **Porfoli** plugin from the Cursor Marketplace (`cursor.com/marketplace`).
- **One-click MCP install deeplink:** Open `cursor://anysphere.cursor-deeplink/mcp/install?name=porfoli&config=eyJ1cmwiOiJodHRwczovL21jcC5wb3Jmb2xpLmNvbS9tY3AifQ%3D%3D` in Cursor.
- **Manual `.cursor/mcp.json`:** Add `{"mcpServers":{"porfoli":{"url":"https://mcp.porfoli.com/mcp"}}}` to `.cursor/mcp.json` or `~/.cursor/mcp.json`.

## Documentation & Support

- Developer MCP Guide: https://porfoli.com/developers/mcp
- Privacy Policy: https://porfoli.com/legal/privacy-policy
- Terms of Service: https://porfoli.com/legal/terms-of-service
- Support: admin@porfoli.com
