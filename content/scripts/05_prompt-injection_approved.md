# Approved Master Script Package: Prompt Injection Explained

**Topic ID:** `05_prompt-injection`  
**Pillar:** AI / Cybersecurity  
**Series:** Security in 40 Seconds / AI Explained  
**Audience:** Developers and general technology audience  
**Status:** APPROVED FOR RECORDING  
**Sign-off:** Repository Owner (2026-12-07) — primary sources verified & script approved  
**Target Duration:** 35–45 seconds  
**Format:** Short Video (9:16 Vertical) + Companion Carousel (ID & EN)  
**Idea Reference:** `content/ideas/05_prompt-injection.md`  
**Source Register Reference:** `research/sources/primary-sources-register.md` (`S-05-1`–`S-05-5`)  
**Benchmark Patterns Applied:** `research/sources/niche-benchmark-references.md` — `B-01` (2–4s visual rhythm, crisp cold open), `B-02` (visual-first token-stream diagram), `B-04` (calm defensive security tone), `B-07` & `B-08` (natural Indonesian developer voice), `B-13`–`B-18` (3-layer 0–3s Real-World Stakes hook & platform packaging), `B-19`–`B-22` (6-slide high-save carousel playbook)

---

## 1. Canonical Research Brief

### Central Thesis
Prompt injection happens because language models process developer instructions and untrusted user or retrieved content inside the same text stream—making prompt-only rules or single filters unreliable, and requiring architectural defenses that isolate untrusted data, constrain tool permissions, and gate sensitive actions behind explicit human approval.

### Claim Register (Primary Sources Verified `2026-12-07`)

