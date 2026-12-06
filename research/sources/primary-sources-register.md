# Verified Primary Sources Register (Topics 02–10)

**Access Date:** `2026-12-07`  
**Owner:** Niche & Primary Source Research (`research/sources/`)  
**Policy Reference:** `research/RESEARCH_AND_FACT_CHECK_POLICY.md`

> **Verification & Editorial Gate Notice:** Every URL, DOI, and publication/version date listed below was verified via live `search_web` retrieval on `2026-12-07`. Zero URLs were guessed or fabricated. Downstream scriptwriters and production workers must cite only verified records from this register (or newly search-verified primary sources) and preserve all listed caveats. Per `research/RESEARCH_AND_FACT_CHECK_POLICY.md`, a human editor must still inspect final scripts, verify exact quoted passages, and sign off prior to publication.

---

## Topic Index & Source Coverage Summary

| Topic ID | Target Repo File | Pillar | Verified Primary Sources | Critical Version / Freshness Note (`2026-12-07`) |
|---|---|---|---|---|
| `02_hidden_risks-of-ai-agents` | `content/scripts/02_hidden_risks-of-ai-agents_draft.md` | AI / Cybersecurity | 6 (`S-02-1` to `S-02-6`) | OWASP Top 10 for LLM Apps lists Excessive Agency as `LLM06:2025` (Nov 2024 release) and re-indexed it to `LLM03:2026` (Aug/Sep 2026 edition); dedicated OWASP Top 10 for Agentic Apps released Dec 2025. |
| `03_ai-hallucination` | `content/scripts/03_ai-hallucination_draft.md` | AI | 5 (`S-03-1` to `S-03-5`) | NIST AI 600-1 (Sec. 2.2) formally defines "confabulation" (colloquially "hallucination"); OpenAI Sept 2025 paper explains statistical/evaluation causes. |
| `04_bola-api-authorization` | `content/scripts/04_bola-api-authorization_draft.md` | Cybersecurity | 4 (`S-04-1` to `S-04-4`) | Official OWASP API Security Top 10 (2023) `API1:2023`, OWASP Authorization Cheat Sheet, WSTG v4.2 `WSTG-ATHZ-04`, and MITRE `CWE-639`. |
| `05_prompt-injection` | `content/scripts/05_prompt-injection_draft.md` | AI / Cybersecurity | 5 (`S-05-1` to `S-05-5`) | OWASP `LLM01` (2025 & 2026); UK NCSC published both Aug 2023 guidance and Dec 2025 follow-up (*"Prompt injection is not SQL injection (it may be worse)"*); NIST AI 100-2e2025 finalized Mar 2025. |
| `06_why-gpus-power-modern-computing` | `content/ideas/06_why-gpus-power-modern-computing.md` | Technology & Innovation | 4 (`S-06-1` to `S-06-4`) | Grounded in NVIDIA CUDA Programming Guide, NVIDIA Matrix Multiplication Performance Guide, Hennessy & Patterson Turing Lecture (2019), and Jouppi et al. TPU architecture (2017/2018). |
| `07_passkeys-phishing-resistant-login` | `content/ideas/07_passkeys-phishing-resistant-login.md` | Cybersecurity | 4 (`S-07-1` to `S-07-4`) | W3C WebAuthn Level 3 became a W3C Recommendation on `2026-08-25` (Level 2: `2021-04-08`); NIST SP 800-63B-4 finalized `2025-07-31`; FIDO Alliance & CISA fact sheet verified. |
| `08_algorithmic-feeds-and-virality` | `content/ideas/08_algorithmic-feeds-and-virality.md` | Tech News & Internet Culture | 4 (`S-08-1` to `S-08-4`) | Primary platform disclosures from TikTok Newsroom, Instagram/Meta, YouTube Official Blog, plus Covington et al. (RecSys '16). Separate documented signals from proprietary/analytical unknowns. |
| `09_ai-and-entry-level-work` | `content/ideas/09_ai-and-entry-level-work.md` | Future & Digital Society | 5 (`S-09-1` to `S-09-5`) | IMF SDN/2024/001, OECD Employment Outlook 2023, WEF Future of Jobs Report 2025, Stanford Digital Economy Lab (*Canaries in the Coal Mine*, Aug 2025), and Stack Overflow Developer Survey. |
| `10_rag-retrieval-augmented-generation` | `content/ideas/10_rag-retrieval-augmented-generation.md` | AI | 5 (`S-10-1` to `S-10-5`) | Lewis et al. (2020), Gao et al. RAG Survey (2023/2024), Anthropic Contextual Retrieval (Sep 2024), Microsoft Learn & AWS Prescriptive Guidance on RAG vs. fine-tuning. |

---

## Topic `02`: The Hidden Risks of AI Agents (`02_hidden_risks-of-ai-agents`)

**Target File:** `content/scripts/02_hidden_risks-of-ai-agents_draft.md`

### `S-02-1`
- **Topic ID:** `02_hidden_risks-of-ai-agents`
- **Exact Title:** OWASP Top 10 for Large Language Model Applications (2025 & 2026 Editions — Excessive Agency & Prompt Injection)
- **Exact Verified URL:** https://genai.owasp.org/llm-top-10/
- **Publisher:** OWASP GenAI Security Project
- **Publication / Version Date:** `2024-11-18` (2025 Edition); updated `2026-08`/`2026-09` (2026 Edition)
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary_or_institutional`
- **Factual Scope & Caveats Supported:** Verifies Claim `C02-2` and `C02-4`: formally categorizes *Excessive Agency* (excessive functionality, excessive permissions, excessive autonomy) as a top LLM application risk (`LLM06:2025` in the 2025 Edition; elevated to `LLM03:2026` in the 2026 Edition due to AI agent adoption) and details least-privilege and human-in-the-loop controls. **Caveat:** If naming a category code in descriptions or carousels, explicitly specify the edition year (`LLM06:2025` or `LLM03:2026`); for evergreen video narration, cite "Excessive Agency" by name without hard-coding a shifting rank number.

### `S-02-2`
- **Topic ID:** `02_hidden_risks-of-ai-agents`
- **Exact Title:** OWASP Top 10 for Agentic Applications (OWASP Agentic Security Initiative)
- **Exact Verified URL:** https://genai.owasp.org/agentic-top-10/ *(Initiative hub: https://genai.owasp.org/agentic-security-initiative/)*
- **Publisher:** OWASP GenAI Security Project
- **Publication / Version Date:** `2025-12-10`
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary_or_institutional`
- **Factual Scope & Caveats Supported:** Verifies Claim `C02-1`, `C02-2`, and `C02-4`: authoritative institutional threat taxonomy focused specifically on autonomous multi-step AI agents, external tool execution, permission boundaries, and layered defense. **Caveat:** Conceptual and defensive framing only; do not generalize any specific agent framework's vulnerability to all systems.

### `S-02-3`
- **Topic ID:** `02_hidden_risks-of-ai-agents`
- **Exact Title:** Artificial Intelligence Risk Management Framework (AI RMF 1.0)
- **Exact Verified URL:** https://doi.org/10.6028/NIST.AI.100-1
- **Publisher:** National Institute of Standards and Technology (NIST)
- **Publication / Version Date:** `2023-01-26`
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary_or_institutional`
- **Factual Scope & Caveats Supported:** Verifies Claim `C02-1` and `C02-4`: establishes risk governance lifecycle (Govern, Map, Measure, Manage), human oversight, monitoring/logging, and layered risk management when deploying AI into operational workflows. **Caveat:** Framework-level governance guidance; does not prescribe a single technical safeguard that eliminates risk.

### `S-02-4`
- **Topic ID:** `02_hidden_risks-of-ai-agents`
- **Exact Title:** Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile (NIST AI 600-1)
- **Exact Verified URL:** https://doi.org/10.6028/NIST.AI.600-1
- **Publisher:** National Institute of Standards and Technology (NIST)
- **Publication / Version Date:** `2024-07-26`
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary_or_institutional`
- **Factual Scope & Caveats Supported:** Verifies Claim `C02-3` and `C02-4`: profiles generative AI-specific risks (including security risks from untrusted inputs and connected systems) and maps risk-mitigation actions including testing in controlled environments, logging, and human oversight. **Caveat:** Risk mitigation reduces exposure through layered controls rather than guaranteeing zero failures.

### `S-02-5`
- **Topic ID:** `02_hidden_risks-of-ai-agents`
- **Exact Title:** Building effective agents
- **Exact Verified URL:** https://www.anthropic.com/engineering/building-effective-agents
- **Publisher:** Anthropic (Engineering)
- **Publication / Version Date:** `2024-12-19`
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary`
- **Factual Scope & Caveats Supported:** Verifies Claim `C02-1` and `C02-4`: primary AI engineering documentation defining workflows vs. autonomous agents that dynamically direct their own tool calls, explaining compounding error risks across autonomous steps, and recommending sandboxing, guardrails, human checkpoints, and thorough testing before production use. **Caveat:** Vendor engineering guidance focused on architectural reliability patterns; pair with OWASP/NIST for vendor-neutral security standards.

### `S-02-6`
- **Topic ID:** `02_hidden_risks-of-ai-agents`
- **Exact Title:** A practical guide to building agents
- **Exact Verified URL:** https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf
- **Publisher:** OpenAI
- **Publication / Version Date:** `2025-04-17`
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary`
- **Factual Scope & Caveats Supported:** Verifies Claim `C02-1` and `C02-4`: primary engineering guide detailing tool-connected agent architectures, layered guardrails, risk-tiered human intervention/approval for high-impact or irreversible actions, and observability/logging. **Caveat:** Vendor engineering guide; keep script framing vendor-neutral. *(Cross-reference `S-05-1` OWASP `LLM01` and `S-05-4` NIST AI 100-2e2025 for Claim `C02-3` indirect prompt injection.)*

---

## Topic `03`: AI Hallucinations: When Models Make Things Up (`03_ai-hallucination`)

**Target File:** `content/scripts/03_ai-hallucination_draft.md`

### `S-03-1`
- **Topic ID:** `03_ai-hallucination`
- **Exact Title:** Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile (NIST AI 600-1 — Section 2.2: Confabulation)
- **Exact Verified URL:** https://doi.org/10.6028/NIST.AI.600-1
- **Publisher:** National Institute of Standards and Technology (NIST)
- **Publication / Version Date:** `2024-07-26`
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary_or_institutional`
- **Factual Scope & Caveats Supported:** Verifies Claim `C03-1` and `C03-4`: Section 2.2 formally defines **confabulation** (*"colloquially also referred to as 'hallucinations' or 'fabrications'"*) as generative AI systems generating and confidently presenting erroneous or false content, including outputs diverging from inputs or contradicting prior context. Directly supports noting "confabulation" in YouTube descriptions for technical precision. **Caveat:** Confabulation occurs across GAI outputs and contexts; fluency does not imply factual verification.

### `S-03-2`
- **Topic ID:** `03_ai-hallucination`
- **Exact Title:** Artificial Intelligence Risk Management Framework (AI RMF 1.0)
- **Exact Verified URL:** https://doi.org/10.6028/NIST.AI.100-1
- **Publisher:** National Institute of Standards and Technology (NIST)
- **Publication / Version Date:** `2023-01-26`
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary_or_institutional`
- **Factual Scope & Caveats Supported:** Verifies Claim `C03-4`: establishes human oversight, accountability, and context-appropriate risk management practices for high-consequence deployments (medical, legal, financial, and formal research workflows). **Caveat:** Risk controls depend on domain stakes; independent primary-source verification remains essential.

### `S-03-3`
- **Topic ID:** `03_ai-hallucination`
- **Exact Title:** Why Language Models Hallucinate
- **Exact Verified URL:** https://arxiv.org/abs/2509.04664 *(OpenAI research post: https://openai.com/index/why-language-models-hallucinate/)*
- **Publisher:** OpenAI / arXiv
- **Publication / Version Date:** `2025-09-04` (arXiv) / `2025-09-05` (OpenAI)
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary`
- **Factual Scope & Caveats Supported:** Verifies Claim `C03-2` and `C03-3`: primary AI lab research analyzing why language models produce confident fabrications due to statistical next-token generation objectives and evaluation incentives that penalize abstention less than guessing. **Caveat:** Avoid quoting single-model hallucination percentages without exact model versions, dates, and benchmark protocols.

### `S-03-4`
- **Topic ID:** `03_ai-hallucination`
- **Exact Title:** A Survey on Hallucination in Large Language Models: Principles, Taxonomy, Challenges, and Open Questions (Huang et al.)
- **Exact Verified URL:** https://arxiv.org/abs/2311.05232 *(DOI: https://doi.org/10.48550/arXiv.2311.05232)*
- **Publisher:** arXiv / ACM Transactions on Information Systems (TOIS)
- **Publication / Version Date:** `2023-11` (arXiv preprint); `2024-01` (ACM TOIS)
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary`
- **Factual Scope & Caveats Supported:** Verifies Claim `C03-2` and `C03-3`: peer-reviewed taxonomy distinguishing *factuality hallucination* (contradicting real-world facts) from *faithfulness hallucination* (diverging from user instructions or retrieved source context)—directly backing our caveat that **retrieved context or citations are not proof of accuracy** because models can still misread or misquote provided passages. **Caveat:** No single mitigation (prompting, RAG, decoding, or evaluation) eliminates hallucinations completely.

### `S-03-5`
- **Topic ID:** `03_ai-hallucination`
- **Exact Title:** Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (Lewis et al.)
- **Exact Verified URL:** https://arxiv.org/abs/2005.11401
- **Publisher:** NeurIPS 2020 / arXiv
- **Publication / Version Date:** `2020-05` (arXiv) / `2020` (NeurIPS)
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary`
- **Factual Scope & Caveats Supported:** Verifies Claim `C03-3`: foundational paper introducing RAG (combining parametric LLM memory with non-parametric external retrieval) and demonstrating improved factuality and provenance relative to parametric-only models on knowledge-intensive tasks. **Caveat:** RAG reduces reliance on memorized weights but remains bounded by retrieval accuracy and model faithfulness; never frame RAG as a complete hallucination cure.

---

## Topic `04`: One API Authorization Bug Can Expose Other Users' Data (`04_bola-api-authorization`)

**Target File:** `content/scripts/04_bola-api-authorization_draft.md`

### `S-04-1`
- **Topic ID:** `04_bola-api-authorization`
- **Exact Title:** OWASP API Security Top 10 (2023) — API1:2023 Broken Object Level Authorization
- **Exact Verified URL:** https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/
- **Publisher:** OWASP Foundation
- **Publication / Version Date:** `2023` (2023 Edition)
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary_or_institutional`
- **Factual Scope & Caveats Supported:** Verifies Claim `C04-1` and `C04-3`: defines `API1:2023 Broken Object Level Authorization` (BOLA) as the #1 risk in the 2023 OWASP API Security Top 10—occurring when endpoints expose object identifiers without enforcing object-level authorization checks—and recommends server-side ownership checks on every function accessing a data source via user input, plus automated authorization tests. **Caveat:** Random/opaque IDs (e.g., UUIDs) reduce predictability as defense in depth but **never** replace server-side authorization checks. Strictly defensive framing; fictional local-lab examples only.

### `S-04-2`
- **Topic ID:** `04_bola-api-authorization`
- **Exact Title:** OWASP Cheat Sheet Series — Authorization Cheat Sheet
- **Exact Verified URL:** https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
- **Publisher:** OWASP Foundation (Cheat Sheet Series)
- **Publication / Version Date:** `unspecified` (living standard documentation)
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary_or_institutional`
- **Factual Scope & Caveats Supported:** Verifies Claim `C04-2` and `C04-3`: defines authentication (identity) vs. authorization (access decisions), mandates server-side enforcement on every request, and establishes **deny-by-default** ("least privilege / default deny") policy design. **Caveat:** Authorization must be enforced server-side regardless of API style (REST, GraphQL, RPC).

### `S-04-3`
- **Topic ID:** `04_bola-api-authorization`
- **Exact Title:** OWASP Web Security Testing Guide (WSTG v4.2) — Testing for Insecure Direct Object References (WSTG-ATHZ-04)
- **Exact Verified URL:** https://wstg.owasp.org/v4.2/4-Web_Application_Security_Testing/05-Authorization_Testing/04-Testing_for_Insecure_Direct_Object_References/
- **Publisher:** OWASP Foundation
- **Publication / Version Date:** `unspecified` (WSTG v4.2)
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary_or_institutional`
- **Factual Scope & Caveats Supported:** Verifies Claim `C04-1`, `C04-3`, and `C04-4`: documents the close relationship between IDOR and object-level authorization failures and outlines structured verification testing for unauthorized cross-user object access. **Caveat:** Testing must be conducted strictly in authorized local labs, staging environments, or systems with explicit written permission; zero live target URLs or exploit scripts in content.

### `S-04-4`
- **Topic ID:** `04_bola-api-authorization`
- **Exact Title:** CWE-639: Authorization Bypass Through User-Controlled Key
- **Exact Verified URL:** https://cwe.mitre.org/data/definitions/639.html
- **Publisher:** MITRE Corporation (Common Weakness Enumeration)
- **Publication / Version Date:** `unspecified` (living CWE catalog)
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary_or_institutional`
- **Factual Scope & Caveats Supported:** Verifies Claim `C04-1` and `C04-3`: formal weakness definition mapping user-controlled object identifiers to authorization bypass (underlying weakness behind BOLA/IDOR) and reinforcing server-side ownership validation. **Caveat:** Recommended as a secondary developer citation in YouTube Shorts descriptions and Carousel Slide 6.

---

## Topic `05`: Prompt Injection Explained (`05_prompt-injection`)

**Target File:** `content/scripts/05_prompt-injection_draft.md`

### `S-05-1`
- **Topic ID:** `05_prompt-injection`
- **Exact Title:** OWASP Top 10 for LLM Applications — LLM01 Prompt Injection
- **Exact Verified URL:** https://genai.owasp.org/llmrisk/llm01-prompt-injection/ *(Top 10 hub: https://genai.owasp.org/llm-top-10/)*
- **Publisher:** OWASP GenAI Security Project
- **Publication / Version Date:** `2024-11-18` (2025 Edition: `LLM01:2025`); retained as `LLM01:2026` (`2026-08`/`2026-09`)
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary_or_institutional`
- **Factual Scope & Caveats Supported:** Verifies Claim `C05-1`, `C05-2`, and `C05-4`: defines direct vs. indirect prompt injection (untrusted external content such as web pages, documents, or emails altering model behavior), explains elevated impact when connected to private data or tools, and prescribes least-privilege tool scoping, privilege separation, and human approval for sensitive operations. **Caveat:** Zero copy-pasteable exploit payloads or jailbreak strings in content.

### `S-05-2`
- **Topic ID:** `05_prompt-injection`
- **Exact Title:** Exercise caution when building off LLMs
- **Exact Verified URL:** https://www.ncsc.gov.uk/blog-post/exercise-caution-when-building-off-llms
- **Publisher:** UK National Cyber Security Centre (NCSC)
- **Publication / Version Date:** `2023-08-30`
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary_or_institutional`
- **Factual Scope & Caveats Supported:** Verifies Claim `C05-2`, `C05-3`, and `C05-4`: explains that LLMs inherently struggle to separate instructions from data provided to complete those instructions, warns against trusting LLMs with high-privilege transactions unchecked, and advises treating LLM components with architectural caution. **Caveat:** Strictly defensive framing; explain the architectural root cause without attack demonstrations.

### `S-05-3`
- **Topic ID:** `05_prompt-injection`
- **Exact Title:** Prompt injection is not SQL injection (it may be worse)
- **Exact Verified URL:** https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection-it-may-be-worse
- **Publisher:** UK National Cyber Security Centre (NCSC)
- **Publication / Version Date:** `2025-12-08`
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary_or_institutional`
- **Factual Scope & Caveats Supported:** Verifies Claim `C05-3` and `C05-4`: directly confirms why prompt injection may never be completely "solved" like parameterized SQL queries, reinforcing our core guardrail that **no single system prompt or input filter solves prompt injection** and that engineering teams must rely on deterministic architectural controls, data isolation, and strict tool/API limits. **Caveat:** Directly answers editorial question #2 on contrasting SQL injection vs. prompt injection (useful as a concise YouTube description note).

### `S-05-4`
- **Topic ID:** `05_prompt-injection`
- **Exact Title:** Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations (NIST AI 100-2e2025)
- **Exact Verified URL:** https://doi.org/10.6028/NIST.AI.100-2e2025
- **Publisher:** National Institute of Standards and Technology (NIST)
- **Publication / Version Date:** `2025-03-24`
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary_or_institutional`
- **Factual Scope & Caveats Supported:** Verifies Claim `C05-2` and `C05-3` (and `C02-3` for agents): formal institutional taxonomy categorizing direct and indirect prompt injection attacks against generative AI / LLM systems and documenting the limits of single-layer mitigations. **Caveat:** Supersedes the earlier `NIST AI 100-2e2023` initial version; cite `2025` final taxonomy.

### `S-05-5`
- **Topic ID:** `05_prompt-injection`
- **Exact Title:** Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile (NIST AI 600-1)
- **Exact Verified URL:** https://doi.org/10.6028/NIST.AI.600-1
- **Publisher:** National Institute of Standards and Technology (NIST)
- **Publication / Version Date:** `2024-07-26`
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary_or_institutional`
- **Factual Scope & Caveats Supported:** Verifies Claim `C05-4`: supports treating retrieved data as untrusted input, isolating privileged system operations, and maintaining human oversight and risk governance across LLM applications. **Caveat:** Layered controls reduce blast radius rather than guaranteeing zero injection attempts.

---

## Topic `06`: Why GPUs Became the Engine of Modern Computing (`06_why-gpus-power-modern-computing`)

**Target File:** `content/ideas/06_why-gpus-power-modern-computing.md`

### `S-06-1`
- **Topic ID:** `06_why-gpus-power-modern-computing`
- **Exact Title:** NVIDIA CUDA Programming Guide — Introduction (CPU vs. GPU Architecture, Parallel Throughput, & Memory Bandwidth)
- **Exact Verified URL:** https://docs.nvidia.com/cuda/cuda-programming-guide/index.html
- **Publisher:** NVIDIA Corporation
- **Publication / Version Date:** `unspecified` (living official architecture documentation)
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary`
- **Factual Scope & Caveats Supported:** Supports Key Questions 1–3: documents the core architectural divergence—CPUs devote substantial silicon to complex flow control and large caches for low-latency serial execution, whereas GPUs devote far more transistors to arithmetic/data-processing units to maximize parallel instruction throughput and memory bandwidth while hiding memory latency across thousands of concurrent threads. **Caveat:** Explain `CPU` (Central Processing Unit) and `GPU` (Graphics Processing Unit) on first use; avoid reducing performance solely to raw core counts, and explicitly note where CPUs still win (low-latency branching/sequential everyday OS and control tasks).

### `S-06-2`
- **Topic ID:** `06_why-gpus-power-modern-computing`
- **Exact Title:** NVIDIA Deep Learning Performance Guide — Matrix Multiplication Background User's Guide
- **Exact Verified URL:** https://docs.nvidia.com/deeplearning/performance/dl-performance-matrix-multiplication/index.html
- **Publisher:** NVIDIA Corporation
- **Publication / Version Date:** `unspecified` (living official technical documentation)
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary`
- **Factual Scope & Caveats Supported:** Supports Key Question 2: explains why dense matrix multiplications (GEMMs) dominate deep learning workloads and why both compute throughput (specialized matrix units / Tensor Cores) and memory bandwidth (feeding weights and activations to compute units without stalling) govern real-world performance. **Caveat:** Keep explanations architecture-general unless quoting a specific documented hardware generation and precision mode.

### `S-06-3`
- **Topic ID:** `06_why-gpus-power-modern-computing`
- **Exact Title:** A New Golden Age for Computer Architecture (John L. Hennessy & David A. Patterson, ACM Turing Lecture)
- **Exact Verified URL:** https://doi.org/10.1145/3282307
- **Publisher:** Communications of the ACM (Vol. 62, No. 2, pp. 48–60)
- **Publication / Version Date:** `2019-02`
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary`
- **Factual Scope & Caveats Supported:** Supports Key Questions 3 & 4: authoritative computer architecture analysis explaining the slowdown of Dennard scaling and general-purpose single-thread CPU scaling, and why domain-specific architectures (DSAs) and parallel accelerators emerged alongside general-purpose CPUs and GPUs for efficiency. **Caveat:** Frame specialized accelerators as complementary to CPUs/GPUs for targeted workloads, not universal CPU replacements.

### `S-06-4`
- **Topic ID:** `06_why-gpus-power-modern-computing`
- **Exact Title:** In-Datacenter Performance Analysis of a Tensor Processing Unit (Jouppi et al., ISCA 2017) & A Domain-Specific Architecture for Deep Neural Networks (CACM 2018)
- **Exact Verified URL:** https://arxiv.org/abs/1704.04760 *(Expanded CACM article: https://doi.org/10.1145/3154484)*
- **Publisher:** Google / ACM ISCA & Communications of the ACM
- **Publication / Version Date:** `2017-04` (arXiv / ISCA 2017); `2018` (CACM)
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary`
- **Factual Scope & Caveats Supported:** Supports Key Question 4: primary architectural case study demonstrating why custom matrix-focused accelerators (such as TPUs and similar AI ASICs) emerged alongside general-purpose GPUs to optimize performance-per-watt on neural-network matrix operations. **Caveat:** Do not cite 2017 TPU v1 benchmark ratios as current-generation comparisons; use strictly for architectural principles.

---

## Topic `07`: Passkeys Explained: Why Phishing-Resistant Login Matters (`07_passkeys-phishing-resistant-login`)

**Target File:** `content/ideas/07_passkeys-phishing-resistant-login.md`

### `S-07-1`
- **Topic ID:** `07_passkeys-phishing-resistant-login`
- **Exact Title:** Web Authentication: An API for accessing Public Key Credentials — Level 3 (and Level 2)
- **Exact Verified URL:** https://www.w3.org/TR/webauthn-3/ *(Level 2: https://www.w3.org/TR/webauthn-2/)*
- **Publisher:** World Wide Web Consortium (W3C)
- **Publication / Version Date:** `2026-08-25` (Level 3 W3C Recommendation); `2021-04-08` (Level 2 W3C Recommendation)
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary_or_institutional`
- **Factual Scope & Caveats Supported:** Supports Key Questions 1 & 2: official W3C protocol specification defining public-key cryptographic authentication where the private key stays on the authenticator (no shared secret sent across the network) and cryptographic responses are strictly bound to the relying party's exact origin/domain—blocking lookalike phishing sites. **Caveat:** Passkeys protect the login credential exchange against phishing/replay, but **do not** eliminate all account takeover vectors (e.g., malware on a compromised device or stolen active session cookies).

### `S-07-2`
- **Topic ID:** `07_passkeys-phishing-resistant-login`
- **Exact Title:** Passkeys (FIDO2 / Multi-Device & Device-Bound FIDO Credentials)
- **Exact Verified URL:** https://fidoalliance.org/passkeys/ *(Specifications overview: https://fidoalliance.org/specifications/)*
- **Publisher:** FIDO Alliance
- **Publication / Version Date:** `unspecified` (living official standard portal)
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary_or_institutional`
- **Factual Scope & Caveats Supported:** Supports Key Questions 1, 2, & 4: explains FIDO2 passkey architecture, the distinction between **device-bound passkeys** (non-exportable hardware keys/single device) and **synced passkeys** (cloud-synced across a user's devices via platform keychain/password manager), and account-recovery considerations when devices are lost. **Caveat:** Note practical tradeoffs: synced passkeys improve recovery and convenience, while fallback recovery channels (like weak SMS resets) can weaken overall account security if poorly designed.

### `S-07-3`
- **Topic ID:** `07_passkeys-phishing-resistant-login`
- **Exact Title:** NIST Special Publication 800-63B-4: Digital Identity Guidelines — Authentication and Authenticator Management (Revision 4)
- **Exact Verified URL:** https://doi.org/10.6028/NIST.SP.800-63b-4 *(CSRC landing page: https://csrc.nist.gov/pubs/sp/800/63/B/4/final)*
- **Publisher:** National Institute of Standards and Technology (NIST)
- **Publication / Version Date:** `2025-07-31`
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary_or_institutional`
- **Factual Scope & Caveats Supported:** Supports Key Questions 2, 3, & 4: official federal digital identity standard defining phishing-resistant authenticators, Authenticator Assurance Levels (AALs), synced vs. device-bound authenticator considerations, and why cryptographic verifier-name/origin binding outperforms phishable OTP codes (SMS or manual TOTP codes typed into fake sites). **Caveat:** Explain `MFA` (Multi-Factor Authentication) and `OTP` (One-Time Password) on first use; avoid claiming SMS/TOTP are "useless"—frame passkeys as a stronger phishing-resistant upgrade.

### `S-07-4`
- **Topic ID:** `07_passkeys-phishing-resistant-login`
- **Exact Title:** Implementing Phishing-Resistant MFA (Fact Sheet)
- **Exact Verified URL:** https://www.cisa.gov/sites/default/files/2023-01/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf
- **Publisher:** Cybersecurity and Infrastructure Security Agency (CISA)
- **Publication / Version Date:** `2022-10-31`
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary_or_institutional`
- **Factual Scope & Caveats Supported:** Supports Key Question 3: clearly compares FIDO/WebAuthn phishing-resistant MFA against conventional MFA forms (SMS codes, voice calls, push prompts, and typed authenticator-app codes) that remain susceptible to adversary-in-the-middle phishing or MFA fatigue. **Caveat:** Defensive framing only; pair with device hygiene and session security reminders.

---

## Topic `08`: How Algorithmic Feeds Shape What Goes Viral Online (`08_algorithmic-feeds-and-virality`)

**Target File:** `content/ideas/08_algorithmic-feeds-and-virality.md`

### `S-08-1`
- **Topic ID:** `08_algorithmic-feeds-and-virality`
- **Exact Title:** How TikTok recommends videos #ForYou
- **Exact Verified URL:** https://newsroom.tiktok.com/en-us/how-tiktok-recommends-videos-for-you
- **Publisher:** TikTok Newsroom (Official Platform Disclosure)
- **Publication / Version Date:** `2020-06-18`
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary`
- **Factual Scope & Caveats Supported:** Supports Key Questions 1 & 2: primary disclosure documenting how an interest-graph recommendation feed ranks videos primarily from user interactions (likes, shares, comments, accounts followed, and strong indicators like whether a user finishes watching a video from start to finish), video metadata (captions, sounds, hashtags), and lower-weight device/account settings—explicitly decoupling reach from follower count alone. **Caveat:** Proprietary ranking weights evolve continuously; clearly state this represents publicly disclosed signal categories, not a fixed formula.

### `S-08-2`
- **Topic ID:** `08_algorithmic-feeds-and-virality`
- **Exact Title:** Instagram Ranking Explained
- **Exact Verified URL:** https://about.instagram.com/blog/announcements/instagram-ranking-explained
- **Publisher:** Instagram / Meta (Adam Mosseri)
- **Publication / Version Date:** `2023-05-31`
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary`
- **Factual Scope & Caveats Supported:** Supports Key Questions 1 & 2: documents how modern platforms run multiple specialized ranking models across surfaces (e.g., follower-anchored Feed/Stories vs. discovery-oriented Reels/Explore) predicting probabilities of actions such as watching to completion, liking, saving, and sharing/sending. **Caveat:** Separate documented Meta ranking predictions from broader analytical commentary on creator incentives or polarization.

### `S-08-3`
- **Topic ID:** `08_algorithmic-feeds-and-virality`
- **Exact Title:** On YouTube's recommendation system
- **Exact Verified URL:** https://blog.youtube/inside-youtube/on-youtubes-recommendation-system/
- **Publisher:** YouTube Official Blog (Cristos Goodrow, VP of Engineering)
- **Publication / Version Date:** `2021-09-15`
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary`
- **Factual Scope & Caveats Supported:** Supports Key Questions 2 & 3: official engineering explanation of how recommendation systems balance click signals, watch time, and user-satisfaction surveys rather than relying purely on clicks—illustrating why optimization objectives directly shape what content gains distribution. **Caveat:** Clearly distinguish documented platform goals from analytical observation that engagement-optimized ranking can still reward emotional intensity or repetitive templates.

### `S-08-4`
- **Topic ID:** `08_algorithmic-feeds-and-virality`
- **Exact Title:** Deep Neural Networks for YouTube Recommendations (Paul Covington, Jay Adams, & Emre Sargin)
- **Exact Verified URL:** https://doi.org/10.1145/2959100.2959190
- **Publisher:** Google / ACM Conference on Recommender Systems (RecSys '16)
- **Publication / Version Date:** `2016-09`
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary`
- **Factual Scope & Caveats Supported:** Supports Key Questions 1 & 2: foundational primary engineering paper documenting the canonical two-stage modern recommender architecture (**candidate generation** from massive corpora followed by **ranking** using rich user/video interaction features and expected watch time). **Caveat:** Foundational 2016 architecture reference; note that production systems have evolved substantially since publication and remain proprietary.

---

## Topic `09`: How AI Automation Reshapes Entry-Level Tech and Knowledge Work (`09_ai-and-entry-level-work`)

**Target File:** `content/ideas/09_ai-and-entry-level-work.md`

### `S-09-1`
- **Topic ID:** `09_ai-and-entry-level-work`
- **Exact Title:** Gen-AI: Artificial Intelligence and the Future of Work (IMF Staff Discussion Note SDN/2024/001)
- **Exact Verified URL:** https://doi.org/10.5089/9798400262548.006 *(IMF eLibrary: https://www.elibrary.imf.org/view/journals/006/2024/001/006.2024.issue-001-en.xml)*
- **Publisher:** International Monetary Fund (IMF)
- **Publication / Version Date:** `2024-01-14`
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary_or_institutional`
- **Factual Scope & Caveats Supported:** Supports Editorial Angle & Key Question 1: foundational institutional macroeconomic framework distinguishing **AI task exposure** from **AI complementarity vs. substitution** across advanced, emerging, and developing economies—showing why AI affects tasks inside knowledge roles differently rather than uniformly erasing entire professions. **Caveat:** Avoid sensationalized blanket job-loss numbers; explicitly note wide variation across industries, roles, and regions (including emerging markets like Indonesia vs. advanced economies).

### `S-09-2`
- **Topic ID:** `09_ai-and-entry-level-work`
- **Exact Title:** OECD Employment Outlook 2023: Artificial Intelligence and the Labour Market
- **Exact Verified URL:** https://doi.org/10.1787/08785bba-en
- **Publisher:** Organisation for Economic Co-operation and Development (OECD)
- **Publication / Version Date:** `2023-07-11`
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary_or_institutional`
- **Factual Scope & Caveats Supported:** Supports Key Questions 1, 3, & 4: institutional labor-market evidence examining how AI reshapes task composition, raises demand for human judgment, verification, and training/upskilling, and underscores policy/organizational responsibility for redesigning workplace learning. **Caveat:** Empirical labor effects lag technology adoption; treat forward projections with explicit uncertainty.

### `S-09-3`
- **Topic ID:** `09_ai-and-entry-level-work`
- **Exact Title:** The Future of Jobs Report 2025
- **Exact Verified URL:** https://reports.weforum.org/docs/WEF_Future_of_Jobs_Report_2025.pdf
- **Publisher:** World Economic Forum (WEF)
- **Publication / Version Date:** `2025-01-07`
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary_or_institutional`
- **Factual Scope & Caveats Supported:** Supports Key Questions 3 & 4: global employer survey documenting shifting skill priorities—rising emphasis on analytical thinking, AI literacy, resilience, and human verification/problem framing alongside routine-task automation. **Caveat:** Employer-survey projections reflect expectations, not guaranteed realized employment outcomes—label explicitly as employer survey findings if cited.

### `S-09-4`
- **Topic ID:** `09_ai-and-entry-level-work`
- **Exact Title:** Canaries in the Coal Mine? Six Facts about the Recent Employment Effects of Artificial Intelligence (Erik Brynjolfsson, Bharat Chandar, & Ruyu Chen)
- **Exact Verified URL:** https://digitaleconomy.stanford.edu/publications/canaries-in-the-coal-mine/
- **Publisher:** Stanford Digital Economy Lab
- **Publication / Version Date:** `2025-08` *(initial release; updated 2026)*
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary_or_institutional`
- **Factual Scope & Caveats Supported:** Supports Key Questions 1, 2, & 4: primary empirical labor-market study analyzing high-frequency payroll data (ADP) to examine early-career/entry-level workers (ages 22–25) in highly AI-exposed fields such as software development—showing disproportionate early-career headwind where routine tasks are automated compared with more experienced workers whose domain context and review judgment complement AI. **Caveat:** Study is U.S. payroll-data based and reflects early adoption dynamics; do not extrapolate U.S. figures verbatim to Indonesia or claim universal collapse of junior roles.

### `S-09-5`
- **Topic ID:** `09_ai-and-entry-level-work`
- **Exact Title:** Stack Overflow Developer Survey (AI Section — Adoption, Trust, & Verification)
- **Exact Verified URL:** https://survey.stackoverflow.co/
- **Publisher:** Stack Overflow
- **Publication / Version Date:** `unspecified` (annual primary developer survey portal; 2024–2026 editions)
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary`
- **Factual Scope & Caveats Supported:** Supports Key Questions 2 & 3: large-scale primary developer survey tracking widespread adoption of AI coding tools alongside persistent skepticism toward AI output accuracy—underscoring why debugging, code review, problem framing, and verification remain critical human skills. **Caveat:** Before quoting any exact percentage from a specific survey year, human editor must open the target edition page on `survey.stackoverflow.co` and record the exact year and sample size.

---

## Topic `10`: RAG Explained: How AI Connects to External Knowledge (`10_rag-retrieval-augmented-generation`)

**Target File:** `content/ideas/10_rag-retrieval-augmented-generation.md`

### `S-10-1`
- **Topic ID:** `10_rag-retrieval-augmented-generation`
- **Exact Title:** Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (Patrick Lewis et al.)
- **Exact Verified URL:** https://arxiv.org/abs/2005.11401
- **Publisher:** NeurIPS 2020 / arXiv
- **Publication / Version Date:** `2020-05` (arXiv) / `2020` (NeurIPS)
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary`
- **Factual Scope & Caveats Supported:** Supports Key Question 1: original primary research paper introducing Retrieval-Augmented Generation (`RAG`), combining a pre-trained parametric language model with a non-parametric dense retrieval index so models can access updatable external knowledge with improved provenance. **Caveat:** Explain `RAG` and `LLM` on first use; clearly state that retrieved context improves traceability but does not guarantee verified truth.

### `S-10-2`
- **Topic ID:** `10_rag-retrieval-augmented-generation`
- **Exact Title:** Retrieval-Augmented Generation for Large Language Models: A Survey (Yunfan Gao et al.)
- **Exact Verified URL:** https://arxiv.org/abs/2312.10997
- **Publisher:** arXiv
- **Publication / Version Date:** `2023-12-18` (v1) / `2024-03-27` (v5)
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary`
- **Factual Scope & Caveats Supported:** Supports Key Questions 1, 2, & 4: comprehensive academic taxonomy covering the RAG pipeline—document **chunking**, **embeddings**, vector retrieval, **reranking**, and generation—plus systematic failure modes (irrelevant retrieval, missing context, conflicting or stale documents, and faithfulness errors where the LLM ignores or distorts retrieved passages). **Caveat:** Explicitly distinguish retrieval errors ("wrong/outdated source fetched") from generation errors ("right source fetched, model misread it").

### `S-10-3`
- **Topic ID:** `10_rag-retrieval-augmented-generation`
- **Exact Title:** Introducing Contextual Retrieval
- **Exact Verified URL:** https://www.anthropic.com/news/contextual-retrieval
- **Publisher:** Anthropic (Engineering)
- **Publication / Version Date:** `2024-09-19`
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary`
- **Factual Scope & Caveats Supported:** Supports Key Questions 2 & 4: primary engineering breakdown illustrating why naive chunking strips surrounding document context and degrades retrieval quality, and how hybrid search (semantic embeddings + keyword/BM25) plus reranking improve retrieval precision. **Caveat:** Do not quote vendor benchmark percentage gains without exact test-suite conditions; use for clear architectural explanation of chunking and ranking failure modes.

### `S-10-4`
- **Topic ID:** `10_rag-retrieval-augmented-generation`
- **Exact Title:** Retrieval-augmented generation (RAG) and indexes in Microsoft Foundry
- **Exact Verified URL:** https://learn.microsoft.com/en-us/azure/foundry/concepts/retrieval-augmented-generation
- **Publisher:** Microsoft Learn
- **Publication / Version Date:** `unspecified` (living official engineering documentation)
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary`
- **Factual Scope & Caveats Supported:** Supports Key Questions 1, 2, & 3: clear engineering guide contrasting RAG (grounding runtime responses in fresh, private, or frequently changing indexed documents) vs. fine-tuning (adapting style, tone, format, or narrow task behavior). **Caveat:** Keep explanations cloud-agnostic in scripts and carousels; never echo marketing phrasing that implies RAG "eliminates" hallucinations.

### `S-10-5`
- **Topic ID:** `10_rag-retrieval-augmented-generation`
- **Exact Title:** Comparing Retrieval Augmented Generation and Fine-Tuning (AWS Prescriptive Guidance)
- **Exact Verified URL:** https://docs.aws.amazon.com/prescriptive-guidance/latest/generative-ai-on-aws/rag-vs-fine-tuning.html
- **Publisher:** Amazon Web Services (AWS)
- **Publication / Version Date:** `unspecified` (living official engineering documentation)
- **Access Date:** `2026-12-07`
- **Trust Tier:** `primary`
- **Factual Scope & Caveats Supported:** Supports Key Question 3: authoritative engineering comparison of RAG vs. fine-tuning across data freshness, auditability/source citation, operational cost, and when the two patterns complement each other. **Caveat:** Maintain editorial discipline—RAG reduces ungrounded guesses when the knowledge base is clean and current, but stale, incomplete, or conflicting documents still produce inaccurate answers.

---

## Cross-Topic Editorial Guardrails for Downstream Workers

1. **Zero Unverified Statistics:** Do not insert exact percentages (hallucination rates, breach counts, job-loss percentages, or RAG accuracy lifts) unless a human editor opens the specific primary document above and logs the exact figure, sample/benchmark scope, and year in the package's Claim Register.
2. **Version-Sensitive Standards (Checked `2026-12-07`):**
   - **OWASP Top 10 for LLM Applications:** Cite edition year explicitly if referencing codes (`LLM06:2025` vs. `LLM03:2026` for Excessive Agency; `LLM01` in both 2025 and 2026 for Prompt Injection).
   - **W3C WebAuthn:** Level 3 reached W3C Recommendation on `2026-08-25` (Level 2: `2021-04-08`).
   - **NIST Digital Identity:** NIST SP 800-63B Revision 4 (`800-63B-4`) finalized `2025-07-31`.
   - **NIST Adversarial ML:** `NIST AI 100-2e2025` finalized `2025-03-24`.
3. **Strict Defensive & Non-Silver-Bullet Framing:** Across Topics `02`, `03`, `04`, `05`, `07`, and `10`, explicitly state that no single control (prompt rule, filter, RAG, passkey, or opaque ID) eliminates all risk; security and accuracy require layered verification and architecture.
