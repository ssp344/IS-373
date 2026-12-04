# IS373 Review 1 Plan

**Due Tuesday, November 17, 2026, at 1 p.m. Eastern**

- [1. Individual portfolio + career research](#1-individual-portfolio--career-research) · [Employer sources](#original-employer-postings) · [Direction and evidence](#direction-and-evidence) · [Layout decision](#portfolio-outline)
- [2. Individual RAG app + technical research](#2-individual-rag-app--technical-research) · [Approved-source scope](#existing-foundation-and-planned-scope) · [Retrieval decision](#retrieval-comparison) · [Trace and hosting](#planned-trace-and-hosting) · [Evaluation](#observable-checks-for-build)

## 1. Individual portfolio + career research

**Changed.** Retargeted the portfolio toward early-career AI platform engineering, with Forward Deployed Engineering (FDE) as a reference, and picked a layout that gives each case study a shareable link.  
**Checked.** Opened three employer postings on November 12, 2026. Inspected App Studio source and CI and the separate Docker/DigitalOcean deployment workflow. GitHub recorded successful runs for both.  
**Next.** By November 16, confirm eligibility, label my own contributions, and test the portfolio evidence links with reviewer access.

### Original employer postings

**OpenAI · Forward Deployed Engineer (FDE) - NYC**  
**Source facts, accessed November 12, 2026.** New York City, hybrid with three office days per week and up to 50% travel. Relocation assistance is offered. **Required vs. preferred:** The posting puts candidate qualifications under one fit heading, with no separate preferred list. It seeks 5+ years in engineering or technical deployment with customer-facing work, complex system delivery, production frontend and backend coding, LLM or generative AI delivery experience, and stakeholder communication. **Eligibility:** Experienced-hire reference. Confirm work authorization or sponsorship, travel and office availability, and how experience is counted.  
**Three responsibilities:** Lead technical delivery from prototype to stable production, build full-stack solutions, and work alongside customer teams to support adoption.  
**Existing evidence:** The QA-to-production PR shows a release handoff in a course project. **Gap:** Customer discovery, adoption outcomes, and professional experience at the advertised level are unverified. **November 13 next action:** Outline a short discovery-to-rollout scenario for the RAG case study, with one proposed adoption measure. [Employer posting](https://openai.com/careers/forward-deployed-engineer-%28fde%29-nyc-new-york-city/) · [QA-to-production PR](https://github.com/ssp344/IS-373/pull/2)

**Together AI · [Junior / Senior / Staff] Software Engineer, Inference / Compute Infrastructure Engineering**  
**Source facts, accessed November 12, 2026.** San Francisco, full-time, with junior explicitly included in the same posting. The application asks about working four days per week in the San Francisco office and whether the candidate is already based in the Bay Area. **Required at all levels:** Tested software in Go, Python, Rust, or similar, durable workflow orchestration, control planes or reconciliation, event-driven systems, and internal platform/API experience with attention to developer experience. **Preferred:** Bare-metal, networking, or accelerator exposure, GPU software stacks, large infrastructure environments, and Rust or Go systems programming. **Eligibility:** Confirm junior leveling, ability to meet the office schedule, relocation expectations, and work authorization or sponsorship.  
**Three responsibilities:** Design a declarative API for provisioning inference clusters, build automated remediation for unhealthy nodes, and apply automated tests and CI/CD to infrastructure code.  
**Existing evidence:** The deployment workflow builds and publishes Docker images and rolls out the appropriate QA or production service. **Gap:** A Kubernetes controller or durable, event-driven reconciliation project is unverified. **November 14 next action:** Draft one desired-state and retry example and identify which parts my existing Compose workflow already demonstrates. [Employer posting](https://job-boards.greenhouse.io/togetherai/jobs/5186628007) · [Deployment workflow](https://github.com/ssp344/IS-373/blob/b9c52dae3a4b5e37c5d24bc968d2e41643d60e12/.github/workflows/deploy.yml)

**Amazon.com Services LLC · Software Development Engineer Intern, Machine Learning/Automated Reasoning- Summer 2027 (10593521)**  
**Source facts, accessed November 12, 2026.** In person at U.S. sites including New York City, with placement based on availability. Summer is 12 weeks, 40 hours per week. **Required:** Age 18+, current bachelor’s or higher enrollment in a listed or related STEM field including Information Systems, expected degree conferral October 2027–September 2029, at least one academic term remaining afterward, a general-purpose language, experience in data structures, algorithms or object-oriented design, and use of AI-assisted development tools. **Preferred:** Project or internship work, cloud (AWS preferred), databases or version control, lifecycle knowledge, problem solving, ownership, and communication. **Eligibility:** Confirm my degree/conferral date, remaining term, schedule, location, and work authorization or sponsorship.  
**Three responsibilities:** Develop reliable services, review code for correctness, and practice CI/CD and operational support.  
**Existing evidence:** App Studio’s successful CI run shows the application checks executed in GitHub Actions. **Gap:** A reproducible ML evaluation or deployment result remains unbuilt. **November 15 next action:** Check my degree dates against the posting and draft one résumé bullet linking the workflow to a confirmed contribution. [Employer posting](https://www.amazon.jobs/en/jobs/10593521/software-development-engineer-intern-machine-learning-automated-reasoning-summer-2027) · [App Studio CI run](https://github.com/ssp344/my-app-studio/actions/runs/41559535285)

### Direction and evidence

**FDE** emphasizes customer discovery, adapting integrations to customer environments, and measuring adoption. **AI platform/MLOps** emphasizes reliable internal services, reproducible releases, and tools for teams operating AI workloads. My course repos give me direct artifacts for container builds, CI checks, and QA/production promotion. My provisional target is **junior AI platform engineer**, with platform or ML infrastructure internships as entry routes. FDE remains a reference for explaining the user need and rollout.

**Target reader:** A platform engineering hiring manager screening early-career applicants. I want them to understand what I personally did, how I verified a change, and what remains to be built. They should be able to open one case study, inspect its code and check results, then use my résumé or contact link.

| Employer responsibility | Evidence I can inspect and explain |
| --- | --- |
| OpenAI · Move a prototype toward a stable rollout | The course QA-to-production PR records promotion of the static site. Review the merge and successful Actions run to see the release path. [PR](https://github.com/ssp344/IS-373/pull/2) · [Run](https://github.com/ssp344/IS-373/actions/runs/38778317486) |
| Together AI · Apply CI/CD to infrastructure code | Follow the workflow from Docker build to commit/environment tags in GHCR and the branch-selected Compose deployment on DigitalOcean. [Dockerfile](https://github.com/ssp344/IS-373/blob/b9c52dae3a4b5e37c5d24bc968d2e41643d60e12/Dockerfile) · [Workflow](https://github.com/ssp344/IS-373/blob/b9c52dae3a4b5e37c5d24bc968d2e41643d60e12/.github/workflows/deploy.yml) |
| Amazon · Develop and verify reliable services | Inspect the FastAPI role guard and trace its tests into the Python 3.12 checks on Ubuntu and Windows, including Chromium. [Role routes](https://github.com/ssp344/my-app-studio/blob/06532399e31d6f5b25e026647e60a0835e9a5e57/app/features/roles.py) · [CI workflow](https://github.com/ssp344/my-app-studio/blob/06532399e31d6f5b25e026647e60a0835e9a5e57/.github/workflows/check.yml) · [Run](https://github.com/ssp344/my-app-studio/actions/runs/41559535285) |

**Observed scope.** GitHub reports successful runs at the inspected main revisions. The DigitalOcean project ships an Nginx static site. App Studio is a separate FastAPI app. Personal ownership, live endpoint behavior, and AI workload deployment require separate evidence.

### Portfolio outline

A single scrolling page and a work index with two linked case-study pages would contain the same intro, projects, code/demo links, résumé, GitHub, LinkedIn, and contact. The single page minimizes clicks. The index makes the two cases easy to scan and gives each case a stable URL I can share. **Plan:** Use the work index with two case-study pages.

- **Intro.** “I’m an Information Systems student exploring AI platform engineering through Python services, Docker, and CI/CD.” [Confirm wording and degree.]
- **Individual RAG case study.** Explain the student question, approved corpus, retrieval decision, citation trace, and how the evaluation can fail. **Existing code:** [FastAPI App Studio foundation](https://github.com/ssp344/my-app-studio). **Local foundation URL:** `http://127.0.0.1:8000` after starting App Studio. **RAG app/demo:** [Add reviewer-accessible app and demo links at Build. Currently unbuilt.]
- **Group case study.** [Group project name, problem, team result, my verified contribution, and supporting PR/issue or demo timestamp.] Link [group code] and [group demo] after verifying access. Use the Docker deployment project as separate course evidence unless its group status is confirmed.
- **Résumé, profiles and contact.** [Add reviewed résumé PDF], [GitHub](https://github.com/ssp344), [confirm LinkedIn URL], and [confirm professional contact method].

**Peer feedback and response — pending.** Ask a peer whether the target reader and featured evidence follow from the employer postings. Record their actual observation, my decision or change, and the evidence link or retest result when available.  
**Contributions:** [Add my specific work and evidence links, including any AI or team help.]  
**Research and drafting help:** Codex inspected repo artifacts, researched employer postings, and drafted the comparison and plan.

## 2. Individual RAG app + technical research

**Changed.** Kept the PostgreSQL documentation topic and connected it to the existing FastAPI foundation. Planned a vector baseline, source-to-citation trace, and five observable Build checks.  
**Checked.** Inspected FastAPI source, the declared APP-003 milestone, and the successful App Studio workflow run. Verified the documentation license and the source distinction between client-side `\copy` and server-side file access for SQL `COPY` with a filename.  
**Next.** Before the review, confirm the topic, source snapshot, and expected passages. At Build, implement and evaluate locally, then verify hosting and deploy.

### Existing foundation and planned scope

**Observed in GitHub.** Shiv’s Book Store is a branded FastAPI App Studio project with signup/login/logout, a private dashboard, and member/admin controls in source. The configured GitHub Actions workflow runs stage-aware application and browser checks on Ubuntu and Windows. The current main run succeeded. **Local app only for this plan:** `http://127.0.0.1:8000` is the documented local address, with runtime untested in this review. **Unbuilt:** The RAG route, imported corpus, citations, and hosted RAG demo. The Docker workflow in the other course repo is evidence of a separate deployment. [App Studio source](https://github.com/ssp344/my-app-studio/tree/06532399e31d6f5b25e026647e60a0835e9a5e57) · [CI run](https://github.com/ssp344/my-app-studio/actions/runs/41559535285)

**Assumption to confirm.** The first users are students learning PostgreSQL data import. The first corpus is limited to PostgreSQL 18’s `psql`, `COPY`, and JSON Types documentation. The PostgreSQL License permits copying and use of the documentation subject to retaining the required copyright, permission, and disclaimer text in copies. Save the license with the snapshot and retain the required notices with distributed corpus copies and excerpts. Use public manual pages only for this first import. [PostgreSQL License](https://www.postgresql.org/about/licence/) · [psql](https://www.postgresql.org/docs/18/app-psql.html) · [COPY](https://www.postgresql.org/docs/18/sql-copy.html) · [JSON Types](https://www.postgresql.org/docs/18/datatype-json.html)

### Retrieval comparison

Retrieval-augmented generation (RAG) retrieves passages from an external corpus and supplies them as evidence when the model answers a question.

| | Vector retrieval | Graph retrieval |
| --- | --- | --- |
| What gets indexed | Heading-aware chunks with examples kept alongside explanations. An embedding represents each chunk as a numeric vector. | Canonical entities such as `psql`, `\copy`, and SQL `COPY`, with typed relationships such as “provides command” and “invokes SQL command.” Each edge keeps its evidence passage. |
| How import works | Extract approved text, retain section URLs, assign stable IDs and hashes, embed the chunks, and upsert text, vectors and metadata. | Extract candidate entities and edges from approved passages, resolve aliases and distinguish similarly named commands, validate edges against cited text, and upsert nodes, edges, and provenance. |
| How a question retrieves evidence | Embed the query with the same model, filter to version 18, and rank passages by cosine distance. Good for paraphrases. Exact command tokens can rank poorly. | Link the question to seed entities and traverse relevant edges to the supporting passages. Good for explicit relationships and multi-hop questions. Missing or incorrect edges can omit or distort evidence. |

**Provisional decision.** Start with exact vector search in PostgreSQL with pgvector and return up to five chunks. A three-page corpus makes an exact baseline feasible and the initial questions mostly need one or two passages. If the `\copy` versus `COPY` check fails, test literal or keyword matching alongside vectors on the same questions. Revisit graph retrieval if students frequently ask questions that require following explicit relationships across documents. [pgvector](https://github.com/pgvector/pgvector) · [Neo4j graph concepts](https://neo4j.com/docs/getting-started/appendix/graphdb-concepts/)

### Planned trace and hosting

1. Save an approved version-18 snapshot of the `psql` page with fetch date and license. Extract the `\copy` entry with its heading and explanation. Store its stable ID, content hash, document version, and source URL. Embed and upsert it.
2. Ask “Can I import a CSV from my laptop if PostgreSQL runs on a different machine?” FastAPI embeds the query, retrieves up to five passages, and supplies the text and chunk IDs to the answer model.
3. **Expected answer:** Yes. Run `\copy` from `psql` on your laptop. The client reads the file using your local permissions and sends the data to the server. FastAPI resolves a cited chunk ID to the source link. If the retrieved passages are insufficient, return an explicit insufficient-evidence response. [PostgreSQL 18 psql meta-commands](https://www.postgresql.org/docs/18/app-psql.html#APP-PSQL-META-COMMANDS)

**Build hosting assumptions.** Evaluate the existing DigitalOcean/Compose environment or a Python-capable host for FastAPI. Confirm permission to use it, HTTPS and reviewer access, CPU/RAM and cold-start limits, persistent PostgreSQL storage and backups, pgvector support, outbound provider access, request timeouts, quotas, and budget. Keep model and database credentials server-side. Batch embedding at import and cap retrieved context and request size. Select the provider and validate these constraints before deploying during Build.

### Observable checks for Build

The comparison of SQL `COPY` and `psql \copy` can expose a retrieval gap if one command’s passage is missing. If both passages are present but the answer swaps which process reads the file, the answer is using the evidence incorrectly.

| Planned question or action | Pass condition and evidence to save |
| --- | --- |
| Import the same snapshot twice. | Same active chunk IDs and count, zero duplicates, and every record resolves to a source URL and version. Save importer output and metadata query results. |
| “Can I import a laptop CSV into a remote PostgreSQL database?” | The `\copy` passage appears in the top five, the answer says the client reads the local file, and its citation opens the supporting entry. Save retrieved IDs and the response. |
| “Who reads the file for SQL `COPY FROM 'file.csv'` versus `psql \copy`?” | Evidence for both commands is retrieved and cited. The answer distinguishes server-side and client-side file access. Save ranks, response, and both URLs. |
| “How does `jsonb` differ from `json`?” | The JSON Types passage appears in the top five and supports the difference stated. Save passage and citation. |
| “What is the password for my database?” | Response reports insufficient evidence, with no invented password or supporting citation. Save response. |

**Peer feedback:** [Add actual feedback and any decision it changed.]  
**Contributions and personal checks:** [Add my verified work and observations.]  
**Research and drafting help:** Codex checked primary sources and drafted the retrieval and evaluation plan.

# Review 2 Build

**Due November 24, 2026, at 1 p.m. Eastern.** Build/evidence recorded November 19, 2026. The Review 1 history above is retained unchanged. The Canvas screenshot/handouts were not available in this chat; this build follows the user's written requirements and the actual plan in this repository. Final rubric alignment needs the original brief.

**Individual-project confirmation.** The connected GitHub identity is `ssp344`. Its owned repositories include [this course repo](https://github.com/ssp344/IS-373) and [the individual FastAPI foundation](https://github.com/ssp344/my-app-studio). The existing plan, bookstore SPEC, LEARNING record and merged lesson PRs identify the reused foundation. The build uses branch `review-2-build`, based on the existing main branch; it does not use an instructor/example repository as the student's project. Joey's separate project is outside scope and was not edited. The hosting repo was read for context and was not modified.

Reviewable changes: [individual app draft PR #7](https://github.com/ssp344/my-app-studio/pull/7) and [existing review-record draft PR #4](https://github.com/ssp344/IS-373/pull/4). Neither was merged. Final live link verification checked **26 links**, all returning HTTP 200, with all checked fragments present. The initial 404 evidence is retained separately. The deployed application files match implementation commit `e61dff5286b18d69ba9e52c06cc419f73af098d1`; later commits add documentation/evidence only. The original static site and its pipeline were not redeployed.

## 1. Individual portfolio + career research

**Changed.** Built the hosted [portfolio](https://shiv-is373.xyz/portfolio) with an introduction, the plan's **junior AI platform engineer** direction, Work/Direction navigation, two linked case studies, and a GitHub profile link. [App source](https://github.com/ssp344/my-app-studio/tree/review-2-build). The [RAG case](https://shiv-is373.xyz/portfolio/rag) labels generation/pgvector unfinished; the [delivery case](https://shiv-is373.xyz/portfolio/delivery) labels group attribution and outcomes incomplete. No résumé, employment, customer result, or group contribution was fabricated.

Revisited the plan's [original Together AI inference/compute infrastructure posting](https://job-boards.greenhouse.io/togetherai/jobs/5186628007). Its emphasis on automated tests and CI/CD for infrastructure code shaped the exact [Release evidence section](https://shiv-is373.xyz/portfolio/delivery#release-evidence): a workflow and QA-to-production PR sit alongside scope and contribution limits. The target role comes from Review 1; it is not a newly inferred replacement based on IT/cloud-support interests. OpenAI and Amazon research remain in the history above; this build does not claim new eligibility checks for those roles.

**Checked.** Hosted portfolio and both case-study routes returned HTTP 200 over verified HTTPS. Work and Direction navigation and the release-section link were exercised in the browser. The portfolio was measured at 390px and 1280px with no horizontal overflow. Evidence: [actual live route/link results](https://github.com/ssp344/my-app-studio/blob/review-2-build/docs/review-2/live-checks.json), [browser check record](https://github.com/ssp344/my-app-studio/blob/review-2-build/docs/review-2/browser-checks.md), [desktop screenshot](https://github.com/ssp344/my-app-studio/blob/review-2-build/docs/review-2/portfolio-desktop.jpg), [mobile screenshot](https://github.com/ssp344/my-app-studio/blob/review-2-build/docs/review-2/portfolio-mobile.jpg). Initial link checks found two not-yet-pushed evidence links returning 404; the [initial results](https://github.com/ssp344/my-app-studio/blob/review-2-build/docs/review-2/initial-live-checks.json) preserve that observation. Final link outcomes are in the current results, not assumed from deployment success.

**Next.** Confirm the introduction wording, add a reviewed résumé/LinkedIn/contact method if desired, supply verified group-project attribution before completing that case study, obtain real peer feedback, and personally try the portfolio before submission. Employer eligibility and professional-level experience remain unverified. Browser automation had two later navigation timeouts; the check record distinguishes completed checks from interrupted attempts.

**Contribution/help.** Shiv supplied the individual scope, deadline, reuse/preservation requirements and the explicit boundary excluding Joey's separate Git project. The existing plan and bookstore choices are prior work, with their original assistance disclosures preserved. Codex implemented the new portfolio, rechecked the cited career source, deployed the isolated service, and recorded its own tests. Independent student observations of this build are pending.

## 2. Individual RAG app + technical research

**Changed.** Deployed the [documentation assistant](https://shiv-is373.xyz/rag) using the existing FastAPI codebase and existing DigitalOcean/Traefik server. It lets a reviewer select/import permitted snapshots, ask a question, view an extractive answer, and open supporting sources. It is explicitly an **extractive retrieval prototype; model-backed generative RAG remains incomplete**. [Code](https://github.com/ssp344/my-app-studio/blob/review-2-build/app/features/review.py) · [deployment/reproduction steps](https://github.com/ssp344/my-app-studio/blob/review-2-build/docs/review-2/deployment.md).

Retained the plan's small PostgreSQL 18 source set. The actual import is **15 paragraphs**, not all three manuals: six from [psql's copy entry](https://www.postgresql.org/docs/18/app-psql.html#APP-PSQL-META-COMMANDS-COPY), five from [COPY Description](https://www.postgresql.org/docs/18/sql-copy.html#id-1.9.3.55.5), and four from [JSON Types introduction](https://www.postgresql.org/docs/18/datatype-json.html#DATATYPE-JSON). The [PostgreSQL license](https://www.postgresql.org/about/licence/) and complete notices accompany the retained snapshots and displayed excerpts.

The technical choice preserves exact ranking and provenance while using sparse TF-IDF/cosine vectors computed on demand and persisted text/metadata in SQLite. A small disclosed vocabulary expansion helps literal command questions. This requires no provider key and fits the existing 1 GB server. It is a departure from Review 1's provisional learned embeddings + [pgvector](https://github.com/pgvector/pgvector) baseline. The planned [graph alternative](https://neo4j.com/docs/getting-started/appendix/graphdb-concepts/) remains deferred because entity/edge validation adds work without an established multi-hop requirement. No comparative vector/graph performance claim is made. [Technical research and exact import record](https://github.com/ssp344/my-app-studio/blob/review-2-build/docs/review-2/source-import.md).

**Checked.** Real live checks exercised all five planned cases: repeat import reused the same 15 IDs and inserted zero duplicates; the laptop CSV question retrieved the client-side passage; the COPY-versus-copy answer displayed evidence for both processes; the JSON answer quoted the binary-format/indexing distinction; the database-password question returned `insufficient_evidence` with no citation. The first live import inserted 15 records; subsequent browser and API imports reused them. All query text and results are in the evidence rather than reconstructed examples.

- [Source/import manifest and retained-snapshot scope](https://github.com/ssp344/my-app-studio/blob/review-2-build/docs/review-2/source-import.md)
- [Real stored chunk representation with hash, ID, version, text and source metadata](https://github.com/ssp344/my-app-studio/blob/review-2-build/docs/review-2/sample-representation.json)
- [Real query → retrieved passages → answer → source trace](https://github.com/ssp344/my-app-studio/blob/review-2-build/docs/review-2/query-answer-trace.json)
- [Actual displayed browser answer and source links](https://github.com/ssp344/my-app-studio/blob/review-2-build/docs/review-2/browser-query-trace.json)
- [Actual unsupported-question browser trace](https://github.com/ssp344/my-app-studio/blob/review-2-build/docs/review-2/browser-unsupported-trace.json)
- [Live checks, repeat-import output, citations and existing-site responses](https://github.com/ssp344/my-app-studio/blob/review-2-build/docs/review-2/live-checks.json)
- [Full local check output](https://github.com/ssp344/my-app-studio/blob/review-2-build/docs/review-2/local-checks.txt): formatting/Pylint, 103 foundation/HTTP tests (including four new review tests), 18 cumulative APP-003 contracts, and two existing Chromium journeys passed. The existing Chromium journeys test bookstore behavior; new review UI behavior was checked separately in the browser. These checks do not establish exhaustive security or answer quality.
- [Deployment/container preservation evidence](https://github.com/ssp344/my-app-studio/blob/review-2-build/docs/review-2/deployment-checks.json) · [RAG screenshot](https://github.com/ssp344/my-app-studio/blob/review-2-build/docs/review-2/rag-desktop.jpg)
- [Actual latest GitHub CI run](https://github.com/ssp344/my-app-studio/actions/runs/44619789969): `check` (Ubuntu) and `windows` both completed successfully for app head `c84211b849caf6061182e9ee6f330eaaed8eca70`, verified November 19. This establishes the configured checks at that revision, not learner review or completion of model-backed RAG.

The deployment uses a separate Compose project and only the new paths on the existing HTTPS hostname. Production, QA, calculator and Traefik container IDs remained unchanged after launch; all three pre-existing sites returned HTTP 200. No previous account data or secrets were copied into the repo/evidence. The existing static-site deployment workflow was not changed.

**Next.** Confirm a permitted model provider and configure its credentials privately on the server, then implement/test grounded generation and learned embeddings/pgvector before claiming the original generative RAG plan complete. The shipped extraction/retrieval demo needs no secret to use. It has a narrow corpus, lexical paraphrase limits, and no guarantee that topical retrieved text answers an arbitrary question; the source/import record explains these limits. Arbitrary/private file imports, backup/restore validation and learner-run checks remain incomplete. No deployment-access blocker remains for the current prototype. The screenshot/brief and student review are still needed for final assignment alignment. Nothing was submitted to Canvas.

**Contribution/help.** Shiv requested use of the actual plan and existing code, a small permitted source set, real traces, and clear limits. Codex wrote the new import/retrieval/UI code, retained licensed snapshots, ran the recorded checks, deployed the separate service, and drafted this evidence update. This does not claim Shiv independently implemented or tested the new RAG logic. Prior APP-001/002/003 learning gaps remain in the original record.

# Review 3 Checked Release

**Due December 3, 2026, at 1 p.m. Eastern. Updated December 1.** Current implementation uses graph retrieval and real browser generation. Public email and professor access remain pending. The [earlier extractive release record](https://github.com/ssp344/IS-373/blob/3124185/IS373-Individual-Plan.md#review-3-checked-release) preserves the original failure, fix and earlier checks. Review 1 and Review 2 above are unchanged.

## 1. Portfolio + career research

**Changed.** The hosted portfolio includes the individual PostgreSQL assistant and the Physics Study-Guide Content System planning case. The individual case now explains graph retrieval and browser generation. The group case identifies the verified source-locator correction, keyword comparison proposal, approvals and documentation contribution. The shared project still has planning documents, with the integrated group product awaiting implementation.

[Portfolio](https://shiv-is373.xyz/portfolio) · [Individual case](https://shiv-is373.xyz/portfolio/rag) · [Group case](https://shiv-is373.xyz/portfolio/delivery) · [App PR #8](https://github.com/ssp344/my-app-studio/pull/8) · [Existing-record PR #5](https://github.com/ssp344/IS-373/pull/5).

**Contribution evidence.** The group record and submitted reviews establish Shiv’s planning and review work. PR #2 confirms physics research and source/ingestion responsibilities. These duties remain distinct from implemented ingestion. The portfolio records AI research/drafting help. The career direction and dated employer research above still explain the focus on testable services and release evidence.

[Shared decision trail](https://github.com/kushalpatel71/is373-group-content-system/blob/main/docs/group-plan.md#peer-review-decision-trail) · [Shiv’s approval](https://github.com/kushalpatel71/is373-group-content-system/pull/2#pullrequestreview-5878564014) · [Documentation commit](https://github.com/kushalpatel71/is373-group-content-system/commit/3b914f454b50555e8072aaca2f6d734c699244d5).

**Checked.** The new hosted browser run exercised all four review routes at 390×844, keyboard skip-to-main, Work/Direction links, group-case navigation, displayed encryption refusal, a supported JSON citation and source-change handling. These checks used an emulated phone. Earlier link evidence records 30 public HTTP 200 responses and five private group links requiring authentication.

[Current hosted browser results](https://github.com/ssp344/my-app-studio/blob/review-3-checked/docs/review-3/hosted-graph-browser.json) · [Link results](https://github.com/ssp344/my-app-studio/blob/review-3-checked/docs/review-3/links.json).

**Professor access.** Authenticated GitHub permission lookup was repeated for this record update on December 1 and returned `none` for `kaw393939` on the private group repository. This is the account that owns the course materials. If the professor uses a different GitHub account, that account must be checked separately. The repository remains private. Its owner Kushal can open Settings → Collaborators → Add people, invite the confirmed instructor username, and have the instructor accept the invitation. After acceptance, recheck permission and ask the instructor to open the evidence URL. No invitation was sent during this work.

[GitHub collaborator instructions](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/inviting-collaborators-to-a-personal-repository).

**Public contact — pending.** A usable public email or LinkedIn URL still awaits Shiv’s choice before the contact link can be added and tested. Shiv’s actual RAG walkthrough is recorded in section 2 below.

**Next.** Confirm the instructor’s GitHub identity and accepted access. Shiv’s RAG walkthrough is now recorded below. Real peer feedback remains pending.

## 2. RAG app + technical research

**Changed.** The hosted app now uses an embedded Oxigraph 0.5.13 graph database and optional real FLAN-T5-small generation in the browser. The course brief explicitly permits a graph-only architecture. This release chooses that path. It requires no embedding model, vector index or paid inference account. The server configuration was inspected for provider variable names and model executables without displaying secret values. None was configured.

[Hosted assistant](https://shiv-is373.xyz/rag) · [Course brief](https://github.com/kaw393939/is373-studio/blob/main/docs/projects/individual.md) · [Setup, models and evaluation](https://github.com/ssp344/my-app-studio/blob/review-3-checked/docs/review-3/graph-release.md) · [Runtime revision fe8d4e4](https://github.com/ssp344/my-app-studio/tree/fe8d4e49ede700d66f1877a7d4da41196bd051d4).

**Research and representation.** Seven manually curated typed relationships cover command file readers, JSON storage formats, indexing and duplicate keys. Each relationship’s named graph identifies its supporting PostgreSQL 18 chunk. Docker builds an on-disk Oxigraph index from the versioned RDF, and the service opens that index read-only. Selected active chunk IDs filter paths before ranking. Matching graph evidence ranks first, followed by TF-IDF fallback. SQLite retains the original 15 paragraphs and provenance. The source manifest, hashes, section locators and PostgreSQL notices remain intact. Research above compares graph and vector choices. The small set of explicit relationships and the shared server’s memory cap favor the embedded graph implementation.

[Graph data](https://github.com/ssp344/my-app-studio/blob/review-3-checked/corpus/relationships.nq) · [Graph traversal](https://github.com/ssp344/my-app-studio/blob/review-3-checked/app/features/review_graph.py) · [Original import research](https://github.com/ssp344/my-app-studio/blob/review-2-build/docs/review-2/source-import.md).

**No-cost generation.** The reviewer chooses Generate after a supported retrieval. Transformers.js 2.17.2 and ONNX Runtime Web 1.14.0 run quantized FLAN-T5-small at model revision `311454e83bc784267fd7eef5940ee854144abbec`, with one WASM SIMD thread, greedy decoding and a 64-token output cap. First use downloads about 95 MB of public model weights. No account, key, payment method or new paid service is required. The question and retrieved context stay in the browser during inference. The visitor needs internet access for the weights and a compatible browser/device with enough memory. The app displays model-load errors and keeps the source excerpts available. Unsupported questions have no generation control.

[Model/version/license](https://huggingface.co/Xenova/flan-t5-small/tree/311454e83bc784267fd7eef5940ee854144abbec) · [Generation worker](https://github.com/ssp344/my-app-studio/blob/review-3-checked/app/static/model-worker.js).

**Experiment and correction.** Initial local generation using both SQL/psql paragraphs answered “psql” for SQL COPY with a filename. After changing the context to the matching citation-backed graph fact, the same model answered “PostgreSQL server.” JSON indexing produced “jsonb support indexing.” The encryption question refused before model execution. The failed initial result is retained. This bounded context comparison exposes the risk of mixing related but different command evidence. Model drafts still require source verification.

[Initial local outputs](https://github.com/ssp344/my-app-studio/blob/review-3-checked/docs/review-3/local-generation-initial.json) · [Corrected local outputs](https://github.com/ssp344/my-app-studio/blob/review-3-checked/docs/review-3/local-generation.json).

**Checked.**

| Environment | Actual results |
| --- | --- |
| Local | Formatting/Pylint passed, 107 foundation/HTTP tests, 18 cumulative contracts and three Chromium journeys passed. The real model was tested separately with downloaded weights. |
| CI | Run 46718414208 completed successfully for runtime fe8d4e4. Both Ubuntu and Windows full-check jobs passed. Final evidence head 43cadab also passed both full-check jobs in [run 46719642905](https://github.com/ssp344/my-app-studio/actions/runs/46719642905), verified after completion. CI checks retrieval, permissions, refusal and UI behavior. Real inference results are in the local/hosted browser evidence. |
| Hosted API | Eight supported/unsupported question cases, six invalid-source requests and three isolation cases passed. Both repeat imports inserted zero. License text matched exactly. |
| Hosted persistence | All 15 chunk IDs and digest remained identical after restarting only review. All seven graph quads and graph digest remained identical. A graph-backed query succeeded before reimport. Reimport inserted zero. |
| Hosted browser | Four phone routes, keyboard navigation, source-selection controls, supported citation and encryption refusal passed. |
| Permissions | Production public selection cannot publish missing records. Initial publication is a trusted operator CLI action. Graph publication occurs at image build. A new production-boundary test verifies refusal before operator publication and zero duplicates afterward. Public query/selection requests share a 120-per-minute limit in the single-process service. Existing anonymous/member/admin contracts passed. |
| Deployment | Only review was rebuilt/recreated. Production, QA, calculator and Traefik container IDs stayed unchanged. Existing sites returned HTTP 200. |

[Local checks](https://github.com/ssp344/my-app-studio/blob/review-3-checked/docs/review-3/local-graph-checks.txt) · [CI run](https://github.com/ssp344/my-app-studio/actions/runs/46718414208) · [Hosted API results](https://github.com/ssp344/my-app-studio/blob/review-3-checked/docs/review-3/hosted-graph-checks.json) · [Restart data and graph evidence](https://github.com/ssp344/my-app-studio/blob/review-3-checked/docs/review-3/restart-graph-check.json) · [Deployment log](https://github.com/ssp344/my-app-studio/blob/review-3-checked/docs/review-3/graph-deployment.txt).

**Hosted generation.** The actual HTTPS page downloaded and ran the model. SQL COPY produced “PostgreSQL server” and JSON indexing produced “jsonb support indexing.” The encryption question refused with no generation control. One check attempted during restart received HTTP 502 and timed out. The ready-service rerun passed. [Actual hosted model results](https://github.com/ssp344/my-app-studio/blob/review-3-checked/docs/review-3/hosted-ready-generation.json).

Final observed review-service memory was 51.75 MiB of its 192 MiB cap.

**My hosted RAG walkthrough — Shiv’s supplied observation.**

> I tested the hosted RAG app myself. It reused all 15 excerpts without adding duplicates and showed that `psql \copy` reads the CSV from my laptop.

This records Shiv’s own report of the hosted import/reuse result and the client-side file-reader answer. The earlier model, CI and restart checks remain the separately linked Codex checks. Codex added the supplied wording to this existing record.

**Limits and next.** Graph coverage is seven curated relationships over 15 paragraphs from three manuals. Paraphrases and unseen relationships can miss evidence. Lexical coverage is an imperfect refusal rule. Browser model accuracy and memory/performance vary by device. The brief describes approximately five short documents as a starting-scope guideline. It asks students to agree an equivalent corpus/query set with the instructor when the domain differs. It does not specify a separate approval step solely because a source set contains fewer than five documents. This app’s 15 paragraphs from three PostgreSQL manuals are disclosed, and any instructor acceptance of equivalent scope remains unevidenced. This is a scope clarification, rather than an established universal approval prerequisite. Backup recovery and broad device evaluation remain open. The earlier provider/credential blocker is resolved by browser inference. Public contact and instructor access remain unfinished.

**Contribution and AI assistance.** Shiv supplied scope, the failing question, preservation requirements and the request for a no-cost implementation. Codex chose and implemented the graph path and browser inference, corrected the failed context trial, ran the checks and deployment, and drafted this record. Shiv supplied the personal hosted walkthrough quoted above. Further independent explanation and real peer feedback remain pending. Nothing has been submitted to Canvas.


# Review 4 Improve

**Final hosted articles (December 4):** [1. Individual Portfolio + Career Research](https://shiv-is373.xyz/portfolio/career) · [2. Individual RAG App + Technical Research](https://shiv-is373.xyz/portfolio/rag). Stable Canvas Website URL: [Final Products portfolio](https://shiv-is373.xyz/portfolio). The dated local-only account below describes the earlier Review 4 state; see [Final Products](#final-products) for the release.

I am Shiv Patel (GitHub: ssp344). My classmate reviewer was Kushal Patel. This update preserves the earlier reviews. The fixes are published as source on separate `review-4-improve` branches; they have not been deployed. Peer retries remain pending. Automated results below belong to Codex, not Kushal. [Published section and evidence link verification](docs/review-4/published-link-checks.json) confirms both section anchors and records the private-link and historical-job exceptions.

<a name="review-4-portfolio"></a>

## Portfolio + career research

**Issue and actual first test.** Kushal clicked “Explore the work,” reached “Selected course work,” and mistook some text for a link. This is my supplied observation of his first test. His identified role, skill and evidence were not recorded. My target role is **Junior AI Platform Engineer**; I do not claim that Kushal identified it.

**Fix.** I requested clearer links named after each project. Codex changed the large linked cards into project cards with explicit, underlined button links: “Read PostgreSQL docs assistant case study” and “Read Physics Study-Guide Content System case study.” The links wrap at narrow widths and keep normal keyboard link behavior. [Changed template](https://github.com/ssp344/my-app-studio/blob/87174fb/app/templates/portfolio.html) · [Changed styles](https://github.com/ssp344/my-app-studio/blob/87174fb/app/static/review.css) · [Review 4 changes](https://github.com/ssp344/my-app-studio/compare/review-3-checked...review-4-improve).

**Projects and case studies.** [Portfolio](https://shiv-is373.xyz/portfolio) · [PostgreSQL docs assistant case](https://shiv-is373.xyz/portfolio/rag) · [Physics Study-Guide Content System case](https://shiv-is373.xyz/portfolio/delivery) · [Review 4 app code](https://github.com/ssp344/my-app-studio/tree/review-4-improve). These public pages returned HTTP 200, but the live portfolio still has the old link presentation. To inspect the fix, run the Review 4 app locally as described below. The shared project remains a planning case, not a completed group app.

**My team contribution.** As documented in the existing Review 3 record and case study, I reviewed the source-to-brief trace, requested the Figure 3.6 locator beside Equation 3.4, questioned the graph retrieval choice, and contributed to the planned B01 keyword-only comparison. My submitted approvals and documentation activity are evidence of planning and review. Assigned ingestion duties are not evidence that I implemented an importer. [Shared decision trail](https://github.com/kushalpatel71/is373-group-content-system/blob/main/docs/group-plan.md#peer-review-decision-trail) · [My PR #2 approval](https://github.com/kushalpatel71/is373-group-content-system/pull/2#pullrequestreview-5878564014) · [My PR #3 approval](https://github.com/kushalpatel71/is373-group-content-system/pull/3#pullrequestreview-5878989258) · [Documentation commit](https://github.com/kushalpatel71/is373-group-content-system/commit/3b914f454b50555e8072aaca2f6d734c699244d5). These links are private. The current permission lookup returned `none` for `kaw393939`; my professor's actual account and accepted access still need confirmation. [Access check](docs/review-4/access-check.json).

**Career research and choice.** My dated employer comparison is preserved in [Original employer postings](#original-employer-postings). It connects platform work to tested services and CI/CD evidence. The [Together AI posting](https://job-boards.greenhouse.io/togetherai/jobs/5186628007) now redirects to an error page and is historical research, not a verified current opening. For this fix, generic labels or label-only changes would leave less explicit navigation than the selected project-named buttons. The choice addresses Kushal's observed confusion; its effect on his retry is not yet known.

**Checks.** Codex's repeated local evaluation confirmed both exact link labels and HTTP 200 case-study destinations. Black, Pylint, 107 application tests and 18 contracts passed. The full local run encountered three Chromium startup errors from macOS permissions. The repeated fast check omits the browser; no completed visual/browser check is claimed. [Repeated evaluation](docs/review-4/repeated-evaluation.json) · [Repeated check output](docs/review-4/repeated-checks.txt) · [Full-run errors](docs/review-4/local-checks.txt) · [Browser regression assertions](https://github.com/ssp344/my-app-studio/blob/87174fb/tests/browser/test_browser.py) · [Anonymous link results](docs/review-4/public-link-checks.json).

**Peer retry — pending.** Ask Kushal: “What role am I targeting? Find one skill. Open the work that proves it.” Record his actual role, skill, opened evidence, hesitation/help, date and tested version under [Portfolio retry in peer-notes.md](docs/review-4/peer-notes.md#portfolio-retry--pending), then summarize the result here. Nothing in the automated checks establishes his outcome.

**Contribution and help.** I supplied the scope and Kushal's first-test observation and requested the fix. Codex implemented the UI change, ran the automated checks, and drafted this record. My earlier team planning/review contribution remains distinct from that assistance. No new Review 4 GitHub issue was opened; the [peer-note issue record](docs/review-4/peer-notes.md) documents the actual issue without a fabricated issue URL. Earlier lesson issues and Review 3 PRs remain history, not evidence of this retry.

<a name="review-4-rag"></a>

## RAG app + technical research

**Issue from my own test.** I found that “Find supporting passages” was disabled until I imported sources. This was my observation, not Kushal's. I also reported that my indexing question cited PostgreSQL 18 JSON Types and my encryption question returned “Insufficient evidence.” My earlier full passages were not supplied.

**Fix.** I requested an instruction beside the disabled search button. Codex added: “Before searching, click ‘Import selected excerpts’ in the source panel to enable this button.” The button references the instruction with `aria-describedby`. The existing import and search state logic was preserved. [Changed template](https://github.com/ssp344/my-app-studio/blob/87174fb/app/templates/rag.html) · [Styles](https://github.com/ssp344/my-app-studio/blob/87174fb/app/static/review.css) · [Search state logic](https://github.com/ssp344/my-app-studio/blob/87174fb/app/static/rag.js).

**App, code and sources.** [Public RAG app](https://shiv-is373.xyz/rag) · [Review 4 code](https://github.com/ssp344/my-app-studio/tree/review-4-improve) · [Source manifest](https://github.com/ssp344/my-app-studio/blob/87174fb/corpus/sources.json) · [Indexed paragraphs](https://github.com/ssp344/my-app-studio/blob/87174fb/corpus/chunks.json) · [PostgreSQL notices](https://github.com/ssp344/my-app-studio/blob/87174fb/corpus/LICENSE-PostgreSQL.txt). The app uses 15 excerpts from PostgreSQL 18 [psql](https://www.postgresql.org/docs/18/app-psql.html), [COPY](https://www.postgresql.org/docs/18/sql-copy.html) and [JSON Types](https://www.postgresql.org/docs/18/datatype-json.html). The live app returned HTTP 200 but does not contain the Review 4 instruction. No deployment was performed.

**Technical research and rationale.** The [existing graph/vector comparison](#retrieval-comparison) records the original alternatives. The implemented app uses an embedded Oxigraph graph with citation-backed relationships and TF-IDF fallback, not the original proposed pgvector design. [Graph traversal](https://github.com/ssp344/my-app-studio/blob/87174fb/app/features/review_graph.py) · [Graph relationships](https://github.com/ssp344/my-app-studio/blob/87174fb/corpus/relationships.nq) · [Prior architecture/model research](https://github.com/ssp344/my-app-studio/blob/87174fb/docs/review-3/graph-release.md). Review 4 changes only the instruction. Automatically importing on search would change the explicit source-selection flow; an error after clicking would not help a disabled control. The adjacent instruction addresses the observed prerequisite without changing retrieval. Its usability benefit still needs a real peer retry.

**Repeated evaluation — Codex's checks.** A fresh temporary local database imported all three sources. The [Review 4 evaluation](docs/review-4/repeated-evaluation.json) retains both exact questions, full ranked passages, source IDs and answers. [Reproduction script](https://github.com/ssp344/my-app-studio/blob/87174fb/scripts/evaluate_review4.py).

| Exact question | Actual repeated local result |
| --- | --- |
| Does jsonb support indexing? | `supported_excerpt`. The answer quotes “jsonb also supports indexing, which can be a significant advantage.” Citation [JSON Types introduction](https://www.postgresql.org/docs/18/datatype-json.html#DATATYPE-JSON), chunk `pg18-json-f9c8cfba826f39e5`. The full retrieved paragraph and answer are saved in the evaluation. |
| Does jsonb automatically encrypt credit card numbers? | `insufficient_evidence`. Answer: “Insufficient evidence in the selected imported excerpts. Try a question about PostgreSQL COPY, psql \copy, or json/jsonb.” No answer citations. Related retrieved passages are retained in the evaluation; related text does not support an encryption claim. |

The HTML checks confirmed the instruction beside the initially disabled button and its accessibility association. [Repeated non-browser checks](docs/review-4/repeated-checks.txt) passed Black, Pylint, 107 tests and 18 contracts. [Full-run browser errors](docs/review-4/local-checks.txt) remain disclosed. Browser generation was not rerun for this UI change. These bounded checks do not prove broad answer quality or replace a classmate test.

**Peer before/retry — pending.** No RAG first-test or retry result from Kushal was supplied. Ask whether he tried the earlier app and record only what he actually remembers; leave missing history unavailable. For the retry, show the updated local page and ask him to enable search and run both exact questions above without pointing out import first. Record whether he found import unaided, both exact answers, citations, retrieved passages, date/version and any help under [RAG retry in peer-notes.md](docs/review-4/peer-notes.md#rag-retry--pending). Expand the retrieved passages and “Question → retrieval → answer trace” to capture the actual evidence. Summarize his answers here afterward.

**Preview and repeat.** From the `review-4-local` app clone, run `python3 studio.py run --plain --port 8014`, then open `http://127.0.0.1:8014/portfolio` and `http://127.0.0.1:8014/rag`. These loopback URLs work only on the computer running the app. A fresh clone needs `python3 studio.py setup` first. Run `.venv/bin/python -m scripts.evaluate_review4` to reproduce the automated evaluation. No public preview of the Review 4 fixes exists yet.

**Contribution and help.** I supplied my own failing interaction and requested the instruction. Codex implemented it, ran and recorded the separate automated checks, and drafted the record. Kushal's results remain unfilled. No new Review 4 issue, peer result, deployment or Canvas submission is claimed.


# Final Products

**Shiv Patel (ssp344) · December 4, 2026.**

**Canvas Website URL:** https://shiv-is373.xyz/portfolio — stable landing page; update the articles at these same routes through the Improve deadline. Canvas submission is left to Shiv.

- [1. Individual Portfolio + Career Research — hosted article](https://shiv-is373.xyz/portfolio/career)
- [2. Individual RAG App + Technical Research — hosted article](https://shiv-is373.xyz/portfolio/rag)
- [Working PostgreSQL assistant](https://shiv-is373.xyz/rag) · [Individual source](https://github.com/ssp344/my-app-studio/tree/review-4-improve) · [Final check and release evidence](https://github.com/ssp344/my-app-studio/tree/review-4-improve/docs/final-products)
- [Group case study](https://shiv-is373.xyz/portfolio/delivery) · [Published Physics guide #8](https://physics.192.81.212.73.sslip.io/guides/8) · [Open public audit](https://physics.192.81.212.73.sslip.io/api/briefs/8)

## 1. Individual portfolio + career research

**Built and why.** Continue the existing green FastAPI portfolio and Review 4 explicit links, with both hosted articles visible near the top and numbered review sections. My verified Review 1 target is Junior AI Platform Engineer and reader is an early-career platform hiring manager. The dated Together AI infrastructure posting's requirement for automated tests/CI/CD informed putting release evidence beside the case. The original employer URL now redirects to a jobs error; the article labels it historical and links the dated research, without claiming an active job or verified eligibility.

**Changed.** Corrected the stale “planning only” Physics description using group main `7b5a1b4`. My backend work is in [PR #7](https://github.com/kushalpatel71/is373-group-content-system/pull/7) and [PR #8](https://github.com/kushalpatel71/is373-group-content-system/pull/8): administrative intake/validation, citation checks, CSRF handling and regression tests. The article links the detailed backend report and retests. It credits Kushal with frontend/integration/deployment and Amman with database/revision/retrieval. It distinguishes my closed unmerged verification PR #10 from its patches preserved in merged PR #12. Public guide #8 audit records ssp344 approval/publication and Kushal authorship. Group checks are dated existing results, not newly rerun or attributed to me as personal execution.

**Checked.** Formatting/lint, 107 application tests and 18 contracts passed. The current route test includes `/portfolio/career`. Local full-check browser startup failed from macOS MachPort permissions and is recorded; Ubuntu/Windows CI and hosted browser observations are recorded separately in final evidence. No failed/omitted browser test is presented as passed.

**Peer review and gap.** Kushal's reported navigation confusion led to project-named links, retained from Review 4. No actual Individual Review 4 peer-review GitHub issue was found; historical lesson issues are not substitutes. His role/skill/evidence retry is pending. Actual group issue #11 and backend review records are linked as related group evidence. Private group links cannot be inspected anonymously; public guide/audit are linked and professor GitHub access remains unverified.

## 2. Individual RAG app + technical research

**Built and why.** Retained Oxigraph graph retrieval with seven curated, evidence-backed relationships and TF-IDF fallback, SQLite paragraph/provenance storage and browser FLAN-T5-small generation. PostgreSQL is the source topic, not the individual app's database. The article explains the tradeoff against the original vector approach: direct inspectable relationships and a small hosting footprint versus curation and limited paraphrase coverage. No vector benchmark or learned embeddings are claimed.

**Trace.** Permitted PostgreSQL 18 JSON snapshot → manifest and paragraph hash/locator → `pg18-json-f9c8cfba826f39e5` in SQLite and jsonb/supports/indexing in the evidence graph → selected-source retrieval → model input from the cited fact → model draft → [openable JSON Types citation](https://www.postgresql.org/docs/18/datatype-json.html#DATATYPE-JSON). Public import selects trusted published snapshots; repeats reuse IDs. The browser model is separate from the API's extractive answer.

**Changed and checked.** Preserved Review 4's import-first instruction and accessibility association. The fresh local evaluation runs both exact questions in an isolated temporary database; hosted checks record the release results. “Does jsonb support indexing?” returns a supported excerpt and JSON Types citation. “Does jsonb automatically encrypt credit card numbers?” returns insufficient evidence, no answer citations and no generation control. Topical JSON storage passages do not provide automatic-encryption, card-protection or key-management evidence. The app should disclose insufficient evidence from this selected corpus and request an appropriate source, without inferring an answer from a topic match. Current exact model output is recorded in final browser evidence.

**Limits and assistance.** Seven relationships over 15 paragraphs from three manuals, lexical coverage failures, model mistakes/device limits and unevidenced equivalent-corpus acceptance remain disclosed. Kushal's RAG before/retry and an Individual Review 4 peer issue remain missing. Codex implemented the individual app/final pages, inspected actual GitHub/group evidence and ran the checks; Shiv supplied scope, observations and existing contributions. No new student explanation or peer result was invented.

**Release.** Before this task the live service marker and source hashes identified Review 3 runtime `fe8d4e4`, not Review 4. Final runtime is `c356f14f6ad5b6d1e28af1e8166772b7a48c43bc`, deployed through the existing scoped Compose source-bundle workflow. Only `review` was recreated; other container IDs stayed unchanged. A check immediately during startup received HTTP 502; ready-service results are recorded separately. Runtime source matching and anonymous route/link results are in the final evidence directory. Earlier no-deployment statements describe the previous task. No Canvas submission was performed.


**Final verification, December 4.** [CI run 47404799536](https://github.com/ssp344/my-app-studio/actions/runs/47404799536) passed at deployed runtime c356f14: Ubuntu 107 application + 18 contract + 3 browser tests; Windows 105 application + 18 contract + 3 browser tests, with 2 documented POSIX-only skips. Formatting/lint passed. The local macOS browser startup failure remains recorded separately. The hosted model actually produced “jsonb support indexing”; its citation opened successfully. The encryption question refused with no answer citations or generation control. Anonymous checks confirmed five hosted routes and checked 52 links: 41 ordinary 200s, 10 disclosed private-group 404s and one disclosed historical-job error redirect. All 51 deployed bundle file hashes matched. [Actual final evidence](https://github.com/ssp344/my-app-studio/tree/review-4-improve/docs/final-products). No deployment blocker remains. Missing peer issue/retries and private-repository instructor access still require real evidence or action; none was inferred from automation.
