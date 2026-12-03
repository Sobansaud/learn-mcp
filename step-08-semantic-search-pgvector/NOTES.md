https://learn-mcp-step-08.soban-stockroom.workers.dev/mcp

# Step 08: Search by Meaning with pgvector: Answers That Cite or Abstain

## Implementation summary

- Neon pgvector stores 1,024-dimension embeddings for policy passages and product descriptions. RLS policies scope the data to the verified company.
- Cloudflare Workers AI `@cf/baai/bge-m3` creates the embeddings. Policy search cites the source document and line, and abstains below the configured similarity threshold (`0.46`).
- Product search combines semantic similarity, full-text ranking, and SKU matching. Admins can add or replace company policy documents.
- [`TENANCY.md`](./TENANCY.md) records the isolation decisions and tenant-specific search design.

## Verification results (2026-12-03)

- `npm.cmd test`: passed, 28 tests, including live pgvector isolation and shared/dedicated tenant isolation.
- `npx.cmd tsc --noEmit`: passed.
- `npx.cmd wrangler deploy --dry-run`: passed.
- Live protected-resource and authorization-server metadata returned 200. The authorization-server issuer is the Worker's `/api/auth` URL; an unauthenticated `/mcp` request returned the expected 401 challenge.
- Claude and ChatGPT both connected to the deployed Step 08 MCP server.

## Retrieval evaluation

- The question set contains 12 cases: 10 answerable policy questions and 2 out-of-scope questions that should be refused.
- The selected similarity threshold is `0.46`. The recorded evaluation reports `foundInTop3=10/10` and `correctAbstentions=2/2` for both live `@cf/baai/bge-m3` with pgvector and the deterministic CI embedder.
- The HNSW index is configured for larger passage collections. At the current small test-data size, PostgreSQL may correctly choose a sequential scan instead.

## Client verification

- **Shared company:** Claude and ChatGPT answered that a 15% discount requires written manager approval, citing `discount-policy.md`. See `claude_shared.png` and `chatgpt_shared.png`.
- **Enterprise company:** Claude and ChatGPT returned the enterprise discount policy and explained the role-based approval limit, citing `discount-policy.md`. The required primary screenshots are `claude.png` and `chatgpt.png`; the original enterprise captures are also kept as `claude_enterprise.png` and `chatgpt_enterprise.png`.
- **Abstention:** Both clients said the policy set does not cover employee dental insurance or 401(k) enrollment and did not invent company policy.
- `claude_mcp.png` and `chatgpt_mcp.png` show the connector setup. Crop private account details from `chatgpt_mcp.png` or leave that settings screenshot out of the public commit.
