# Approved Master Script Package: AI Hallucinations: When Models Make Things Up

**Topic ID:** `03_ai-hallucination`  
**Pillar:** AI  
**Series:** AI Explained  
**Audience:** General audience, students, professionals  
**Status:** APPROVED FOR RECORDING  
**Sign-off:** Repository Owner (2026-12-07) — primary sources verified & script approved  
**Target Duration:** 35–45 seconds  
**Format:** Short Video (9:16 Vertical) + Companion Carousel (ID & EN)  
**Idea Reference:** `content/ideas/03_ai-hallucination.md`  
**Source Register Reference:** `research/sources/primary-sources-register.md` (`S-03-1`–`S-03-5`)  
**Benchmark Patterns Applied:** `research/sources/niche-benchmark-references.md` — `B-01` (2–4s beat pacing, zero throat-clearing), `B-02` (visual-first contrast diagrams), `B-06` (primary research grounding with explicit caveats), `B-07` & `B-12` (accessible Indonesian cadence), `B-13`–`B-18` (3-layer 0–3s Contrast hook & platform packaging), `B-19`–`B-22` (6-slide high-save carousel playbook)

---

## 1. Canonical Research Brief

### Central Thesis
Fluent, confident AI output is not equivalent to verified truth because generative language models predict statistically plausible text rather than verifying facts—and while retrieval, citations, and evaluations reduce errors, no single technique eliminates hallucinations, making independent primary-source verification essential for consequential tasks.

### Claim Register (Primary Sources Verified `2026-12-07`)