| Claim ID | Claim | Status | Verified Source ID & URL | Publication / Access Date | Caveats & Scope |
|---|---|---|---|---|---|
| `C05-1` | Prompt injection (`LLM01:2025` / `LLM01:2026` in the OWASP Top 10 for LLM Applications) occurs when untrusted input introduces instructions that conflict with or override an AI application's intended behavior, with heightened impact when the app accesses private context or external tools. | `VERIFIED` | `S-05-1` (https://genai.owasp.org/llmrisk/llm01-prompt-injection/) | `2024-11-18` (2025 Ed.) & `2026-08`/`2026-09` (2026 Ed.) / Accessed `2026-12-07` | Strictly conceptual, defensive explanation; zero copy-pasteable injection strings or jailbreak templates. |
| `C05-2` | Direct prompt injection enters through a user's own prompt to the application, whereas indirect prompt injection hides conflicting instructions inside external content the application retrieves—such as web pages, emails, or uploaded documents. | `VERIFIED` | `S-05-1` (https://genai.owasp.org/llmrisk/llm01-prompt-injection/), `S-05-2` (https://www.ncsc.gov.uk/blog-post/exercise-caution-when-building-off-llms), `S-05-4` (https://doi.org/10.6028/NIST.AI.100-2e2025) | `2024-11-18`/`2026`, `2023-08-30`, `2025-03-24` / Accessed `2026-12-07` | Both vectors arise from the same shared instruction/data processing boundary in LLMs. |
| `C05-3` | Because current Large Language Models (LLMs) process developer instructions and untrusted text within the same token stream without a strict deterministic boundary like parameterized SQL queries, no single system prompt or input filter completely solves prompt injection. | `VERIFIED` | `S-05-2` (https://www.ncsc.gov.uk/blog-post/exercise-caution-when-building-off-llms), `S-05-3` (https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection-it-may-be-worse), `S-05-4` (https://doi.org/10.6028/NIST.AI.100-2e2025) | `2023-08-30`, `2025-12-08`, `2025-03-24` / Accessed `2026-12-07` | Explicitly avoid claiming any single prompt wording, delimiter, or classifier eliminates prompt injection. |
| `C05-4` | Architectural risk reduction focuses on deterministic system design: treating all retrieved content as untrusted data, isolating data handling from privileged operations, enforcing least-privilege tool permissions, and requiring explicit human confirmation before sensitive actions. | `VERIFIED` | `S-05-1` (https://genai.owasp.org/llmrisk/llm01-prompt-injection/), `S-05-3` (https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection-it-may-be-worse), `S-05-5` (https://doi.org/10.6028/NIST.AI.600-1) | `2024-11-18`/`2026`, `2025-12-08`, `2024-07-26` / Accessed `2026-12-07` | Layered architectural controls reduce blast radius and exposure rather than guaranteeing zero injection attempts. |

### Verified Primary Source Register (Excerpt)
- **`S-05-1`:** OWASP GenAI Security Project — *OWASP Top 10 for LLM Applications: LLM01 Prompt Injection* (`LLM01:2025` / `LLM01:2026`) — https://genai.owasp.org/llmrisk/llm01-prompt-injection/ *(Top 10 hub: https://genai.owasp.org/llm-top-10/)* *(Accessed `2026-12-07`)*
- **`S-05-2`:** UK National Cyber Security Centre (NCSC) — *Exercise caution when building off LLMs* (`2023-08-30`) — https://www.ncsc.gov.uk/blog-post/exercise-caution-when-building-off-llms *(Accessed `2026-12-07`)*
- **`S-05-3`:** UK National Cyber Security Centre (NCSC) — *Prompt injection is not SQL injection (it may be worse)* (`2025-12-08`) — https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection-it-may-be-worse *(Accessed `2026-12-07`)*
- **`S-05-4`:** NIST — *Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations (`NIST AI 100-2e2025`)* (`2025-03-24`) — https://doi.org/10.6028/NIST.AI.100-2e2025 *(Accessed `2026-12-07`)*
- **`S-05-5`:** NIST — *Generative Artificial Intelligence Profile (`NIST AI 600-1`)* (`2024-07-26`) — https://doi.org/10.6028/NIST.AI.600-1 *(Accessed `2026-12-07`)*

### Caveats, Uncertainty & Safety Guardrails
- **No false claim of a complete fix:** Explicitly state that no single system prompt or input filter solves prompt injection completely.
- **Strictly defensive framing (`B-04`):** Explain direct vs. indirect vectors and architectural mitigations conceptually; zero exploit strings, jailbreak templates, or attack instructions.
- **SQL injection note (description-only context):** Per UK NCSC (`S-05-3`), unlike SQL injection (mitigated by strict code/data separation via parameterized queries), LLM token streams do not natively enforce that boundary—reinforcing why deterministic architectural controls around tools and approvals are critical.

---

## 2. Indonesian Version (ID)

### 3-Layer 0–3s Hook Gate (`B-01`, `B-02`, `B-13`, `B-16`)
- **Hook Archetype:** Concrete Real-World Stakes
- **Visual Hook (`00:00`):** Clean document icon slides into an AI summarizer frame on frame 1; an abstract highlighted line pulses amber and redirects the app arrow (zero exploit text).
- **Mute-First Text Hook (`00:00`):** `Dokumen Mengubah Perintah AI?`
- **Verbal Hook (00:00 – 00:05):**
> "Bagaimana kalau dokumen yang kamu minta diringkas AI justru diam-diam memberi perintah baru ke sistemnya?"

### Narration (00:05 – 00:37)
> "Itulah *prompt injection*: saat input tidak tepercaya menyisipkan instruksi yang bertabrakan dengan aturan aplikasi AI. Bentuknya ada dua: *direct* berasal langsung dari input pengguna, sementara *indirect* bersembunyi di konten luar yang diambil sistem—seperti halaman web atau dokumen. Karena *Large Language Model* (model bahasa besar) membaca instruksi sistem dan data luar dalam satu aliran teks, semua konten yang diambil tetap input tidak tepercaya—apalagi jika AI terhubung ke data privat atau *tools*. Mengandalkan larangan di prompt atau satu filter saja tidak cukup menyelesaikannya. Kuncinya di arsitektur: isolasi data, batasi hak akses *tools*, dan wajibkan persetujuan manusia untuk aksi sensitif."

### Call to Action (00:37 – 00:45)
> "Menurutmu, seberapa siap aplikasi AI saat ini menghadapi instruksi tersembunyi dari dokumen luar? Bahas di komentar!"

### ID Production & Narration Notes (`B-07`, `B-08`)
- **Word count:** Hook 15 words | Narration 99 words | CTA 16 words | Total 130 words (~40–45s at natural conversational pace).
- **Acronyms / terms explained on first use:** `prompt injection` (saat input tidak tepercaya menyisipkan instruksi yang bertabrakan dengan aturan aplikasi AI), `Large Language Model` (model bahasa besar).
- **Pronunciation guide:** `prompt injection` (prom in-jek-syen), `direct` (day-rek), `indirect` (in-day-rek), `Large Language Model` (larj leng-gwij mo-del).

---

## 3. English Version (EN)

### 3-Layer 0–3s Hook Gate (`B-01`, `B-02`, `B-13`, `B-16`)
- **Hook Archetype:** Concrete Real-World Stakes
- **Visual Hook (`00:00`):** Identical frame-1 visual: document enters AI summary box and an abstract highlighted line shifts the app's direction arrow.
- **Mute-First Text Hook (`00:00`):** `Hidden Instructions in Docs?`
- **Verbal Hook (00:00 – 00:05):**
> "What if a document you ask an AI to summarize quietly slips conflicting instructions into the app?"

### Narration (00:05 – 00:37)
> "That is prompt injection: when untrusted input introduces instructions that clash with an AI application's intended behavior. Direct injection comes straight from a user's prompt, while indirect injection hides inside external content the system retrieves—like web pages, emails, or uploaded files. Because Large Language Models, or LLMs, process developer instructions and retrieved text in the same token stream, retrieved content is always untrusted input—especially when the app accesses private context or tools. No single system prompt or filter completely solves this. Stronger defense happens in the architecture: isolate untrusted data, constrain tool permissions, and require explicit human approval for sensitive actions."

### Call to Action (00:37 – 00:45)
> "How are teams around you designing AI apps to treat retrieved data as untrusted? Share your thoughts below."

### EN Production & Narration Notes (`B-01`, `B-04`)
- **Word count:** Hook 17 words | Narration 103 words | CTA 18 words | Total 138 words (~41–45s at natural editorial pace).
- **Acronyms / terms explained on first use:** `LLM` (Large Language Models), `prompt injection` (defined cleanly in the opening sentence).
- **Delivery cadence:** Crisp contrast between "No single system prompt or filter completely solves this" and "Stronger defense happens in the architecture."

---

## 4. Companion Carousel Outline (6 Slides — ID & EN, `B-19`–`B-22`)

- **Format:** 4:5 portrait (`1080×1350`) minimalist editorial carousel; `<= 50 words` per slide, strictly schematic (zero exploit strings).
- **Status:** APPROVED FOR DESIGN & PRODUCTION.

### Slide 1 — Hook Cover
- **ID Headline:** Prompt Injection Dijelaskan dengan Sederhana
- **ID Subtext:** Kenapa konten yang dibaca AI bisa bentrok dengan aturan asli aplikasinya—dan cara merancang pertahanannya. *(Geser ->)*
- **EN Headline:** Prompt Injection, Explained Clearly
- **EN Subtext:** Why untrusted content read by an AI can clash with app rules—and how to defend architecturally. *(Swipe ->)*
- **Visual Direction:** Minimalist editorial cover showing two converging ribbons (`System Rules` + `Untrusted Data`) entering one clean prism labeled `LLM`.

### Slide 2 — Context / Contrast: Direct vs. Indirect
- **ID Headline:** 2 Bentuk Prompt Injection
- **ID Copy:**
  - **Direct:** instruksi yang bertabrakan datang langsung dari input pengguna.
  - **Indirect:** instruksi tersembunyi di konten eksternal yang diambil aplikasi (halaman web, email, atau file).
- **EN Headline:** Direct vs. Indirect Prompt Injection
- **EN Copy:**
  - **Direct:** conflicting instructions arrive directly from a user's prompt.
  - **Indirect:** conflicting instructions hide inside retrieved external content (web pages, emails, or files).
- **Visual Direction:** Two clean horizontal lanes (`User Prompt -> App` vs. `Web/Email/Doc -> Retrieval -> App`). Zero attack payload strings.

### Slide 3 — Visual Mechanism: One Shared Token Stream
- **ID Headline:** Kenapa Konten yang Diambil Tetap Tidak Tepercaya?
- **ID Copy:** *Large Language Model* (LLM) memproses instruksi pengembang dan teks eksternal dalam satu aliran token yang sama. Dampaknya makin tinggi jika aplikasi terhubung ke data privat atau *tools*.
- **EN Headline:** Why Retrieved Content Is Untrusted Input
- **EN Copy:** Large Language Models (LLMs) process developer instructions and retrieved text in one shared token stream. Risk rises sharply when the app connects to private context or tools.
- **Visual Direction:** Clean schematic `[Developer Rules | Retrieved Text]` merging inside one unified `LLM Token Stream` box pointing toward `Private Context / Tools`.

### Slide 4 — Explicit Limits: Why Prompt-Only Defenses Fail
- **ID Headline:** Larangan di Prompt & Satu Filter Tidak Cukup
- **ID Copy:** Menambah aturan keras di *system prompt* atau satu filter input bisa membantu, tetapi **tidak pernah menyelesaikan prompt injection sepenuhnya** karena model tidak punya pemisah keras antara instruksi dan data.
- **EN Headline:** Why Prompt-Only Rules Are Insufficient
- **EN Copy:** Stricter system-prompt wording or a single input filter can help, but **no single prompt or filter completely solves prompt injection** because models lack a strict control/data boundary.
- **Visual Direction:** Thin dotted fence labeled `System Prompt / 1 Filter` paired with a clear editorial badge: `Helpful layer ≠ Complete boundary`.

### Slide 5 — Actionable Architecture Checklist (Primary Save Trigger)
- **ID Headline:** 3 Prinsip Pertahanan di Level Arsitektur
- **ID Copy:**
  1. **Isolasi data:** perlakukan semua konten luar sebagai input tidak tepercaya.
  2. **Batasi *tools*:** terapkan hak akses minimal pada tiap integrasi.
  3. **Persetujuan manusia:** wajibkan konfirmasi eksplisit sebelum aksi sensitif.
- **EN Headline:** 3 Architectural Defenses Against Prompt Injection
- **EN Copy:**
  1. **Isolate data:** treat all retrieved content as untrusted data.
  2. **Constrain tools:** apply least-privilege permissions to every tool.
  3. **Require approval:** gate sensitive actions behind explicit human confirmation.
- **Visual Direction:** Scannable 3-layer defense diagram (`Untrusted Data Zone -> Scoped Tool Layer -> Human Approval Gate -> Sensitive Actions`) optimized for team saves and shares.

### Slide 6 — Takeaway, Verified Sources & CTA
- **ID Headline:** Rancang Sistem Aman Meski Inputnya Bermusuhan
- **ID Copy:** Simpan carousel ini untuk review arsitektur aplikasi AI timmu. Bagaimana tim di sekitarmu membatasi risiko input eksternal? Tulis di komentar!
- **ID Sources:** *Referensi: OWASP Top 10 for LLM Apps (LLM01:2025/2026), UK NCSC (2023 & 2025), NIST AI 100-2e2025, NIST AI 600-1 (2024).*
- **EN Headline:** Design for Safety Even When Inputs Are Untrusted
- **EN Copy:** Save this for your next AI architecture review. How is your team handling untrusted retrieved data? Share below.
- **EN Sources:** *Sources: OWASP Top 10 for LLM Apps (LLM01:2025/2026), UK NCSC (2023 & 2025), NIST AI 100-2e2025, NIST AI 600-1 (2024).*
- **Visual Direction:** Clean brand closing card (`The Digital Frontier — Understand Tomorrow, Today.`) with compact source footer bar.

---

## 5. 9:16 Vertical Storyboard Table (2–4s Visual Beats, `B-01`, `B-02`, `B-04`, `B-16`)

Visual states shift every **2–4 seconds** with mute-first kinetic overlays (`3–5 words`, center safe zone, zero exploit text).

| Time | Scene / Visual Beat | Visual Direction (1080×1920, 9:16) | On-Screen Overlay (Mute-First) |
|---|---|---|---|
| 00:00 – 00:02 | Beat 1 — Hook Open | Instant frame-1 motion: clean document icon enters an AI summary box. | **ID:** `Minta AI Ringkas Dokumen...` <br> **EN:** `Ask AI to Summarize a Doc...` |
| 00:02 – 00:05 | Beat 2 — Hook Twist | Abstract highlighted bar inside the document pulses amber and bends the system output arrow (zero exploit strings). | **ID:** `Dokumen Mengubah Perintah?` <br> **EN:** `Hidden Conflicting Instructions?` |
| 00:05 – 00:09 | Beat 3 — Definition | Clean full-screen concept badge snaps in (`Prompt Injection`: Untrusted Input clashes with App Rules). | **ID:** `Prompt Injection` <br> **EN:** `Prompt Injection` |
| 00:09 – 00:12 | Beat 4 — Direct Vector | Top half of vertical split illuminates: `User Input -> App` labeled `Direct`. | **ID:** `Direct: Dari Input Pengguna` <br> **EN:** `Direct: User's Own Prompt` |
| 00:12 – 00:16 | Beat 5 — Indirect Vector | Bottom half illuminates: `Web / Email / File -> Retrieval -> App` labeled `Indirect`. | **ID:** `Indirect: Dari Konten Luar` <br> **EN:** `Indirect: Hidden in Retrieved Data` |
| 00:16 – 00:20 | Beat 6 — Shared Stream | Two colored streams (`App Rules` + `Retrieved Text`) merge into one single `LLM Token Stream` pipe. | **ID:** `Instruksi + Data = Satu Aliran` <br> **EN:** `Rules + Data = One Token Stream` |
| 00:20 – 00:24 | Beat 7 — Blast Radius | Unified stream branches cautiously toward two amber-framed targets: `Private Context` and `Tools`. | **ID:** `Risiko Naik Saat Akses Tools` <br> **EN:** `Higher Risk with Tools & Data` |
| 00:24 – 00:29 | Beat 8 — Defense Limit | Thin dotted barrier (`System Prompt / 1 Filter`) gets a calm editorial stamp: `Insufficient Alone`. | **ID:** `1 Prompt / Filter Tidak Cukup` <br> **EN:** `No Prompt or Filter Solves It` |
| 00:29 – 00:32 | Beat 9 — Arch Layer 1 | Structural blueprint builds upward: Layer 1 (`Isolate Untrusted Data`). | **ID:** `1. Isolasi Data Eksternal` <br> **EN:** `1. Isolate Untrusted Data` |
| 00:32 – 00:34 | Beat 10 — Arch Layer 2 | Layer 2 locks above: narrow scoped keyhole (`Constrain Tool Permissions`). | **ID:** `2. Batasi Hak Akses Tools` <br> **EN:** `2. Constrain Tool Permissions` |
| 00:34 – 00:37 | Beat 11 — Arch Layer 3 | Layer 3 locks on top: bold checkpoint (`Explicit Human Approval` before sensitive actions). | **ID:** `3. Persetujuan Manusia` <br> **EN:** `3. Explicit Human Approval` |
| 00:37 – 00:45 | Beat 12 — CTA End Card | Minimalist closing prompt inside platform safe margins; crisp abrupt end. | **ID:** `Siapkah app AI hadapi input luar?` <br> **EN:** `Treating retrieved data as untrusted?` |

### Asset Requirements & Production Notes
- Custom 1080×1920 minimalist vector motion graphics; zero real-world jailbreak strings or copy-paste injection examples on screen.
- Maintain center safe zones and review bilingual kinetic captions before export.

---

## 6. Platform Metadata (ID & EN, `B-13`–`B-18`)

### Indonesian (ID)

#### TikTok (ID)
- **Opening Frame (`00:00`):** `Dokumen Mengubah Perintah AI?`
- **Caption:** Bagaimana kalau dokumen yang diringkas AI diam-diam menyisipkan perintah baru? Pahami *direct* vs *indirect prompt injection*—dan kenapa solusinya ada di arsitektur. Seberapa siap aplikasi AI saat ini?
- **Hashtags:** `#PromptInjection #AISecurity #CybersecurityID #AIIndonesia #TheDigitalFrontier`

#### Instagram Reels (ID)
- **Cover Text (4:5 Grid-Safe):** `Prompt Injection: Direct vs Indirect`
- **Caption:** Semua konten luar yang diambil aplikasi AI (halaman web, email, dokumen) tetap harus dianggap input tidak tepercaya. Simpan Reels + carousel pendamping ini sebagai 3 prinsip pertahanan arsitektur terhadap *prompt injection*:
  1. Isolasi data eksternal dari operasi berhak istimewa
  2. Batasi hak akses *tools* seminimal mungkin
  3. Wajibkan konfirmasi manusia sebelum aksi sensitif
  Satu larangan di prompt atau satu filter saja tidak pernah cukup menyelesaikannya.
- **Hashtags:** `#PromptInjection #CybersecurityIndonesia #AIIndonesia #AppSec #TheDigitalFrontier`

#### YouTube Shorts (ID)
- **Title:** `Prompt Injection: Saat Dokumen Mengubah Perintah AI #Shorts` *(59 chars — within 100-char limit)*
- **Description:** Apa itu *prompt injection* (`LLM01` di OWASP Top 10 for LLM Applications) dan bedanya *direct* vs *indirect*? Karena *Large Language Model* (LLM) memproses instruksi sistem dan konten eksternal dalam satu aliran token—tidak seperti SQL injection yang bisa dipisahkan tegas lewat *parameterized queries* (lihat panduan UK NCSC)—tidak ada satu prompt atau filter pun yang menyelesaikannya sepenuhnya. Pertahanan harus dibangun di arsitektur: isolasi data, batasi *tools*, dan wajibkan persetujuan manusia.

  Referensi sumber primer (diakses `2026-12-07`):
  - OWASP Top 10 for LLM Applications — LLM01 Prompt Injection (2025/2026): https://genai.owasp.org/llmrisk/llm01-prompt-injection/
  - UK NCSC, *Exercise caution when building off LLMs* (2023): https://www.ncsc.gov.uk/blog-post/exercise-caution-when-building-off-llms
  - UK NCSC, *Prompt injection is not SQL injection (it may be worse)* (2025): https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection-it-may-be-worse
  - NIST AI 100-2e2025 Adversarial ML Taxonomy (2025): https://doi.org/10.6028/NIST.AI.100-2e2025
  - NIST AI 600-1 Generative AI Profile (2024): https://doi.org/10.6028/NIST.AI.600-1
- **Tags:** `prompt injection, indirect prompt injection, AI security, LLM01, OWASP, cybersecurity, The Digital Frontier`

### English (EN)

#### TikTok (EN)
- **Opening Frame (`00:00`):** `Hidden Instructions in Docs?`
- **Caption:** What happens when a document an AI summarizes carries conflicting instructions? Direct vs. indirect prompt injection—and why architecture beats prompt-only rules. How is your team defending against untrusted data?
- **Hashtags:** `#PromptInjection #AISecurity #Cybersecurity #LLMSecurity #TheDigitalFrontier`

#### Instagram Reels (EN)
- **Cover Text (4:5 Grid-Safe):** `Prompt Injection: Direct vs Indirect`
- **Caption:** Retrieved web pages, emails, and files are always untrusted input for an AI app. Save this defensive architecture checklist (and swipe our companion 6-slide carousel):
  1. Isolate untrusted retrieved data from privileged operations
  2. Constrain tool permissions to least privilege
  3. Require explicit human approval for sensitive actions
  No single system prompt or filter completely solves prompt injection.
- **Hashtags:** `#PromptInjection #AISecurity #Cybersecurity #SoftwareArchitecture #TheDigitalFrontier`

#### YouTube Shorts (EN)
- **Title:** `Prompt Injection Explained: Direct vs Indirect #Shorts` *(54 chars — within 100-char limit)*
- **Description:** Understand direct vs. indirect prompt injection (`LLM01` in the OWASP Top 10 for LLM Applications), why retrieved content is always untrusted input inside an LLM's shared token stream, and why—unlike SQL injection, which parameterized queries can strictly separate (per UK NCSC guidance)—no single prompt or filter completely solves prompt injection. Stronger defense lives in architecture: isolate untrusted data, constrain tool permissions, and require explicit human approval for sensitive actions.

  Primary sources (accessed `2026-12-07`):
  - OWASP Top 10 for LLM Applications — LLM01 Prompt Injection (2025/2026): https://genai.owasp.org/llmrisk/llm01-prompt-injection/
  - UK NCSC, *Exercise caution when building off LLMs* (2023): https://www.ncsc.gov.uk/blog-post/exercise-caution-when-building-off-llms
  - UK NCSC, *Prompt injection is not SQL injection (it may be worse)* (2025): https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection-it-may-be-worse
  - NIST AI 100-2e2025 Adversarial ML Taxonomy (2025): https://doi.org/10.6028/NIST.AI.100-2e2025
  - NIST AI 600-1 Generative AI Profile (2024): https://doi.org/10.6028/NIST.AI.600-1
- **Tags:** `prompt injection, indirect prompt injection, LLM security, OWASP LLM01, AI security, cybersecurity, The Digital Frontier`

---

## 7. Bilingual Parity Notes & Approval / Production Gates

### Bilingual Parity Notes
- **Factual Scope:** Both ID and EN versions explain prompt injection conceptually, contrast direct vs. indirect vectors, explain the shared instruction/data token stream in LLMs, highlight elevated risk with private context or tools, and prescribe the same three architectural defenses (isolate data, constrain tools, require human approval).
- **Caveat Parity:** Both versions explicitly state that no single system prompt or single filter completely solves prompt injection, and both YouTube descriptions include the UK NCSC contrast with parameterized SQL queries.
- **Localization:** Natural Indonesian conversational phrasing (`B-07`/`B-08`: `diam-diam memberi perintah baru`, `kuncinya di arsitektur`) keeps technical precision for `prompt injection`, `direct`, `indirect`, and `Large Language Model`.

### Editorial & Script Approval Gate (Completed `2026-12-07`)
- [x] Research brief approved (primary sources verified against `research/sources/primary-sources-register.md`)
- [x] Claims checked against primary sources (`C05-1`–`C05-4` verified; anti-silver-bullet caveat preserved)
- [x] Strictly defensive framing verified (zero exploit payloads, jailbreak templates, or offensive instructions)
- [x] Bilingual factual parity confirmed (same scope, caveats, terminology, and localized phrasing across ID & EN)
- [x] Human script approval recorded (Repository Owner, `2026-12-07`)

### Pre-Recording, Production & Publishing Gate (Pending — Do Not Check Until Executed)
- [ ] Narration recorded (ID & EN voiceover pacing verified at 35–45s)
- [ ] Subtitles synced and bilingual pronunciation reviewed
- [ ] Assets licensed, rights cleared, and privacy/platform compliance checked
- [ ] Mobile export checked (9:16 safe zones, 2–4s visual beats legible on mute, 4:5 carousel cover crop)
- [ ] Published URL recorded in `analytics/CONTENT_TRACKER.csv`
