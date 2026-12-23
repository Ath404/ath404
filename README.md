# Atharv Chauhan

I build APIs and developer tools with **TypeScript, Node.js and PostgreSQL**. I've delivered 10 freelance projects for clients in four countries. I also built 60+ NestJS endpoints and real-time chat with Socket.IO and Redis for Kumele, a meetup app prototype.

I'm based in Delhi NCR and expect to graduate from ABES Engineering College in 2027 with a B.Tech in Information Technology. I'm looking for **internships and new grad roles in backend or platform engineering**.

[Portfolio](https://atharvc.tech) · [LinkedIn](https://www.linkedin.com/in/atharv-chauhan/) · [Email](mailto:atharvskeletons@gmail.com) · [Freelance work](https://www.fiverr.com/atharvskills) · [X](https://x.com/atharv404)

## Merged contributions

[9 merged pull requests](https://github.com/search?q=author%3AAth404+is%3Apr+is%3Amerged+-user%3AAth404&type=pullrequests) across 5 repositories.

| Project | What I changed |
| --- | --- |
| [MetaMask Multichain API Client #114](https://github.com/MetaMask/multichain-api-client/pull/114) | Pending requests now fail when the wallet disconnects. Late replies from old connections are ignored. |
| [MetaMask Connect Stellar #21](https://github.com/MetaMask/connect-stellar/pull/21) | Removed a runtime dependency that broke Vite builds for apps using the newer Stellar Wallets Kit. |
| [Resend Node SDK #1240](https://github.com/resend/resend-node/pull/1240) | Fixed a pagination bug that made `topics.list()` return the first page repeatedly. Added types for topic visibility. |
| [Zod to OpenAPI #412](https://github.com/asteasolutions/zod-to-openapi/pull/412) | Mapped `z.xor()` to `oneOf` so the generated schema rejects values that match more than one alternative. |
| [Zod to OpenAPI #413](https://github.com/asteasolutions/zod-to-openapi/pull/413) | Fixed tuple schemas that rejected valid extra items in OpenAPI 3.0 or accepted the wrong types in 3.1 and 3.2. |
| [Smart Forms #2289](https://github.com/aehrc/smart-forms/pull/2289) | Conditional questions now distinguish identical codes from different coding systems. |
| [Smart Forms #2286](https://github.com/aehrc/smart-forms/pull/2286) | Fixed repeated rows showing a question even when a required condition failed. |
| [Smart Forms #2267](https://github.com/aehrc/smart-forms/pull/2267) | Restored automatic answers in forms that defined variables only on individual questions. |
| [Smart Forms #2266](https://github.com/aehrc/smart-forms/pull/2266) | Preserved request conditions such as `If-Match` when converting form answers into FHIR bundles. |

## Projects

| Project | What it does |
| --- | --- |
| [recon-trace](https://github.com/Ath404/recon-trace) | Reconciles HDFC statements with Tally ledgers and flags ambiguous matches. The demo traces a ₹12,500 discrepancy back to line 37 of the statement. |
| [USDC checkout](https://github.com/Ath404/usdc-checkout) | Checks the recipient, amount and order reference before marking an order paid on Solana or EVM networks. I tested the EVM flow on a Base Sepolia fork. |
| [ClawRoute](https://github.com/Ath404/ClawRoute) · [npm](https://www.npmjs.com/package/clawroute) | Routes model requests by task complexity, retries with a stronger model on failure and logs costs in SQLite. |
| [Solana transaction firewall](https://github.com/Ath404/solana-tx-firewall) | Inspects transaction bytes in a Rust and WebAssembly sandbox before signing. It can allow, flag or block a transaction. |
| [Tross SDK](https://github.com/Ath404/tross-sdk) | Generates a TypeScript client, Zod schemas and MCP tools from public documentation for 119 API operations across 11 integrations. |
| [FHIR Journey MCP](https://github.com/Ath404/fhir-journey-mcp) | Builds a timeline of visits and appointments and flags missing follow-ups after discharge. |

## Open pull requests

- **[Typesense #397](https://github.com/typesense/typesense-js/pull/397)** · I reproduced an import that reported success after retrying with an empty body. My fix preserves the error for a consumed stream while keeping retries for buffered imports.
- **[MetaMask Core #12309](https://github.com/MetaMask/core/pull/12309)** · If a page splits payments with the same timestamp, my patch keeps that partial group out of strict funding history.
- **[Cloudinary #749](https://github.com/cloudinary/cloudinary_npm/pull/749)** · Generating 1,000 URLs used to read `package.json` 1,000 times. Reusing the SDK version removed those reads and produced identical analytics tokens.
- **[Agave #17571](https://github.com/anza-xyz/agave/pull/17571)** · Renaming a file could skip a CI job triggered by its old path. The patch checks both paths when selecting jobs.
- **[ClickHouse #1418](https://github.com/ClickHouse/clickhouse-js/pull/1418)** · My patch prevents duplicate HTTP headers when callers and the SDK spell the same name differently, like `authorization` and `Authorization`.

<details>
<summary>More pull requests by project</summary>

| Project | Changes |
| --- | --- |
| Agave | [Rejected benchmark writes #17570](https://github.com/anza-xyz/agave/pull/17570) · [CI for changed binaries #17569](https://github.com/anza-xyz/agave/pull/17569) · [Equal counter rates #17444](https://github.com/anza-xyz/agave/pull/17444) |
| Anza Kit Plugins | [RPC concurrency limits #568](https://github.com/anza-xyz/kit-plugins/pull/568) |
| Appwrite | [Meilisearch document sync #531](https://github.com/appwrite/templates/pull/531) |
| AWS Durable Execution SDK | [Stale telemetry results #1330](https://github.com/aws/aws-durable-execution-sdk-js/pull/1330) |
| ClickHouse | [Backslashes in data types #1369](https://github.com/ClickHouse/clickhouse-js/pull/1369) |
| Cloudflare Containers | [Startup probe timeouts #275](https://github.com/cloudflare/containers/pull/275) · [Monitor failures during startup #276](https://github.com/cloudflare/containers/pull/276) |
| Cloudflare Python SDK | [Empty server-sent events #2763](https://github.com/cloudflare/cloudflare-python/pull/2763) |
| Coinbase | [x402 discovery filters #915](https://github.com/coinbase/cdp-sdk/pull/915) · [Wallet account changes #1950](https://github.com/coinbase/coinbase-wallet-sdk/pull/1950) |
| Effect | [Partial OpenRouter responses #11878](https://github.com/Effect-TS/effect/pull/11878) |
| Express OpenAPI Validator | [Brackets in query parameter names #1285](https://github.com/cdimascio/express-openapi-validator/pull/1285) |
| HL7 FHIRPath | [Quantity units #198](https://github.com/HL7/fhirpath.js/pull/198) |
| Jira Python SDK | [Cloud project avatar uploads #2504](https://github.com/pycontribs/jira/pull/2504) |
| MetaMask Core | [Event subscription timing #12301](https://github.com/MetaMask/core/pull/12301) · [Retry-After handling #12158](https://github.com/MetaMask/core/pull/12158) · [Missing token balances #12141](https://github.com/MetaMask/core/pull/12141) |
| MetaMask Multichain API Client | [Connection cancellation #115](https://github.com/MetaMask/multichain-api-client/pull/115) |
| MetaMask Release Tools | [Yarn patches #190](https://github.com/MetaMask/release-tools/pull/190) · [Changelog backfills #189](https://github.com/MetaMask/release-tools/pull/189) |
| Microsoft JSONC Parser | [Preserving comments when deleting a setting #166](https://github.com/microsoft/node-jsonc-parser/pull/166) |
| Octokit | [Paginating files in a commit #756](https://github.com/octokit/plugin-paginate-rest.js/pull/756) |
| Raydium | [Token amount precision #242](https://github.com/raydium-io/raydium-sdk-V2/pull/242) |
| SendGrid Python SDK | [EmailMessage recipient handling #1141](https://github.com/sendgrid/sendgrid-python/pull/1141) |
| Supabase Phoenix | [Node.js types without the DOM #61](https://github.com/supabase/phoenix/pull/61) |
| The Graph | [Generated event types #2193](https://github.com/graphprotocol/graph-tooling/pull/2193) · [Indexed tuple signatures #2192](https://github.com/graphprotocol/graph-tooling/pull/2192) · [Entity name collisions #2191](https://github.com/graphprotocol/graph-tooling/pull/2191) |
| TronWeb | [Exact string amounts in SUN conversions #741](https://github.com/tronprotocol/tronweb/pull/741) |
| Wallet Standard | [Duplicate wallet events #155](https://github.com/wallet-standard/wallet-standard/pull/155) |
| Zod OpenAPI | [Unused output schemas #599](https://github.com/samchungy/zod-openapi/pull/599) |
| Zod to OpenAPI | [String formats after transformations #419](https://github.com/asteasolutions/zod-to-openapi/pull/419) · [Numeric constraints #417](https://github.com/asteasolutions/zod-to-openapi/pull/417) · [Optional fields #415](https://github.com/asteasolutions/zod-to-openapi/pull/415) |

</details>

[All pull requests](https://github.com/search?q=author%3AAth404+is%3Apr+-user%3AAth404&type=pullrequests) · [Open pull requests](https://github.com/search?q=author%3AAth404+is%3Apr+is%3Aopen+-user%3AAth404&type=pullrequests)
