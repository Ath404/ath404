# Atharv Chauhan

I build APIs and developer tools in **TypeScript and Node.js**. At Kumele, I built 60+ REST endpoints for a meetup app and used Socket.IO and Redis for real-time chat. I've also delivered 10 freelance projects for clients in four countries.

I'm based in Delhi NCR and will graduate from ABES Engineering College in 2027. I'm looking for **internships and new grad roles in backend or platform engineering**.

[Portfolio](https://atharvc.tech) · [LinkedIn](https://www.linkedin.com/in/atharv-chauhan/) · [Email](mailto:atharvskeletons@gmail.com) · [Freelance work](https://www.fiverr.com/atharvskills) · [X](https://x.com/atharv404)

## Open source

### Merged in [zod-to-openapi](https://github.com/asteasolutions/zod-to-openapi)

- [Exclusive unions #412](https://github.com/asteasolutions/zod-to-openapi/pull/412) — A value that matched two alternatives passed the generated OpenAPI schema even though Zod rejected it. I mapped `z.xor()` to `oneOf` so exactly one alternative must match.
- [Tuples with rest elements #413](https://github.com/asteasolutions/zod-to-openapi/pull/413) — For `z.tuple([z.string()]).rest(z.number())`, the generated OpenAPI 3.0 schema rejected `["sku", 1, 2]`. I removed the one-item limit and made the 3.1 and 3.2 schemas enforce the number type after the first item.

### Selected open pull requests

- [Cloudflare Containers #275](https://github.com/cloudflare/containers/pull/275) — Two callers sharing a container launch could hang after a health check timed out. My patch lets both retry the check while still handling cancellation.
- [Supabase Phoenix #61](https://github.com/supabase/phoenix/pull/61) — A Node.js app needed browser types just to import the SDK. My patch cleared seven TypeScript errors in a Node 22 test project without changing the runtime.
- [Octokit #756](https://github.com/octokit/plugin-paginate-rest.js/pull/756) — Paginating a commit returned repeated copies of the commit. I updated the paginator and iterator to return the changed files and checked the results against GitHub's API.
- [MetaMask Multichain API Client #114](https://github.com/MetaMask/multichain-api-client/pull/114) — Requests could hang indefinitely when the wallet extension disconnected. My patch rejects pending requests and ignores late replies from a previous connection.
- [Microsoft JSONC Parser #166](https://github.com/microsoft/node-jsonc-parser/pull/166) — My fix keeps the comment above the next setting when the first one is deleted. I added regression tests for inline comments, block comments and Windows line endings.

[All my pull requests](https://github.com/search?q=author%3AAth404+is%3Apr&type=pullrequests)

## Projects

| Project | What it does |
| --- | --- |
| [recon-trace](https://github.com/Ath404/recon-trace) | Matches HDFC statements to Tally ledgers. The demo traces a ₹12,500 discrepancy to line 37 of the statement and the corresponding receipt. |
| [USDC checkout](https://github.com/Ath404/usdc-checkout) | Verifies the recipient, amount and order reference on Solana and EVM networks before marking an order paid. I tested the EVM flow against Circle's USDC contract on a Base Sepolia fork. |
| [ClawRoute](https://github.com/Ath404/ClawRoute) · [npm](https://www.npmjs.com/package/clawroute) | Routes model requests by task complexity, retries on a stronger model when needed, and records the cost of each request in SQLite. |
| [tross-sdk](https://github.com/Ath404/tross-sdk) | Generates a TypeScript client, Zod schemas and MCP tools for 119 healthcare API operations from public documentation. |
| [fhir-journey-mcp](https://github.com/Ath404/fhir-journey-mcp) | Builds a read-only timeline of FHIR encounters and appointments. Flags patients without a follow-up booked within a chosen number of days after discharge. |

I use **NestJS, PostgreSQL and Redis** for backend work and **Solidity, Viem and Next.js** for wallet and payment integrations.