| Claim ID | Claim | Status | Verified Source ID & URL | Publication / Access Date | Caveats & Scope |
|---|---|---|---|---|---|
| `C03-1` | In generative AI, "hallucination" (formally defined as **confabulation** in NIST AI 600-1 Section 2.2) describes fluent, plausible-sounding outputs that are fabricated, unsupported, or factually erroneous. | `VERIFIED` | `S-03-1` (https://doi.org/10.6028/NIST.AI.600-1) | `2024-07-26` / Accessed `2026-12-07` | Note NIST's formal term "confabulation" in YouTube descriptions for technical precision while using widely understood "hallucination" / "halusinasi" in spoken scripts. |
| `C03-2` | Large Language Models (LLMs) generate text by predicting statistically likely next tokens from learned patterns rather than checking claims against an authoritative ground-truth database. | `CONTEXT_ONLY` | `S-03-3` (https://arxiv.org/abs/2509.04664), `S-03-4` (https://arxiv.org/abs/2311.05232) | `2025-09-04`, `2023-11` / Accessed `2026-12-07` | Conceptual summary of statistical next-token generation and evaluation incentives; post-training alignment or tools reduce some errors without guaranteeing factual truth. |
| `C03-3` | Grounding methods such as Retrieval-Augmented Generation (RAG), source citations, and systematic evaluations help reduce mistakes and improve provenance, but no single technique eliminates hallucinations completely—and retrieved context is not proof of correctness because models can still exhibit faithfulness errors (misreading or misquoting retrieved passages). | `VERIFIED` | `S-03-3` (https://arxiv.org/abs/2509.04664), `S-03-4` (https://arxiv.org/abs/2311.05232), `S-03-5` (https://arxiv.org/abs/2005.11401) | `2025-09-04`, `2023-11`/`2024-01`, `2020-05` / Accessed `2026-12-07` | Explicitly distinguish factuality vs. faithfulness hallucinations; avoid quoting unverified percentage reductions without exact model versions and benchmark protocols. |
| `C03-4` | For high-stakes or consequential work—such as medical, legal, financial, or formal research tasks—users should treat generative AI output as a draft and verify material claims independently against primary sources. | `CONTEXT_ONLY` | `S-03-1` (https://doi.org/10.6028/NIST.AI.600-1), `S-03-2` (https://doi.org/10.6028/NIST.AI.100-1) | `2024-07-26`, `2023-01-26` / Accessed `2026-12-07` | Risk-management guidance aligned with human oversight principles in NIST AI RMF 1.0. |

### Verified Primary Source Register (Excerpt)
- **`S-03-1`:** NIST — *Generative Artificial Intelligence Profile (NIST AI 600-1, Section 2.2: Confabulation)* (`2024-07-26`) — https://doi.org/10.6028/NIST.AI.600-1 *(Accessed `2026-12-07`)*
- **`S-03-2`:** NIST — *Artificial Intelligence Risk Management Framework (AI RMF 1.0)* (`2023-01-26`) — https://doi.org/10.6028/NIST.AI.100-1 *(Accessed `2026-12-07`)*
- **`S-03-3`:** OpenAI / arXiv — *Why Language Models Hallucinate* (`2025-09-04` / `2025-09-05`) — https://arxiv.org/abs/2509.04664 *(OpenAI post: https://openai.com/index/why-language-models-hallucinate/)* *(Accessed `2026-12-07`)*
- **`S-03-4`:** Huang et al. — *A Survey on Hallucination in Large Language Models: Principles, Taxonomy, Challenges, and Open Questions* (`2023-11` arXiv / `2024-01` ACM TOIS) — https://arxiv.org/abs/2311.05232 *(DOI: https://doi.org/10.48550/arXiv.2311.05232)* *(Accessed `2026-12-07`)*
- **`S-03-5`:** Lewis et al. — *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks* (`2020-05` / NeurIPS 2020) — https://arxiv.org/abs/2005.11401 *(Accessed `2026-12-07`)*

### Caveats, Uncertainty & Editorial Guardrails
- **No magic fix (`B-06`):** Never imply that RAG, prompting, citations, or newer models eliminate hallucinations completely.
- **Retrieval ≠ Proof:** Explicitly separate having a retrieved snippet/citation from proving a claim is accurate.
- **Zero fabricated metrics:** Do not display invented hallucination percentages or unlabeled single-model claims.

---

## 2. Indonesian Version (ID)

### 3-Layer 0–3s Hook Gate (`B-01`, `B-02`, `B-13`, `B-16`)
- **Hook Archetype:** Contrast / Myth-vs-Reality
- **Visual Hook (`00:00`):** Polished AI reply card with a crisp citation badge snaps onto frame 1; an editorial red-pencil strike marks the badge with `?`.
- **Mute-First Text Hook (`00:00`):** `Meyakinkan ≠ Terverifikasi`
- **Verbal Hook (00:00 – 00:05):**
> "Jawaban AI bisa terdengar sangat meyakinkan, lengkap dengan kutipan—tapi isinya bisa saja sepenuhnya keliru."

### Narration (00:05 – 00:37)
> "Di AI generatif, ini disebut halusinasi: jawaban yang terdengar logis, tapi tidak didukung fakta atau sumber asli. Penyebabnya sederhana: *Large Language Model*—model bahasa besar—memprediksi kata paling masuk akal dari pola data, bukan memverifikasi kebenaran. Teknik seperti RAG (*Retrieval-Augmented Generation*, mengambil referensi eksternal sebelum menjawab), sitasi, dan evaluasi rutin memang membantu mengurangi error. Tapi tidak ada satu teknik pun yang menghilangkan halusinasi sepenuhnya—dokumen yang dikutip pun tetap bisa disalahartikan. Jadi untuk tugas berisiko seperti riset, hukum, medis, atau keuangan, anggap output AI sekadar draf dan verifikasi ke sumber primer."

### Call to Action (00:37 – 00:45)
> "Pernah ketemu jawaban AI yang kedengarannya meyakinkan tapi ternyata salah? Ceritain di kolom komentar!"

### ID Production & Narration Notes (`B-07`, `B-12`)
- **Word count:** Hook 15 words | Narration 91 words | CTA 14 words | Total 120 words (~38–42s at natural conversational pace).
- **Acronyms / terms explained on first use:** `Large Language Model` (model bahasa besar), `RAG` (*Retrieval-Augmented Generation*, mengambil referensi eksternal sebelum menjawab).
- **Pronunciation guide:** `Large Language Model` (larj leng-gwij mo-del), `RAG` (ar-ey-ji atau reg — confirm consistent house pronunciation before recording).

---

## 3. English Version (EN)

### 3-Layer 0–3s Hook Gate (`B-01`, `B-02`, `B-13`, `B-16`)
- **Hook Archetype:** Contrast / Myth-vs-Reality
- **Visual Hook (`00:00`):** Polished AI answer card animates on frame 1; crisp editorial highlight flags its confident tone with `?`.
- **Mute-First Text Hook (`00:00`):** `Confident ≠ Verified`
- **Verbal Hook (00:00 – 00:05):**
> "An AI answer can sound calm, confident, and well-structured—and still be completely unsupported by facts."

### Narration (00:05 – 00:37)
> "In generative AI, this is called a hallucination: fluent, plausible-sounding output that is fabricated or unverified. It happens because Large Language Models—or LLMs—predict statistically likely text from learned patterns rather than verifying truth against reality. Methods like Retrieval-Augmented Generation, or RAG—pulling in external documents before answering—along with citations and regular evaluations can reduce mistakes. However, no single technique eliminates hallucinations completely, and retrieved text is not proof of accuracy; a model can still misread or misquote a source. For medical, legal, financial, or research tasks, treat AI output as a draft and verify primary sources independently."

### Call to Action (00:37 – 00:45)
> "What is the most convincing AI mistake you have caught while fact-checking? Share it in the comments."

### EN Production & Narration Notes (`B-01`, `B-06`)
- **Word count:** Hook 16 words | Narration 100 words | CTA 17 words | Total 133 words (~40–45s at natural editorial pace).
- **Acronyms / terms explained on first use:** `LLM` (Large Language Models), `RAG` (Retrieval-Augmented Generation — pulling in external documents before answering).
- **Delivery tone:** Analytical, clear, zero hype—emphasize "fluent" vs. "verified" and "retrieved text is not proof of accuracy."

---

## 4. Companion Carousel Outline (6 Slides — ID & EN, `B-19`–`B-22`)

- **Format:** 4:5 portrait (`1080×1350`) minimalist editorial carousel; `<= 50 words` per slide, high-contrast mobile typography.
- **Status:** APPROVED FOR DESIGN & PRODUCTION.

### Slide 1 — Hook Cover
- **ID Headline:** Halusinasi AI: Saat Model Mengarang dengan Meyakinkan
- **ID Subtext:** Bahasa yang rapi dan percaya diri bukan jaminan informasi sudah terverifikasi. *(Geser ->)*
- **EN Headline:** AI Hallucinations: When Models Make Things Up
- **EN Subtext:** Fluent, confident writing is not equivalent to verified information. *(Swipe ->)*
- **Visual Direction:** Clean editorial typography over subtle dot grid with contrasted label pills (`Lancar ≠ Terverifikasi` / `Fluent ≠ Verified`).

### Slide 2 — Context / Contrast: Definition
- **ID Headline:** Apa Itu Halusinasi (Konfabulasi) di AI?
- **ID Copy:** Output yang terdengar logis dan terstruktur, tetapi faktanya keliru, tidak didukung sumber, atau bertentangan dengan dokumen rujukan. (NIST menyebutnya *confabulation*.)
- **EN Headline:** What Does AI Hallucination Mean?
- **EN Copy:** Output that reads smoothly and plausibly, yet is fabricated, factually wrong, or unfaithful to its source. (NIST formally terms this *confabulation*.)
- **Visual Direction:** Minimalist answer card with calm editorial margin stamp: `Check primary source`.

### Slide 3 — Visual Mechanism: Why It Happens
- **ID Headline:** Prediksi Pola Bahasa, Bukan Pemeriksa Fakta
- **ID Copy:** *Large Language Model* (LLM) menyusun teks dengan memprediksi kata paling mungkin secara statistik dari pola data—bukan memverifikasi kebenaran terhadap realitas.
- **EN Headline:** Pattern Prediction, Not Fact-Checking
- **EN Copy:** Large Language Models (LLMs) generate text by predicting statistically likely next tokens—not by checking claims against ground truth.
- **Visual Direction:** Progressive next-token prediction bars (unlabeled relative lengths—zero fabricated percentages) contrasted against a muted `No Built-in Fact-Checker` tag.

### Slide 4 — Mitigations & Explicit Limits
- **ID Headline:** RAG, Sitasi, & Evaluasi Membantu—Bukan Obat Sempurna
- **ID Copy:**
  - **RAG:** mengambil dokumen luar sebelum menjawab.
  - **Sitasi & Evaluasi:** bantu pelacakan & ukur tingkat error.
  - **Batasannya:** dokumen rujukan tetap bisa salah baca atau salah kutip.
- **EN Headline:** Retrieval, Citations & Evals Help—Not Cure
- **EN Copy:**
  - **RAG:** retrieves external documents before answering.
  - **Citations & Evals:** improve traceability and measure errors.
  - **The limit:** retrieval support ≠ proof; models can still misread or misquote sources.
- **Visual Direction:** Three clean mitigation blocks feeding into a filter icon, anchored by a clear caveat banner: `Reduces risk ≠ Eliminates risk`.

### Slide 5 — Practical Verification Checklist (Primary Save Trigger)
- **ID Headline:** Checklist Verifikasi Saat Pakai AI
- **ID Copy:** Anggap output AI sekadar draf awal. Wajib cek langsung ke sumber primer untuk:
  - Medis & kesehatan
  - Hukum & kebijakan
  - Keuangan & keputusan bisnis
  - Riset, angka, dan kutipan resmi
- **EN Headline:** When Independent Verification Is Non-Negotiable
- **EN Copy:** Treat AI output as a draft. Always verify primary sources yourself for:
  - Medical & health decisions
  - Legal & policy matters
  - Financial & business calls
  - Research, figures, and formal citations
- **Visual Direction:** Scannable 4-tile grid with minimalist icons (Stethoscope, Scales, Chart, Document) designed for saves and sharing.

### Slide 6 — Takeaway, Verified Sources & CTA
- **ID Headline:** Percaya Proses Verifikasi, Bukan Sekadar Gaya Bahasa
- **ID Copy:** Simpan panduan ini sebagai pengingat cek fakta saat memakai AI. Kesalahan AI paling meyakinkan apa yang pernah kamu temukan? Ceritain di komentar!
- **ID Sources:** *Referensi: NIST AI 600-1 Sec. 2.2 (2024), NIST AI RMF 1.0 (2023), OpenAI / arXiv:2509.04664 (2025), Huang et al. ACM TOIS (2024), Lewis et al. NeurIPS (2020).*
- **EN Headline:** Trust Verification, Not Fluency
- **EN Copy:** Save this as a practical AI fact-checking guide. What is the most convincing AI mistake you have caught? Share below.
- **EN Sources:** *Sources: NIST AI 600-1 Sec. 2.2 (2024), NIST AI RMF 1.0 (2023), OpenAI / arXiv:2509.04664 (2025), Huang et al. ACM TOIS (2024), Lewis et al. NeurIPS (2020).*
- **Visual Direction:** Clean brand closing card (`The Digital Frontier — Understand Tomorrow, Today.`) with compact verified source footer.

---

## 5. 9:16 Vertical Storyboard Table (2–4s Visual Beats, `B-01`, `B-02`, `B-10`, `B-16`)

Visual states change every **2–4 seconds** with mute-first kinetic overlays (`3–5 words`, center safe zone, zero fabricated numbers).

| Time | Scene / Visual Beat | Visual Direction (1080×1920, 9:16) | On-Screen Overlay (Mute-First) |
|---|---|---|---|
| 00:00 – 00:02 | Beat 1 — Hook Open | Instant frame-1 motion: sleek AI response card types out smoothly with a clean `[1]` citation chip. | **ID:** `Jawaban AI Rapi + Sitasi` <br> **EN:** `Calm, Confident AI Answer` |
| 00:02 – 00:05 | Beat 2 — Hook Contrast | Editorial highlight strikes through `[1]` and snaps in a bold `?` contrast badge. | **ID:** `Meyakinkan ≠ Benar` <br> **EN:** `Confident ≠ Verified` |
| 00:05 – 00:09 | Beat 3 — Definition | Full-bleed clean definition card animates in (`Hallucination` / subtle sub-tag `NIST: Confabulation`). | **ID:** `Halusinasi AI` <br> **EN:** `AI Hallucination` |
| 00:09 – 00:12 | Beat 4 — Unsupported Output | Split line separates `Sounds Logical` (check) from `No Primary Proof` (cross). | **ID:** `Logis, Tanpa Dasar Fakta` <br> **EN:** `Plausible, Yet Unsupported` |
| 00:12 – 00:16 | Beat 5 — LLM Mechanism | Relative next-token probability bars animate cleanly (no fake numbers) under an `LLM` label. | **ID:** `LLM = Prediksi Pola Kata` <br> **EN:** `LLMs = Predict Likely Text` |
| 00:16 – 00:19 | Beat 6 — Not Fact-Checking | Contrast flip shows `Built-in Truth Verifier` dimmed and crossed out cleanly. | **ID:** `Bukan Pemeriksa Fakta` <br> **EN:** `Not a Fact-Checker` |
| 00:19 – 00:23 | Beat 7 — Grounding Tools | Three clean icons drop into place sequentially: `RAG (External Docs)`, `Citations`, `Evaluations`. | **ID:** `RAG + Sitasi + Evaluasi` <br> **EN:** `RAG + Citations + Evals` |
| 00:23 – 00:27 | Beat 8 — Anti-Silver-Bullet | Caution banner slides under the three icons: `Reduces Errors` -> `Never 0%`. | **ID:** `Tidak Menghapus 100%` <br> **EN:** `No Technique Eliminates It` |
| 00:27 – 00:31 | Beat 9 — Retrieval ≠ Proof | Magnifying glass shows a real document snippet on left vs. a misquoted summary arrow on right. | **ID:** `Kutipan Bisa Disalahartikan` <br> **EN:** `Retrieved Text ≠ Proof` |
| 00:31 – 00:34 | Beat 10 — High-Stakes Grid | Clean 2×2 icon grid pops in: `Research`, `Legal`, `Medical`, `Financial`. | **ID:** `Riset, Hukum, Medis, Keuangan` <br> **EN:** `Medical, Legal, Finance, Research` |
| 00:34 – 00:37 | Beat 11 — Action Rule | Two-step pipeline locks in: `AI Output (Draft)` -> `Verify Primary Source`. | **ID:** `Draf -> Cek Sumber Primer` <br> **EN:** `Draft -> Check Primary Sources` |
| 00:37 – 00:45 | Beat 12 — CTA End Card | Minimalist closing card with centered question prompt inside platform safe zones. | **ID:** `Pernah nemu AI mengarang?` <br> **EN:** `Caught a convincing AI mistake?` |

### Asset Requirements & Production Notes
- Custom 1080×1920 vector motion graphics; avoid showing real third-party chat UI screenshots or unverified benchmark numbers.
- Verify ID and EN kinetic captions and acronym formatting (`LLM`, `RAG`) before export.

---

## 6. Platform Metadata (ID & EN, `B-13`–`B-18`)

### Indonesian (ID)

#### TikTok (ID)
- **Opening Frame (`00:00`):** `Meyakinkan ≠ Terverifikasi`
- **Caption:** Bahasa AI yang rapi dan lengkap dengan sitasi bukan jaminan fakta. Pernah ketemu jawaban AI yang terdengar super yakin tapi ternyata keliru?
- **Hashtags:** `#AIHalusinasi #AIIndonesia #LiterasiDigital #TechExplainer #TheDigitalFrontier`

#### Instagram Reels (ID)
- **Cover Text (4:5 Grid-Safe):** `Halusinasi AI: Lancar ≠ Benar`
- **Caption:** Kenapa AI bisa mengarang dengan gaya sangat meyakinkan? *Large Language Model* memprediksi pola bahasa, bukan mengecek kebenaran (NIST menyebutnya *confabulation*). Simpan Reels ini + geser carousel pendampingnya sebagai pengingat praktis:
  - RAG, sitasi, dan evaluasi membantu menekan error, tapi tidak menghilangkannya 100%
  - Dokumen yang diambil tetap bisa disalahartikan
  - Untuk riset, medis, hukum, dan keuangan: anggap output AI sekadar draf dan cek sumber primer
- **Hashtags:** `#AIIndonesia #AIExplained #LiterasiAI #FactCheck #TheDigitalFrontier`

#### YouTube Shorts (ID)
- **Title:** `Kenapa AI Bisa Halusinasi & Cara Memverifikasinya #Shorts` *(57 chars — within 100-char limit)*
- **Description:** Jawaban AI generatif bisa terdengar lancar dan meyakinkan meski keliru atau tanpa sumber—kondisi yang disebut halusinasi (atau *confabulation* dalam dokumen NIST AI 600-1 Bagian 2.2). Video ini menjelaskan cara kerja prediksi bahasa pada *Large Language Model* (LLM), peran serta batasan RAG (*Retrieval-Augmented Generation*), sitasi, dan evaluasi, serta pentingnya verifikasi mandiri ke sumber primer. Tidak ada satu teknik pun yang menghapus halusinasi sepenuhnya.

  Referensi sumber primer (diakses `2026-12-07`):
  - NIST AI 600-1 Generative AI Profile, Sec. 2.2 Confabulation (2024): https://doi.org/10.6028/NIST.AI.600-1
  - NIST AI RMF 1.0 (2023): https://doi.org/10.6028/NIST.AI.100-1
  - OpenAI / arXiv, *Why Language Models Hallucinate* (2025): https://arxiv.org/abs/2509.04664
  - Huang et al., *A Survey on Hallucination in Large Language Models* (arXiv / ACM TOIS, 2023/2024): https://arxiv.org/abs/2311.05232
  - Lewis et al., *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks* (NeurIPS 2020): https://arxiv.org/abs/2005.11401
- **Tags:** `halusinasi AI, AI hallucination, confabulation, LLM, RAG, verifikasi fakta, AI explained, The Digital Frontier`

### English (EN)

#### TikTok (EN)
- **Opening Frame (`00:00`):** `Confident ≠ Verified`
- **Caption:** Fluent writing is not proof of accuracy—and even retrieved citations can be misquoted. What is the most convincing AI mistake you have caught?
- **Hashtags:** `#AIHallucination #AIExplained #TechLiteracy #FactCheck #TheDigitalFrontier`

#### Instagram Reels (EN)
- **Cover Text (4:5 Grid-Safe):** `AI Hallucinations: Fluent ≠ Verified`
- **Caption:** A model can sound calm, organized, and completely unsupported by facts (formally called *confabulation* in NIST AI 600-1). Save this explainer + companion carousel for a clear mental model:
  - LLMs predict likely language, not verified truth
  - RAG, citations, and evaluations reduce mistakes without eliminating them completely
  - Retrieved text ≠ proof of correctness
  - For medical, legal, financial, or research work, treat AI output as a draft and verify primary sources yourself
- **Hashtags:** `#AIExplained #GenerativeAI #TechEducation #DigitalLiteracy #TheDigitalFrontier`

#### YouTube Shorts (EN)
- **Title:** `Why AI Hallucinates & How to Verify Answers #Shorts` *(51 chars — within 100-char limit)*
- **Description:** Fluent generative AI output is not equivalent to verified information. Formally defined as *confabulation* in NIST AI 600-1 (Section 2.2), AI hallucinations happen because Large Language Models (LLMs) predict statistically likely text rather than checking ground truth. Retrieval-Augmented Generation (RAG), citations, and evaluations reduce errors, but no single technique eliminates hallucinations completely—and retrieved context is not proof of accuracy.

  Primary sources (accessed `2026-12-07`):
  - NIST AI 600-1 Generative AI Profile, Sec. 2.2 Confabulation (2024): https://doi.org/10.6028/NIST.AI.600-1
  - NIST AI RMF 1.0 (2023): https://doi.org/10.6028/NIST.AI.100-1
  - OpenAI / arXiv, *Why Language Models Hallucinate* (2025): https://arxiv.org/abs/2509.04664
  - Huang et al., *A Survey on Hallucination in Large Language Models* (arXiv / ACM TOIS, 2023/2024): https://arxiv.org/abs/2311.05232
  - Lewis et al., *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks* (NeurIPS 2020): https://arxiv.org/abs/2005.11401
- **Tags:** `AI hallucination, confabulation, LLM, RAG, generative AI, fact checking, AI explained, The Digital Frontier`

---

## 7. Bilingual Parity Notes & Approval / Production Gates

### Bilingual Parity Notes
- **Factual Scope:** Both ID and EN versions explain the same definition of hallucination (noting NIST's formal term *confabulation* in brief/carousel/descriptions), the same next-token pattern-prediction mechanism, the same three mitigation tools (RAG, citations, evaluations), and the same four high-stakes domains (research, legal, medical, financial).
- **Caveat Parity:** Both versions explicitly state that no single technique eliminates hallucinations completely and that retrieved documents/citations are not proof of accuracy because models can still misread or misquote them.
- **Localization:** Natural Indonesian phrasing (`terdengar logis`, `sekadar draf`, `ceritain di kolom komentar`) matches `B-07`/`B-12` cadence while explaining `Large Language Model` and `RAG` on first use in both languages.

### Editorial & Script Approval Gate (Completed `2026-12-07`)
- [x] Research brief approved (primary sources verified against `research/sources/primary-sources-register.md`)
- [x] Claims checked against primary sources (`C03-1`, `C03-3` verified; `C03-2`, `C03-4` contextual; anti-silver-bullet & retrieval-vs-proof caveats preserved)
- [x] No unsupported claims, fabricated statistics, or misleading framing
- [x] Bilingual factual parity confirmed (same scope, caveats, terminology, and localized phrasing across ID & EN)
- [x] Human script approval recorded (Repository Owner, `2026-12-07`)

### Pre-Recording, Production & Publishing Gate (Pending — Do Not Check Until Executed)
- [ ] Narration recorded (ID & EN voiceover pacing verified at 35–45s)
- [ ] Subtitles synced and bilingual pronunciation reviewed
- [ ] Assets licensed, rights cleared, and privacy/platform compliance checked
- [ ] Mobile export checked (9:16 safe zones, 2–4s visual beats legible on mute, 4:5 carousel cover crop)
- [ ] Published URL recorded in `analytics/CONTENT_TRACKER.csv`
