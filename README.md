# Muhammad Hammad

**Senior Full-Stack Software Engineer** | Ruby on Rails, Node.js, React, GraphQL, AI-Enabled Systems
Lahore, Pakistan | 7+ years building high-throughput web platforms

I build and scale web platforms that stay fast and correct under real load. Over 7+ years I have worked across healthcare diagnostics, inventory management, employee benefits, energy, event ticketing, and enterprise SaaS. I lead engineering teams, modernize legacy systems, and build AI features that keep sensitive data out of the model.

[LinkedIn](https://linkedin.com/in/hammad-sheikh-007) · [GitHub](https://github.com/Hammad-Sheikh2)

---

## Now

- Senior Software Engineer at Cinnova Technologies, leading a team of 7 developers
- Focus: modular services, federated GraphQL, Rails upgrades, and safe AI features

---

## Tech Stack

| Area | Tools |
|---|---|
| Languages | JavaScript (ES6+), TypeScript, Ruby, Python, SQL |
| Backend | Ruby on Rails (4 to 8 upgrades), Node.js, Express.js, Nest.js, FastAPI |
| Frontend | React.js, Next.js, Redux, Tailwind CSS, Material-UI |
| APIs and architecture | GraphQL (Apollo Federation, Subscriptions, DataLoader), REST, WebSockets, Microservices |
| Data | PostgreSQL, MongoDB, Redis, Elasticsearch, MySQL |
| Cloud and DevOps | AWS (ECS, EC2, RDS, S3, Lambda, ElastiCache, OpenSearch), Docker, Kubernetes, GitHub Actions |
| Testing | Playwright, RSpec, Minitest, Capybara, Jest, TDD, BDD |
| AI and LLMs | Claude API, Model Context Protocol (MCP), Claude Code, Agent Skills, prompt engineering, fine-tuning dataset curation, adversarial red-teaming, guardrails |

---

## Case Studies

Client work is confidential, so these are anonymized summaries. Client names and proprietary code are withheld.

### 1. Cutting a 45-second dashboard to 20 milliseconds

**Problem:** An employee benefits dashboard took 45 seconds to render because of heavy ORM queries and slow aggregations.

**What I did:** Replaced the ORM queries with tuned raw SQL, refactored MongoDB aggregation pipelines, and added PostgreSQL materialized views behind the GraphQL resolvers.

**Result:** Render time dropped to 17 to 20 milliseconds.

**Stack:** PostgreSQL, MongoDB, Ruby on Rails, GraphQL

### 2. A regression suite that catches bugs before merge

**Problem:** Release testing was manual and happened every two weeks, and production hotfixes were frequent.

**What I did:** Built an automated regression suite with Playwright and Capybara/Minitest. It checks GraphQL and UI behavior and verifies database persistence, and it runs on every pull request. I moved it to a self-hosted AWS EC2 runner with a separate database per pull request.

**Result:** Production hotfixes dropped by 90% or more. Regression runs fell from 15 to 20 minutes to 1 to 3 minutes.

**Stack:** GitHub Actions, Playwright, Capybara, Minitest, AWS EC2

### 3. Federated GraphQL layer for a diagnostics platform

**Problem:** Clinical views needed data from several services, which meant chains of REST calls.

**What I did:** Built a federated GraphQL API with Apollo Federation, using graphql-ruby and NestJS subgraphs across ordering, lab, and reporting domains. Field-level permissions and DataLoader batching prevent N+1 queries. Live status updates run on GraphQL subscriptions backed by Redis pub/sub.

**Result:** Removed multi-endpoint REST waterfalls for complex views.

**Stack:** Ruby on Rails, NestJS, Apollo Federation, GraphQL subscriptions, Redis, React

### 4. Automating laboratory workflows

**Problem:** The lab pipeline was heavily manual. Data moved between sequential instruments by hand, which led to transcription errors.

**What I did:** Built ingestion and export pipelines that turn each instrument's output into the next instrument's input format. Staff now only load plates and approve runs.

**Result:** Automated 8 workflows, saving 15 to 17 hours of manual work per week.

**Stack:** Node.js, Ruby on Rails, Excel generation, background workers

### 5. Natural-language reporting without exposing raw records

**Problem:** Managers needed plain-language reports over sensitive data, but raw records could not be sent to an LLM.

**What I did:** The model receives only sanitized schema metadata. It generates SQL, which is validated against an allowlist, shown to the user for approval, and run under a read-only database role with tenant scoping.

**Result:** Natural-language reporting shipped without sending raw records to the model.

**Stack:** Claude API, Model Context Protocol (MCP), PostgreSQL, SQL AST validation

### 6. Zero-downtime Rails upgrades

**Problem:** A high-traffic ticketing platform needed Ruby and Rails upgrades during live sales. A documentation platform needed to move from Rails 4 to Rails 8.

**What I did:** Ran dual-boot CI so test suites pass on the current and target Rails versions at once. Upgrades were phased (4 to 5 to 6 to 7 to 8). The frontend moved to Next.js over GraphQL, and hosting moved from a single EC2 server to Elastic Beanstalk, RDS, ElastiCache, and OpenSearch.

**Result:** Four major Rails versions upgraded without production downtime.

**Stack:** Ruby on Rails, Next.js, GraphQL, Elastic Beanstalk, RDS, Minitest, RSpec, Capybara

### 7. LLM evaluation and adversarial red-teaming

**Problem:** Model releases needed systematic testing for safety and instruction-following failures.

**What I did:** Ran structured multi-turn adversarial tests covering prompt injection, jailbreak framing, and context-overflow attacks. Failures were sorted into a taxonomy and fed back into supervised fine-tuning and preference datasets. I also helped build a FastAPI and GraphQL workbench for side-by-side model comparisons and rubric scoring.

**Result:** Failure cases became training data and automated regression evals.

**Stack:** Python, FastAPI, Strawberry GraphQL, React, TypeScript, promptfoo, deepeval

---

## Experience

| Period | Role | Company |
|---|---|---|
| Jan 2025 to Present | Senior Software Engineer | Cinnova Technologies, LLC |
| Jul 2023 to Jan 2025 | Software Engineer | Devsinc |
| Jul 2022 to Jul 2023 | Associate Software Engineer | Devsinc |
| Aug 2019 to Jun 2022 | Freelance Full-Stack Software Engineer | Self-employed (Upwork and Fiverr) |
| Sep 2020 to Dec 2020 | Junior Web Developer (Internship) | Edupedia Online |

---

## Certifications

- Building with the Claude API, Anthropic (Sep 2026)
- Claude Code in Action, Anthropic (Aug 2026)
- Introduction to Model Context Protocol (MCP), Anthropic (Aug 2026)
- Introduction to Agent Skills, Anthropic (Jul 2026)
- AWS From Zero to Hero - The Complete Guide, Udemy (Dec 2025)

---

## Education

**Bachelor of Science in Software Engineering**, University of the Punjab (Sep 2018 to Jul 2022)

---

## Public Projects

<!-- Add 2 to 4 public repositories here, each with a one-line description, stack, and link.
     Client work cannot be shown as code, so it appears in the case studies above. -->

---

## Languages

English, Urdu, Punjabi
