---
name: porfoli
description: The smartest way to manage your money on Porfoli — connect your brokerage account, discover top verified portfolios and open due-diligence research, compare performance, and draft safe updates to your own transparent portfolio.
---

# Porfoli Investing & Portfolio Workflow

Use this skill whenever the user asks to connect or analyze their brokerage portfolio, discover top investors and verified portfolios, research stocks and ETFs with open due diligence, or manage and update their own transparent portfolio via the Porfoli MCP server (`https://mcp.porfoli.com/mcp`).

## Core Rules

1. **Discover before asking.** Call `list_my_portfolios` before asking the user for a portfolio slug or ID. Resolve tickers and company names via `search_instruments` before calling instrument-specific tools.
2. **Default to share quantities.** Portfolio updates default to share quantities (`valueType: "quantity"`). Preserve explicit dollar budgets as `valueType: "dollar"` — never reinterpret a dollar amount as shares. Cash-only investment amounts remain dollars.
3. **Read before write; draft before merge.** Inspect current positions (`get_portfolio_positions`), quotes (`get_quotes`), and update history (`list_commits`) before drafting changes. Simulate rebalance legs with `simulate_rebalance_ledger`, then create an **open** draft with `draft_commit`.
4. **Never bypass human approval.** Stop after creating an open draft and share the canonical `https://porfoli.com/...` link. Never call `merge_commit`, `delete_commit`, `resolve_merge_conflict`, or investment-request mutations without explicit user confirmation. When a tool returns `status: "confirmation_required"` with an `approvalUrl`, present that exact URL to the user to approve in Porfoli.
5. **No live brokerage order execution.** External MCP does not execute live brokerage orders. For buy/sell/pull sizing, use read-only dry-run previews (`determine_buy_transactions`, `determine_sell_transactions`, `determine_pull_transactions`, `preview_portfolio_buy_funding`, `get_order_impact`) and direct the user to Porfoli to execute.
6. **Page large payloads cleanly.** If a tool response returns a paged handle (for responses over 12 KB), call `read_mcp_result_page` with the returned `handle` and `nextOffset` instead of repeating the original tool call.
7. **Cite exact figures and canonical links.** Quote numbers directly from Porfoli tool outputs, note timestamps or return durations, and include canonical `https://porfoli.com/...` links when present.

## Starter Workflows

### 1. Discover Top Verified Portfolios & Open Research
1. Search or rank verified portfolios on Porfoli and inspect their holdings (`get_portfolio_details`, `get_portfolio_positions`) and historical returns (`get_wealth_chart`).
2. Compare strategy, concentration, cash %, and benchmark performance, citing exact tool-returned figures and canonical `https://porfoli.com/...` links.

### 2. Connected Brokerage Portfolio Risk & Earnings Audit
1. Discover portfolios with `list_my_portfolios` if no slug was provided.
2. Fetch `get_portfolio_details` and `get_portfolio_positions`.
3. Check upcoming earnings across held instruments with `get_earnings_schedule` and recent catalysts with `list_instrument_events`.
4. Report exact cash allocation %, top-3 position concentration %, upcoming earnings within 30 days, and canonical Porfoli links.

### 3. Company or ETF Due-Diligence Brief
1. Resolve the instrument via `search_instruments`, then call `get_instrument` and `get_quotes`.
2. Fetch `get_fundamentals`, `get_financial_ratios`, `get_earnings_schedule`, and `list_instrument_events` in parallel.
3. Synthesize business profile, valuation multiples, financial trajectory, and near-term catalysts/risks using exact tool-returned figures.

### 4. Propose an Update to Your Transparent Portfolio
1. Inspect current positions (`get_portfolio_positions`), quotes (`get_quotes`), and open/head updates (`list_commits`).
2. Keep transaction sizing in share quantities (`valueType: "quantity"`) unless the user explicitly gives a dollar budget (`valueType: "dollar"`).
3. Preview net legs with `simulate_rebalance_ledger`.
4. Create an open draft with `draft_commit` and a clear thesis description so followers understand the rationale, then **stop** and present the canonical `https://porfoli.com/...` link for review.
