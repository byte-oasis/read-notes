# read-notes

One-page HTML explainers of things I've read, each built around the one shift the piece is trying to cause. Plus travel plans.

## Index

### Explainers

| Note | What it covers | Date |
|---|---|---|
| [Hand the cook the whole menu](explainers/hand-the-cook-the-whole-menu.html) | Addy Osmani's "How I use Claude Code to build apps", told in a restaurant kitchen: ask for the whole build, let Claude check its own work, fix what it was missing | 2026-12-16 |
| [All code is slop, except mine](explainers/all-code-is-slop-except-mine.html) | Explainer, application and critique of the article | |
| [common-vault-starter: from Spring basics to live rotation](explainers/common-vault-starter.html) ([中文](explainers/common-vault-starter-zh.html)) | Combined presentation guide covering Spring Boot auto-configuration &amp; `@Conditional` simulator, 7-stage Bean lifecycle stepper, HikariCP/SQLState `28*`/Java 21 recap, interactive 4-layer class &amp; wiring map, threading model, static vs dynamic strategy comparison, live 90-day static-role simulator, animated event tracer, `delayAfter()` timing curve, and 8 key design decisions (EN / 中文 switch in top-right) | 2026-12-20 |
| [Two presentations on common-vault-starter (beginner + deep dive)](explainers/common-vault-starter-presentations.html) | Track 1: 10-minute talk assuming no Vault knowledge, with 5 offline SVG sequence diagrams and copyable Mermaid source; Track 2: 15-minute deep dive into how Spring Boot auto-configuration and the 7 Spring bean lifecycle gates shape every class in the starter | 2026-12-20 |
| [common-vault-starter: the talk (slides, PDF)](explainers/common-vault-starter-talk.pdf) ([speaker script](explainers/common-vault-starter-talk.md)) | 26-slide deck, "How a Spring Boot app survives a password change": why new logins fail after a rotation, how the starter hooks into Spring Boot's startup, static and dynamic roles, retry limits, token re-login, five trade-offs and the setup. The script has the words and cues for each slide, plus likely questions with answers | 2026-12-23 |
| [common-vault-starter, step by step](explainers/common-vault-starter-step-by-step.html) | Plain-language explainer: one picture of who talks to whom, five click-through stories (scheduled change, forced change, user expiry, token expiry, Vault outage), startup order, failure table, design choices and known limits | 2026-12-22 |
| [common-vault-starter architecture](explainers/common-vault-starter-architecture.html) | Architecture document: component and runtime-flow diagrams, startup wiring, threading model, configuration reference, failure modes, security, six ADRs, testing and open risks | 2026-12-21 |
| [Vault certificate login and static role: two clocks, one certificate](explainers/vault-deployment-flow.html) | How a Spring Boot app logs in to Vault with a client certificate, renews a 1 h token up to its 24 h cap (re-logging in right after it), and follows a static role; step-by-step stories, a token simulator, every setting with the code that reads it, tuning for a 180-day rotation, lease vs TTL, and a setup checklist | 2026-12-17 |

### Travel plans

| Plan | What it covers | Date |
|---|---|---|
| [Mount Kinabalu, hour by hour](travel/kinabalu-plan.html) | Six-day solo climb from Hong Kong: timed blocks, hard deadlines, Plan B branches, checked in four review rounds | 2026-12-14 |
| [Where to sleep on a mountain next](travel/mountain-stays.html) | Mountain huts and summit stays in Japan and beyond: three picks, seven more options, and what to check before booking | 2026-12-09 |
