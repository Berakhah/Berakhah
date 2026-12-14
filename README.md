## Bereket Tilahun

**Secure AI Agent & RAG Developer · AI App Security Audits · Python.** I build AI chatbots and AI agents that work safely with real users, and I check AI-built apps for security holes. My rule is simple: the AI should only do what it is allowed to do. Based in Addis Ababa, Ethiopia (UTC+3).

### Main projects

| Project | What it is | Proof |
|---|---|---|
| [**rls-proof-rag**](https://github.com/Berakhah/rls-proof-rag) | A multi-tenant RAG app on pgvector (hybrid search, cited answers), and a CI test that proves one customer can't retrieve another customer's documents. It decides from the rows that come back, not from what the model says. | Caught all 10 planted RLS flaws. 0 leaks in 3,000 probes on the fixed app. Runs on plain Postgres with a Supabase auth shim, not a live Supabase stack yet. |
| [**agent-perimeter**](https://github.com/Berakhah/agent-perimeter) | A scanner for MCP servers and AI agents. It runs from the command line, as an API, or as a GitHub Action. | 34 checks in 8 groups. 944 Python tests. On 14 Sep 2026 it ran a passive census of all 31,953 entries in the official MCP Registry, and I analysed a sample of 377 in depth. |
| [**shopfast-demo**](https://github.com/Berakhah/shopfast-demo) | A demo security audit of an AI-built Supabase + Stripe store. | 12 planted flaws (3 Critical, 6 High, 3 Medium), each proven live. 10 proofs run in CI. A demo, not client work. |
| [**ground-truth**](https://github.com/Berakhah/ground-truth) | Tests how well AI models read invoices and pay applications. Every score has an error range. | 300 test items, and 682 Python tests. One script rebuilds every score. No real model results yet. The README says so. |
| [**ledger-sense**](https://github.com/Berakhah/ledger-sense) | Reads PDF invoices and checks the math. If bank details change, it stops until a person confirms. | 11 rules, and 921 Python tests. Tested on made-up invoices only. Not ready for real accounting yet. |
| [**selector-drift**](https://github.com/Berakhah/selector-drift) | Gets data from websites that have no API. When a page changes, it does not guess. | 7 checks run before any data is saved. 1,438 Python tests. Still in progress. |

### Hire me for

1. **AI chatbots that answer from your documents (RAG).** Each answer shows its source, and each user only gets answers from documents they may read ([how I test that](https://github.com/Berakhah/rls-proof-rag)).
2. **AI agents and MCP servers:** let Claude, ChatGPT or your own agent use your API or database. Tools are read-only by default, and the agent asks before any risky step. Every call is logged.
3. **Security reviews for AI-built apps:** Supabase, Next.js and Stripe apps, AI agents and MCP servers. You get a written report. Each problem has its risk level, proof and fix.
4. **Tests for your LLM feature:** a test set from your real examples. The tests run on every change. If quality drops, the change does not go live.

Book through [Upwork](https://www.upwork.com/freelancers/~01645da719eb4829ed).

### How I work with AI agents

Most commits in my 2026 repos come from [@Berakhah-sys](https://github.com/Berakhah-sys). That is the second account my AI coding agents use. I design the systems, write the plans with Claude Code, and set the test rules. I review and test every change. Claude Code writes a large part of the code under my direction. Since 9 Nov 2026, those commits also carry a `Co-authored-by` line for this account ([how and why](docs/commit-identity.md)). Each repo's README says how it was built and what is not finished.

[Portfolio](https://berakhah.github.io) · [Résumé](https://berakhah.github.io/resume.html) · [Upwork](https://www.upwork.com/freelancers/~01645da719eb4829ed) · [LinkedIn](https://www.linkedin.com/in/berekettilahun)
