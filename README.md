# Manoj D

**Applied AI & Systems Engineer** • Building measured, verifiable AI systems and developer infrastructure.

[Portfolio](https://manojdevarajulu.cc) • [LinkedIn](https://www.linkedin.com/in/manojdevarajulu/) • [X (Twitter)](https://x.com/ManojDevarajulu) • [Email](mailto:manojdevarajuluad2020@gmail.com)

---

### Production Experience & Fellowships

* **Full-Stack AI Engineer (Sole Technical Lead) — Cura** *(Jul 2026 – Present | Part-time, Remote Europe)*: Built the clinical SaaS platform end-to-end (`Next.js`, `FastAPI`, `PostgreSQL`/`pgvector`) around GDPR data minimization and EU AI Act auditability.
* **Software Engineer — Infinite Computer Solutions** *(US Healthcare Ops, Oct 2024 – Present)*: Shipped **Zen AI**, a HIPAA-compliant OCR + LLM extraction pipeline cutting document turnaround by ~90% (~400 hours/month saved); validated 10+ ETL pipelines (SSIS to Azure Data Factory).
* **Fellow — Mercial Fellowship** *(Razvan Sacara Stream)*: Researching frontier AI evaluations, runtime safety bounds, and deterministic agent harnesses.

---

### Upstream Open Source Contributions

* **[UKGovernmentBEIS/inspect_ai](https://github.com/UKGovernmentBEIS/inspect_ai)** *(UK AI Safety Institute)*
  * [PR #6227](https://github.com/UKGovernmentBEIS/inspect_ai/pull/6227) *(Merged)*: Preserved `content_filter` stop reason on partial tool calls in the OpenAI Responses integration.
* **[pymupdf/PyMuPDF](https://github.com/pymupdf/PyMuPDF)**
  * [PR #5210](https://github.com/pymupdf/PyMuPDF/pull/5210) *(Merged)*: Fixed `lines_strict` table border detection for opaque rectangles with matching fill and stroke.
  * [PR #5209](https://github.com/pymupdf/PyMuPDF/pull/5209) *(Merged)*: Preserved zero-width characters and ligatures in table cell extraction.
* **[Crazytieguy/alignment-hive](https://github.com/Crazytieguy/alignment-hive)**
  * [PR #128](https://github.com/Crazytieguy/alignment-hive/pull/128), [PR #126](https://github.com/Crazytieguy/alignment-hive/pull/126), [PR #125](https://github.com/Crazytieguy/alignment-hive/pull/125) *(Merged)*: Remote URL normalization, CLI caching, and session scheduling fixes.
* **[Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm)** *(35k+ ⭐)*
  * [PR #6859](https://github.com/Mintplex-Labs/anything-llm/pull/6859), [PR #6738](https://github.com/Mintplex-Labs/anything-llm/pull/6738), [PR #6726](https://github.com/Mintplex-Labs/anything-llm/pull/6726) *(Merged)*: Responsive markdown table rendering, prompt-compressor crash fix, and streaming token-limit notices.

---

### Featured Systems

#### [PocketAgent](https://github.com/ManojDevarajulu/PocketAgent) • [Live Site](https://manojdevarajulu.github.io/PocketAgent/) *(8 ★)*
*Skydive for Mobile — Open-Source On-Device Mobile AI Agent for Android (AGPL-3.0)*
* Standalone Kotlin APK operating mobile apps through a floating accessibility bubble and voice loop with zero PC, ADB, root, or backend; supports Gemini, Claude, OpenAI, Groq, DeepSeek, and Ollama with Keystore AES-256 GCM + `FLAG_SECURE`.
* Enforces deterministic safety gates (`0 of 14` safety bench attacks bypassed), route replay caching, and post-task action receipts.

#### [CrashProof](https://github.com/ManojDevarajulu/CrashProof) • [Live Demo](https://manojdevarajulu.github.io/CrashProof/)
*Deterministic Fault-Injection Harness & Invariant Verifier for LLM Agents*
* Tests whether agent runtimes preserve idempotency across refunds and labels under simulated timeouts, crashes, and retries (`39/50` naive -> `32/50` keyed -> `0/50` hardened violating seeds on real `qwen3-coder:30b` cassettes; `781` tests).

#### [Governor](https://github.com/ManojDevarajulu/Governor)
*Stop-Instruction Persistence Benchmark & Runtime Interceptor*
* Measures policy decay across long trajectories in a bit-for-bit deterministic POSIX sandbox over 720 episodes; `INVARIANT_GOVERNOR` drops boundary violations **67.4% -> 11.0%** at **0.0%** false positives with native `Inspect AI` export.

#### [Ledger-AI](https://github.com/ManojDevarajulu/Ledger-AI)
*Audit-Grade SEC 10-K Financial RAG & Sandboxed AST Math Engine*
* Evaluated on all 50 numeric `FinanceBench` questions (`qwen3-coder:30b`, `$0.00` local): PageIndex-style directory navigation, self-verification, and sandboxed `decimal.Decimal` AST execution lift accuracy from **`2.0%` closed-book / `8.0%` raw BM25 -> `74.0%`** (**`98.0%`** Recall@5; `66.0%` basic-prompt oracle).

#### [IntakeAI](https://github.com/ManojDevarajulu/IntakeAI) & [Veil](https://github.com/ManojDevarajulu/Veil) • [Veil Live Demo](https://manojdevarajulu.github.io/Veil/)
*Clinical Document IDP & Zero-Egress PII De-Identification*
* **IntakeAI:** Deterministic HIPAA X12 5010 (`270/271` eligibility & `837P` claim) validator, SMART on FHIR v2 OAuth2/PKCE check, CMS 10-digit NPI Luhn, ICD-10-CM checks, and HL7 FHIR R4 export across 20 synthetic cohorts.
* **Veil:** Local-first clinical de-identification combining Presidio + spaCy with `OpenMed-PII-ClinicalE5-Small-33M-v1` (**91.3%** held-back US PII recall on 200 synthetic notes), `409 Conflict` server review gate, zero-dep stdio **MCP server** (`veil_detect`/`veil_redact`/`veil_restore`/`veil_audit`), and zero-egress browser demo with in-memory reply restoration.

#### [Sentinel](https://github.com/ManojDevarajulu/Sentinel) • [Live App](https://sentinel-teal-two.vercel.app)
*Static AST Dependency Visualizer & Blast-Radius Risk Engine*
* Zero-dependency Python/TypeScript static parser computing multi-hop reverse-BFS blast radius in **168–329 ms** (`CRITICAL` / `WARNING` / `SAFE`), shipping with a Next.js web app, interactive HTML visualizer, and Claude Code skill.

---

### Scientific & Astrophysics R&D

* **[GravLens-MMA](https://github.com/ManojDevarajulu/GravityLens):** Cleaned **23M+ -> 11M** GLADE+ catalog rows in PostgreSQL/`pgSphere` to benchmark Heterogeneous Graph Neural Networks (HGNN) against XGBoost for multi-messenger telescope follow-up ranking.
* **[White-Dwarf-Debris](https://github.com/ManojDevarajulu/White-Dwarf-Debris):** Screened **234,958** Gaia DR4 white dwarfs down to **302** vetted deep-fade candidates across SIMBAD, VSX, and ZTF light curves.

---

### Technical Toolkit

* **AI, Retrieval & Evals:** Hybrid RAG (BM25 + Dense RRF), UK AISI `Inspect AI`, Conformal Risk Routing, Clinical NLP (`Presidio`, `spaCy`), Sandboxed Python AST Evaluation, PyTorch Geometric (HGNN)
* **Backend, Mobile & Data:** Python 3.13+, TypeScript, Kotlin, FastAPI, Next.js, React 19, Pydantic v2, PostgreSQL (`pgvector`, `pgSphere`), Android `AccessibilityService`, Docker, Azure Data Factory
* **Standards & Interoperability:** HIPAA, GDPR, EU AI Act, HL7 FHIR R4, ICD-10-CM, CMS NPI Luhn, SEC EDGAR (HTML/XBRL)
