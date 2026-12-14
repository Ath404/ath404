# Atharv Chauhan

I build APIs and developer tools in TypeScript. At Kumele, I built 60+ REST endpoints for a social meetup app and used Socket.IO and Redis for real-time chat. I've also delivered 10 freelance projects for clients in four countries.

I'm based in Delhi NCR and will graduate from ABES Engineering College in 2027. **I'm looking for backend and platform engineering internships and new grad roles.**

[Portfolio](https://atharvc.tech) · [LinkedIn](https://www.linkedin.com/in/atharv-chauhan/) · [Email](mailto:atharvskeletons@gmail.com) · [Freelance work](https://www.fiverr.com/atharvskills) · [X](https://x.com/atharv404)

## Open source

**Why did two startup calls hang when the container was already running?**

In [Cloudflare Containers #275](https://github.com/cloudflare/containers/pull/275), I reproduced the hang in a unit test with two calls sharing one container launch. When the first health check timed out, both callers started waiting for the container to exit. My patch lets them check whether the port is ready and still respects caller cancellation.

### Other fixes I've submitted

- [AWS Durable Execution SDK #1330](https://github.com/aws/aws-durable-execution-sdk-js/pull/1330) — A workflow check returned `undefined`, but the viewer still showed the previous value. My regression test checks that an empty final result clears both the value and its truncation flag.
- [ClickHouse JS #1369](https://github.com/ClickHouse/clickhouse-js/pull/1369) — The parser turned two different enum labels, `a\zb` and `azb`, into the same string. The patch preserves the backslash.
- [Coinbase Wallet SDK #1950](https://github.com/coinbase/coinbase-wallet-sdk/pull/1950) — A wallet could switch accounts while the app still showed the old address. My patch sends one `accountsChanged` event to each provider sharing the session.

[All my pull requests](https://github.com/search?q=author%3AAth404+is%3Apr&type=pullrequests)

## Projects

| Project | What it does |
| --- | --- |
| [recon-trace](https://github.com/Ath404/recon-trace) | Reconciles a bank statement against a Tally ledger. In the demo, it traces a ₹12,500 discrepancy to line 37 of the statement and the corresponding receipt. |
| [ClawRoute](https://github.com/Ath404/ClawRoute) · [npm](https://www.npmjs.com/package/clawroute) | Routes model requests by task complexity, retries on a stronger model when needed, and records the cost of each request in SQLite. |
| [tross-sdk](https://github.com/Ath404/tross-sdk) | Generates a TypeScript client, Zod schemas and MCP tools for 119 healthcare API operations from public documentation. |
| [fhir-journey-mcp](https://github.com/Ath404/fhir-journey-mcp) | Builds a read-only timeline of FHIR encounters and appointments. Flags patients without a follow-up booked within a chosen number of days after discharge. |
| [USDC checkout](https://github.com/Ath404/usdc-checkout) | Verifies the recipient, amount and order reference on Solana and EVM networks before marking an order paid. |

I work mostly with **Node.js, NestJS, PostgreSQL and Redis**. For wallet and on-chain projects, I use **Solidity, Viem, Next.js and Solana**.
