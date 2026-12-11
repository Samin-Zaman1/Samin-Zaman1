# Samin Zaman

**Software QA Engineer** · Dhaka, Bangladesh

Three years of QA on SaaS products: Playwright automation in TypeScript, REST API testing against OpenAPI specs, regression and UAT, and release sign-off. I also build AI agents that do QA work, with a human QA lead approving every step.
- **Agentic QA:** Claude Agent SDK, Claude Code plugins and hooks, human approval gates, code checks on agent output
- **UI & API automation:** Playwright, Page Object Model, custom fixtures
- **API testing:** Postman, Swagger/OpenAPI, Playwright request
- **Unit & database testing:** Vitest, Jest, Testing Library, PGlite, SQL
- **CI:** GitHub Actions, HTML reports, CodeQL
- **Process:** test planning, test case design, defect tracking in Jira, Agile/Scrum

## Agentic QA

| Repo | What it does |
|---|---|
| **[agentic-qa](https://github.com/Samin-Zaman1/agentic-qa)** | AI agents that plan, design, write, run and triage Playwright tests for a web app, then recommend GO or NO-GO. I approve each stage in a browser or VS Code review UI. Code checks the agents' work: requirement coverage, an audit that blocks weakened assertions, and a demo shop with 6 planted bugs to grade the triage |
| **[AI-Agents-For_QA](https://github.com/Samin-Zaman1/AI-Agents-For_QA)** | Claude Code plugin with a QA agent for each testing stage, from requirements to the release report. Hooks enforce human approval: the model can't approve its own work, and approved files are locked by content hash. Jira and Postman built in |
| **[agentic-qa-team](https://github.com/Samin-Zaman1/agentic-qa-team)** | QA practice on a team of six AI agents (product manager, project manager, QA lead, three devs). They write code on git branches, run CI, push back on my bug reports and hide seeded defects for me to find |

## Test projects

| Repo | Testing |
|---|---|
| **[bangla-medical-hall](https://github.com/Samin-Zaman1/bangla-medical-hall)** | ~300 tests across unit, component, database and E2E layers. CI with CodeQL, post-deploy smoke tests and automatic rollback |
| **[learners-hub](https://github.com/Samin-Zaman1/learners-hub)** | LMS (NestJS, Next.js, PostgreSQL). Postman collections in a public workspace. A 132-test Playwright API, database and UI suite running in GitHub Actions, plus a fix for a bug that let students grade themselves ([in review](https://github.com/Samin-Zaman1/learners-hub/pull/4)) |
| **[saucedemo-qa-suite](https://github.com/Samin-Zaman1/saucedemo-qa-suite)** | 38 Playwright UI and API tests with POM and fixtures. 11 defects logged as expected-failure tests. [Live report](https://samin-zaman1.github.io/saucedemo-qa-suite/) |

Portfolio: https://samin-zaman1.github.io/portfolio-samin-zaman/ · Email: [saminzaman7@gmail.com](mailto:saminzaman7@gmail.com)
