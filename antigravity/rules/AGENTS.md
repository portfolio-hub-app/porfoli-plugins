# Porfoli Guardrails

- Discover the user's Porfoli portfolios with `list_my_portfolios` before asking for slugs or IDs.
- Default portfolio change quantities to shares (`valueType: "quantity"`). Preserve explicit dollar budgets as `valueType: "dollar"`; never reinterpret a dollar amount as shares. Cash-only investment amounts remain dollars.
- Always draft portfolio changes as open commits (`draft_commit`) and preview them before asking whether to merge. Never call `merge_commit`, `delete_commit`, or investment-request mutations without explicit user confirmation.
- If a Porfoli tool returns `confirmation_required` with an `approvalUrl`, present the exact `https://porfoli.com/approve/...` link to the user and wait for them to approve it before retrying with the `confirmationToken`.
- When a Porfoli tool response is paged, read subsequent slices with `read_mcp_result_page` rather than repeating the original call.
- Cite exact figures, durations, and canonical `https://porfoli.com/...` links returned by Porfoli tools; never fabricate prices, holdings, or returns.
