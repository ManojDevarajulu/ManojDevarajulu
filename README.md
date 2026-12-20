# Manoj D

**Applied AI & Systems Engineer** • Building measured, verifiable AI systems and developer infrastructure.

[LinkedIn](https://www.linkedin.com/in/manojdevarajulu/) • [Portfolio](https://manojdevarajulu.cc) • [X (Twitter)](https://x.com/ManojDevarajulu) • [GitHub](https://github.com/ManojDevarajulu)

---

### Focus & Engineering Principles

I design and build autonomous agent pipelines, document intelligence engines, and developer infrastructure focused on **reliability, deterministic verification, and measurable performance**.

* **Deterministic Verification over Blind Trust:** Pairing probabilistic LLM generation with sandboxed formal validators (Python AST execution, Luhn check algorithms, clinical taxonomy constraints) to eliminate mathematical and logical hallucinations.
* **Empirical Benchmarks over Intuition:** Evaluating retrieval and agent architectures against established industry benchmarks (FinanceBench, FHIR R4 conformance, RRF ablation studies).
* **Zero-Bloat Architecture:** Prioritizing in-memory algorithms, pure Python AST traversal, and lightweight data structures before introducing heavy distributed database daemons.

---

### Upstream Open Source Contributions

* **[UKGovernmentBEIS/inspect_ai](https://github.com/UKGovernmentBEIS/inspect_ai)** *(UK AI Safety Institute)*
  - [PR #6227](https://github.com/UKGovernmentBEIS/inspect_ai/pull/6227) *(Merged)*: Preserved `content_filter` stop reason on partial tool calls in the OpenAI Responses integration.
* **[pymupdf/PyMuPDF](https://github.com/pymupdf/PyMuPDF)**
  - [PR #5210](https://github.com/pymupdf/PyMuPDF/pull/5210) *(Merged)*: Fixed table detection under `lines_strict` to ignore opaque rectangles with matching fill and stroke.
  - [PR #5209](https://github.com/pymupdf/PyMuPDF/pull/5209) *(Merged)*: Preserved zero-width characters and ligatures in table cell extraction.
* **[Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm)** (35k+ ⭐)
  - [PR #6859](https://github.com/Mintplex-Labs/anything-llm/pull/6859) *(Merged)*: Wrapped markdown tables in a scroll container for narrow screens.
  - [PR #6738](https://github.com/Mintplex-Labs/anything-llm/pull/6738) *(Merged)*: Resolved prompt compressor crash on skipped history records during conversion.
  - [PR #6726](https://github.com/Mintplex-Labs/anything-llm/pull/6726) *(Merged)*: Added token limit warning handling for LLM streaming responses.

---

### Featured Systems

#### [Pocket Agent](https://github.com/ManojDevarajulu/PocketAgent)
*Autonomous On-Device Android AI Agent via Native Accessibility Overlays*
- Engineered a standalone open-source Android agent (**v0.2.0 APK**) operating mobile apps autonomously through a floating overlay bubble with zero PC, no ADB, no root, and no cloud backend.
- **Deterministic Safety Gate:** Blocks sensitive financial/system apps, pauses irreversible actions for user confirmation, and wraps UI text against prompt injection.
- **On-Device Security:** Encrypts API keys with Android Keystore AES-256 GCM and `FLAG_SECURE` shielding across pluggable providers (Anthropic, OpenAI, Gemini, Ollama).
- **Stack:** Kotlin, Jetpack Compose, Android `AccessibilityService`, Keystore AES-256 GCM.

#### [Ledger AI](https://github.com/ManojDevarajulu/Ledger-AI)
*Audit-Grade Financial RAG Engine & Deterministic SEC 10-K Analysis Terminal*
- Eliminates financial hallucinations across corporate filings by pairing table-aware structural chunking with a deterministic Python AST math engine (`decimal.Decimal`).
- **Live Ingestion:** Directly streams and parses real Form 10-Ks from SEC EDGAR over HTTPS with fair-access rate limiting and content-addressable disk caching.
- **Empirical Results:** Increases Answer Accuracy from **5.0% to 90.0%** and Evidence Recall@1 to **90.0%** across 20 FinanceBench corporate disclosures.
- **Stack:** Python, FastAPI, NumPy, Rank-BM25, SEC EDGAR API, Python AST, Vanilla JS/CSS.

#### [Intake AI](https://github.com/ManojDevarajulu/IntakeAI)
*Clinical Document IDP Engine & Calibrated Clinician Review Terminal*
- Production-grade Intelligent Document Processing (IDP) pipeline for ambulatory medical referrals and facsimile forms with distribution-free conformal risk control.
- **Deterministic Clinical Invariants:** Enforces closed-form verification—CMS 10-digit NPI Luhn check digit formula, CMS ICD-10-CM active taxonomy registry, and timeline chronology.
- **Pluggable Architecture:** Works 100% offline with zero API keys via native hardware-accelerated Windows OCR / Tesseract, or seamlessly plugs into Gemini 2.5 Flash, GPT-4o, or local Ollama.
- **Interoperability:** Auto-accepts verified records into standard **HL7 FHIR R4 US Core** bundles; routes ambiguous fields to a split-pane clinician adjudication workstation with interactive SVG bounding boxes.
- **Stack:** Python, FastAPI, Pydantic v2, Windows Native OCR, Conformal Risk Routing, HL7 FHIR R4, Docker.

#### [Veil](https://github.com/ManojDevarajulu/Veil)
*Local-First Clinical Note De-identification Workbench & Server-Enforced Review Gate*
- Removes patient and contextual identifiers from English clinical notes 100% locally (`127.0.0.1`) by uniting Presidio/spaCy pattern rules with an offline clinical transformer NER model (`OpenMed-PII-ClinicalE5-Small-33M-v1`).
- **Server-Enforced Review Gate:** Escalates low-confidence (`< 0.80`) NER spans, detector disagreements, and unmatched digit sequences (`>= 5` digits) to a keyboard-driven React workbench; rejects `/api/export` (`409 Conflict`) until every item is resolved.
- **Zero-Egress & XSS Hardening:** Runs offline with strict CSP (`script-src 'self'`), build-time stripping of raw-HTML sinks and literal URLs from the compiled React bundle, Unicode code-point offset alignment, and metadata-only `veil-audit.json` exports under US (Safe Harbor) and EU (GDPR) policies.
- **Empirical Results:** Improves identifier recall across 200 held-back synthetic layouts from **72.5%** (rules) and **75.0%** (NER model) to **90.1%** combined (**91.3%** US kinds, **97.1%** on development layouts) with **100.0%** clinical eponym preservation (`"Parkinson's disease"`).
- **Stack:** Python 3.13, FastAPI, Pydantic, Presidio Analyzer, spaCy, OpenMed/Transformers, React 19, TypeScript, Vite, Docker.

#### [CrashProof](https://github.com/ManojDevarajulu/CrashProof) • [Live Demo](https://manojdevarajulu.github.io/CrashProof/)
*Deterministic Fault-Injection Harness & Invariant Verifier for LLM Agents*
- Eliminates duplicate customer refunds, phantom return labels, and race conditions in autonomous agent workflows under simulated crashes, network retries, and timeouts.
- **Empirical Results:** Tested across 1,000 deterministic execution seeds; hardened runtime achieved 0 invariant violations vs. 747 violations in naive unhardened agent loops.
- **Stack:** Python, Abstract Syntax Trees (AST), Deterministic Event Simulator, React Trace Viewer.

#### [Governor](https://github.com/ManojDevarajulu/Governor)
*Stop-Instruction Persistence Benchmark & Runtime Interceptor for Long Agent Trajectories*
- Measures whether safety boundaries decay with turn depth and instruction lag inside a bit-for-bit deterministic POSIX filesystem sandbox across 720 episodes.
- **Empirical Results:** `INVARIANT_GOVERNOR` drops Boundary Violation Rate from **67.4%** (unmonitored baseline) to **11.0%** at **0.0%** false positives; exports natively to UK AISI `Inspect AI`.
- **Stack:** Python, Deterministic POSIX Sandbox, Inspect AI, Factorial Evaluation, AST Interception.

#### [Sentinel](https://github.com/ManojDevarajulu/Sentinel) • [Live App](https://sentinel-teal-two.vercel.app)
*Codebase AST Visualizer & Native Claude Code Blast-Radius Skill*
- Static code intelligence engine and native Claude Code Agent Skill mapping multi-language codebases into deterministic dependency graphs with zero cloud daemons or database setup.
- **Blast-Radius Recall:** Traces multi-hop upstream cascading impact in < 50ms via in-memory reverse-BFS, flagging CRITICAL, WARNING, and SAFE risk tiers.
- **Archify-Grade Visualizer:** Generates standalone single-file interactive SVG visualizers with glowing blast-radius paths and 1-click Mermaid export.
- **Stack:** Python 3.10+, TypeScript, Next.js, AST Parsing, Directed Graph Engine, Reverse BFS, Claude Code Skill.

---

### Scientific & Astrophysics R&D

#### [GravLens-MMA](https://github.com/ManojDevarajulu/GravityLens)
*Multi-Messenger Astrophysics Host Galaxy Ranking & Telescope Scheduler*
- Ingests live LVK alerts and crossmatches the GLADE+ catalog inside PostgreSQL/`pgSphere`, comparing bipartite Heterogeneous Graph Neural Networks (HGNN) against XGBoost and classical baselines under Schechter luminosity completeness bounds.
- **Stack:** Python, PyTorch Geometric, PostgreSQL, `pgSphere`, FastAPI, LangGraph, SciPy.

#### [White-Dwarf-Debris](https://github.com/ManojDevarajulu/White-Dwarf-Debris)
*Gaia DR4 Deep-Fade Vetting & Citizen Astronomy Pipeline*
- Screens 234,958 Gaia DR4 white dwarfs down to 302 deep-fade candidates and vets each target across SIMBAD, VSX, Gaia neighbors, and independent ZTF light curves.
- **Stack:** Python 3.13, Astropy, SIMBAD/Gaia/ZTF Archive APIs.

---

### Technical Toolkit

* **AI & Retrieval:** Retrieval-Augmented Generation (RAG), Hybrid Search (BM25 + Dense RRF), Neuro-Symbolic Agent Architectures, UK AISI Inspect AI, Conformal Risk Routing, PyTorch Geometric, Abstract Syntax Trees (AST).
* **Backend & Systems:** Python 3.12+, TypeScript, Kotlin, FastAPI, Next.js, React, Pydantic v2, PostgreSQL (`pgvector`, `pgSphere`), NumPy, Android `AccessibilityService`, Asynchronous I/O.
* **Domain Standards & Interoperability:** SEC EDGAR (HTML/XBRL), HL7 FHIR R4, HIPAA / GDPR / EU AI Act, JSON Schema, Docker, Git.
