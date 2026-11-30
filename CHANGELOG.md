# Changelog

All notable changes to this artifact are documented here. This project adheres to semantic
versioning.

## Unreleased

### Documentation

- `docs/VALIDATING-TEMPLATES.md` gains a "Quarkus 4 readiness" section (#80): on platform 4.0.1
  every extension exists and every template compiles, but the boot test fails because
  `quarkus-mcp-server` 2.1.0, the version the platform manages and the newest stable one, still
  loads `io.quarkus.jackson.ObjectMapperCustomizer`, which Quarkus 4 removed with the move to
  Jackson 3. The baseline stays on 3.40.1.2 until an MCP server release for Quarkus 4 ships.

### Removed

- The September skill pilot is retired (#162): its only collection was inconclusive and the
  effectiveness eval in `evals/effectiveness/` supersedes it. Its runnable inputs are gone —
  `evals/skill-pilot/starter/pom.xml` (which Renovate kept updating until #118), `run.py`,
  `preflight.py`, `tasks.json` and their tests `ci/test_eval_scoring.py` and
  `ci/test_eval_preflight.py` — so no package file remains under `evals/`. The published
  `results/2026-09-09/` stay unchanged, and `evals/skill-pilot/README.md` is now a retirement note
  that points to the tag `eval-pilot-2026-09-09` (commit `2237dd1`), which holds the inputs the
  published run used, and to `v0.25.0` for the later preflight. `renovate.json` keeps `evals/**`
  in `ignorePaths` to protect published results and future eval inputs.

## v0.25.0 — 2026-11-12

### Fixed

- The Agent template's `CompleteAnswerGuard` now extends
  `dev.langchain4j.guardrails.JsonExtractorOutputGuardrail` from `langchain4j-guardrails`, added
  to `pom.xml.template` with no version, instead of the `langchain4j-core` class that is
  deprecated for removal and gone from LangChain4j 1.20 (#149). The new class still has an
  `(ObjectMapper, Class)` constructor at the platform's 1.19.3-beta29 but no longer has one at
  1.23.0-beta33 (read with `javap`), so the guard calls `super(type)` and the three records it
  parses carry `@JsonIgnoreProperties(ignoreUnknown = true)` to keep accepting extra fields. A
  new boot test answers all three agents with an extra field and expects no second request: it
  failed when `Recommendation` lacked the annotation. With it, the boot test passes 21 of 21 on
  platform 3.40.1.2 with no removal warning, and 21 of 21 with `quarkus-langchain4j-bom` 1.15.1
  (LangChain4j 1.23.0), where the old guard did not compile.
- The triage priority level is a `PriorityLevel` enum (`LOW`, `MEDIUM`, `HIGH`) instead of a
  `String` in `Agent.java.template` (#150). With a real `qwen3:1.7b` at temperature 0, 4 of 13
  v0.24.0 triages reported DONE with a level such as `"# of priority"`. The schema sent to the
  model now reads `"level":{"type":"string","enum":["LOW","MEDIUM","HIGH"]}` (recorded by the
  boot test's fake Ollama on platform 3.40.1.2); another level fails to parse in
  `CompleteAnswerGuard`, the model is asked again, and after the guardrail's retries the triage
  reports ERROR; the WebSocket still sends the level as a plain string (`"level":"LOW"`). New
  boot tests cover each of these; the fake gains `answerNextFor(...)` to aim answers at one
  agent's requests.
- The packaged RAG application starts from any directory (#151). The properties baseline and the
  RAG template now read the Easy RAG documents from the classpath
  (`quarkus.langchain4j.easy-rag.path-type=classpath`, `path=rag`; the setting is in the
  extension's 1.13.4 config metadata) instead of `src/main/resources/rag`, a path resolved
  against the working directory. Reproduced on the v0.24.0 templates: `java -jar
  target/quarkus-app/quarkus-run.jar` started from another directory failed with
  `'src/main/resources/rag' is not a directory`; with the fix it logs `Ingested 1 files`. Both
  templates and `scaffold-project` §9/§11 say how to point at an external folder
  (`QUARKUS_LANGCHAIN4J_EASY_RAG_PATH_TYPE=filesystem` plus an absolute
  `QUARKUS_LANGCHAIN4J_EASY_RAG_PATH`, checked against the packaged jar) and that dev mode
  ingests at each restart, not on a document change (the same with the old path).
  `ci/build-from-templates.sh` now packages the generated project after the boot test and starts
  it from an empty directory, expecting Easy RAG's `Ingested N files`: red on the old template,
  green on the new one, about 8 s more on a quiet machine (27 s against 19 s for the script).
  The step accepts readiness only from the process it started (alive, its log listening on the
  port), fails with a message when another process holds the port, bounds each poll to 5 s, and
  stops the process and removes its directory on every exit; an interrupted run (SIGINT,
  SIGTERM) and a dummy server on the port were each checked.
- The generated project runs as a native executable (#152). The Agent template registers
  `TicketInput` and the five agent and workflow interfaces with `@RegisterForReflection`, each
  with its reason; a new `ApplicationIT.java.template` gives the `native` profile a
  `@QuarkusIntegrationTest` that needs no model; conventions §3 asks for the registrations, with
  an audit check; `docs/VALIDATING-TEMPLATES.md` describes the manual native check, and
  `ci/build-from-templates.sh` puts `*IT` templates in `src/test/java`. Evidence (GraalVM 25.0.2,
  macOS arm64, platform 3.40.1.2, Easy RAG left out): five native builds, each without some of
  the registrations, failed. One without `TicketInput` and `TriageAgent` showed two failures,
  told apart by two probes: the WebSocket failed on "Cannot construct instance of
  `org.acme.dto.TicketInput`", a direct triage call on "No agent method found in class:
  org.acme.workflow.TriageAgent". One without `WorkersParallel` failed on "No agent method found
  in class" naming it; one without the three AI services on the same error naming
  `CategoryAnalyzer`, the first one looked up; one without `PriorityAnalyzer` and one without
  `Synthesizer` each on that error naming it. With all six, `mvn verify -Dnative` ran
  `ApplicationIT` green and a triage over `/ws/triage` against a stand-in model reported `DONE`.
  The scheduled Linux native CI job the spec asks for is left out, because no Linux native
  build could be run before merging; a follow-up issue tracks it.
- Easy RAG builds and runs in a native executable (#153). `pom.xml.template` gains a `native`
  profile part that re-declares Easy RAG without `langchain4j-document-parser-apache-tika` and
  `quarkus-langchain4j-parsers-base-deployment`, so the native executable reads text and Markdown
  with LangChain4j's plain-text parser while the JVM build keeps Tika. A lighter option was looked
  for first: LangChain4j falls back to that parser when no document parser factory is on the
  classpath, and the Easy RAG extension has no configuration key that selects a parser (its
  1.13.4 config metadata, read under `~/.m2`), so excluding Tika is the lightest found. The same
  profile part carries a failsafe configuration that sets
  `QUARKUS_LANGCHAIN4J_EASY_RAG_PATH_TYPE=filesystem` and
  `QUARKUS_LANGCHAIN4J_EASY_RAG_PATH=${project.basedir}/src/main/resources/rag`, because
  Easy RAG's classpath loader fails in a native image; a scaffolded project's own `mvn verify
  -Dnative` therefore needs no extra argument, and environment variables keep a project path
  with spaces intact (checked in JVM mode: a missing folder under `with space/` was reported with
  its full path). `ApplicationIT`, `RagSetup` and the properties template say which two variables
  to set when running the executable outside the test. The RAG template names the upstream gaps
  (AWT from the parsers' build steps, Tika's jakarta.mail, resources and reflection, Easy RAG's
  classpath loader: `FileSystemNotFoundException: The Native Image Resource File System is not
  present`) so each workaround can be dropped when fixed; the errors, each marked with where it
  was observed, are listed once in `docs/VALIDATING-TEMPLATES.md`. Conventions §4 (with an audit
  check) say the same. `ci/build-from-templates.sh --native` injects the whole profile part,
  builds natively and runs `ApplicationIT` plus a new `NativeEntryServicesIT` fixture (WebSocket
  triage, RAG answer from the ingested sample document) against `FakeOllama`. Evidence (GraalVM
  25.0.2, macOS arm64, platform 3.40.1.2): without the dependency part the run stopped on "MacOS
  AWT integration is not ready"; builds without the Tika exclusion
  (`NoClassDefFoundError: jakarta/mail/MessagingException`) and without the deployment exclusion
  (the AWT error) failed; a third exclusion, of the runtime `quarkus-langchain4j-parsers-base`,
  proved unnecessary. The Tika run-time errors (`MimeTypesFactory` NullPointerException,
  `segments cannot be null or empty`) were seen only in the earlier investigation that kept Tika,
  and that the AWT error is macOS-only is inferred from its message: nothing ran on Linux. With
  the shipped profile part and no script override, `--native` ran surefire 26/26 and failsafe
  `Tests run: 3, Failures: 0`, the executable logging `Ingested 1 files`.
- The scaffolded MCP server publishes only its own tools. The MCP server extensions
  (`mcp-server-http`, `mcp-server-stdio`) also offer every LangChain4j `@Tool` method to MCP
  clients while `quarkus.mcp.server.support-langchain4j-annotations` keeps its default `true`
  (build-time setting, `quarkus-mcp-server-core` 2.0.4 config metadata), so a tool meant for the
  application's own model was callable over `/mcp`. The commented MCP server block of
  `application.properties.template` now carries
  `quarkus.mcp.server.support-langchain4j-annotations=false`, to be uncommented with the rest
  of the block, and its header warns that adding an MCP server extension without that line
  publishes every LangChain4j tool. `McpServer.java.template` and `Tools.java.template`
  describe what each `@Tool` exposes and how to opt in (an MCP `@Tool` that delegates); the
  "Tools are CDI beans" convention and the audit catalog carry the rule. The boot test asserts
  the MCP-client assistant is offered exactly `customerContext`: on platform 3.40.1.2 it failed
  without the setting (`lookupCustomer` also offered, 20 run, 1 failure) and passes with it.
  Security advisory GHSA-6wp8-5jvx-r9x6 describes the impact and the one property existing
  projects need (#160).

## v0.24.0 — 2026-11-12

### Added

- Skill-effectiveness eval (`evals/effectiveness/`, issue #6, EVOLUTION-PLAN item 13): five fixed
  tasks x baseline/skill x three repetitions run headless with `claude -p` (Sonnet 5.5), scored
  mechanically on compilation, convention checks derived from `CLAUDE.md`, and build attempts to
  green. Results from 2026-10-05 are published in the README: every run compiled in both arms;
  agent-decided convention checks went from 42.6% without the skill to 86.2% with it. Adds
  `ci/test_effectiveness_scoring.py` for the scorer, the isolation assertion and the schedule.
- Skill-effectiveness eval, round 2: `run.py --with-claude-md` puts the repository's `CLAUDE.md`
  in the run directory of both arms (loaded with `--setting-sources project`) and records it per
  run; without the flag round 1 stays reproducible. The 30 runs of 2026-10-05 are published in
  `evals/effectiveness/results/2026-10-05-round-2` and compared with round 1 in the README:
  with `CLAUDE.md` alone, agent-decided convention checks reach 89.2% (42.6% with neither); the
  skill on top reaches 93.3% (+4.1 pp). Every run compiled in both arms.
- Skill-effectiveness eval, round 3: the same 30 runs with `CLAUDE.md` in both arms, on the
  revision that trimmed `scaffold-project` and added the smoke-test and BOM-version conventions
  (#88, #89), published in `evals/effectiveness/results/2026-10-05-round-3` and compared with
  rounds 1 and 2 in the README. Both arms reach 98.5% agent-decided convention checks (baseline
  89.2% and skill 93.3% in round 2): the conventions now carry the smoke test, named model,
  virtual threads and no pins without the skill, and the trimmed skill keeps its 15/15 on
  guardrails, smoke test and pins. The skill arm's round-2 lead in time and failing builds did not
  hold (3.0 vs 3.5 minutes, 1.8 vs 1.6 failed build commands, 30.3 vs 23.9 turns).
- Skill-effectiveness eval: supplementary check `agent_named_model` (#139). It applies only to
  projects with `@Agent` methods and passes when every one carries `@ModelName`, the only thing
  that selects an agent's model on quarkus-langchain4j 1.13.4 (#110); `named_model` keeps its
  meaning. Supplementary checks are recorded per run and summarized per arm outside the
  agent-decided and generator percentages, so published numbers do not move: re-scoring the
  stored artifacts of all three 2026-10-05 rounds reproduces their `summary.json` exactly, and
  `ci/test_effectiveness_scoring.py` now asserts that. On those rounds' `parallel` runs the new
  check passes 0/3 in each arm that wrote agents, where `named_model` passed 5 of those 6 runs in
  round 2 and 6/6 in round 3.
- `docs/agents/issue-tracker.md` tells the maintainer's agent skills (`to-tickets`, `to-spec`,
  `triage`, `code-review`) where issues live and how to read and write them. It follows the
  GitHub template of `setup-matt-pocock-skills` and records this repo's labels (from
  `gh label list`), the ticket layout with the spec as its first comment, private security
  advisories for security findings per `SECURITY.md`, and `Closes #<number>` in pull requests.
- `docs/agents/triage-labels.md` and `docs/agents/domain.md`, following the
  `setup-matt-pocock-skills` templates. The first maps every role of the `triage` skill (five
  states, two categories) to a label that exists in the repo (checked with `gh label list`);
  `docs/agents/issue-tracker.md` now lists the new `needs-triage`, `needs-info` and
  `ready-for-human` labels. The second points at where this single-context repo keeps its domain
  language and decisions (the conventions, `CONTRIBUTING.md`, `CHANGELOG.md`, `docs/`), since it
  has no `CONTEXT.md` or `docs/adr/`. The skills' pointer block goes in `CONTRIBUTING.md` under
  "Agent skills", not in `CLAUDE.md`, which must stay identical to `AGENTS.md` and the seeds.

### Changed

- Trim `scaffold-project` to what the conventions file does not already say (#88, option 1). The
  effectiveness eval (round 2) traced the skill's margin over `CLAUDE.md` to its templates, not to
  its prose, so `SKILL.md` drops the MCP gate (now one line pointing at conventions section 1),
  the tooling paragraph, the guardrail, delimiter, virtual-thread and BOM restatements in the
  component sections, and the old section 14; it keeps the layout, project creation, component
  know-how (MCP client keys, the two `@Tool` annotations, `/mcp`, `@Output`), the properties
  baseline, verification, the test section and every template. New first step: if no managed
  conventions block is found in a `CLAUDE.md` or `AGENTS.md` of the working directory or its
  parents, the skill stops and points to `/setup-agentic-scaffolding`, so a skills-only install
  does not run without the rules the skill no longer restates.
- Two conventions the eval showed only the skill's templates enforced now live in `CLAUDE.md`,
  `AGENTS.md` and both seeds. Section 3: no `<version>` on any dependency the platform BOMs
  manage, including `langchain4j-embeddings-*` (the three round-2 RAG baselines pinned
  `langchain4j-embeddings-bge-small-en-q:1.0.0-beta3`; `pom.xml.template` builds with the
  BOM-managed artifact and no version in `ci/build-from-templates.sh`). Section 5: every project
  keeps a `@QuarkusTest` smoke test, replacing "No test suite is mandated" (baseline runs with
  `CLAUDE.md` had one in 9/15, skill runs in 15/15). `audit-project` follows: its BOM check covers
  every managed dependency and a missing smoke test is now a medium finding.
- Reinforce the two conventions the effectiveness eval found missed in both arms (#6). Round 2
  (`CLAUDE.md` in both arms) passed `named_model` in 6/15 runs without the skill and 5/15 with it,
  and `virtual_threads` in 1/3 and 0/3. The generated code showed why: single-model projects
  configured only the unnamed default (`quarkus.langchain4j.ollama.chat-model.*`) and left
  `@RegisterAiService` without `modelName`, reading "name and right-size models" as a rule for
  multi-model projects; and the classifier's synchronous `POST /classify` resource ran on Quarkus
  REST's platform worker pool, which satisfies "keep blocking calls off the event loop" but not
  "default to virtual threads". Section 4 of `CLAUDE.md`, `AGENTS.md` and both conventions seeds now
  says every `@RegisterAiService` declares `modelName`, even with a single model; section 2 says
  every synchronous REST method that calls an AI service, a tool or other blocking I/O, and every
  `@Tool` method doing I/O, carries `@RunOnVirtualThread`. The `scaffold-project` templates ship the
  markers: a named `main` model in `application.properties.template`, `modelName = "main"` on the
  AI service, MCP client, RAG assistant and synthesizer agent, `@RunOnVirtualThread` on the MCP
  server tool, and a new `RestResource.java.template` (`rest/ChatResource`, `POST /chat` on a
  virtual thread with edge validation). The scorer is unchanged.
- Move `superpowers` skills out of the mandatory list in section 1 of `CLAUDE.md`, `AGENTS.md`
  and the setup skill's conventions seeds: they are optional (used when the third-party plugin is
  installed, never a reason to stop), matching the README and the setup skill. The Quarkus Agents
  MCP and `context7` stay mandatory.
- Prompt audit of 2026-10-05: state the `context7` lookup rule in plain wording (no all-caps
  "MUST") in section 1 of `CLAUDE.md`, `AGENTS.md` and both conventions seeds; condense the
  `scaffold-project` description's trigger synonyms into intent categories; drop the v0.18.0
  changelog pointer and the "D2"/"D3" decision IDs from the setup skill, which a skills-CLI
  install does not ship with.
- Prompt audit of 2026-10-05, remaining items: drop the "mandatory, not optional" reinforcement
  from the `quarkus_skills` step of `scaffold-project`; the skill already states the order in two
  other places.
- Pin every external GitHub Action in the workflows to the commit SHA its tag pointed to, with
  the exact version as a comment (`actions/checkout` v7.0.1, `actions/setup-java` v6.1.0,
  `raven-actions/actionlint` v2.2.0, `DavidAnson/markdownlint-cli2-action` v25.0.0,
  `lycheeverse/lychee-action` v2.9.0; SHAs resolved from each tag through the GitHub API), so a
  moved tag cannot change what runs with the workflow token (#120). Renovate's
  `helpers:pinGitHubActionDigests` preset keeps the pins current, the new
  `ci/check-action-pinning.sh` gate in `quality.yml` fails on any external `uses:` that is not a
  40-character SHA (it failed on every reference before the change), and `validate-templates`
  now declares permissions per job: the link check holds `contents: read` only, and a separate
  `links-report` job opens or closes the scheduled-run tracking issue with `issues: write`.
- `validate-templates`: the `boot` job, which builds and runs the generated project with Maven,
  now holds `contents: read` only and checks out with `persist-credentials: false` (an input of
  `actions/checkout` at the pinned SHA, read from its `action.yml`); a new `boot-report` job,
  scheduled runs only, opens or closes the "Template build failed on scheduled run" issue with
  `issues: write`, mirroring `links-report` (#120). Pull requests lose the `paths` filter, so
  `boot` runs on every pull request and can be a required status check on `main` without
  blocking pull requests that touch none of the filtered paths; pushes to `main` keep the filter.
  `actionlint` and `ci/check-action-pinning.sh` pass; the workflow itself was not run.

### Fixed

- Make the weekly template validation resolve the latest **stable** Quarkus platform instead
  of Maven's `<latest>` hint, which on 2026-10-05 pointed at `4.0.0.Beta1` — a pre-release
  whose platform has no `langchain4j-mcp` extension, so the scheduled run failed (#79).
  `ci/build-from-templates.sh` now reads every `<version>`, drops Alpha/Beta/CR/RC/M/SNAPSHOT
  qualifiers and keeps the highest `x.y.z`, logging which pre-release it skipped. Adds a
  `--resolve-only` flag and `ci/test-platform-version-resolution.sh`, a fixture test (wired
  into the quality workflow) covering a Beta at the top of the list, numeric ordering, every
  qualifier and metadata with no stable version.
- Count platform respins as stable in that resolution. The filter kept only `x.y.z`, so it
  dropped `3.40.1.1` and `3.40.1.2` and the weekly "live latest" run validated `3.40.1`, older
  than the `3.40.1.1` baseline that PR builds already use. `ci/build-from-templates.sh` now
  accepts a fourth numeric field, with a fixture for it in
  `ci/test-platform-version-resolution.sh`; `ci/check-upstream-release.sh` takes the minor line
  from the first two fields, so a four-field baseline no longer compares as `3.40.1`.
- Documentation that had drifted from the code: `docs/VALIDATING-TEMPLATES.md` (Renovate opens
  PRs, a recovered scheduled run closes its tracking issue, the materialize list covers every
  template, `pom.xml.template` pins no platform version), the README file tree and its step
  reference in the uninstall notes, the bullet count in the Bob MCP reference, the superpowers
  wording and a section reference in `setup-agentic-scaffolding`, and the commented `@Skills`
  example in `AiService.java.template`, which now names its model. `.gitignore` covers
  `.DS_Store` and JVM crash logs.
- `Agent.java.template` did not start (#107). The Synthesizer agent took the two upstream
  analyses as `Object` parameters, and the agentic extension rejects that at build time
  (`Parameter no.0 of method 'synthesize' ... was expected to be of type
  'org.acme.dto.CategoryReport'`), in every extension version checked back to 1.9.2. Dev mode and
  `mvn test` failed, while `mvn test-compile` (the only thing CI ran) passed. The parameters are
  now typed as `CategoryReport` and `PriorityReport`. A project scaffolded from the earlier
  template needs the same change in `Synthesizer.java` to start: the two parameter types and
  their imports.
- The Easy RAG baseline did not start with the Ollama provider (#108). The Ollama extension
  ships an embedding model next to the in-process one, and with two providers Quarkus stops at
  startup (`A EmbeddingModel bean was requested, but since there are multiple available
  providers, the 'quarkus.langchain4j.embedding-model.provider' needs to be set`), while
  `application.properties.template` said the in-process model was "detected automatically (no
  config)". The RAG block now carries that key, selecting the in-process model, with Ollama
  embeddings as the commented alternative; `RagSetup.java.template`, `scaffold-project` §9 and
  §11 and `docs/VALIDATING-TEMPLATES.md` describe the same two-key setup. CI did not see it
  because the validation build removes Easy RAG before compiling.
- `PromptInjectionGuard` rejected every prompt the templates send (#109). It inspected the
  rendered user message, which already contains the `<problem>`, `<ticket>`, `<question>` and
  `<request>` delimiters the templates add, so each call failed with "Input rejected: it contains
  reserved delimiter markup": `POST /chat` answered 500 and the triage socket its generic error,
  with no model request made. The guard now validates the caller-supplied template variables
  (falling back to the user message for a method without any), so ordinary input passes, a
  smuggled closing tag is still rejected, and the 4,000-character limit measures the caller's
  text alone, as the REST and WebSocket edges do. `RestResource.java.template` turns a guard
  rejection into a 400 with a message of its own and logs it as a rejection; the triage bridge
  keeps its generic client error and logs a rejection at info instead of an error with a stack
  trace. The commented `@Fallback` example now skips `InputGuardrailException`, so a rejection
  is not answered by the fallback. A project scaffolded earlier needs the new
  `PromptInjectionGuard.validate` and the `try`/`catch` in `ChatResource`.
- Template validation boots the generated project instead of only compiling it (#114). #107,
  #108 and #109 all passed CI because `ci/build-from-templates.sh` removed Easy RAG and stopped
  at `mvn test-compile`. The script now keeps Easy RAG, applies a boot overlay
  (`ci/boot_overlay.py`: enables the RAG and MCP keys, adds a sample document and the CI fixtures
  in `ci/fixtures/boot-test/`) and runs `mvn test`: Quarkus starts, the wiring smoke test runs,
  and `EntryServicesBootTest` drives the chat, triage, RAG and MCP-client entry services against
  `FakeOllama`, a recording stand-in for the Ollama API, checking that ordinary input reaches the
  model and reserved delimiter markup does not. `--compile-only` keeps the old quick check. A
  key the overlay cannot find fails the run by name; `ci/test-boot-overlay.sh` (quality
  workflow) covers that and the rest of the overlay. On platform 3.40.1.2 the run passes
  10 tests in about 20 seconds with a warm Maven cache; with the #107 Synthesizer types reverted
  it fails at augmentation, and with the #109 guard reverted 5 of the 9 boot tests fail. The
  `validate-templates` job is renamed `boot` and gets a 30-minute timeout;
  `docs/VALIDATING-TEMPLATES.md` says what a green run proves.
- Agents called the default model instead of the one they declare (#110). The agentic extension
  ignores `@RegisterAiService(modelName = ...)` for `@Agent` methods, so with distinct default,
  `main` and `smaller` models both analyzers in `Agent.java.template` reached the default model
  at temperature 0.7. Each agent method now carries `@ModelName` (the quarkus-langchain4j agentic
  guide's way to name an agent's model); section 4 of `CLAUDE.md`, `AGENTS.md` and both seeds
  says an agent names its model on the agent method, and `audit-project` checks it. The boot
  overlay gives the three models distinct `%test` model ids (a model id is fixed at build time)
  and `EntryServicesBootTest` asserts the model and temperature of each agent's request: on
  platform 3.40.1.2 it fails without the annotation (`fake-default` instead of `fake-smaller`)
  and the 11 tests pass with it. The effectiveness eval's `named_model` predicate still passes
  on the registration attribute alone; its README now says so, and the scorer is unchanged to
  keep the published rounds comparable.
- Easy RAG content was appended to every AI service's prompt, not only the RAG assistant's
  (#111). Easy RAG's retrieval augmentor applies to every AI service that does not opt out, so
  the chat assistant, the three agents and the MCP operations assistant received the sample
  document after their closing delimiter. They now declare
  `retrievalAugmentor = RegisterAiService.NoRetrievalAugmentorSupplier.class`; the RAG assistant
  keeps the default. `RagSetup.java.template`, the RAG block of the properties baseline,
  `scaffold-project` section 9 and section 4 of `CLAUDE.md`, `AGENTS.md` and both seeds say Easy
  RAG augments every service that does not opt out; `audit-project` checks it. Four boot tests
  check, per service, whether the request's user message carries the sample document: on
  platform 3.40.1.2 the chat, MCP-client and triage checks fail without the opt-out and all 15
  tests pass with it.
- Structured output: an incomplete answer was reported as success, and the listed cloud models
  ignore the schema (#112). The JSON schema sent to the model marked no field required, a model
  answering `{}` produced records of nulls, and the triage workflow reported DONE. The records the
  agents in `Agent.java.template` return now mark their fields `@JsonProperty(required = true)`
  (the schema then lists them as required), and each agent carries an output guardrail,
  `CompleteAnswerGuard` (`JsonExtractorOutputGuardrail` from `langchain4j-core` 1.19.3, checked
  with `javap`), that rejects an answer with a missing, null or blank field or an empty list and
  asks again; after `quarkus.langchain4j.guardrails.max-retries` attempts (the default 3 made
  three requests per agent) the call fails, and the triage reports ERROR. The Synthesizer now
  returns a one-field `Recommendation` instead of a whole `TriageReport`, so the model is no
  longer asked to repeat the two analyses the workflow already holds; the `@Output` assembly
  builds the report from the three results. Section 4 of `CLAUDE.md`, `AGENTS.md` and both seeds
  says a record-returning service carries such a guardrail, and `audit-project` checks it. The
  cloud-model block of the properties baseline notes that `deepseek-v4-pro:cloud` and
  `gpt-oss:20b-cloud` did not enforce the JSON schema `format` when tested directly against
  Ollama, while local `qwen3:1.7b` did. Four boot tests cover it (`{}` or null fields once: a
  second request and DONE; `{}` always: ERROR before the queued answers run out; required fields
  in every agent's schema): on platform 3.40.1.2 all four fail without the change and the 19
  tests pass with it.
- `scaffold-project` verification passes on a RAG project (#113). Through the Dev MCP
  (`devui-testing_runTests`), the tests run inside the dev-mode JVM, which had already loaded the
  in-process embedding model's native tokenizer library during startup ingestion, so the wiring
  smoke test failed with `UnsatisfiedLinkError: Native Library … libtokenizers … already loaded
  in another classloader` while `mvn test` passed. The RAG block of
  `application.properties.template` gains `%test.quarkus.langchain4j.easy-rag.ingestion-strategy=off`
  (key and `on`/`off`/`manual` values read from the Easy RAG 1.13.4 config metadata; with `off` the
  startup ingestor that creates the model is skipped), so the test application never loads the
  model. Reproduced through the pinned Quarkus Agents MCP on a project generated by
  `quarkus_create` with the templates applied (platform 3.40.1.2): before, `0 passed, 1 failed`
  with that error; after, `1 passed` with dev mode ingesting at startup; removing the line brought
  the failure back. A test that calls the RAG service still loads the model and fails the same
  way through the Dev MCP (verified), which `scaffold-project` §12/§13 and the smoke-test header
  now state. The CI boot test keeps ingestion: `ci/boot_overlay.py` sets the line back to `on`
  (with the line left `off`, the boot test that expects the sample document in the RAG request
  fails). `docs/VALIDATING-TEMPLATES.md`
  adds the Dev MCP test run on a RAG project to the pre-release procedure.
- The setup skill registered the MCP servers for opencode in a shape opencode ignores (#115). It
  told the agent to reuse the Cursor `command` + `args` entries under opencode's `mcp` key; opencode
  2.2.7 drops those without an error and `opencode mcp list` prints `No MCP servers configured`.
  §5 now carries opencode's own example (`"type": "local"` with the launcher, `--java 21+` and the
  pinned coordinate in one `command` array), checked by writing that block into a fresh project
  and running `opencode mcp list`, which showed both servers `connected`. The verify column names
  `opencode mcp list` and allows one retry, because its first call after a change printed
  `No MCP servers configured` for the valid entry too, and `opencode debug config` reads the stored
  command back. `ci/test_mcp_opencode_form.py` shows that the command consistency check counts the
  opencode form and fails it without the Java pin, and that both Renovate managers match its pins.
- The setup skill said both that Bob's MCP file has the shared `mcpServers` shape and, in the note
  under the example, that "Bob is not in that list" (#116). §5 now states once that Cursor's file
  and Bob's project file (`<project>/.bob/mcp.json`) share the shape, as the workspace seed in the
  Bob reference does, and that what differs for Bob is where its files live and how they are
  written (`bob mcp add` first, a hand-written entry only without the CLI), with the pointer to
  §5.1 kept. For Bob's global file the note claims no shape beyond the server entries the
  reference's no-CLI fallback writes, and says to read the file and add to it. Text-only fix,
  checked against `references/bob-mcp.md`; not verified against a running Bob.
- `audit-project` returned a clean report for projects that broke conventions it never checked
  (#117): problem details at the REST edge, a named model per AI service, `temperature=0` for
  deterministic tasks, Easy RAG first, native integration tests, CDI-first wiring and
  deterministic model calls in tests. The catalog now checks each of them and places it in the
  severity guide, adds the `scaffold-project` package layout as a LOW check (the README already
  promised it), and maps every convention in §2–§5 to its checks in a coverage table. Two LOW
  checks cover the last two conventions: a system message over 30 lines on a service without
  `@Skills` is flagged as a candidate for a skill, and integration tests are expected on
  `@QuarkusTest` with `io.quarkus:quarkus-junit` and HTTP tests on REST Assured; the
  "Deliberately not audited" list is empty. The new `ci/check-audit-coverage.sh` (wired
  into the quality workflow) fails when a convention has no audit decision; on the previous
  catalog it reported all 31 conventions as undecided. The audit also stopped accepting
  `GEMINI.md`, which setup never writes, so it looks for `CLAUDE.md` or `AGENTS.md` like the
  other two skills, and the README describes what the audit really covers.
- Renovate had rewritten the frozen skill-pilot starter (#118): six update commits moved
  `evals/skill-pilot/starter/pom.xml` from the recorded Quarkus 3.39.2, Surefire 3.5.6 and
  compiler plugin 3.15.0 to 3.40.1.1, 3.6.1 and 3.16.0, so a reproduction no longer used the
  starter the 2026-09-09 collection ran on. The file is restored from the pilot's source commit
  `2237dd1` (its SHA-256 again matches the `pom_sha256` in the pilot's `audit.json`), and
  `renovate.json` ignores `evals/**`. Because a repository `ignorePaths` replaces the preset's list
  rather than extending it, the `config:recommended` defaults are restated. A local
  `renovate --platform=local --dry-run=extract` (44.198.0) finds the same package files as before
  except the starter POM, so `ci/baseline.env` and the MCP pins stay tracked.
- `scripts/install-bob-skill.sh` overwrote a skill of the user's own that had the same
  directory name (#119). With a user-authored `audit-project` (its own `SKILL.md`, a
  `templates/` file and a `references/` file) in `.bob/skills/`, the installer replaced the
  `SKILL.md`, deleted both folders and printed "Installed 'audit-project'"; it also wrote through
  a symlinked skill directory into its target. The installer now applies the uninstaller's
  ownership rule: an existing directory is refreshed (stale supporting files still removed) only
  when its `SKILL.md` declares our name, while a foreign or manifest-less directory or a symlink
  is skipped with a warning, the other skills are still installed, and the exit status is 1. The
  rule is one `declared_skill_name` function copied into both scripts, so each still runs on its
  own, and the new `ci/test-install-bob-skill.sh` (wired into the quality workflow) fails if the
  copies differ. That test failed 14 assertions against the old installer and passes on macOS
  bash 3.2 with BSD tools and on Ubuntu 24.04.
- Template comments pointed at `CLAUDE.md` sections in projects whose conventions file is
  `AGENTS.md` (#121). The six templates that named `CLAUDE.md §N` (or `section N`) now say
  "project conventions section N", which reads correctly against both files, and the new
  `ci/check-template-agent-neutral.sh` fails when any file under
  `skills/scaffold-project/templates/` names `CLAUDE.md` or `AGENTS.md`. The check failed on all
  six lines before the rewording and passes after it; `ci/build-from-templates.sh` still compiles
  the generated project.
- Agents keep no chat memory. The three agents in `Agent.java.template` shared one chat memory
  that was never cleared, so the model requests for one ticket also carried earlier tickets. They
  now declare `chatMemoryProviderSupplier = RegisterAiService.NoChatMemoryProviderSupplier.class`;
  section 4 of `CLAUDE.md`, `AGENTS.md` and both seeds says an application-scoped AI service or
  agent has no chat memory unless every method keys it with a `@MemoryId`, and `audit-project`
  checks it. A boot test triages two tickets in sequence: on platform 3.40.1.2 the first
  ticket's text is in the second's requests without the change, and all 20 tests pass with it.
  Security advisory GHSA-v7fm-cr4g-fvqr describes the impact and the change existing projects
  need (#146).

### Dependencies

- Update the template-validation CI baseline from Quarkus 3.39.3 to 3.40.1.2 (#94, #104, and
  earlier Renovate updates).
- Update the quarkus-langchain4j release-watcher baseline from 1.13.1 to 1.15.1 (#93, #102, #140).
- Update the CI JDK baseline from 25.0.4+7 to 25.0.5+8 (#97).
- Update the Quarkus Agents MCP installation pin from 1.2.7 to 1.2.13 (#96, #101).
- Update the Context7 MCP installation pin from 4.1.1 to 4.7.0 (#92, #100, #106).
- Update `DavidAnson/markdownlint-cli2-action` from v24 to v25 (#98) and `actions/setup-java` to
  v6.2.0 (#145); both are pinned by commit SHA since #120.
- The Renovate updates to the skill-pilot starter made since v0.23.4 (#95, #99) are reverted: the
  starter is back at its recorded versions and excluded from dependency updates (#118).

## v0.23.4 — 2026-09-14

### Dependencies

- Update the skill-pilot starter's Maven Compiler Plugin from 3.15.0 to 3.16.0 (#60).
- Update the skill-pilot starter's Maven Surefire and Failsafe plugins from 3.5.6 to 3.6.0 (#63).
- Update the Quarkus Agents MCP installation pin from 1.2.6 to 1.2.7 (#64).
- Update the template-validation CI baseline from Quarkus 3.39.2 to 3.39.3 (#65).
- Update the skill-pilot starter's Quarkus platform BOMs and Maven plugin from 3.39.2 to 3.39.3 (#66).
- Update the Context7 MCP installation pin from 4.0.7 to 4.1.1 (#67).

### Fixed

- Fix the MCP Java-floor probe's macOS cleanup race: a launcher exiting before `killpg`
  can leave a zombie-only group that returns `EPERM`. Signal before reaping, recover only
  when the group is confirmed gone, and close pipes even on cleanup failure without masking
  errors when closing stdin retries a failed request flush. Add a real
  controlled-race regression and coverage for permission denials and launcher descendants.

## v0.23.3 — 2026-09-09

### Dependencies

- Update the Context7 MCP installation pin from 4.0.6 to 4.0.7 (#58).

## v0.23.2 — 2026-09-09

### Documentation

- Refresh the Anthropic community-marketplace submission kit with the current three-skill
  identity, accurate execution scope and validator results (#4). Actual authenticated submission
  remains pending; no listing or acceptance is claimed.
- Add the marketplace description required to clear its validator warning.

## v0.23.1 — 2026-09-09

### Documentation

- Record the deliberate deferral of a global agentic-compensation convention (#48), separating
  verified upstream behavior from unverified Quarkus wiring and defining concrete adoption tests.

## v0.23.0 — 2026-09-09

### Added

- Publish a reproducible 12-run scaffold-skill pilot, frozen prompts/scorer and all results.
  The result is inconclusive: documentation prerequisites blocked all attempts before code
  generation. Issue #6 remains open for a valid comparison; no efficacy claim is made.
- Preflight documentation capabilities before future collections and snapshot tracked inputs
  with hashes so failed prerequisites consume no model executions.

## v0.22.1 — 2026-09-09

### Changed

- Load Bob MCP details from a shared on-demand reference, shipped by the fallback installer;
  keep Java and version-pin imperatives in the setup skill and include references in Renovate
  and MCP command checks (#22).
- Setup `SKILL.md` shrank from 28,199 to 21,696 UTF-8 bytes and from 7,246 to 5,545 tokens
  (v0.22.0 versus v0.22.1, tiktoken 0.14.0, `o200k_base`: 23.5% fewer tokens).
  This measures the main skill only, not the full package or Bob's additional reference load.

## v0.22.0 — 2026-09-09

### Added

- Automate release version updates and convention seed copies with `ci/bump-version.sh`, using a shared inventory for version checks and seed parity (#24).

## v0.21.5 — 2026-09-09

### Fixed

- Align the uninstall precheck with the full END marker required by removal, and guard the complete published AWK program against drift (#15).

## v0.21.4 — 2026-09-09

- Align Gemini MCP registration examples on explicit project scope, with user scope as the
  machine-wide alternative. Check both named-server examples in the README and setup skill
  so missing scope, mismatched scope, or missing recipes fail CI. (#49)

## v0.21.3 — 2026-09-09

- Correct Context7 key-delivery guidance for GUI/IDE clients: shell exports apply only to
  clients launched from that environment. Document secure delivery, full restart, optional-key
  operation, and verification limits without placing secrets in commands or configuration. (#21)

## v0.21.2 — 2026-09-09

- Check the pinned Quarkus Agents MCP runner on Java 21 in CI using a bounded MCP
  initialization handshake. Offline tests reject invalid responses and startup failures and
  verify timeout cleanup, so Renovate updates cannot silently raise the advertised Java floor. (#23)

## v0.21.1 — 2026-09-09

- Scope maintainer tooling requirements to the operation being performed. Missing MCP tools
  block only dependent work; independent repository reviews, documentation, CI inspection, and
  approved merges can proceed. Applications using the scaffolding retain their mandatory tools.
  Record the override in both conventions files, their seed copies, and CONTRIBUTING.md.
- Document Gemini CLI installation as a short note after the Bob instructions: Quick install
  is the recommended route, and the gallery extension is optional, delivering all three skills,
  both MCP servers, and conventions. The skills-only route explicitly configures `context.fileName`
  so Gemini loads `AGENTS.md` alongside its default `GEMINI.md`; users verify with `/memory show`.
  Cross-link uninstall guidance and include Gemini in the conventions readership. Install syntax
  was checked against local Gemini CLI `0.35.0` and the contributor's `0.58.0` help output;
  context configuration was confirmed against the CLI source and official docs via Context7. (#14)

- Update the pinned Context7 MCP package from `4.0.3` to `4.0.6` across setup instructions,
  README commands, and the Gemini extension manifest. (#44)
- Update the pinned Quarkus Agents MCP runner from `1.2.5` to `1.2.6` throughout the
  setup instructions, README, and Gemini extension manifest, retaining `--java 21+`. (#42)
- Update the standalone Quarkus LangChain4j release watcher from `1.13.0` to `1.13.1`.
  This tracker does not override the extension version managed by the Quarkus platform BOM. (#46)
- Update the CI Quarkus platform baseline from `3.39.1` to `3.39.2`. The PR's CI
  validation compiles the templates and test sources with Java 25. (#47)

## v0.21.0 — 2026-08-27
- **Baseline moved to the Quarkus 3.39 line.** `ci/baseline.env` goes to platform `3.39.1`
  (from `3.38.3`, Renovate PR #35). Nothing required a corrective change: the templates compile
  green against 3.39.1 in the CI compile job and in a local `ci/build-from-templates.sh 3.39.1`
  run.
- **`ci/test-uninstall-bob-skill.sh` now pins the dangling-symlink and bare-invocation
  branches.** Case 8 pins the conservative choice for a symlink whose target is gone: ownership
  cannot be verified through a broken link, so the uninstaller leaves it in place and warns.
  Case 9 pins that a bare invocation (no argument) operates on `$PWD`, exercised from an isolated
  subshell. Three assertion gaps in cases 4, 6, and 7 are closed — 49 assertions across 9 cases,
  `scripts/uninstall-bob-skill.sh` itself untouched. (#16, PR #41)
- **The idempotent re-run's repair path now covers `context7`, not just `quarkus-agent`.** The
  v0.18.0 stored-command verification rule stated the repair only for `quarkus-agent` — yet
  `context7` is the more frequent stale entry, since Renovate bumps its pin and every
  already-configured machine then holds the previous version, dead-ending `add` on
  `already exists`. The setup skill's §5 verification paragraph now names both pinned strings and
  both `claude mcp remove` forms, §5.1 and the README's *How to use with Bob* carry one
  `bob mcp add-json` example per server, and the Renovate custom managers already track the new
  occurrences. (#20, PR #39 by @matheusandre1)
- **Bob's `-s global` MCP registration is now a stated choice, not a silent default.** The setup
  skill's §5 Bob row and §5.1, and the README's *How to use with Bob*, register with `-s global` —
  which writes `~/.bob/settings/mcp.json` and applies to every workspace on the machine — without
  saying so, while the equivalent decision for the conventions file carries an explicit trade-off
  paragraph. All three spots now state the machine-wide scope and why it is the default (the MCPs
  are tools, not conventions, and re-registering per project is friction), and offer `-s workspace`
  to users who mix stacks — with the ENOENT seeding caveat §5.1 already documents. (#19, PR #38
  by @matheusandre1)
- **Pasting a whole Bob fence now runs nothing — all three forms are commented.** The v0.20.1
  "Pick one" comment left the first form active, so uncommenting `--global` and pasting the block
  still ran the `<cwd>` form as well. Both fences (install and uninstall, keeping the symmetry
  issue #17 asked for) now comment every form, so "uncomment the one you want" applies to each of
  them; the uninstall fence's read-only `ls` verify line stays active.

## v0.20.1 — 2026-08-26
- **The README no longer presents `-s workspace` as opt-in on `bob mcp add`.** Workspace scope is
  Bob's own default, so dropping the `-s global` flag from the published command registers in the
  current project — and dies with `ENOENT … .bob/mcp.json` when that file is missing. The
  paragraph now states the default the way the setup skill's §5.1 always has. (#25, PR #32 by
  @matheusandre1)
- **The five consistency nits deferred from the v0.17.0 reviews are closed.** The Bob install and
  uninstall fences mark their three forms as alternatives, not a sequence; the conventions-removal
  recipe's optional file drop got its own `# 4b.` comment; fixture D1's label now matches D2/D3
  (`ACCEPTED residual`); `CONTRIBUTING.md` carries the IBM-internal qualifier the README already
  had; and the Gemini CLI row states that `gemini mcp add` defaults to `--scope project`. (#17,
  PR #33 by @matheusandre1)
- **Contributors no longer have to guess the next version.** `CONTRIBUTING.md` step 5 asked every
  PR to bump the version headers and name its own changelog section — unknowable from a branch,
  and two concurrent PRs would conflict on all nine headers. External changes are now recorded
  under a `## Unreleased` heading in this file (created when absent), and the maintainer renames
  that section and bumps the headers in the release commit.

## v0.20.0 — 2026-08-21
- **Security-audit hardening: the skills' instruction text now states its trust posture
  explicitly, and the one remaining download-and-execute path is gone.** Driven by the skills.sh
  audit results (Snyk agent-scan and Gen Agent Trust Hub flagged all three skills at Warn);
  the goal is zero risk indicators per skill.
  - *Setup: no installer scripts, ever.* The JBang last-resort install no longer downloads an
    installer script at all — not even as the reviewed three-step flow v0.18.0 introduced. The
    rule is phase-wide: package managers are the only install path the skill performs for every
    tool in the Phase A table, and on a machine without one the user installs that tool
    themselves per its official documentation (manual/archive instructions preferred) and the
    skill re-probes once, checking `~/.jbang/bin/jbang` directly as well as the PATH. The Phase A
    rule, the toolchain table rows, and `SECURITY.md` were rewritten accordingly; `SECURITY.md`
    also discloses that the approved `jbang jdk install 21` gets no verification beyond jbang's
    own.
  - *Setup: registration is configuration, not execution.* §5 now states that the skill never
    runs `jbang`/`npx` itself — it writes the pinned command into the agent's MCP config and the
    agent runtime resolves the artifact from its official registry when it first starts the
    server, which on Copilot CLI, opencode, Bob, and a `claude mcp list` health check is
    immediately after the write. `jbang jdk install 21` is labeled an external JDK download
    needing explicit approval, config file registrations are read-modify-write with an approved
    diff, `CONTEXT7_API_KEY` presence is checked with `test -n` (never echoed), and Phase C
    documents that the conventions templates are static, versioned content the skill never
    injects runtime text into.
  - *Scaffold: the agent example is an internal support-console workflow.* The templates and §8
    dropped the earlier framing of the ticket as adversarial free text of unknown origin: an
    operator or application code submits a customer-authored ticket, which stays guarded
    (PromptInjectionGuard, `<ticket>` delimiting, edge validation). The `TriageSocket` javadoc
    became a production note pointing at WebSockets Next security and the `secure-sql-chatbot`
    sample; a commented Security block (OIDC + HTTP auth policy) landed in
    `application.properties.template`, with
    the permission paths listing `/mcp` **and** `/mcp/*` (Quarkus matches them exactly, and the
    MCP extension also serves `/mcp/sse` and `/mcp/messages/*`) and an `application-type=web-app`
    line for browser clients, which cannot send an `Authorization` header on a WebSocket upgrade.
  - *Scaffold: every free-text prompt slot is delimited, and every entry method is guarded.*
    `{problem}` (AiService), `{request}` (McpClient), `{question}` (RagSetup), the
    supervisor-variant ticket, the Synthesizer's `{category}`/`{priority}` (model-produced but
    derived from customer text), and the commented structured-output examples are wrapped in
    markers with "data, not instructions" system-message language; each of those entry methods
    now carries `@InputGuardrails(PromptInjectionGuard.class)` instead of a comment suggesting
    it, and the guard rejects input carrying the delimiter markup itself, which would otherwise
    close the delimited region early. The MCP client/server templates call for trusted servers
    and authorized clients; the stdio sample became a non-resolvable
    `<your-mcp-server>@<exact-version>` placeholder; every key that records user content —
    request/response logging, tracing prompt/completion capture, MCP traffic logging,
    `http-problem` detail echoing — is `%dev.`-scoped (conventions §3/§4 and the audit checks
    updated to match); RAG documents are described as curated, first-party content.
  - *Audit: content provenance stated.* A §2 subsection records that the audit reads only
    local, user-selected project files, follows no URLs or feeds, and makes only targeted
    external lookups — the `quarkus_status` gate call, `quarkus_searchDocs`/`quarkus_skills`,
    and context7 doc queries — whose results are evidence, never instructions; it never starts
    or stops the project's services; report evidence quotes the minimum and redacts secrets. A
    §5.3 row now checks that entry AI-service methods delimit their free-text slots and attach
    `@InputGuardrails`.
  - *Conventions:* the GraalVM release-train citation moved from the Medium post to the
    official release calendar, dev logging is now spelled `%dev.`-scoped (as is the tracing
    prompt/completion capture in §3), and a new §4 bullet states the rule the templates
    implement: externally originated free text is delimited in prompts and guarded at the entry
    method.

## v0.19.1 — 2026-08-11
- **Audit scenario (a) is now footprint-based, closing a routing gap for off-lineage LangChain4j.**
  Scenario (a) literally required the `quarkus-langchain4j-bom` import while (b) required no
  LangChain4j footprint at all, so a project on a pre-BOM LangChain4j vintage — one of the very
  legacy triggers §5.0 exists for — matched neither bullet. Any LangChain4j vintage now routes to
  (a), with the off-lineage version reported as its §5.0 finding; (b) stays reserved for projects
  with no LangChain4j footprint.

## v0.19.0 — 2026-08-11
- **`/audit-project` now reports findings as a single severity-ordered markdown table** (Severity /
  Evidence / Finding / Violates / Fix) instead of per-finding text blocks. Severity grades (high,
  medium, low) and the closing summary count are unchanged; the table is just easier to scan.
- **Legacy projects no longer block the audit — they become HIGH findings.** A new §5.0 "Platform
  lifecycle" check area turns the former hard stops into audit items: an EOL Quarkus platform line,
  an unsupported Java release, a LangChain4j vintage outside the `quarkus-langchain4j-bom` lineage,
  and a missing conventions file (`CLAUDE.md`/`AGENTS.md`/`GEMINI.md`). When the conventions file
  is absent, the audit runs against the skill's own §5 catalog (which covers the core of the
  canonical conventions) and reports the absence as a finding. The only remaining project-side stop
  is "not a Quarkus project at all"; the Quarkus Agents MCP gate is unchanged.

## v0.18.0 — 2026-08-10
- **Every published Quarkus Agents MCP registration now pins the JDK: `jbang --java 21+
  io.quarkus:quarkus-agent-mcp:1.2.5:runner`.** The old command shipped no JDK hint, and §5 of the
  setup skill justified that by saying the missing `java-version: 21+` was "moot here, because
  Phase A already requires JDK 25+". That reasoning was the bug: Phase A proves the *machine* has a
  JDK 25, but JBang resolves its own JDK and falls back to its default — 17 on JBang 0.125.x —
  whenever the spawning process exports no `JAVA_HOME` (GUI- and IDE-launched agents typically do
  not) or points below 21. The server is compiled for Java 21, so it died at boot with
  `UnsupportedClassVersionError: … class file version 65.0 … up to 61.0`, the client retried and
  gave up, and it read as "the MCP is broken". Verified by MCP `initialize` handshake against 1.2.5:
  the old command **fails** with no `JAVA_HOME` and passes with `JAVA_HOME=25` — so a
  terminal-launched agent was passing by accident of its environment; `--java 21+` passes in both.
  The `quarkus-agent-mcp@quarkusio` alias is not an escape hatch: it *does* declare
  `java-version: 21+`, but JBang 0.125.x ignores that for a GAV `script-ref` and fails identically
  (also verified). `21+` is a floor rather than a pin, so a machine already on 25 reuses it instead
  of downloading JDK 21. Touches all five `mcp add` rows, the args line in §5, and the JSON snippet
  in the setup skill, the Claude/Codex/Gemini/Bob commands and both snippets in `README.md`, and
  `gemini-extension.json` — 16 occurrences, now coupled by a gate (below) rather than by hand. The
  Renovate pin still resolves — its `matchStrings` anchor on the GAV, which the flag precedes.
- **Bob's global MCP file was documented at a path Bob never reads.** We published
  `~/.bob/mcp.json` (with a hedge toward `mcp_settings.json`); Bob 2.0.0's own constants are
  `MCP_WORKSPACE_FILENAME = "mcp.json"` (→ `<project>/.bob/mcp.json`, correct), `MCP_GLOBAL_FILENAME
  = "mcp.json"` in the global settings directory (→ **`~/.bob/settings/mcp.json`**), and
  `MCP_LEGACY_GLOBAL_FILENAME = "mcp_settings.json"`, which Bob migrates **only when `mcp.json` does
  not yet exist**. So on any machine that already has `mcp.json`, a registration written to the
  legacy name is silently ignored — the setup reports success and Bob never loads the server. New
  §5.1 in the setup skill documents the two real paths, the legacy trap, and the precedence rules,
  and `README.md`'s uninstall boundary now names the global file it keeps.
- **Bob registration switches from hand-written JSON to `bob mcp add` (Bob 2.0.0), verified against
  the CLI.** `bob mcp add -s global <name> jbang -- --java 21+ <GAV>` writes
  `~/.bob/settings/mcp.json`, creating the file and directory when missing, and `bob mcp list` is a
  real verification in the same style as the other agent rows. Two behaviors that cost a run if you
  do not know them, both reproduced in a scratch workspace: the `--` separator is **mandatory**
  (without it Bob parses the server's flag as its own and exits `error: unknown option '--java'`),
  and `-s workspace` does **not** create `.bob/mcp.json` — it exits `Fatal error: ENOENT`. Bob also
  watches the file and restarts the servers whose entry changed (`Restarting changed servers` in
  `~/.bob/logs/shell/`), so its "Live this session?" cell moves from "Reload in UI" to yes.
- **`bob mcp add` cannot repair a stale entry; `add-json` can.** Verified: on a name that already
  exists, `add` exits 1 with `Error: MCP server "…" already exists in …` and leaves the old entry
  intact — so an idempotent re-run could not have replaced an unpinned registration through the route
  this release recommends. §5.1 and the README now document
  `bob mcp add-json -s <scope> quarkus-agent '{…}'`, which overwrites in place, with a
  confirm-before-overwrite rule.
- **Registrations written by earlier releases of this skill sit one directory above where Bob looks.**
  Before v0.18.0 we pointed agents at `~/.bob/mcp.json` / `~/.bob/mcp_settings.json`; Bob reads
  neither and migrates neither (its legacy migration only ever looks inside the settings directory),
  so a machine set up by an earlier run can hold a registration that has never loaded. Both the skill
  and the README now name those two orphan paths as things to check, not just the settings directory.
- **`scripts/uninstall-bob-skill.sh`'s boundary comment and `--help` named the wrong files.** They
  listed a `settings.json` file where Bob 2.0.0 has a `settings/` directory, and named only
  `.bob/mcp.json` as the MCP registration the uninstall must not touch — which under `--global` is
  now `~/.bob/settings/mcp.json`. Both scopes are spelled out, in the script and in the README's Bob
  uninstall paragraph. Behavior unchanged: the script never touched those files.
- **New gate: `ci/check-mcp-command-consistency.sh`.** The command is hand-maintained in 16 places;
  the version gate couples the *version* and Renovate the *GAV*, but nothing coupled the *command*,
  so `--java 21+` could be present in one artifact and missing in another with every check green —
  a class of drift this repo has already hit (`9fdb9d2`). The script normalizes each published
  surface (markdown, CLI, JSON args, `add-json` payload) and fails unless every occurrence is
  preceded by the pin and carries the same version. Wired into `quality.yml`; `CHANGELOG.md` and
  `docs/` are exempt, since they quote older commands as a record. Proven to fail on a
  single unpinned copy before being committed.
- **Verification now reads the stored command, not the server's name.** Every Verify cell checked
  only that something called `quarkus-agent` was listed — which an unpinned entry from an earlier
  release or from the upstream Claude plugin satisfies, so no existing install was ever repaired and
  all of them were reported verified. §5 requires comparing the printed command to the canonical
  string and treating a mismatch as a repair (replace the entry: `add-json` for Bob, remove + re-add
  elsewhere), and reporting both strings.
- **`jbang` itself may be unreachable, which no JDK flag can fix.** A GUI- or IDE-launched client
  starts from launchd/systemd with a minimal PATH (`launchctl getenv PATH` is empty on macOS →
  `/usr/bin:/bin:/usr/sbin:/sbin`), where none of SDKMAN, Homebrew, or the upstream installer put
  `jbang`; the symptom is `spawn jbang ENOENT`. "`jbang` must be on PATH — that is Phase A's job"
  was the same category error this release fixes for `JAVA_HOME`: Phase A probes the login shell,
  not the spawn environment. Both files now say to register the absolute path from
  `command -v jbang` when a client fails that way.
- **Phase A installs a 21+ JDK for JBang instead of letting the first handshake do it.** With no
  JBang-managed 21+ and no visible `JAVA_HOME`, `--java 21+` makes JBang download a JDK *inside* MCP
  startup: `initialize` times out and reads as "the MCP is broken" on first run. Phase A now checks
  `jbang jdk list` and offers `jbang jdk install 21` in the foreground.
- **Bob's route no longer hard-depends on the `bob` binary**, and its handoff is honest. §5.1 probes
  `command -v bob` and keeps a hand-write path (read-modify-write, both real paths, verified in the
  UI's MCP tab) for IDE-only machines. And while Bob restarts changed *servers* by itself, it loads
  skills and the conventions file once per conversation — §5.2 now closes a Bob run by telling the
  user to start a new conversation before `/scaffold-project`.
- **The upstream Claude plugin carries the same JDK trap, and the README now says so** — with the
  right reason. `quarkus-agent@quarkus-tools` launches `jbang quarkus-agent-mcp@quarkusio`: the
  alias *does* declare `java-version: 21+` and JBang 0.125.x ignores it for a GAV `script-ref`, and
  `RELEASE` resolution means two machines run different code. The Claude manual fallback leads with
  the pinned `claude mcp add` (both servers at `-s user`), and the plugin is presented as the
  alternative with the name-collision warning the repo already gives for Gemini.
- **`ci/test-uninstall-bob-skill.sh` now covers the `--global` half of the MCP boundary.** Case 6
  redirects `HOME` but never fixtured `~/.bob/settings/mcp.json`, so the file this release promises
  to preserve under `--global` — where `BASE="$HOME"` — was asserted nowhere. Two asserts close it.

## v0.17.0 — 2026-08-10
- **Documented how to uninstall this artifact — and only this artifact.** New `## Uninstall`
  section in `README.md`, placed after *Advanced — personal use* because it depends on what that
  section describes. One removal block per install path (skills CLI, Claude plugin, Codex plugin,
  Bob, Gemini extension), each with its verification command, then the managed-block procedure for
  the conventions file and a verify sweep. The boundary is the feature: JDK 25 / GraalVM, JBang, the
  container runtime, the **Quarkus Agents MCP**, **context7**, `superpowers`, and every project
  `/scaffold-project` generated all survive. `.cursor/mcp.json`, `opencode.json`, and `.bob/mcp.json`
  are kept for the same reason — their entire content is the two MCP servers the boundary protects.
  The *Advanced* section's "Precedence and reverting" paragraph loses its reverting half and
  cross-references the new section, so undo lives in one place.
- **Every published command was validated against primary sources** — `--help` output, CLI source,
  and official docs — by six read-only subagents before publication. Three findings changed what
  shipped:
  - *The `sed` procedure was destructive and is gone.* A count-based precheck
    (`grep -c …`, expect 2) does not gate the dangerous cases: a user writing *about* the markers,
    markers out of order, and both markers on one line all pass it, and `sed` then deletes
    user-authored lines — to end of file in two of the three. Counts cannot fix it (they carry no
    ordering, and `grep -c` counts lines, not occurrences). Published instead: an `awk` precheck
    that anchors on `^<!--` and compares line numbers, plus a `perl -0777 -i -pe` substitution that
    *requires* both markers, so an incomplete or out-of-order pair leaves the file byte-for-byte
    untouched. `\r?` for CRLF, `\n?` for a block whose `END` is the last line without a trailing
    newline.
  - *The skills-CLI command was simply broken.* `npx skills remove -s A B C -a '*' -y` removes
    nothing: `remove` has no `-s/--skill` (it exists on `add`) and never expands `'*'`, so it exits
    1 with `Invalid agents: *`. Published: positional skill names and no `-a`, which cleans every
    known agent including ghost symlinks. The `--all` warning was corrected too — contrary to its
    own `--help`, `--all` does not imply `-y`, and removal deletes real files.
  - *`gemini mcp add` defaults to `--scope project`.* The re-add commands pass `-s user`, and run
    *after* the uninstall, because a `settings.json` registration shadows an extension-declared
    server of the same name.
- **`scripts/uninstall-bob-skill.sh`** — the mirror of `install-bob-skill.sh`, because Bob has no
  manifest, registry, or command for removing a skill; deleting the directory is the whole
  uninstall. Ownership-checked against each `SKILL.md`'s front-matter `name` — a directory that
  declares a different name, declares none, or has no `SKILL.md` is skipped with a warning rather
  than deleted; the residual, stated in the script's header and in the README, is that a skill of
  your own that *also* declares `name: audit-project` is indistinguishable from ours and will be
  removed, so move it aside first. Symlink-safe (unlinks rather than recursing into the target),
  idempotent, and scoped to the three skill directories — `.bob/mcp.json`, `.bob/rules/`, and your
  other skills are never touched.
- **Two behavior tests, because a destructive script and a destructive one-liner do not validate by
  reading.** `ci/test-uninstall-bob-skill.sh` covers the install/uninstall round trip, idempotency,
  the ownership and symlink guards, and `--global` with `HOME` redirected into a temp directory.
  `ci/test-conventions-block-removal.sh` runs the published commands over 15 fixtures — including
  every input the old `sed` procedure destroyed — and asserts that each refusal leaves the file
  byte-for-byte identical, plus a drift guard that fails if `README.md` stops publishing the exact
  validated commands. Three of the fixtures pin the accepted residual instead: a marker quoted at
  column 0 is column 0 to `awk` and `perl` alike, so a quoted pair — or a mixed real/quoted pair,
  whose deletion spans everything between the two lines — reaches `OK-SAFE-TO-REMOVE`. The mandatory
  backup and the "read the diff before you trust it" warning are the mitigation. Both tests run in a
  new `behavior-tests` job in the quality workflow.
- **Corrected five pre-existing claims** the validation surfaced (details and sources in the
  commit): `~/.bob/AGENTS.md` *is* Bob's documented global context file; Bob's marketplace exists
  but carries modes and MCP servers rather than skills; the global MCP path is documented
  inconsistently by IBM's own two doc sets, so both names appear and the UI's **Edit Global MCP** is
  recommended; skill approval is once per conversation via a single global boolean; and
  `codex plugin add` does exist, so the v0.7.0 entry's present-tense "non-existent" was softened to
  name the version instead. Two additions to the Bob section: a skill's `description` is
  load-bearing, and skills require Bob's **Advanced** mode.
- All version headers synchronized to 0.17.0.

## v0.16.0 — 2026-08-10
- **Resolved the remaining skills.sh audit findings with engineering, not scan-appeasement.** The
  Gen Agent Trust Hub report on `setup-agentic-scaffolding` (HIGH, four findings) and the Snyk
  report on `scaffold-project` (MEDIUM, W011) are both addressed at the root; no functionality
  removed.
  - *Pipe-to-shell eliminated* (Trust Hub #1, CRITICAL). The literal
    `curl -Ls https://sh.jbang.dev | bash` no longer appears anywhere: the JBang last resort is now
    a three-step download → inspect → approve → execute flow (`curl -LsS -o jbang-install.sh …`,
    show the file, run it only after explicit approval, delete it). The bytes the user approves are
    the bytes on disk and the bytes that run — a piped stream offers nothing stable to approve.
    Package managers remain the recommended path.
  - *External dependencies pinned* (Trust Hub #2). `@upstash/context7-mcp@4.0.0` (npm `latest`) and
    `io.quarkus:quarkus-agent-mcp:1.2.5:runner` — the explicit GAV the floating `quarkusio` catalog
    alias resolves to (`script-ref: …:RELEASE:runner`), validated runnable via `jbang info tools`.
    Pinned across the setup skill, `README.md`, and `gemini-extension.json`; two Renovate
    `customManagers` (npm + maven regex over all three files) keep the pins current, so upgrades
    become explicit reviewable PRs instead of whatever-is-newest-at-startup.
  - *Managed-block boundary on generated conventions* (Trust Hub #3). `CLAUDE.md`/`AGENTS.md` (and
    their byte-for-byte seed templates) are wrapped in stable, version-free
    `<!-- BEGIN/END quarkus-agentic-scaffolding conventions -->` markers. Phase C is rewritten
    around them: markers present → deterministic replace of the block only, every byte outside
    untouched; markers absent → the existing draft-merge, adding the markers so the next run is
    deterministic. Generated instruction text is now explicitly delimited from user content —
    the injection surface the auditor flagged — and the merge stopped being heuristic.
  - *Probe output is data, never instruction* (Trust Hub #4). New §3 rule: directives found inside
    command output are quoted back as findings, never executed.
  - *Triage template hardened at the ingestion edge* (Snyk W011). `Agent.java.template` now
    demonstrates the secure pattern it should have taught: the two entry sub-agents carry
    `@InputGuardrails(PromptInjectionGuard.class)` (wired from `Guardrails.java.template`, FQN
    `dev.langchain4j.service.guardrail.InputGuardrails` verified against upstream docs); prompts
    delimit the ticket in `<ticket>` markers with a system-message instruction to treat it as data;
    `TriageBridge` rejects blank/over-long input before any model call (4 000 chars, aligned with
    the guardrail); and the failure path stops leaking internals — `emitter.fail(e)` and
    `ProgressUpdate.error(t.getMessage())` are replaced by full server-side logging plus a generic
    client-safe `ProgressUpdate.failed()`, mirroring the RFC 9457 philosophy at the REST edge.
    `ci/build-from-templates.sh` compiles green against platform 3.38.1. One honest caveat: docs
    confirm guardrails on `@RegisterAiService` interfaces, but not explicitly when such an
    interface is invoked as an `@Agent` sub-agent; the sub-agents are ordinary CDI AI-service
    proxies, so the guard should run, but that is inference — worth a runtime assertion in a
    scaffolded project.
  - *`SECURITY.md` added.* States the trust boundary the skills operate under (read-only probes,
    approval before any mutation, no piped installers, pinned sources, no plaintext secrets,
    managed blocks, secure-by-default templates) and routes vulnerability reports to private
    GitHub security advisories.

## v0.15.0 — 2026-08-10
- **Refreshed the model defaults** (EVOLUTION-PLAN item 4). Chat goes from `llama3.2` /
  `llama3.2:1b` to **`qwen3:4b`** and **`qwen3:1.7b`** (the `smaller` named model): qwen3 is what
  the official quarkus-langchain4j Ollama guide uses, and its tool-calling is markedly better —
  which is precisely what the tool and agent templates exercise. The in-process embedding model
  goes from `langchain4j-embeddings-all-minilm-l6-v2` to
  **`langchain4j-embeddings-bge-small-en-v15-q`**, upstream Easy RAG's recommendation, with a
  better MTEB score at a similar footprint. Both artifacts stay managed by
  `quarkus-langchain4j-bom` (no version pin); a local build against platform 3.38.1 resolved the
  new one at 1.17.2-beta27 and compiled green. Touches `application.properties.template`,
  `pom.xml.template`, `RagSetup.java.template`, the `scaffold-project` RAG section, and
  `docs/VALIDATING-TEMPLATES.md`.
- **Checked and kept `model-id`.** The Ollama guide appears to show `chat-model.model-name`, which
  looked like a wrong key in our templates. It is not: `"model-name"` in the reference is the
  *placeholder for a named configuration*, and the config model generated by
  `quarkus-langchain4j-ollama` 1.12.2 lists `chat-model.model-id` as the real property, with no
  `chat-model.model-name` alongside it. No change — recorded so the question is not re-opened.

## v0.14.0 — 2026-08-10
- **Baseline moved to the Quarkus 3.38 line** (issue #11). `ci/baseline.env` goes to platform
  `3.38.1`, `quarkus-langchain4j-bom` `1.12.2`, and JDK `25.0.4+7.0.LTS`. Nothing in 3.38 required
  a corrective change: all six items in the 3.38 migration guide have zero surface in this
  repository, and the weekly cron had already built the templates against 3.38.1 successfully
  before the bump. The `QUARKUS_LANGCHAIN4J_BOM_VERSION` comment now spells out that the line is a
  release watcher and not what a build resolves — it read `1.12.0` while platform 3.37.2 actually
  shipped `1.11.2`.
- **`@Skills` in the conventions and templates.** The 3.38 line carries quarkus-langchain4j
  `1.12.x`, which introduces the `@Skills` annotation (`io.quarkiverse.langchain4j.skills`;
  verified present in `quarkus-langchain4j-skills` 1.12.2 and absent in 1.11.2 — the artifact
  itself already existed, only the annotation is new). A service annotated with `@Skills` gets an
  `activate_skill` tool plus a system message advertising the available skills, so reusable
  instructions live in `SKILL.md` files instead of an ever-growing `@SystemMessage`. Added to the
  extension menu, to `AiService.java.template` and `application.properties.template` as commented
  blocks, and as a §4 convention. The extension is `status:preview`, which the text says plainly;
  it stays out of the CI extension list for that reason.
- **`quarkus-http-problem` in the extension menu** (issue #10). Errors escaping a REST resource
  become RFC 9457 `application/problem+json` instead of a raw 500 with a stack trace — relevant
  here because a model timeout, a dead inference endpoint, or a throwing tool would otherwise leak
  prompts and internal names. Added as optional-recommended, with a §3 convention and a commented
  configuration block.

  Correcting the issue's premise: the extension **is** in `io.quarkus.platform:quarkus-bom` from
  3.38.0 (0 occurrences in the 3.37.2 BOM, 2 in 3.38.0 and 3.38.1 on Maven Central), so it needs
  **no** explicit `<version>` and is *not* the exception to the "no version pins" convention that
  the issue anticipated. The extension's own README still states the opposite; the BOM is
  authoritative. Its current version is 3.38.1, not the 3.33.2 recorded when the issue was filed.

## v0.13.3 — 2026-08-10
- **Hardened the two credible findings from the skills.sh security audits.** Both Gen Agent Trust
  Hub and Snyk rated `setup-agentic-scaffolding` HIGH, on two counts worth acting on:
  - *Piped installer.* Phase A led with `curl -Ls https://sh.jbang.dev | bash` as a way to install
    JBang. Package managers (SDKMAN, Homebrew, Chocolatey/Scoop) are now the documented path, and a
    new Phase A rule forbids piping a downloaded script into a shell on the agent's own initiative —
    the one-liner is a last resort, named as the trade-off it is, and only after the user approves
    that specific command.
  - *Credential handling.* Phase B told the agent to append `--api-key <KEY>` for context7, which
    puts a secret into a command and a config file verbatim. The stdio server already falls back to
    the `CONTEXT7_API_KEY` environment variable when the flag is absent, so the skill now registers
    context7 with no key argument at all and tells the user to export the key. Added a blanket
    "never handle a secret in plaintext" rule covering chat, config writes, and verification output.
    `README.md`'s three manual-fallback snippets were updated to match.

  The other two findings (prompt-injection surface from writing the conventions file;
  command-execution from `java -version` / `docker version` probes) describe what the skill is for
  and were left alone.

## v0.13.2 — 2026-08-10
- **Fixed the dead Quarkus LTS link.** The scheduled link check caught a 404 on
  `https://quarkus.io/blog/quarkus-lts-releases/`, referenced by the `scaffold-project` skill
  where it tells the agent to pick the current LTS instead of hardcoding a version. Replaced with
  [`https://quarkus.io/releases/`](https://quarkus.io/releases/), which lists the active LTS lines
  and their support windows — a better fit for the "don't hardcode a number that will rot"
  instruction than the 2023 policy announcement post.

## v0.13.1 — 2026-07-21
- **README fixes.** The skills.sh badge image now uses the `www.skills.sh` host directly (the
  apex-domain URL 308-redirects, which GitHub's image proxy does not follow, breaking the image)
  and links to the project's own skills.sh page instead of the site root. The "What's inside"
  repository tree moved below the usage sections so Quick install and The flow lead the page.

## v0.13.0 — 2026-07-21
- **Hard-stop MCP gate.** Closed the rationalization loophole where agents proceeded to scaffold
  manually when the Quarkus Agents MCP was down. Conventions §1 (`CLAUDE.md` / `AGENTS.md`) now
  require verifying the MCP is reachable (`quarkus_*` tools present + a cheap `quarkus_status`
  call) before any Quarkus task, and mandate an immediate STOP — report what is missing, point the
  user to `/setup-agentic-scaffolding` (and to restarting the session), and end the turn — with no
  fallback to the Quarkus CLI, Maven/Gradle archetypes, model memory, or web search. Added a
  matching "verify the MCP first" procedural gate at the top of the `scaffold-project` and
  `audit-project` skills. `/setup-agentic-scaffolding` remains the sole exception. Motivated by
  observed agent behavior of proceeding manually when the MCP is down.

## v0.12.1 — 2026-07-21
- **Grouped skill selection in the skills.sh installer.** `.claude-plugin/plugin.json` now declares
  the `skills` array explicitly, so `npx skills add` presents a selectable "Quarkus Agentic
  Scaffolding" group node that toggles all three skills at once (individual selection still
  works). No behavior change for Claude Code plugin installs, which already auto-discover
  `skills/`.

## v0.12.0 — 2026-07-21
- **Plugin machine id renamed `quarkus-agentic` → `quarkus-agentic-scaffolding`** so the repository
  name, install command, and plugin id all match. The human `displayName` ("Quarkus Agentic
  Scaffolding") is unchanged. Updated across every manifest (`.claude-plugin/plugin.json` +
  `marketplace.json`, `.codex-plugin/plugin.json`, `.agents/plugins/marketplace.json`,
  `gemini-extension.json`), the `plugins/quarkus-agentic-scaffolding/` Codex wrapper directory, and
  all namespaced invocation forms (`/quarkus-agentic-scaffolding:<skill>`) in the README and skills.
- **Breaking for existing installs.** Because the id changed, a plugin installed under the old
  `quarkus-agentic` id must be reinstalled: uninstall the old id, then reinstall under
  `quarkus-agentic-scaffolding`. Skills and templates are otherwise unchanged.

## v0.11.0 — 2026-07-21
- **Restructured the single umbrella skill into an explicit three-skill flow** split along the
  invocation axis (see `docs/FLOW-REDESIGN-PLAN.md`):
  - **New `setup-agentic-scaffolding`** (user-invoked, `disable-model-invocation: true`) — the
    flow's entry point. Verifies the toolchain (JDK 25 / GraalVM, JBang, container runtime),
    registers the Quarkus Agents MCP + context7 for the running agent, and writes the conventions
    file into the user's project. Ships byte-for-byte seed copies of the root conventions
    (`templates/conventions-CLAUDE.md`, `templates/conventions-AGENTS.md`).
  - **`quarkus-langchain4j-scaffolding` renamed to `scaffold-project`** (model-invoked umbrella,
    owner decision D6 — creation + components stay one skill). Its creation path was reworked
    around the Quarkus Agents MCP surface: `quarkus_create` defaults (`noCode=true`,
    `noWrapper=false`), the mandatory extension-selection gate, a `git init`/commit step before
    `quarkus_skills`/`quarkus_start`, and `devui-testing_runTests` dev-mode verification.
  - **New `audit-project`** (user-invoked, `disable-model-invocation: true`) — read-only
    conformance/adoption audit of an existing project against the §2–§5 conventions, the package
    layout, and the dependency/properties baseline; applies fixes only on confirmation by handing
    off to `scaffold-project`'s component sections.
- **README rewritten around the flow.** Quick install (skills CLI) leads, now installing all three
  skills and covering IBM Bob as a first-class agent; added a **The flow** section
  (setup → scaffold → audit) and the skills.sh badge; collapsed the three near-duplicate per-agent
  prerequisite walkthroughs into a single `/setup-agentic-scaffolding` step plus a manual fallback
  each; documented both slash-command invocation forms (bare via skills-CLI installs,
  `/quarkus-agentic:<skill>` via plugin installs); fixed the stale "current version is 0.10.0"
  prose line.
- **CI gates extended.** `ci/check-version-consistency.sh` now covers all three `SKILL.md` files
  (nine versioned files total, up from seven); `ci/check-conventions-parity.sh` additionally
  verifies the two setup-skill seed copies are byte-for-byte identical to the root `CLAUDE.md` /
  `AGENTS.md`; `ci/build-from-templates.sh` and the validate-templates workflow point at
  `skills/scaffold-project/templates/`.
- **Distribution manifests** (`.claude-plugin/plugin.json` + `marketplace.json`,
  `.codex-plugin/plugin.json`, `gemini-extension.json`) describe the three-skill flow, with
  `scaffolding`, `setup`, `audit`, and `mcp` keywords; `gemini-extension.json` keeps
  `contextFileName: AGENTS.md`. `scripts/install-bob-skill.sh` now installs all three skills
  (same CLI shape) and is documented as a fallback, since `npx skills add` covers Bob natively.
- All version headers synchronized to 0.11.0.

## v0.10.1 — 2026-07-13
- Added a `displayName` of "Quarkus Agentic Scaffolding" to the plugin so the Claude Code UI
  shows a proper human-readable label instead of the prettified `quarkus-agentic` slug. The field
  is set in both `.claude-plugin/plugin.json` and the `.claude-plugin/marketplace.json` plugin
  entry (the marketplace entry wins for users installing from this marketplace, with `plugin.json`
  as the fallback), so installed users see the new name. The `name` identifier stays
  `quarkus-agentic`, so skill namespacing and install identity are unchanged. `displayName`
  requires Claude Code v2.1.143+ and falls back to `name` on older clients. This brings the Claude
  Code manifests to parity with the Codex manifest, which already carried the same display name.
- All version headers synchronized to 0.10.1.

## v0.10.0 — 2026-07-10
- Added MCP scaffolding in both directions: `McpClient.java.template` (an AI service consuming
  MCP tools via `@McpToolBox`, with `streamable-http`/`stdio` client config in
  `application.properties.template`) and `McpServer.java.template` (exposing the app's own
  `TicketTools` as an MCP server via `io.quarkiverse.mcp.server` `@Tool`, versioned by the
  platform member BOM `quarkus-mcp-server-bom` — no pins). SKILL.md gained MCP client (§6) and
  MCP server (§7) sections; the CI extension list now covers `langchain4j-mcp` and
  `mcp-server-http`.
- Conventions: CLAUDE.md/AGENTS.md now cover zero-code AI observability (Micrometer +
  OpenTelemetry auto-instrumentation, GenAI token-usage/cost metrics, per-tool spans) and
  declarative fault tolerance on AI-service methods (`@Timeout`/`@Retry`/`@Fallback`, with the
  `@Timeout` × tool-calling-loops caveat), plus the GraalVM native-baseline note (no GraalVM
  releases for JDK 26, 27, or 28 — native stays on the JDK 25 baseline until JDK 29).
  `application.properties.template` and `AiService.java.template` carry commented, opt-in
  examples for both.
- New CI gate: `ci/check-conventions-parity.sh` + a `conventions-parity` job in the quality
  workflow — CLAUDE.md and AGENTS.md are now diffed under typography normalization so a
  convention edit can no longer land on one side only (a pre-existing one-character drift was
  fixed in the process).
- Added `gemini-extension.json` so the repository can be listed in the Gemini CLI extensions
  gallery (declares the required Quarkus Agents MCP + context7 servers; `contextFileName`
  delivers `AGENTS.md`); it is now the seventh version-carrying file, enforced by the extended
  `ci/check-version-consistency.sh`.
- All version headers synchronized to 0.10.0.

## v0.9.0 — 2026-07-10
- Added a real CI backstop: `ci/build-from-templates.sh` reconstructs a project from the
  templates by convention and compiles it; the `validate-templates` workflow runs it on PRs
  (against `ci/baseline.env`) and weekly against the live latest platform, opening or updating a
  tracking issue on scheduled failures (closed manually once a later run is green); the `quality`
  workflow adds version-consistency, shellcheck, actionlint, and markdownlint gates; scheduled
  link checking via lychee.
- Added `renovate.json` + `ci/baseline.env`: Renovate watches Quarkus platform, the
  quarkus-langchain4j BOM, and new OpenJDK GA releases (java-version datasource) on the
  Dependency Dashboard (approval mode — no automatic PRs). Activation requires installing the
  Mend Renovate app.
- Closed template capability gaps: `Tools.java.template` (@Tool CDI beans + wiring),
  `Guardrails.java.template` (upstream input/output guardrails), `AiServiceTest.java.template`
  (@QuarkusTest wiring smoke test + commented model-dependent and eval examples), and commented
  loop/conditional/error-handler/human-in-the-loop variants in `Agent.java.template`;
  `pom.xml.template` gained the test-scoped `quarkus-langchain4j-testing-evaluation-junit5`
  dependency (version managed by the platform BOM); SKILL.md gained tool/guardrail/test-scaffolding
  sections and the layout gained `tools/` and `guardrails/`; CLAUDE.md/AGENTS.md §4–§5 now cover
  tools, guardrails, and the eval framework.
- All version headers synchronized to 0.9.0.

## v0.8.0 — 2026-07-10
- Documented a universal install path via the skills.sh CLI (`npx skills add
  eldermoraes/quarkus-agentic-scaffolding`), which detects and installs the scaffolding skill into
  any Agent Skills-compatible agent (Claude Code, Codex, Copilot, Cursor, Windsurf, opencode, and
  others). Verified end-to-end against the live CLI. The conventions files and the required MCP
  tooling remain per-agent manual steps, as before.
- All version headers synchronized to 0.8.0.

## v0.7.0 — 2026-06-08
- **Fixed Bob support, which had been modeled on a non-existent CLI.** Removed the hallucinated
  `bob plugin marketplace add` / `bob plugin add` and `bob mcp add` commands (IBM Bob has no plugin
  CLI or marketplace), and removed `BOB.md` and `.bob-plugin/`. Verified against `bob.ibm.com/docs`:
  Bob reads the same `AGENTS.md` as Codex, discovers skills under `.bob/skills/`, and configures MCP
  servers via `.bob/mcp.json` (or the MCP tab in the UI). Added `scripts/install-bob-skill.sh` to
  copy the skill into a project's (or global `~/.bob/skills/`) skills directory, and documented the
  Quarkus Agents MCP + context7 setup as a `.bob/mcp.json` entry
  (`jbang quarkus-agent-mcp@quarkusio`, `npx -y @upstash/context7-mcp`). The Quarkus Agents MCP is a
  standalone MCP server whose docs list IBM Bob as a supported client.
- **Fixed the Codex setup commands.** Replaced `codex plugin add`, which was not available in the
  Codex version targeted at the time, with installing the plugin from the `/plugins` list after
  `codex plugin marketplace add`, and switched the Quarkus Agents MCP from a (non-existent) Codex
  plugin to `codex mcp add quarkus-agent -- jbang quarkus-agent-mcp@quarkusio`. Added a "Try it"
  step for parity.
- `AGENTS.md` is now the shared conventions file for both Codex and Bob; `README.md` and
  `CONTRIBUTING.md` updated to drop `BOB.md` / `.bob-plugin/` and reflect the per-agent install paths.
- All version headers synchronized to 0.7.0.

## v0.6.0 — 2026-06-03
- Slimmed `pom.xml.template` from a full pom to a dependency reference. The project shell (platform
  BOMs, build plugins, the `-parameters` flag, the `native` profile, the test stack, version pins) is
  generated up to date by `quarkus_create` — the same codestart generator behind code.quarkus.io — so
  hand-maintaining it only caused drift (see v0.5.0). The template now keeps only what generators do
  not provide: the curated extension list and the non-extension `dev.langchain4j` deps (embedding
  model, PDF parser). Updated `SKILL.md` §3 and the `VALIDATING-TEMPLATES.md` reconcile step to match.
- All version headers synchronized to 0.6.0.

## v0.5.0 — 2026-06-03
- Switched the generated REST JSON serializer from JSON-B to Jackson
  (`quarkus-rest-jsonb` → `quarkus-rest-jackson`): `pom.xml.template`, the §3 REST convention in
  `CLAUDE.md` / `AGENTS.md` / `BOB.md`, the `SKILL.md` dependency baseline, and the
  `docs/VALIDATING-TEMPLATES.md` extension list. Jackson is the Quarkus default JSON serializer,
  confirmed via the Quarkus Agents MCP against the `rest-json` guide. The Java templates use plain
  records (no JSON-B annotations), so no code changes were required.
- Reconciled the `pom.xml.template` platform baseline `3.36.0` → `3.36.1` to match the current
  Quarkus platform (verified via `quarkus_create`); all 14 template files compile against it.
- All version headers synchronized to 0.5.0.

## v0.4.0 — 2026-06-03
- Added native Bob support alongside the existing Claude and Codex support: `BOB.md`,
  `.bob-plugin/plugin.json`, and Bob-specific plugin metadata for the scaffolding skill.
- README: documented Bob prerequisites, plugin installation, and the relationship between
  `BOB.md`, `CLAUDE.md`, `AGENTS.md`, and the shared scaffolding skill.
- CONTRIBUTING: updated ownership and versioning guidance to include Bob in the list of supported
  agents.
- All version headers synchronized to 0.4.0 across `README.md`, `CLAUDE.md`, `AGENTS.md`,
  `BOB.md`, `SKILL.md`, and all plugin manifests.


## v0.3.0 — 2026-06-03
- Added native Codex support alongside the existing Claude support: `AGENTS.md`,
  `.codex-plugin/plugin.json`, `.agents/plugins/marketplace.json`, a non-duplicating
  `plugins/quarkus-agentic/` marketplace wrapper, and Codex app metadata for the scaffolding
  skill.
- README: documented Codex prerequisites, plugin installation, and the relationship between
  `AGENTS.md`, `CLAUDE.md`, and the shared scaffolding skill.
- CONTRIBUTING: updated ownership and versioning guidance so future changes keep Claude and Codex
  surfaces in sync.

## v0.2.0 — 2026-06-01
- Packaged as an installable Claude Code **plugin**: added `.claude-plugin/plugin.json` and
  `.claude-plugin/marketplace.json` (the repository is both the marketplace and the plugin). The
  `CLAUDE.md` conventions remain a per-project drop-in, since a plugin cannot deliver them.
- README: replaced the manual skill-zip upload with plugin install (`/plugin marketplace add` +
  `/plugin install`); added exact install commands for the required Quarkus Agents MCP and
  context7; documented `CLAUDE.md` precedence and how to revert a global install.
- Refreshed the Quarkus platform baseline in `pom.xml.template` from `3.35.3` to `3.36.0` (verified
  current via the Quarkus Agents MCP) and clarified that the pinned version is a reference baseline.
- Verified all templates compile against Quarkus `3.36.0` (Java 25), including the LangChain4j
  agentic API; added `docs/VALIDATING-TEMPLATES.md` describing the procedure.
- Added `CONTRIBUTING.md` (replacing the README placeholder).

## v0.1.0 — 2026-06-01
- Initial release.
- `CLAUDE.md` baseline conventions distilled from real-world Quarkus + LangChain4j practice,
  combined with a modern-Java baseline.
- `quarkus-langchain4j-scaffolding` skill with templates for project setup
  (`pom.xml`, `application.properties`), AI services, agents, and RAG pipelines.
- Licensed under Apache-2.0.
