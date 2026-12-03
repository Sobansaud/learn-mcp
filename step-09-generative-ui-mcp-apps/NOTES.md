https://learn-mcp-step-09.soban-stockroom.workers.dev/mcp

# Step 09: Generative UI with MCP Apps

## What I built

- Three self-contained React MCP App widgets: an orders table, a sales chart, and an order form. The Worker serves the bundled widget resources without external CDN dependencies.
- Linked the widgets to `list_orders`, `get_sales_summary`, and `open_order_form`. The order form loads the active company's customers and products and submits through `create_order`.
- Used the standard `@modelcontextprotocol/ext-apps` APIs, with text and structured-content fallbacks for clients that do not render widgets.

## Verification results (2026-12-03)

- `npm.cmd test`: passed, 31 tests. This also built all three widgets and checked self-contained widget bundles, MCP resource links, and company-scoped order-form context.
- `npx.cmd tsc --noEmit`: passed.
- `npm.cmd run deploy -- --dry-run`: passed.
- Live protected-resource and authorization-server metadata returned 200. The authorization-server issuer is the Worker's `/api/auth` URL; an unauthenticated `/mcp` request returned the expected 401 challenge.
- Claude and ChatGPT both connected to the deployed Step 09 server.
- `npm.cmd run test:workers` could not start the Cloudflare Vitest proxy (`write EOF` before any test ran). The Node test suite above passed.
- Removed the explicit OAuth issuer override in `src/index.ts`; Better Auth's `/api/auth` issuer is now used consistently with its published metadata.

## Client verification

- **Claude:** `claude.png` shows the interactive orders table; `claude(1).png` shows the sales chart grouped by product and customer.
- **ChatGPT:** `chatgpt(1).png` shows the interactive orders table; `chatgpt.png` shows the interactive sales chart.
- Both clients rendered the widget inline with the order and sales data. The connector setup is shown in `claude_mcp.png` and `chatgpt_mcp.png`.
- The order-form bundle and company-scoped context are covered by automated tests; the client screenshots demonstrate the table and chart widgets.
