# Adar Leibovitch

**AI engineer and AI lead.** I build production AI agents and the platforms that run them. Seattle, WA. Open to AI engineering, agent platform, production engineering/SRE and AI technical lead roles, in Seattle or remote.

- **Production agents.** At Yahoo I designed and built an engineering-insights platform and its Claude assistant: a tool-using agent (about 40 tools) with retrieval over Postgres, where application code computes every figure the agent reports. After I demoed the prototype at a CTO review, the company did not renew a commercial product costing about $800K a year.
- **AI rollout at company scale.** Led the rollout and governance of Claude and Cursor: access for 350+ people in a quarter, API keys, SSO, cost control, MCP servers and shared skills.
- **Infrastructure before AI.** Ran the Linux platforms and the configuration system behind up to 200,000 production hosts: more than 20 OS releases, more than 50 fleet-wide staged rollouts, security fixes, and a migration from Red Hat to AlmaLinux.
- MS in Artificial Intelligence in progress (University of Colorado Boulder, 2027). BS in Computer Engineering, Georgia Tech. Unit 8200 veteran.

## What I build

| Project | What it is | Stack |
|---|---|---|
| [grounded-metrics-agent](https://github.com/119adarl/grounded-metrics-agent) | Claude tool-use agent for engineering metrics where application code, not the model, produces every number: a fact ledger, a number filter that rejects ungrounded drafts, and an eval suite with oracle SQL. 199 tests. | Python, Anthropic SDK, SQLite, pytest |
| [linux-advisory-mcp](https://github.com/119adarl/linux-advisory-mcp) | MCP server that answers "is this host patched?" from the public AlmaLinux errata feed, with rpm's own version ordering in code. 59 tests, including end-to-end over stdio. | Python, MCP, SQLite |
| [Sicha](https://github.com/119adarl/sicha-showcase) | Live Hebrew-learning product: 510 lessons, AI tutor and conversation practice, pronunciation scoring, subscriptions. Source is private; the showcase page describes the engineering. | React, Supabase (Postgres, Edge Functions), Claude / Gemini / GPT, Stripe, Capacitor |
| [NYCPlanit](https://github.com/119adarl/nycplanit-showcase) | Live AI city guide for New York: search-grounded recommendations that pass a deterministic validation pipeline before anyone sees them. Source is private. | React, Vercel functions, Supabase, Gemini with search grounding, Playwright |
| [MuseStream](https://github.com/119adarl/musestream) | Voice-first museum tour guide. Narration and Q&A are assembled from museum collection data with source and confidence labels, not written by a model at runtime; a claim verifier and quality gate block ungrounded tours. 3,382 tests. | Next.js, TypeScript, Postgres (Prisma), Redis, text-to-speech |
| [Testimony](https://github.com/119adarl/testimony-ai-film) | Pipeline that turns survivor testimonies into short films, with consent and ethics tracked in the data model. | Python, FastAPI, ffmpeg |
| [Complete AI Course](https://github.com/119adarl/ai-course-app) | Three-day AI skills course app with LLM tutor and career-coach agents. | React, Base44 |

## How I work

I direct coding agents the way I would lead a team: a written plan, small reviewable changes, tests and evals as the gate, and nothing called done until it has been run. Most of the projects above were built that way, and their test suites and CI are how I keep the output honest.

## Toolbox

**AI:** agents and tool use (Anthropic SDK, Claude Code), RAG, MCP servers, grounding and guardrails, evals, prompt and context engineering
**Code:** Python, TypeScript/JavaScript, SQL, Ruby, Bash
**Infrastructure:** AWS, GCP, Linux (RHEL, AlmaLinux), Postgres, Redis, Docker, CI/CD, Chef

## Contact

[LinkedIn](https://www.linkedin.com/in/adar-leibovitch-2b6240171) · [adarleibovitch@gmail.com](mailto:adarleibovitch@gmail.com)
