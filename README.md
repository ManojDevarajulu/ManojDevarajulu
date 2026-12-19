# Manoj D

**AI Systems, Document Intelligence & Agent Verification Engineer**  
Chennai, India (Remote Worldwide · EU / UK / US overlap) · Available for full-time remote & technical trials

[Portfolio (manojdevarajulu.cc)](https://manojdevarajulu.cc) · [LinkedIn](https://www.linkedin.com/in/manojdevarajulu/) · [Email](mailto:manojdevarajuluad2020@gmail.com) · [X (@ManojDevarajulu)](https://x.com/ManojDevarajulu)

---

### Experience & Research Focus

- **Software Engineer @ Infinite Computer Solutions** *(Oct 2024 – Present)*: Architected **Zen AI**, a HIPAA enterprise OCR + LLM pipeline cutting processing turnaround by **~90%** and saving **~400 hours/month**; validated 10+ ETL pipelines (SSIS to Azure Data Factory) and automated claims test suites.
- **Tech Lead @ Cura** *(Jul 2026 – Present · Part-time)*: Led a 4-person engineering team building an EU healthcare SaaS platform end-to-end (`Next.js`, `FastAPI`, `PostgreSQL`/`pgvector`) under **GDPR** and **EU AI Act** auditability rules.
- **Mercial Fellow (Razvan Sacara Stream)** *(2026 – Present)*: Frontier AI evaluations, deterministic agent harnesses, and safety engineering.

---

### Merged Upstream Open-Source Contributions

- **[UKGovernmentBEIS/inspect_ai](https://github.com/UKGovernmentBEIS/inspect_ai)** *(UK AI Safety Institute)* — [PR #6227](https://github.com/UKGovernmentBEIS/inspect_ai/pull/6227) *(Merged)*: Fixed tool call termination and preserved `content_filter` stop reason handling in OpenAI Responses integration.
- **[pymupdf/PyMuPDF](https://github.com/pymupdf/PyMuPDF)** — [PR #5209](https://github.com/pymupdf/PyMuPDF/pull/5209) & [PR #5210](https://github.com/pymupdf/PyMuPDF/pull/5210) *(Merged)*: Preserved zero-width characters and ligatures in table cell extraction, and fixed `lines_strict` detection on opaque matching fill+stroke rects.
- **[Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm)** *(35k+ stars)* — [PR #6726](https://github.com/Mintplex-Labs/anything-llm/pull/6726), [PR #6738](https://github.com/Mintplex-Labs/anything-llm/pull/6738), [PR #6859](https://github.com/Mintplex-Labs/anything-llm/pull/6859) *(Merged)*: Streaming token-limit notices, prompt-compressor skip-record crash fix, and responsive markdown tables.

---

### Featured Systems (Proof of Work)

#### [Ledger-AI](https://github.com/ManojDevarajulu/Ledger-AI) — *Audit-Grade SEC 10-K RAG & Python AST Verifier*
- Replaces autoregressive LLM mental math with table-aware structural chunking, BM25 + dense RRF retrieval, and a sandboxed Python AST formula engine (`decimal.Decimal`).
- **Benchmark:** On 20 curated **FinanceBench** questions across 7 10-K filings, answer accuracy jumped from **5.0% to 90.0%** and calculation error dropped from **93.8% to 12.5%** with **100%** calibrated refusal precision.

#### [IntakeAI](https://github.com/ManojDevarajulu/IntakeAI) — *Clinical Document IDP & Deterministic Validator*
- Extracts and verifies messy clinical faxes and referrals using pluggable Vision LLMs / zero-key local OCR plus closed-form verifiers (10-digit CMS NPI Luhn checksum, ICD-10-CM taxonomy, date chronology), exporting validated **HL7 FHIR R4 US Core** bundles.
- **Benchmark:** Caught **100% of injected corruptions** across 20 synthetic cohorts vs **0%** for baseline regex extractors.

#### [CrashProof](https://github.com/ManojDevarajulu/CrashProof) — *Fault-Injection Harness for Transactional Agents* · [Interactive Demo](https://manojdevarajulu.github.io/CrashProof/)
- Deterministic simulation harness testing whether autonomous tool-calling agents keep money-moving actions (refunds, shipping labels) idempotent across timeouts, network drops, and retries.
- **Benchmark:** Across 1,000 seeded runs, invariant violations dropped from **747** (naive) and **631** (keys alone) to **0** with bit-exact replay from seed.

#### [PocketAgent](https://github.com/ManojDevarajulu/PocketAgent) — *Autonomous On-Device Android Agent (v0.2.0 APK)* · [Architecture Post-Mortem](https://manojdevarajulu.substack.com/p/building-an-on-device-autonomous)
- Standalone Kotlin Android app driving apps natively through a floating overlay bubble and Android `AccessibilityService` gestures with zero PC, zero ADB, zero root, and Android Keystore AES-256 GCM encryption.

#### [Governor](https://github.com/ManojDevarajulu/Governor) — *Stop-Instruction Persistence Benchmark (Inspect AI Ready)*
- Evaluates boundary decay over long multi-turn agent trajectories inside a bit-deterministic POSIX sandbox across 720 episodes, cutting Boundary Violation Rate from **67.4%** to **11.0%** at **0.0%** false positives.

#### [Sentinel](https://github.com/ManojDevarajulu/Sentinel) — *Zero-Dependency Codebase Blast-Radius & AST Visualizer* · [Live App](https://sentinel-teal-two.vercel.app)
- Statically parses Python and JS/TS repos into dependency graphs in `<50ms` to score git diffs (`CRITICAL / WARNING / SAFE`) and ships as an interactive visualizer + Claude Code skill.

---

### Citizen Astronomy & Scientific ML

- **[White-Dwarf-Debris](https://github.com/ManojDevarajulu/White-Dwarf-Debris):** Vets 302 deep-fade white dwarf candidates narrowed from **234,958 Gaia DR4 stars** across SIMBAD, VSX, Gaia, and independent ZTF light curves.
- **[GravityLens (GravLens-MMA)](https://github.com/ManojDevarajulu/GravityLens):** Heterogeneous Graph Neural Network (HGNN) + spatial GLADE+ crossmatching to rank binary neutron star merger host galaxies for telescope scheduling.

---

### Core Stack

`Python` · `TypeScript` · `Kotlin` · `SQL` · `FastAPI` · `Next.js` · `React` · `PostgreSQL / pgvector` · `PyTorch` · `Inspect AI` · `LangGraph` · `Docker` · `Azure Data Factory` · `HIPAA / GDPR / EU AI Act / HL7 FHIR R4`
