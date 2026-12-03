![](https://github.com/TheJambo/awesome-testing/blob/master/AwesomeTesting.jpg?raw=true)

# Awesome Testing with stars

> A curated list of testing software, extensions and resources

## Foreword

This is intended to be a curation of resources for the new among the software testing community. It is not tailored to a specific area (Usability/Performance) or role (Automation/Management). The idea is that you could hand this list to a CS graduate and it would greatly improve their testing skills, efficiency and overall breadth of knowledge. Note that this is for all areas of software testing after the code in question is written (no unit tests/static analysis!).

Finally, I'm sure everyone who reads this list has one thing they want to add. Please read the [How to Contribute](https://github.com/TheJambo/awesome-testing/blob/master/CONTRIBUTING.md) page and add to the list. :)

## Contents

* [Software](#software)
* [Books](#books)
* [Training](#training-includes-developer-training-for-automation-testers)
* [Blogs](#blogs)
* [Newsletters](#newsletters)
* [Suggested Awesome Lists](#suggested-awesome-lists)
* [QA & Testing Road Map](#qa-and-testing-road-map)
* [Others](#others)
* [Contributing](#contributing)
* [Code of Conduct](#code-of-conduct)
* [License](#license)

## Software

### API Testing

* [Bruno](https://github.com/usebruno/bruno) ⭐ 48,709 | 🐛 2,009 | 🌐 JavaScript | 📅 2026-12-02 - Open-source API client for exploring and testing APIs.
* [Keploy](https://github.com/keploy/keploy) ⭐ 20,069 | 🐛 831 | 🌐 Go | 📅 2026-12-03 - API Testing Platform that automatically generates unit test cases along with dependency mocks.
* [RestQA](https://github.com/restqa/restqa) ⭐ 93 | 🐛 18 | 🌐 JavaScript | 📅 2024-09-13 - REST API testing framework based on Gherkin.
* [SolidPing](https://github.com/fclairamb/solidping) ⭐ 75 | 🐛 5 | 🌐 Go | 📅 2026-12-02 - Open-source (AGPL-3.0) uptime and API monitoring with a free hosted tier. Runs HTTP, gRPC, WebSocket and custom JS checks on a schedule and alerts when an endpoint fails.
* [Swagger Coverage Tool](https://github.com/Nikita-Filonov/swagger-coverage-tool) ⭐ 27 | 🐛 0 | 🌐 HTML | 📅 2026-09-26 - The Swagger Coverage Tool is designed to measure API test coverage based on Swagger documentation. It provides automated tracking and reporting of test coverage for APIs, helping ensure that your endpoints and services are well-tested.
* [SpecTest](https://github.com/justiceo/spectest) ⭐ 21 | 🐛 4 | 🌐 TypeScript | 📅 2026-11-12 - Truly declarative API testing framework in Js, or plain JSON.
* [postman2pytest](https://github.com/golikovichev/postman2pytest) ⭐ 20 | 🐛 2 | 🌐 Python | 📅 2026-11-30 - Convert a Postman Collection v2.1 JSON file into a ready-to-run pytest test suite.
* [Webhook Debugger](https://github.com/brancogao/webhook-debugger) ⭐ 17 | 🐛 1 | 🌐 JavaScript | 📅 2026-02-17 - Open-source, self-hosted webhook inspector with signature verification support.
* [Tests Coverage Tool](https://github.com/Nikita-Filonov/tests-coverage-tool) ⭐ 11 | 🐛 1 | 🌐 HTML | 📅 2026-11-09 - Ultimate tool to measure gRPC service coverage from tests.
* [Bifurc](https://github.com/HarshalKudale/bifurc) ⭐ 10 | 🐛 7 | 🌐 Rust | 📅 2026-12-01 - Local-first API client, mock server and traffic proxy for macOS, Windows and Linux, with a CLI for CI.
* [Openhook](https://github.com/openhook-dev/openhook-inbox) ⭐ 6 | 🐛 0 | 🌐 Python | 📅 2026-11-07 - Open-source webhook inbox for capturing callbacks and inspecting request headers and bodies through a browser, REST API, or MCP.
* [API Spector](https://api-spector.dev) - Open-source API clien, mock server and contract testing tool. Zero telemetry.
* [API Status Check](https://apistatuscheck.com) - Real-time status monitoring dashboard for 188+ third-party APIs (OpenAI, Stripe, AWS, GitHub, etc.) with response time tracking and free alert tiers.
* [Polarity](https://www.polarity.so) - The First AI QA Engineer that does full E2E, API, UI testing. Understands your entire codebase and ensures all relevant tests are conducted with our long running agent setup.
* [BitDive](https://bitdive.io/) - Zero-code API testing platform for Java/Kotlin. Captures deep runtime context (HTTP, SQL, methods), auto-generates mocks from real traffic, and enables Live Context Replay for E2E testing and debugging.
* [CORS Tester](https://cors-error.dev/cors-tester/) - A tool for developers and API testers to check if an API is CORS-enabled for a given domain and identify gaps.
* [HttpMaster](https://www.httpmaster.net) - Professional software tool for HTTP testing and debugging.
* [Webhook Debugger & Logger](https://apify.com/ar27111994/webhook-debugger-logger) - Enterprise-grade tool for testing, debugging, and logging incoming webhooks in real-time.
* [KushoAI](https://kusho.ai/) - AI-native platform for API contract testing, end-to-end testing, UI testing, and continuous security scanning, with self-healing tests that automatically adapt to code changes in CI/CD.
* [funapi](https://funapi.dev) - A free mock REST API service designed for practicing API testing, automation, and integration with realistic scenarios and endpoints.
* [BestJSON JSON Diff](https://bestjson.com/json-diff) - Free browser tool for comparing saved JSON API responses by structure, with explicit array-order and record-ID matching rules.
* [Kerno](https://kerno.io) - The AI Backend Runtime QA Engineer. Runs locally inside your coding agent's loop through MCP and tests each change against your running app and its real databases, queues and services.
* [OpenAPI Breaking Change Checker](https://martingruner.com/tools/openapi-breaking-change-checker) - Free browser tool that compares two Swagger 2.0 or OpenAPI 3.0/3.1 descriptions (JSON or YAML) and sorts each change into likely breaking, review-needed or compatible; the files stay in the browser.

### Security Testing

* [Nuclei Scanner](https://github.com/projectdiscovery/nuclei) ⭐ 33,520 | 🐛 123 | 🌐 Go | 📅 2026-12-02 - nuclei is automated scanner for common vulnerability finding on site.
* [OWASP ZAP](https://github.com/zaproxy/zaproxy) ⭐ 16,351 | 🐛 890 | 🌐 Java | 📅 2026-12-02 - Intercepting proxy for HTTP traffic manipulation, security scanning, and exploitation.
* [Darkmoon](https://github.com/ASCIT31/Dark-Moon) ⭐ 1,341 | 🐛 6 | 🌐 Python | 📅 2026-11-22 - Open-source (GPLv3) autonomous AI penetration-testing CLI with 50 specialist agents and 140+ offensive tools over MCP for DAST-style web and API security assessment.
* [VibeRaven](https://github.com/ohad6k/VibeRaven) ⭐ 65 | 🐛 20 | 🌐 TypeScript | 📅 2026-12-02 - Open-source CLI that checks Supabase migrations for missing RLS and grants, and replays two concurrent requests on a fresh PostgreSQL to reproduce a bug and confirm its fix.
* [appfuzz](https://github.com/StephanSchmidt/appfuzz) ⭐ 3 | 🐛 0 | 🌐 Rust | 📅 2026-11-19 - Fuzzes WebAssembly apps against a simulated backend and reports crashes, injection, n+1 queries and data leaks, with an exit code for CI.
* [BeEF](http://beefproject.com/) - Manipulate the browser by exploiting any XSS vulnerabilities you find.
* [BurpSuite](https://portswigger.net/burp/communitydownload) - Intercept API and Reply with changes in realtime with according api manipulations.

### AI & LLM Testing

* [promptfoo](https://github.com/promptfoo/promptfoo) ⭐ 27,940 | 🐛 1,135 | 🌐 TypeScript | 📅 2026-12-02 - Open-source framework for testing and red teaming LLM applications. Compare prompts, test RAG architectures, run multi-turn adversarial attacks, and catch security vulnerabilities with CI/CD integration.
* [100x Engineer Skill](https://github.com/DeadInternetStudios/100x-engineer-skill) ⭐ 3,629 | 🐛 0 | 🌐 JavaScript | 📅 2026-12-02 - Skill and CLI that makes a coding agent state formal properties before building, checks them, and records second-model review evidence before the work can be called done.
* [OrcaReplay](https://github.com/Continuum-AI-Corp/OrcaReplay) ⭐ 1,269 | 🐛 3 | 🌐 TypeScript | 📅 2026-10-01 - Records a coding-agent session below the harness, keeping the verbatim request and response bytes, then replays the same run offline with the network off or forks it from a checkpoint onto other models with a verify command deciding the verdict.
* [OrcaPromptVault](https://github.com/Continuum-AI-Corp/OrcaPromptVault) ⭐ 669 | 🐛 0 | 📅 2026-10-01 - Dated archive of the system prompts and tool-call schemas shipped AI agents send, so tests can be written against a product's real declared tool surface rather than a guess at it.
* [nika](https://github.com/supernovae-st/nika) ⭐ 101 | 🐛 36 | 🌐 Rust | 📅 2026-12-03 - Workflow engine for AI with testing built in: `nika test` pins a workflow's offline behavior as a golden snapshot (deterministic mock provider, zero keys) and replays it in CI; every run also leaves a hash-chained trace for post-hoc verification.
* [agentest](https://github.com/srpadmanabhuni/agentest) ⭐ 59 | 🐛 72 | 🌐 Python | 📅 2026-12-02 - Open-source CLI that runs 130 deterministic checks on recorded OpenTelemetry GenAI traces, A2A agent cards and MCP tool lists, offline and without an LLM judge, and exports JUnit or SARIF for CI.
* [voicetest](https://github.com/voicetestdev/voicetest) ⭐ 41 | 🐛 9 | 🌐 Python | 📅 2026-12-02 - Open-source test harness for voice AI agents supporting Retell, VAPI, LiveKit, and Bland with autonomous simulations and LLM-based evaluation.
* [Evaliphy](https://github.com/evaliphy/evaliphy) ⭐ 18 | 🐛 12 | 🌐 TypeScript | 📅 2026-05-07 - Test your AI system end-to-end with Evaliphy. It uses a Playwright-style testing approach and generates HTML reports.
* [EvalShift](https://github.com/evalshift/evalshift-cli) ⭐ 17 | 🐛 0 | 🌐 Python | 📅 2026-11-25 - Open-source CLI for regression testing LLM apps and agents before a model change: replays the same cases on two models and reports which outputs and tool calls regressed.
* [Apex verify](https://github.com/apex-engine-dev/apex-verify) ⭐ 5 | 🐛 8 | 🌐 JavaScript | 📅 2026-12-02 - Checks whether an AI coding agent's change does what was asked: a second model writes checks from the task without seeing the change, proves they fail on the old code, and gives a verdict with evidence. CLI and GitHub Action, Apache-2.0.
* [Bite](https://github.com/connabyss/bite) ⭐ 3 | 🐛 19 | 🌐 Python | 📅 2026-12-02 - Open-source CLI that checks whether recent "fixed" commits are really guarded by tests: it takes each fix back out and runs the project's own tests to see if any fail. Free mode needs no API key.
* [crilio](https://github.com/mukundzha/crilio) ⭐ 2 | 🐛 0 | 🌐 Python | 📅 2026-08-31 - An open-source Python CLI that uses LLM-as-a-Judge to automate semantic regression testing for LLM prompts in CI/CD, blocking GitHub PRs that cause hallucinations or break formatting rules. Supports OpenAI, Anthropic, and local Ollama models.
* [aiexpect](https://github.com/dmsehgal/aiexpect) ⭐ 2 | 🐛 4 | 🌐 Python | 📅 2026-09-14 - Python assertions for non-deterministic AI text that drop into pytest. Semantic and rule checks work offline; optional LLM judge with your own model; produces a Trust Score and a single-file HTML report.
* [ScopeHaven](https://github.com/YusefSyed/scopehaven-oss) ⭐ 2 | 🐛 8 | 🌐 JavaScript | 📅 2026-11-05 - Runs an AI agent's tasks against a local copy of your app, as different users, and checks whether "done" matches what the app's records show. Node CLI and GitHub Action, Apache-2.0.
* [flight-recorder](https://github.com/xag/flight-recorder) ⭐ 1 | 🐛 7 | 🌐 Python | 📅 2026-11-08 - Record every nondeterministic input your code reads (LLM answers, HTTP, database, clock, randomness) as one JSONL tape per request, then replay the tape against the real code offline, bit for bit, with the first divergence named. Open format with Python, Node, .NET, Go, Java and PHP implementations.
* [fanout-check](https://github.com/sunxiuguo/fanout-check) ⭐ 1 | 🐛 2 | 🌐 Python | 📅 2026-11-29 - Offline Python library and CLI that checks observed concurrency, overlap, and launch timing in explicitly grouped tool or agent calls.
* [PlumbCheck](https://github.com/stepan4002/plumbcheck) ⭐ 1 | 🐛 6 | 🌐 JavaScript | 📅 2026-12-02 - Open-source unit tests for AI agents' tool calls: replays tool responses from fixtures, fails on forbidden or unapproved calls, adds prompt-injection variants, and reports as JUnit/HTML in CI (JS, Python, MCP, GitHub Action).
* [AgentSkeptic](https://github.com/jwekavanagh/agentskeptic) ⭐ 0 | 🐛 6 | 🌐 TypeScript | 📅 2026-08-03 - Verifies AI/agent workflows by checking database state after execution, comparing expected vs observed outcomes with read-only SQL.
* [geokit-cli](https://github.com/gstar-byte/geokit-cli) ⭐ 0 | 🐛 0 | 🌐 JavaScript | 📅 2026-09-08 - Open-source CLI for automated AI search engine readiness testing, `/llms.txt` validation, and crawler access audits.
* [llmdrill](https://github.com/hamarshehmhmd/llmdrill) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2026-11-03 - Open-source CLI that runs your app behind a local fake of the Anthropic and OpenAI APIs, injects outages (529/503 overloads, 429 with retry-after, hangs, cut streams) and grades its retries, backoff, timeouts and failover.
* [judge-check](https://github.com/dylanpulver/judge-check) ⭐ 0 | 🐛 0 | 🌐 JavaScript | 📅 2026-11-18 - Checks whether an LLM judge can tell good output from bad by mixing planted decoys and known-good answers into its real inputs, then reporting how often the decoys pass. Zero dependencies, with an offline demo.
* [QASkills.sh](https://qaskills.sh) - Open registry of 400+ QA and testing skills (Playwright, API, LLM evaluation, accessibility, performance) that AI coding agents install and follow via the qaskills CLI. Works with Claude Code, Cursor, and 30+ other agents.
* [evalship](https://evalship.com/) - GitHub App that finds flaws in your LLM evals, says on every pull request which evals a change broke and why, and finds prompt and model changes that win beyond chance.

### Service Virtualization

* [WireMock](https://github.com/wiremock/wiremock) ⭐ 7,447 | 🐛 512 | 🌐 Java | 📅 2026-12-01 - Open source HTTP mock engine written in Java. Embed in your test code, run as a standalone process, or deploy via Docker.

* [MockServer](https://github.com/mock-server/mockserver-monorepo) ⭐ 5,020 | 🐛 5 | 🌐 Java | 📅 2026-12-01 - Mocking, debugging proxy and chaos engineering tool for multiple protocols (HTTP, gRPC, GraphQL, LLM, MCP, Kafka, TCP and more); mock any dependency, record/replay and inspect traffic, verify requests, and inject faults. Docker, JAR, Helm, multi-language clients.

* [Buggregator](https://github.com/buggregator/server) ⭐ 1,085 | 🐛 1 | 🌐 Go | 📅 2026-12-01 - Local debugging server with a mock server (OpenAPI import), HTTP request capture and a fake SMTP server whose API waits for an email and extracts one-time codes.

* [fakecloud](https://github.com/faiscadev/fakecloud) ⭐ 802 | 🐛 27 | 🌐 Rust | 📅 2026-11-30 - Free, open-source local AWS cloud emulator for integration tests, with 23 services at 100% conformance and first-party test-assertion SDKs in 6 languages.

* [DeepfakeHTTP](https://github.com/xnbox/DeepfakeHTTP) ⭐ 523 | 🐛 8 | 🌐 Java | 📅 2022-08-05 - Web server using HTTP dumps as a response source for API simulation.

* [mockd](https://github.com/getmockd/mockd) ⭐ 157 | 🐛 12 | 🌐 Go | 📅 2026-09-17 - Open-source multi-protocol mock server supporting HTTP, gRPC, GraphQL, WebSocket, MQTT, and SOAP with chaos engineering and proxy recording.

* [MockForge](https://github.com/SaaSy-Solutions/mockforge) ⭐ 15 | 🐛 106 | 🌐 Rust | 📅 2026-12-02 - Open-source API mock server written in Rust for HTTP/OpenAPI, gRPC, GraphQL, WebSocket, Kafka, MQTT and AMQP, with data generation and latency/fault injection.

* [ChronoStack](https://github.com/Asmodeus14/ChronoStack) ⭐ 4 | 🐛 8 | 🌐 Rust | 📅 2026-11-27 - Open-source CLI that moves time forward across a Docker Compose stack (Postgres, Redis and your services together, no code changes) to test trials, renewals, scheduled jobs and outages in virtual time, with scenarios, seeded simulated users and JUnit reports.

* [ghostwire](https://github.com/nanmuyao-tools/ghostwire) ⭐ 3 | 🐛 0 | 🌐 Go | 📅 2026-10-31 - Open-source Linux tool that mocks ping, TCP connections, UDP errors and DNS per target address, with delay, jitter, loss and faults controllable live through an HTTP API; no proxy to point your program at, no root needed under `exec`.

* [atrezzo](https://github.com/zeta92/atrezzo) ⭐ 3 | 🐛 0 | 🌐 JavaScript | 📅 2026-11-28 - Claude Code plugin that serves API mocks as deterministic projections of one seeded data set and checks the rendered DOM against a YAML scenario.

* [OutageFence](https://github.com/jn6825rsr7-afk/outagefence) ⭐ 0 | 🐛 0 | 🌐 JavaScript | 📅 2026-10-21 - Local HTTP fault-injection CLI by Slanta Cause that checks synthetic sensitive data against declared destination rules, with positive controls and offline reports.

* [Beeceptor](https://beeceptor.com/) - Easy to use no-code mock servers for service virtualization. Rest, SOAP, GraphQL supported. Create an API mock server from OpenAPI Specification or Postman collection.

* [ApiNotes](https://apinotes.io/mock-server) - Drop your OpenAPI spec and get a fully functional mock API server instantly. Export to Bruno API client or test directly.

* [Twinbay](https://twinbay.ai) - Hosted, stateful twins of third-party APIs such as Shopify, Slack, Zendesk and QuickBooks for integration and AI agent tests. Each test run gets a private URL, and directives force states like rate limits or failed payments.

* [fieldtwin](https://nickgeorgeai.com/fieldtwin) - Open-source, local, stateful twins of the Jobber and QuickBooks Online APIs for integration and AI agent tests, with checkpoints, rewind, and faults on demand.

### Visual Testing

* [recheck-web](https://github.com/retest/recheck-web) ⭐ 267 | 🐛 30 | 🌐 HTML | 📅 2023-02-27 - Change comparison tool with Golden Masters and "unbreakable Selenium" tests.
* [Sherlo](https://github.com/sherlo-io/sherlo) ⭐ 84 | 🐛 4 | 🌐 TypeScript | 📅 2026-12-02 - Visual testing platform for React Native Storybook. Captures screenshots on iOS and Android simulators in the cloud and detects visual changes automatically.
* [GoodLooks](https://github.com/dashcamio/goodlooks) ⭐ 52 | 🐛 0 | 🌐 JavaScript | 📅 2025-01-09 - AI-powered visual validation for Playwright tests.
* [VisualCI](https://github.com/DocSpring/visualci) ⭐ 1 | 🐛 14 | 🌐 Rust | 📅 2026-12-03 - Visual and snapshot testing for PDFs, screenshots and data snapshots, reviewed by coding agents over MCP.
* [pdf-snapshot-testing](https://github.com/adilsoncruz/pdf-snapshot-testing) ⭐ 0 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-23 - Visual snapshot testing library for PDFs on the JVM (Kotlin & Java / JUnit 5).
* [cloneproof](https://github.com/pcjansen09-max/cloneproof) ⭐ 0 | 🐛 5 | 🌐 Python | 📅 2026-10-29 - Scores how closely a website clone matches the original (pixels, layout, style, scroll motion) with Playwright and lists the exact differences.
* [Fluxguard](https://fluxguard.com) - Screenshot pixel and DOM change comparisons.
* [Happo](https://happo.io) - Cross-browser screenshot and visual regression testing service, integrates with tools like Storybook, Playwright, and Cypress.
* [Image Diff](https://nutilz.com/image-diff) - Free, browser-based pixel diff tool for comparing two images and highlighting exactly what changed, with an adjustable sensitivity threshold. No upload, no sign-up.
* [Lastest](https://lastest.cloud) - Visual regression testing for Playwright with AI flake triage and baseline review.
* [TestingBot](https://testingbot.com) - Supports automated, manual, and visual testing.
* [wopee.io](https://wopee.io/) - Autonomous visual regression testing platform.
* [SmartUI by TestMu AI (formerly LambdaTest)](https://www.testmuai.com/visual-testing-tool/)- AI-Native Visual Testing Tool for Flawless UIs across browsers, apps, websites, and PDFs.
* [CurlShot](https://curlshot.com) - Screenshot API for capturing baseline and comparison images of web pages in CI as PNG, JPEG, WebP or PDF, with full-page and CSS-selector element capture, device presets and ad/cookie-banner blocking. Free plan available.

### UI & End-to-End Testing

* [Browser Use](https://github.com/browser-use/browser-use) ⭐ 122,602 | 🐛 594 | 🌐 Python | 📅 2026-12-02 - Open-source (MIT) Python AI agent that runs plain-English tasks in a real browser. Browser Use Cloud adds hosted stealth Chromium you can drive over CDP from Playwright, Puppeteer or Selenium, with session recordings and live view.
* [e2e](https://github.com/tester-army/e2e) ⭐ 14,617 | 🐛 148 | 🌐 TypeScript | 📅 2026-12-02 - Open-source end-to-end testing framework for web and mobile apps, combining natural-language agent actions with locators and assertions.
* [QA Wolf](https://github.com/qawolf/qawolf) ⭐ 3,457 | 🐛 21 | 🌐 TypeScript | 📅 2026-12-02 - Node.js library for creating browser tests faster.
* [tapflow](https://github.com/jo-duchan/tapflow) ⭐ 2,359 | 🐛 66 | 🌐 TypeScript | 📅 2026-12-02 - Self-hosted mobile QA tool that streams iOS simulators and Android emulators to the browser for team-wide testing without local setup.
* [Ferrum](https://github.com/rubycdp/ferrum) ⭐ 2,069 | 🐛 1 | 🌐 Ruby | 📅 2026-12-02 - Chrome automation via CDP with a high-level Ruby API.
* [Hercules](https://github.com/test-zeus-ai/testzeus-hercules) ⭐ 1,265 | 🐛 7 | 🌐 Python | 📅 2026-12-02 - Open-source end-to-end testing agent.
* [playwright-bdd](https://github.com/vitalets/playwright-bdd) ⭐ 841 | 🐛 39 | 🌐 TypeScript | 📅 2026-11-27 - BDD-style Playwright testing.
* [agent-qa](https://github.com/vostride/agent-qa) ⭐ 830 | 🐛 6 | 🌐 TypeScript | 📅 2026-12-02 - Self-improving QA agent for natural-language web and mobile tests, with execution memory and regression detection.
* [flutter-skill](https://github.com/ai-dashboad/flutter-skill) ⭐ 417 | 🐛 12 | 🌐 Dart | 📅 2026-09-01 - AI-powered E2E testing via MCP for Flutter, React Native, iOS, Android, Electron, Tauri, KMP, and .NET MAUI. Zero test code.
* [Device Hub Pro](https://github.com/gitemre/device-hub-pro) ⭐ 201 | 🐛 2 | 🌐 Swift | 📅 2026-10-22 - Free, open-source macOS app for manual testing on Android emulators, Android phones and iOS simulators side by side, with live mirroring, device controls (network, location, permissions, deep links, push), logs, screenshots and screen recordings.
* [assay](https://github.com/awss1i/assay) ⭐ 109 | 🐛 0 | 🌐 Python | 📅 2026-11-23 - Deterministic command-line QA tool that serves a local web page, drives every control it finds in Chromium through Playwright. No tests to write and no LLM, with a Python API, an HTML report, and a plugin for AI coding agent. MIT, Python.
* [Agentic Test Explorer](https://github.com/srbarrios/agentic-test-explorer) ⭐ 38 | 🐛 0 | 🌐 Python | 📅 2026-11-26 - Open-source (MIT) AI exploratory testing framework: LangGraph persona agents drive a real browser through a deterministic Playwright engine, and every bug found becomes a reproducible Playwright spec. Can generate test missions from a GitHub pull request.
* [vibe-testing](https://github.com/AishwaryShrivastav/vibe-testing) ⭐ 18 | 🐛 0 | 🌐 TypeScript | 📅 2026-11-27 - Open-source MCP server and CLI that scans web app routes and forms, runs browser checks with Playwright, and produces HTML QA reports.
* [GenClass](https://github.com/genclass-dev/GenClass) ⭐ 12 | 🐛 18 | 🌐 TypeScript | 📅 2026-12-01 - Open-source browser library that reports race conditions in a web app while they happen (stale responses written over newer data, duplicate submits, failure storms) with a small on-device model. Its local MCP server re-runs a page with responses delivered in different orders to find races and replays one order to prove a fix.
* [UI Coverage Tool](https://github.com/Nikita-Filonov/ui-coverage-scenario-tool) ⭐ 10 | 🐛 0 | 🌐 HTML | 📅 2026-09-27 - UI Coverage Tool is an innovative, no-overhead solution for tracking and visualizing UI test coverage — directly on your actual application, not static snapshots.
* [Waterfall AI Test](https://github.com/jiongfeng/waterfall-ai-test-platform) ⭐ 9 | 🐛 2 | 🌐 Python | 📅 2026-09-20 - Open-source visual workbench for Playwright Test Agents that turns requirements into editable plans and verified Playwright tests with human review, repair workflows, version history, and execution evidence.
* [sitelooper](https://github.com/restspace/sitelooper) ⭐ 5 | 🐛 0 | 🌐 TypeScript | 📅 2026-11-25 - Open-source (MIT) CLI that records a browser flow from plain-English steps with an LLM agent, then compiles it into a standalone Playwright spec that runs in CI with no model, and repairs the spec when the app changes.
* [qmax-mcp](https://github.com/Quality-Max/qmax-mcp) ⭐ 4 | 🐛 6 | 🌐 TypeScript | 📅 2026-11-23 - MCP server and CLI that gives coding agents independent QA evidence before they declare a web change done: scans a URL for console errors, broken links, accessibility issues, Core Web Vitals, SEO, security headers, and cookies/trackers, then generates and runs a deterministic Playwright repro behind a human-approval gate.
* [Chromium Builds](https://github.com/holtdroid/chromium-builds) ⭐ 3 | 🐛 0 | 🌐 HTML | 📅 2026-12-02 - Unofficial Chromium browser and Android WebView APKs for every milestone since 83, for x86\_64 emulators and arm64 devices, to test a web page or a WebView app on a specific browser version. Open source (MIT or Apache-2.0).
* [Selenia](https://github.com/penielny/selenia) ⭐ 3 | 🐛 0 | 🌐 Python | 📅 2026-11-26 - Open-source (MIT) Python library that finds Selenium elements from plain-English descriptions with a 24 MB model that runs on CPU. No LLM or API key; it raises an error instead of guessing when no element, or two elements, fit.
* [ai-wright](https://github.com/TestChimp/ai-wright) ⭐ 1 | 🐛 0 | 🌐 TypeScript | 📅 2026-10-14 - Open-source library that adds AI action, assertion, and data extraction steps to Playwright tests, using annotated screenshots and your own OpenAI, Gemini, or Claude API key.
* [Drengr Runner](https://github.com/SharminSirajudeen/drengr-runner) ⭐ 1 | 🐛 0 | 🌐 Swift | 📅 2026-10-16 - Drive an iOS simulator over HTTP from any language. A 479-line Swift XCTest target replacing WebDriverAgent on simulators. Apache-2.0.
* [mendwright](https://github.com/saadbuilt/mendwright) ⭐ 1 | 🐛 0 | 🌐 Python | 📅 2026-11-03 - Self-healing selectors for Playwright and Selenium in Python. Repairs a broken selector from a saved fingerprint of the element, asks a model only when that isn't enough, checks the repair on the live page and can write it back into your code.
* [Proxy QA Browser](https://github.com/UbaidBinWaris/proxy_browser) ⭐ 1 | 🐛 13 | 🌐 TypeScript | 📅 2026-11-26 - Free, open-source desktop app to test your own web forms by US location, emulated device and browser, with recorded scenarios, consent and accessibility checks, and a CI runner.
* [ShipShape](https://github.com/Shadysmetools/shipshape) ⭐ 0 | 🐛 6 | 🌐 Python | 📅 2026-11-17 - Open-source (MIT) Claude Code plugin that turns a plain-language goal into Playwright browser tests, runs each scenario twice to flag flaky results, and writes an offline HTML report with recorded video.
* [Polarity](https://www.polarity.so) - Full visual and desktop environments showcasing complete E2E testing for all UI/UX features. Generated you Playwright, Cypress, and other code for you as the test runs.
* [AnalyticsProof](https://analyticsproof.com) - Regression tests for analytics tracking: replays recorded website journeys and reports which step lost a dataLayer event or GA4 parameter. Has a free plan.
* [blastproof](https://blastproof.dev) - Open-source AI agent that runs plain-English e2e tests in a real browser. It reads the pull request diff, runs only the tests for the pages that changed and can block the merge on a score. Runs locally or in CI with your own LLM key.
* [BugBug](https://bugbug.io) - No-code test automation tool for web applications.
* [cloudf.one](https://www.cloudf.one) - Rent a real Samsung Android phone in Singapore on a Singtel or M1 SIM and use it from a browser tab, to check how an app behaves for Singapore users. Manual use only, no Appium or scripts.
* [Clousd](https://clousd.com) - Cloud Android phones (150+ device models, Android 12-17) for app testing in a browser tab, over ADB, or through a REST API and MCP server for AI-driven tests.
* [ContextQA MCP](https://mcp.contextqa.com/docs) - Hosted MCP server for creating and running end-to-end tests and investigating failures, with OAuth browser sign-in.
* [Courgette](https://courgette-testing.com) - Declarative BDD UI testing with Gherkin.
* [DevAssure](https://app.devassure.io) - Agentic testing for E2E web UI on real browsers. Agent can be added to GitHub Actions to test only the flows that have changed in a PR.
* [DeviceLab](https://devicelab.dev) - Private device lab infrastructure for mobile testing. Connect your own iOS/Android devices and run Appium, Maestro, or XCUITest remotely via WebRTC. Zero-trust architecture keeps test data on your network.
* [Drengr](https://drengr.dev) - Mobile tests written as plain-English tasks instead of selectors, driven by an agent on real Android devices and iOS simulators. Works where there is no accessibility tree — canvas, games, Flutter without semantics labels — by falling back to vision and coordinates. Runs locally or in CI; bring your own model key.
* [Hyperbrowser](https://hyperbrowser.ai) - Scalable headless browser testing with built-in session recording.
* [Kane CLI](https://www.testmuai.com/kane-cli/) - Natural-language browser testing from the terminal, locally or in CI, with export to Playwright and shareable run evidence.
* [Keploy](https://keploy.io) – Open-source AI-powered end-to-end testing tool for APIs and microservices that auto-generates test cases and mocks from real traffic.
* [Mockatoo](https://mockatoo.globalunderdog.com) - Free hosted mock OAuth provider for Google, GitHub, Microsoft, Apple and four other providers, so E2E tests in Playwright, Cypress or CI can sign in without real accounts, CAPTCHAs or app registration.
* [Momentic](https://momentic.ai) - End-to-end tests for web apps in Chromium and mobile apps on hosted iOS simulators and Android emulators, written as YAML that mixes preset steps with natural-language AI steps and run from a CLI locally or in CI. Includes Mo, an agent that explores a running app from a brief and reports findings with evidence.
* [TestMu AI (formerly LambdaTest)](https://www.testmuai.com) - Full-Stack Agentic AI Quality Engineering platform that empowers teams to test intelligently and ship faster.
* [Mocky Balboa](https://docs.mockybalboa.com/) - Mock server side network requests in your fullstack apps declaratively at runtime
* [Octomind](https://github.com/OctoMind-dev) - AI-powered test case discovery and maintenance.
* [Replay QA](https://replay.io/) - Autonomous QA agent for web apps built on Replay's time-travel runtime recording and analysis. It explores an app from its URL, writes and runs Playwright tests, and delivers a root-cause analysis for each failure, backed by evidence from the recorded execution. Free tier, no credit card.
* [VibeView](https://vibeview.io/) - Run & test iOS, Android, Apple TV and Android TV apps right in your browser, with Roku in beta. Build tests by recording a flow or write steps in plain English, flows can be ran cross-platform, and wired into pull requests. When a step fails - AI agent takes over so the rest of the run still completes, and the report tells you what changed based on failed steps and visual diff.
* [Device Changer](https://deviceschanger.org) - Applies device models, build fingerprints and identifiers to rooted Android test devices to reproduce device-specific bugs.
* [TWD](https://twd.dev) - Open-source (MIT) in-browser test runner that runs frontend tests inside your real dev app, with a live sidebar and built-in API mocking. Works with React, Vue, Angular, Solid and more, and a CLI runs the same tests headlessly in CI.

### Test Report Diagnostics

* [pytest-glow-report](https://github.com/godhiraj-code/pytest-glow-report) ⭐ 7 | 🐛 3 | 🌐 Jinja | 📅 2026-11-30 - Open source (MIT) pytest plugin that writes HTML and JSON reports and keeps run history in SQLite.
* [Playwright State Lens](https://github.com/aichance/business-ai-recipes/tree/main/tools/playwright-state-lens) ⭐ 5 | 🐛 27 | 🌐 JavaScript | 📅 2026-11-30 - Experimental Playwright helper showing selected browser-storage field changes and step screenshots in one local HTML report.
* [coverage](https://github.com/xseman/coverage) ⭐ 4 | 🐛 0 | 🌐 TypeScript | 📅 2026-03-08 - GitHub Action that compares LCOV and Go coverage reports against the base branch and posts per-file changes as a sticky PR comment.
* [junit-collision-check](https://github.com/sunxiuguo/junit-collision-check) ⭐ 0 | 🐛 4 | 🌐 Python | 📅 2026-11-22 - Offline Python CLI that detects duplicate test identities and conflicting outcomes across JUnit XML reports before CI report ingestion.

### Test Management

* [TestLink](https://github.com/TestLinkOpenSourceTRMS/testlink-code) ⭐ 1,627 | 🐛 52 | 🌐 PHP | 📅 2026-11-25 - Open-source test case management system.
* [Kiwi TCMS](https://github.com/kiwitcms/Kiwi) ⭐ 1,305 | 🐛 116 | 🌐 Python | 📅 2026-12-02 - Open-source test case management.
* [wardenIQ](https://github.com/adlerqa/wardeniq) ⭐ 18 | 🐛 97 | 🌐 Python | 📅 2026-12-01 - Open-source (MIT), self-hosted test intelligence: generates test cases from requirement documents with an LLM and checks the real code against them for coverage.
* [Gitoza](https://github.com/gitoza-io/gitoza) ⭐ 4 | 🐛 0 | 🌐 JavaScript | 📅 2026-11-30 - Open-source desktop test and task management that stores tickets, wiki, cases, and runs as Markdown in Git.
* [skipper](https://github.com/get-skipper/skipper) ⭐ 3 | 🐛 0 | 🌐 TypeScript | 📅 2026-11-09 - Real-time test execution control via Google Spreadsheet, enabling instant toggle without code changes.
* [qarunbook](https://qarunbook.com) - Free shared test runbook where testers record a pass or fail per platform with screenshots, and an issue marked fixed sends the check back for a retest.
* [Testomatio](https://testomat.io/) - Modern TCMS allowing sync of manual and automated tests.

### Test Data Management

* [Synth](https://github.com/getsynth/synth) ⭐ 1,487 | 🐛 98 | 🌐 Rust | 📅 2024-09-27 - Open-source test data generator.
* [Touca](https://github.com/trytouca/trytouca) ⭐ 509 | 🐛 6 | 🌐 TypeScript | 📅 2024-08-04 - Continuous regression testing for behavioral and performance comparisons.
* [dbmask](https://github.com/sealandseacat/dbmask) ⭐ 152 | 🐛 1 | 🌐 Python | 📅 2026-11-07 - Masks sensitive data in SQL test databases with deterministic fakes and verifies the masking row by row.
* [test-each](https://github.com/ehmicky/test-each) ⭐ 119 | 🐛 0 | 🌐 JavaScript | 📅 2025-05-25 - Data-driven testing framework.
* [DATAMIMIC CE](https://github.com/rapiddweller/datamimic) ⭐ 117 | 🐛 34 | 🌐 Python | 📅 2026-12-02 - Open-source, deterministic engine for model-driven synthetic test data and PII pseudonymization. Pin a seed and get byte-identical output with a provenance hash on every run. Python, MIT.
* [Brume](https://github.com/brumeorg/Brume) ⭐ 7 | 🐛 0 | 🌐 Java | 📅 2026-11-24 - Copies a subset of a PostgreSQL database to a test environment, pseudonymizing personal data and keeping foreign keys valid.
* [Personified](https://github.com/TheTechBasket/personified) ⭐ 3 | 🐛 0 | 🌐 JavaScript | 📅 2026-11-11 - Free AI avatar photos of fictional people with typed personas (name, country, age band, mood) for seed data and placeholder users. MIT code, npm package.
* [Checklist kiểm thử Web tiếng Việt](https://github.com/qakit-vn/checklist-kiem-thu-web) ⭐ 0 | 🐛 0 | 📅 2026-10-25 - Vietnamese-language web form and login testing checklist with copy-paste Vietnamese test data (diacritics, NFC/NFD, +84 phone numbers).
* [JSON Validation Test Cases](https://github.com/UtilHatch/json-validation-test-cases) ⭐ 0 | 🐛 0 | 🌐 JavaScript | 📅 2026-07-14 - Reusable valid, invalid, and edge-case JSON fixtures for testing parsers, validators, APIs, editors, and error handling.
* [postal-code-formats](https://github.com/vinceblock99/postal-code-formats) ⭐ 0 | 🐛 0 | 🌐 JavaScript | 📅 2026-09-16 - Postal code formats, validation regexes and 9,000 real sample codes for 31 countries, with every regex tested against the samples in CI.
* [TempMailGrab](https://tempmailgrab.com/api-docs) - Disposable email API for temporary inboxes, OTP extraction, verification links, and webhooks in Playwright, Cypress, and CI tests.
* [Temp Mail 24](https://temp-mail24.com/) - Browser-based receive-only temporary inbox for permitted manual signup-flow testing.
* [8½ Minute Mail](https://8m30mail.com/) - Receive-only temporary inbox for manual email verification testing, with an 8-minute-30-second default lifetime and no account required.
* [TempMail Hub](https://tempmailhub.net/) - Free disposable inbox for manual or scripted signup and email-verification testing, with a selectable lifetime from 10 minutes to 7 days and no account required.
* [Dummy Data Lab](https://timliu724.github.io/dummy-data-lab/) - Offline, open-source browser tool for transforming CSV or TXT into controlled dummy data and generating linked test datasets without uploading source files.
* [Mails.ai](https://mails.ai/docs/email-testing) - Email inboxes for automated tests: a plus address per test and one call that waits for the email and returns the sign-up code or magic link, with TypeScript and Python SDKs, Cypress and Playwright packages and an MCP server.
* [mailsocket](https://mailsocket.app) - Inbox API that waits for an email OTP or magic link and returns it as JSON, with Python and TypeScript SDKs and an MCP server.
* [Sample Files](https://mzeeshan.me/tools/sample-files) - Free downloadable test file variants across video, audio, document, and archive formats (MP4, MOV, RTF, ZIP, PPTX, etc.), covering codecs, encodings, and edge cases for parser and import testing.
* [ARADURU File Format Test Corpus](https://teamaraduru-hub.github.io/araduru-file-format-test-corpus/) - Open CC0 corpus of deterministic healthy and intentionally broken XLSX, DOCX, PPTX, ZIP, and PDF fixtures with SHA-256 manifests for file validation, parser, upload, and QA testing.
* [FakeNamely](https://fakenamely.com) - Free web generator and keyless JSON API for fictional identities, addresses and names across 38 countries. Seeded requests return byte-identical records, so a fixture can be committed; addresses pair a real city and a genuinely valid postal code with an invented street.
* [Código ao Ponto](https://codigoaoponto.com/en/tools) - Free browser-based test data generators and validators for Brazilian documents (CPF, CNPJ, RG, CNH) with valid check digits, plus test credit cards. No signup.
* [ByteRivet Sample Files](https://byterivet.com/test-files/) - Free browser-based generator for exact-size dummy files from 1 KB to 2 GB in 22 formats (PDF, PNG, JPG, DOCX, XLSX, CSV, JSON, ZIP, MP4, WAV and more) for upload-limit and file-handling tests. Files are built locally, no upload or signup.
* [StanzaAPI Test Data](https://stanzaapi.com/datasets) - Free CC0 synthetic test data for regulated B2B formats (IBAN, X12, ISO 20022, GS1, VAT, LEI, UDI, Peppol, Factur-X, CBAM, EPCIS), deterministic and check-digit-valid, as JSON and CSV.
* [FormFiller test data tools](https://formfillerapp.com/tools/) - Free browser-based generators for fake addresses, identities, IBANs, test card numbers and bulk CSV/JSON/SQL data in 22
  locales.
* [Random IMEI Generator](https://onlineminitools.com/random-imei-generator) - Browser tool that generates 15-digit IMEI numbers with a valid Luhn check digit, exportable as text, JSON or CSV.

### Browser Extensions & Utilities

* [Anchor Browser](https://anchorbrowser.io) - Cloud browser infrastructure with built-in stealth and proxy rotation for automated testing at scale
* [Bug Magnet](https://chrome.google.com/webstore/detail/bug-magnet/efhedldbjahpgjcneebmbolkalbhckfi) - Field-based value suggestions for form testing.
* [BugShot](https://chromewebstore.google.com/detail/bugshot/ohakhekagkodklkickemonmifdcbhmig) - Capture a bug as a screenshot, a screen or tab recording, or a 30-second replay, with console, network, and user action logs collected automatically. Reports go straight from the browser to Jira, GitHub, Linear, Notion, GitLab, Asana, ClickUp, or Slack, with no third-party server in between. Open source, MIT.
* [Check All](https://chrispederick.com/work/web-developer/) - Provides a "Select All" function where missing.
* [Deep Link Tester](https://bestlatestapps.com/tools/deep-link-tester/) - Builds shell-safe adb and xcrun simctl commands and a QR code for testing Android and iOS deep links, and shows which intent filter in a pasted manifest catches a link.
* [Full Page Screenshot](https://chrome.google.com/webstore/detail/full-page-screen-capture/fdpohaocaechififmbbbbbknoalclacl) - Capture full-page screenshots.
* [Form Filler](https://chrome.google.com/webstore/detail/form-filler/bnjjngeaknajbdcgpfkgnonkmififhfo) - Auto-fill large forms with dummy data.
* [Keploy API Test Recorder](https://chromewebstore.google.com/detail/keploy-api-test-recorder/ohcclfkaidblnjnggclkiecgkpgldihe) - Chrome extension that records API calls from your browser session and turns them into API tests.
* [PageSnag](https://pagesnag.com/) - Capture a scrolling panel or full page, add numbered repro steps and redact customer details locally before attaching the image to a bug report.
* [ProxySwitcher](https://chrome.google.com/webstore/detail/proxy-switcher-manager/onnfghpihccifgojkpnnncpagjcdbjod) - Easy proxy switching for test/prod environments.
* [Requestly](https://requestly.io/) - A lightweight proxy to intercept and modify network requests.
* [Spoof Me](https://chromewebstore.google.com/detail/spoof-me/onbjkmhileedchimkcmieeiomipdljki) - Test how a site behaves for users in other browsers, OSes, languages, timezones and screen sizes by switching the whole browser identity. Also available for Firefox.
* [TabQA](https://chromewebstore.google.com/detail/tabqa/ddbodfcbakkoakaonpodnpgbkmmgpedp) - Connect, mirror, and control Android devices directly in Chrome via WebUSB without ADB; capture logs, inspect network requests, and record bug reproduction video buffers.

### Accessibility & Usability Testing

* [Oh My Android](https://github.com/ateymoori/oh-my-android) ⭐ 169 | 🐛 4 | 🌐 Swift | 📅 2026-12-02 - Free, open-source macOS app for checking Android apps on emulators and phones in dark mode, large font sizes, RTL and TalkBack, with a TalkBack-order accessibility audit.
* [a11ied](https://github.com/hypothesi/a11ied) ⭐ 1 | 🐛 4 | 🌐 HTML | 📅 2026-12-01 - Accessibility testing CLI and library: WCAG and ARIA lookup, axe-core scans, and VoiceOver, NVDA, and TalkBack automation.
* [VertaaUX CLI](https://github.com/VertaaUX/cli) ⭐ 0 | 🐛 0 | 📅 2026-06-17 - UX, accessibility, and conversion audits from the terminal and CI, with score-based quality gates and PR regression detection.
* [AuditReady](https://feaefe371424d0725b266468856c9101.ctonew.app/) - Runs 12 deterministic HTML checks on a page against WCAG 2.2 and returns the matching criterion and a suggested fix for each finding, then turns them into a printable report an agency can hand to its client. Free instant scan; the full report is a one-off $29.
* [Barbwire](https://barbwire.ai) - Sends AI buyer personas built from your site through the live pages in a real browser, and reports where each one would stop buying, with a step-by-step replay, screenshots and fixes ranked worst first. 10 free runs, no card; paid plans from €49/month.
* [Colour Blindness Simulator](https://altreus.github.io/colourblind/) - Simulate different types of color blindness.
* [Persqo](https://persqo.com) - Runs AI personas (different ages, devices and patience levels) through a live web app in a real browser and returns ranked issues with screenshots and severity, plus ready-to-paste fix prompts for your coding agent. 3 free test sessions, no card; paid plans from $59/month.
* [RateMyApp Testing Brief Builder](https://ratemyapp.io/tools/app-testing-brief-builder/) - Free, no-account tool for writing mobile usability-testing tasks, expected outcomes, and feedback instructions.
* [RatedWithAI](https://ratedwithai.com) - AI-powered website accessibility scanner that checks for ADA and WCAG 2.2 compliance with instant actionable audits.
* [Site Spell Checker](https://sitespellchecker.com) - Crawls a live website and flags spelling and grammar mistakes on every page, each shown in context with its page URL. Free one-page scan; the full-site scan is a one-off $99.
* [squirrelscan](https://squirrelscan.com) - Audits websites for accessibility, SEO, performance, and security with 260+ rules and returns exact fixes for your coding agent, from the CLI, cloud, or MCP.
* [WAVE](https://wave.webaim.org/) - Suite of evaluation tools that helps authors make their web content more accessible to individuals with disabilities.

### Performance & Load Testing

* [k6](https://github.com/grafana/k6) ⭐ 32,461 | 🐛 777 | 🌐 Go | 📅 2026-12-01 - Modern load testing tool, scriptable in JavaScript, with cloud and open-source options.
* [Locust Kubernetes Operator](https://github.com/AbdelrhmanHamouda/locust-k8s-operator) ⭐ 96 | 🐛 13 | 🌐 Go | 📅 2026-11-19 - Run distributed Locust load tests on Kubernetes with a LocustTest CRD.
* [Load Testing Hub Panel](https://github.com/Nikita-Filonov/load-testing-hub-panel) ⭐ 23 | 🐛 0 | 🌐 TypeScript | 📅 2026-09-28 - Ultimate web UI for visualizing load test results
* [telegym](https://github.com/kolomiichenko/telegym) ⭐ 6 | 🐛 5 | 🌐 Go | 📅 2026-11-25 - Load testing for Telegram bots: a drop-in Bot API mock plus a k6 extension that drives virtual users.
* [check-proxy-tax](https://github.com/600me/check-proxy-tax) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2026-11-09 - Zero-dependency CLI that samples a URL concurrently, then reports the 403 retry tax: usable-response rate and effective cost per 1,000 usable responses instead of the nominal per-1,000 price.
* [Yslow](http://yslow.org/) - Analyze web page performance based on Yahoo!'s rules.

### Web3 & Blockchain Testing

* [Foundry](https://github.com/foundry-rs/foundry) ⭐ 10,796 | 🐛 286 | 🌐 Rust | 📅 2026-12-03 - Fast, modular toolkit for Ethereum development.
* [Robot Framework Solidity Testing Toolkit](https://github.com/jg8481/Robot-Framework-Solidity-Testing-Toolkit) ⭐ 13 | 🐛 14 | 🌐 HTML | 📅 2026-08-10 - Robot Framework integration for Solidity testing.
* [Cannon](https://usecannon.com/) - Continuous configuration automation for Ethereum.
* [Dapp.tools](https://dapp.tools/) - Command-line tools and smart contract libraries for Ethereum.
* [Ganache](https://trufflesuite.com/ganache/) - Personal Ethereum blockchain for running tests.
* [Hardhat](https://hardhat.org/) - Ethereum development and testing environment.
* [Truffle Suite](https://trufflesuite.com/) - Comprehensive smart contract development suite.

### Test Automation Frameworks

* [Bats](https://github.com/bats-core/bats-core) ⭐ 6,387 | 🐛 132 | 🌐 Shell | 📅 2026-12-02 - Bash Automated Testing System.
* [optics-framework](https://github.com/mozarkai/optics-framework) ⭐ 446 | 🐛 551 | 🌐 Python | 📅 2026-12-03 - Self-healing test automation for mobile, web and Smart TV. Keyword-driven CSV/YAML tests run on Appium, Selenium and Playwright; when a locator breaks it falls back across XPath, text, OCR and image strategies, with optional AI-powered self-healing.
* [Jumpstarter](https://github.com/jumpstarter-dev/jumpstarter) ⭐ 237 | 🐛 86 | 🌐 Python | 📅 2026-12-02 - Open source hardware-in-the-loop testing framework for automated testing on real and virtual hardware with CI/CD integration.
* [Cerulion](https://github.com/cerulion-inc/cerulion) ⭐ 145 | 🐛 686 | 🌐 Rust | 📅 2026-12-01 - Open-source robot runtime that records each run and re-executes supported native recordings against new code, exiting 1 with the name of the topic that changed, so a recorded robot run becomes a CI regression test.
* [ai-natural-language-tests](https://github.com/aiqualitylab/ai-natural-language-tests) ⭐ 32 | 🐛 17 | 🌐 Python | 📅 2026-12-01 - Generates Cypress and Playwright E2E tests from natural language requirements using LangGraph, ChromaDB, and multi-provider LLM support.
* [OpenTester](https://github.com/kznr02/OpenTester) ⭐ 29 | 🐛 0 | 🌐 Python | 📅 2026-03-23 - MCP-First Testing Framework: AI Agents Can Now Test Like Humans
* [behave](https://github.com/emirmrkaljevic/behave) ⭐ 25 | 🐛 0 | 🌐 Go | 📅 2026-12-02 - Records how a command-line tool behaves (flags, stdin, exit codes, edge cases) as golden tests and replays them against another implementation, e.g. a Rust or Go rewrite.
* [VeriSpec](https://github.com/godikemahesh/verispec) ⭐ 2 | 🐛 0 | 🌐 JavaScript | 📅 2026-10-21 - Spec-driven quality engineering framework that turns specifications into traceable test strategies, native test suites, and continuous release evidence.
* [Time-Provider](https://github.com/jaenyf/time-provider) ⭐ 1 | 🐛 1 | 🌐 TypeScript | 📅 2026-12-02 - JavaScript/TypeScript clock and timer injection with deterministic runtimes, so time-dependent tests run instantly and identically every time.
* [bareenv](https://github.com/Blasword/bareenv) ⭐ 0 | 🐛 3 | 🌐 JavaScript | 📅 2026-11-03 - Runs a command once per environment combination (unset, empty, invalid) and reports the ones that break.
* [Robot Framework](https://robotframework.org/) - Generic open-source automation framework for testing and RPA.
* [Selenium Boot](https://seleniumboot.com) - Java framework layered on Selenium WebDriver and TestNG. One Maven dependency and one YAML file replace the usual driver-lifecycle, wait, retry and reporting boilerplate, and the raw WebDriver stays accessible.

### Screen Recording & Session Replays

* [rrweb](https://github.com/rrweb-io/rrweb) ⭐ 20,523 | 🐛 464 | 🌐 TypeScript | 📅 2026-12-02 - Records the DOM and user interactions as a typed JSON event stream and replays them pixel-perfect.
* [Captura](https://github.com/MathewSachin/Captura) ⭐ 10,906 | 🐛 125 | 🌐 C# | 📅 2026-05-25 - Open-source video recording tool.
* [Ghostframe Replay](https://github.com/zakariagharzouli/project-ghostframe) ⭐ 2 | 🐛 1 | 🌐 Python | 📅 2026-11-30 - A screenshot that replays its own steps: clicks, timings and notes are encoded in a strip of pixels at the bottom of a JPEG, then replayed in the browser, with no account. MIT.
* [Everframe](https://everframe.dev) - In-app bug reporter for mobile, web and TV apps that attaches an annotated screenshot, console, network, device info and an optional replay of the moments before the bug.
* [PR Preview](https://www.pr-preview.com/) - MCP for Claude Code that drives your web app in a headed browser and records before/after demo videos of a pull request as MP4 or GIF.

### Mind Mapping & Documentation

* [Xmind](http://www.xmind.net/) - Mind mapping tool for documenting test cases and strategies.

### A/B Testing

* [Kirro](https://kirro.io) - A/B testing tool with visual editor, Bayesian statistics, and GA4 conversion tracking.

### Static Analysis

* [test-inventory](https://github.com/Huldoser/test-inventory) ⭐ 4 | 🐛 0 | 🌐 TypeScript | 📅 2026-12-02 - Extract declared tests, states and skip reasons from JavaScript and TypeScript source without running the suite, and compare saved inventories between revisions.
* [SmartBench](https://github.com/xianyu-sheng/SmartBench) ⭐ 3 | 🐛 13 | 🌐 Python | 📅 2026-11-30 - Open-source CLI for evidence-constrained code audits: deterministic static analysis owns the facts and LLM hypotheses must be validated against the code before they become findings.

## Books

* [The Scrum Field Guide, Agile advice for your first year and beyond](https://amzn.to/2OERKEm) - Why you might want to move your company to Agile and great practical advice on how to do it.
* [Agile Testing: A Practical Guide](https://amzn.to/2n1K2aG) - A how to guide for those looking to transition to an Agile as a tester and also how the authors work on their Agile teams.
* [Explore It!: Reduce Risk and Increase Confidence with Exploratory Testing](https://amzn.to/2n8axLn) - A very good book on structuring Exploratory Testing and designing tests.
* [Don't Make Me Think: A Common Sense Approach to Web Usability](https://amzn.to/2naYmhf) - An incredibly useful book for usability testing.
* [Lessons Learned in Software Testing](https://amzn.to/2LTjM01) - One of the best books on Software Testing, broken into bite size lessons that are as applicable now as when it was published.
* [UI is Communication](https://amzn.to/2vbiALY) - How to make intuitive User Interfaces (UI and Usability Testing).
* [Thinking, Fast and Slow](https://amzn.to/2vcjasX) - About how we make decisions and how to run experiments (experiments == tests).
* [Chaos Engineering: Crash test your applications](https://www.manning.com/books/chaos-engineering) - A book on how to design and execute controlled software failure experiments.
* [Testing JavaScript Applications](https://www.manning.com/books/testing-javascript-applications) - A book about JavaScript testing tools and techniques for developers.
* [The Art of Unit Testing, Third Edition](https://www.manning.com/books/the-art-of-unit-testing-third-edition) - A book that guides you step by step from your first simple unit tests to building complete test sets that are maintainable, readable, and trustworthy.
* [Testing Web APIs](https://www.manning.com/books/testing-web-apis) - Guarantee the quality and consistency of your web APIs by implementing an automated testing process.
* [Effective Software Testing](https://www.manning.com/books/effective-software-testing) - A hands-on guide for developers on how to create high quality tests in a systematic and effective way.

## Training (Includes developer training for automation testers)

* [Learn to Code](https://github.com/karlhorky/learn-to-program) ⭐ 5,022 | 🐛 34 | 📅 2026-09-14 - Another awesome list for developer training
* [FrontRow](https://github.com/majdukovic/frontrow) ⭐ 8 | 🐛 0 | 🌐 TypeScript | 📅 2026-11-04 - Open source React Native mobile app built as a hands on training surface for QA automation. Cross platform testIDs work across Maestro, Appium, Espresso and XCUITest, and a deep QA Debug Menu lets trainees force the failure modes that actually bite in production (4xx, 5xx, timeouts, offline, denied permissions, declined IAP, expired tokens) without flaky backends.
* [Coursera](https://www.coursera.org/) - Online courses from top universities.
* [Cybrary](https://www.cybrary.it/) - Online free security training.
* [BBST Testing Courses](https://bbst.courses/bbst-testingeducation-materials/) - The famous Black Box Software Testing (BBST) courses are university level courses on Software Test Foundations, Bug Reporting and Test Design. These materials have been creative commons licensed for use by anyone. Includes articles, slides and video lectures.
* [QA-ace](https://qa-ace.com/en) - Free glossary covering multiple ISTQB certifications, certification guides, and an interactive exam simulator.

## Blogs

* [Janet Gregory](http://janetgregory.ca/blog/)
* [Nikita Sobolev](https://sobolevn.me/)
* [Softwaretester Blog](https://www.softwaretester.blog/)
* [Automation Panda](https://automationpanda.com/)
* [AI Testing Guide](https://aitestingguide.com/)
* [And others](https://github.com/ChristoWolf/awesome-testing-blogs) ⭐ 119 | 🐛 10 | 🌐 Markdown | 📅 2026-10-12

## Newsletters

* [Coding Jag](https://www.testmuai.com/newsletter) - Your weekly dose of the latest in AI, Testing, Development, CI/CD, and Automation—keeping you ahead of the curve.
* [Software Testing Weekly](https://softwaretestingweekly.com/) - A curated round-up of the best software testing news and tools published every Friday.
* [RoleGig QA & Testing](https://rolegig.com/qa-testing/) - Weekly list of QA, test automation and SDET jobs in India, the US, Canada, Europe, Australia and the Gulf.

## Suggested Awesome Lists

### Must Read

* [Naughty Strings](https://github.com/minimaxir/big-list-of-naughty-strings) ⭐ 47,719 | 🐛 109 | 🌐 Python | 📅 2024-04-18 - This is the famous list of Naughty Strings. If you're doing some field validation, look no further for inspiration.
* [Falsehoods](https://github.com/kdeldycke/awesome-falsehood) ⭐ 27,915 | 🐛 4 | 📅 2026-11-30 - A funny and educational list of why nothing in Software Development is ever easy. Think you can store a marriage in a DB?
* [Unicode](https://github.com/jagracey/Awesome-Unicode) ⭐ 989 | 🐛 15 | 🌐 JavaScript | 📅 2022-07-01 - A great resource for learning how unicode works and the issues it can cause.

### Useful References

* [The Original](https://github.com/sindresorhus/awesome) ⭐ 546,576 | 🐛 102 | 📅 2026-09-02 - The awesome list of awesome lists.
* [Security](https://github.com/sbilly/awesome-security) ⭐ 15,196 | 🐛 441 | 📅 2026-01-11 - This is mostly focused on Infrastructure, but if you're testing a series of systems, this is very useful.
* [Application Security](https://github.com/paragonie/awesome-appsec) ⭐ 7,162 | 🐛 55 | 🌐 PHP | 📅 2026-11-25 - Incredibly extensive, but you'll find something to fit the bill.
* [How They Test](https://github.com/abhivaikar/howtheytest) ⭐ 6,889 | 🐛 5 | 🌐 TypeScript | 📅 2026-11-13 - A curated collection of public resources from tech companies on how they test their software and build a quality culture
* [Learn to Code](https://github.com/karlhorky/learn-to-program) ⭐ 5,022 | 🐛 34 | 📅 2026-09-14 - Learning to code, for those looking to make the move to automation
* [Awesome Software Quality](https://github.com/ligurio/awesome-software-quality) ⭐ 2,324 | 🐛 0 | 📅 2023-02-01 - A list of free software testing and verification resources.
* [Selenium](https://github.com/christian-bromann/awesome-selenium) ⭐ 1,141 | 🐛 21 | 📅 2026-09-19 - Better than searching Google if you know what you want.
* [Awesome JMeter](https://github.com/aliesbelik/awesome-jmeter) ⭐ 811 | 🐛 4 | 🌐 HTML | 📅 2026-12-01 - A curated collection of resources around Apache JMeter.
* [Awesome AI Testing](https://github.com/tugkanboz/awesome-ai-testing) ⭐ 210 | 🐛 20 | 📅 2026-11-25 - A curated list of AI-powered testing tools, frameworks, and resources for QA engineers, covering test generation, self-healing automation, MCP-based testing, and LLM-as-judge evaluation.
* [Awesome Cucumber](https://github.com/virajkulkarni14/awesome-cucumber) ⭐ 46 | 🐛 3 | 📅 2021-09-22 - A (relatively-newer) curated list of awesome Cucumber and Gherkin-related resources.
* [Awesome Performance Engineering](https://github.com/be-next/awesome-performance-engineering) ⭐ 45 | 🐛 0 | 📅 2026-11-22 - A curated collection of tools and resources for performance engineering, covering observability and performance testing.
* [Awesome Behave](https://github.com/MathiasPaulenko/awesome-behave#readme) ⭐ 7 | 🐛 1 | 🌐 Python | 📅 2026-11-17 - A curated list of Behave resources, tools, and libraries for Python BDD.

## QA and Testing Road Map

* [How to start QA and Testing career](https://github.com/fityanos/Quality-Assurance-Road-Map) ⭐ 2,216 | 🐛 10 | 📅 2026-06-04 - A wide and rich list of strategies, topics, and skills that you need to start a career in software testing and automation.
* [QALadder](https://qaladder.org) - A free, sequenced roadmap from manual QA to SDET, with a 150-question interview bank, browser-based practice labs, and QA tools.

## Others

* [Software Testing Interview Tool](https://github.com/TheJambo/ToDoInterviewTest) ⭐ 53 | 🐛 0 | 🌐 JavaScript | 📅 2020-10-04 - A very buggy To Do List to facilitate face to face interviews.
* [Testers Rage Playlist](https://play.spotify.com/user/sanchezni/playlist/5yzT0HrymwEeO8ckqgkPiW) - A collaborative playlist from testers for when the red mist descends.
* [Software Testing Conferences](http://testingconferences.org/) - A list of software testing conferences and workshops.

## Contributing

See the *Awesome Testing* [contribution guide](CONTRIBUTING.md) for details on how to contribute.

## Code of Conduct

See the [Code of Conduct](CODE-OF-CONDUCT.md) for details. Basically it comes down to:

> In the interest of fostering an open and welcoming environment, we as
> contributors and maintainers pledge to making participation in our project and
> our community a harassment-free experience for everyone, regardless of age, body
> size, disability, ethnicity, gender identity and expression, level of experience,
> nationality, personal appearance, race, religion, or sexual identity and orientation.

## License

[![CC0](http://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, [the
contributors](https://github.com/TheJambo/awesome-testing/graphs/contributors)
have waived all copyright and related or neighboring rights to this work. See the
[license file](LICENSE) for details.

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2026-12-03._
