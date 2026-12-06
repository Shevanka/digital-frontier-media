# Approved Master Script Package: The Hidden Risks of AI Agents

**Topic ID:** `02_hidden_risks-of-ai-agents`  
**Pillar:** AI / Cybersecurity  
**Series:** AI Explained / Security in 40 Seconds  
**Audience:** Developers, IT students, technology users  
**Status:** APPROVED FOR RECORDING  
**Sign-off:** Repository Owner (2026-12-07) — primary sources verified & script approved  
**Target Duration:** 35–45 seconds  
**Format:** Short Video (9:16 Vertical) + Companion Carousel (ID & EN)  
**Idea Reference:** `content/ideas/02_hidden_risks-of-ai-agents.md`  
**Source Register Reference:** `research/sources/primary-sources-register.md` (`S-02-1`–`S-02-6`, `S-05-1`, `S-05-4`)  
**Benchmark Patterns Applied:** `research/sources/niche-benchmark-references.md` — `B-01` (2–4s visual beat cadence, zero-fluff cold open), `B-02` (visual-first diagram flow), `B-04` (calm defensive security framing), `B-07` & `B-08` (natural Indonesian developer voice), `B-13`–`B-18` (3-layer 0–3s hook gate & cross-platform packaging), `B-19`–`B-22` (6-slide high-save carousel playbook)

---

## 1. Canonical Research Brief

### Central Thesis
Connecting an AI agent to external tools—such as files, browsers, or APIs (*Application Programming Interfaces*)—turns language-model errors into real system actions; teams must therefore constrain risk through layered defense: least-privilege permissions, human confirmation for sensitive actions, audit logging, and isolated testing.

### Claim Register (Primary Sources Verified `2026-12-07`)

| Claim ID | Claim | Status | Verified Source ID & URL | Publication / Access Date | Caveats & Scope |
|---|---|---|---|---|---|
| `C02-1` | Unlike a text-only chatbot, an AI agent can dynamically invoke external tools (files, browsers, APIs), shifting failure impact from inaccurate text to real system actions and compounding error risk across autonomous steps. | `CONTEXT_ONLY` | `S-02-2` (https://genai.owasp.org/agentic-top-10/), `S-02-5` (https://www.anthropic.com/engineering/building-effective-agents), `S-02-6` (https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf) | `2025-12-10`, `2024-12-19`, `2025-04-17` / Accessed `2026-12-07` | Architectural distinction; actual risk profile depends on enabled tools, write permissions, and deployment environment. |
| `C02-2` | Authoritative LLM and agentic security guidance identifies *Excessive Agency*—granting unnecessary tool functionality, overly broad permissions, or unchecked autonomy—as a top security risk category for tool-using AI applications. | `VERIFIED` | `S-02-1` (https://genai.owasp.org/llm-top-10/), `S-02-2` (https://genai.owasp.org/agentic-top-10/) | `2024-11-18` (2025 Ed. `LLM06:2025`) & `2026-08`/`2026-09` (2026 Ed. `LLM03:2026`); `2025-12-10` / Accessed `2026-12-07` | Evergreen narration cites *Excessive Agency* by concept without hard-coding a shifting rank number; edition codes (`LLM06:2025` / `LLM03:2026`) specified explicitly in notes/descriptions. |
| `C02-3` | When an agent processes untrusted external inputs (such as web pages, emails, or documents), conflicting instructions embedded in that data (indirect prompt injection) can steer tool calls away from the user's intent. | `VERIFIED` | `S-05-1` (https://genai.owasp.org/llmrisk/llm01-prompt-injection/), `S-05-4` (https://doi.org/10.6028/NIST.AI.100-2e2025), `S-02-4` (https://doi.org/10.6028/NIST.AI.600-1) | `2024-11-18`/`2026`, `2025-03-24`, `2024-07-26` / Accessed `2026-12-07` | Applies when untrusted external content enters a model with access to private context or tools; behavior varies by system architecture. |
| `C02-4` | Defensive engineering guidance recommends layered controls for agentic workflows: least-privilege tool scoping, explicit human approval before high-impact or irreversible actions, audit logging/observability, and testing in isolated sandboxed environments. | `VERIFIED` | `S-02-1` (https://genai.owasp.org/llm-top-10/), `S-02-3` (https://doi.org/10.6028/NIST.AI.100-1), `S-02-4` (https://doi.org/10.6028/NIST.AI.600-1), `S-02-5` (https://www.anthropic.com/engineering/building-effective-agents), `S-02-6` (https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf) | `2023-01-26` through `2026` / Accessed `2026-12-07` | No single safeguard eliminates agentic risk; controls work best as layered defense in depth. Vendor guides paired with vendor-neutral OWASP/NIST standards. |

### Verified Primary Source Register (Excerpt)
- **`S-02-1`:** OWASP GenAI Security Project — *OWASP Top 10 for Large Language Model Applications* (`2024-11-18` / `2026` editions: `LLM06:2025`, `LLM03:2026`) — https://genai.owasp.org/llm-top-10/ *(Accessed `2026-12-07`)*
- **`S-02-2`:** OWASP GenAI Security Project — *OWASP Top 10 for Agentic Applications* (`2025-12-10`) — https://genai.owasp.org/agentic-top-10/ *(Accessed `2026-12-07`)*
- **`S-02-3`:** NIST — *Artificial Intelligence Risk Management Framework (AI RMF 1.0)* (`2023-01-26`) — https://doi.org/10.6028/NIST.AI.100-1 *(Accessed `2026-12-07`)*
- **`S-02-4`:** NIST — *Generative Artificial Intelligence Profile (NIST AI 600-1)* (`2024-07-26`) — https://doi.org/10.6028/NIST.AI.600-1 *(Accessed `2026-12-07`)*
- **`S-02-5`:** Anthropic Engineering — *Building effective agents* (`2024-12-19`) — https://www.anthropic.com/engineering/building-effective-agents *(Accessed `2026-12-07`)*
- **`S-02-6`:** OpenAI — *A practical guide to building agents* (`2025-04-17`) — https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf *(Accessed `2026-12-07`)*
- **`S-05-1` & `S-05-4`:** OWASP `LLM01` Prompt Injection (https://genai.owasp.org/llmrisk/llm01-prompt-injection/) & NIST AI 100-2e2025 (https://doi.org/10.6028/NIST.AI.100-2e2025) *(Accessed `2026-12-07`)*

### Caveats, Uncertainty & Safety Guardrails
- **No silver bullet:** Explicitly state that no single control eliminates agent risk; defense must be layered.
- **Calm, constructive authority (`B-04`):** Frame AI agents as useful systems requiring disciplined access boundaries—zero fearmongering.
- **Strictly defensive framing:** Explain risk categories and defensive engineering conceptually; zero exploit payloads or instructions for abusing real services.

---

## 2. Indonesian Version (ID)

### 3-Layer 0–3s Hook Gate (`B-01`, `B-02`, `B-13`, `B-16`)
- **Hook Archetype:** Concrete Real-World Stakes
- **Visual Hook (`00:00`):** Immediate animated connection lines snap from central `AI Agent` node to `Files`, `Browser`, and `API` icons; amber pulse locks onto connector nodes.
- **Mute-First Text Hook (`00:00`):** `AI Agent + Tools = Risiko Nyata`
- **Verbal Hook (00:00 – 00:05):**
> "AI agent bisa baca file, buka browser, sampai kirim data lewat API. Tapi di situlah risiko terbesarnya sering tersembunyi."

### Narration (00:05 – 00:37)
> "Begitu AI terhubung ke *tools* atau API—penghubung antar aplikasi—kesalahannya bukan lagi sekadar teks keliru, melainkan aksi nyata di sistemmu. Tiga pemicu utamanya: izin akses terlalu luas, otonomi berlebihan, dan input luar yang tidak tepercaya—seperti dokumen atau halaman web yang membawa instruksi tersembunyi (*prompt injection*). Untuk mengendalikannya, terapkan prinsip *least privilege* atau hak akses minimal, wajibkan konfirmasi manusia untuk aksi sensitif seperti menghapus file atau mengirim data, lalu pasang log audit dan uji di lingkungan terisolasi. Ingat, tidak ada satu pengaman pun yang anti-gagal; perlindungan harus berlapis."

### Call to Action (00:37 – 00:45)
> "Kalau kamu pakai AI agent, aksi apa yang menurutmu wajib tetap minta izin manusia dulu? Tulis di komentar!"

### ID Production & Narration Notes (`B-07`, `B-08`, `B-12`)
- **Word count:** Hook 19 words | Narration 89 words | CTA 18 words | Total 126 words (~39–43s at natural conversational pace).
- **Acronyms / terms explained on first use:** `API` (penghubung antar aplikasi), `prompt injection` (instruksi tersembunyi di input luar tidak tepercaya), `least privilege` (hak akses minimal).
- **Pronunciation guide:** `AI agent` (ey-ay ey-jen), `API` (ey-pi-ay), `least privilege` (list pri-vi-lej), `prompt injection` (prom in-jek-syen).

---

## 3. English Version (EN)

### 3-Layer 0–3s Hook Gate (`B-01`, `B-02`, `B-13`, `B-16`)
- **Hook Archetype:** Concrete Real-World Stakes
- **Visual Hook (`00:00`):** Identical 9:16 pattern interrupt—central `AI Agent` node fires connectors into `Files`, `Browser`, and `APIs` on frame 1.
- **Mute-First Text Hook (`00:00`):** `AI Agents + Tools = Real Risk`
- **Verbal Hook (00:00 – 00:05):**
> "An AI agent can read files, browse the web, and call APIs—and that exact power is where hidden risks begin."

### Narration (00:05 – 00:37)
> "Once an AI model connects to external tools or APIs—Application Programming Interfaces—a mistake is no longer just bad text; it becomes a real system action. Three factors drive that risk: overly broad permissions, excessive autonomy, and untrusted external inputs—like web pages or documents containing hidden instructions, known as prompt injection. To reduce exposure, apply least privilege so each tool gets only minimal access, require human approval before sensitive actions like deleting data or sending external requests, and keep audit logs while testing in isolated environments. No single control eliminates agent risk—defense has to be layered."

### Call to Action (00:37 – 00:45)
> "Which agent actions would you always lock behind human approval? Share your boundary in the comments."

### EN Production & Narration Notes (`B-01`, `B-04`)
- **Word count:** Hook 21 words | Narration 99 words | CTA 16 words | Total 136 words (~40–45s at natural editorial pace).
- **Acronyms / terms explained on first use:** `API` (Application Programming Interfaces), `prompt injection` (hidden instructions in untrusted external inputs), `least privilege` (minimal access per tool).
- **Delivery cadence:** Crisp active clauses, zero dead air; brief 0.3s beat before "No single control eliminates agent risk."

---

## 4. Companion Carousel Outline (6 Slides — ID & EN, `B-19`–`B-22`)

- **Format:** 4:5 portrait (`1080×1350`) minimalist editorial carousel; `<= 50 words` per slide, high-contrast mobile typography.
- **Status:** APPROVED FOR DESIGN & PRODUCTION.

### Slide 1 — Hook Cover
- **ID Headline:** Risiko Tersembunyi di Balik AI Agent
- **ID Subtext:** Saat AI terhubung ke file, browser, dan API, cara mengamankannya ikut berubah. *(Geser ->)*
- **EN Headline:** The Hidden Risks of AI Agents
- **EN Subtext:** When AI connects to files, browsers, and APIs, your security boundaries must change. *(Swipe ->)*
- **Visual Direction:** Dark-slate editorial cover showing a central `AI Agent` node linking to muted outline icons (`Files`, `Browser`, `API`) framed by a restrained amber border.

### Slide 2 — Context / Contrast: Text vs. Action
- **ID Headline:** Bukan Lagi Sekadar Salah Teks
- **ID Copy:** Chatbot biasa hanya menghasilkan teks. AI agent memanggil *tools* eksternal—sehingga satu kekeliruan bisa langsung menjadi perubahan nyata di sistem atau data.
- **EN Headline:** From Wrong Text to Real Actions
- **EN Copy:** A chatbot only generates text. An AI agent calls external tools—so a single mistake can turn directly into an unintended system action.
- **Visual Direction:** Clean two-column contrast (`Chatbot -> Text Only` vs. `AI Agent -> Tool Calls -> Files / APIs / Browser`).

### Slide 3 — Visual Mechanism: 3 Risk Drivers
- **ID Headline:** 3 Pemicu Risiko di Alur Kerja Agent
- **ID Copy:**
  1. **Izin terlalu luas:** akses tulis/hapus yang tidak dibutuhkan.
  2. **Otonomi berlebihan:** berjalan multi-langkah tanpa rem (*Excessive Agency*).
  3. **Input luar tidak tepercaya:** instruksi tersembunyi di web/dokumen (*prompt injection*).
- **EN Headline:** 3 Core Agent Risk Drivers
- **EN Copy:**
  1. **Broad permissions:** unnecessary write or delete rights.
  2. **Excessive autonomy:** multi-step actions with weak boundaries (*Excessive Agency*).
  3. **Untrusted inputs:** hidden instructions inside external content (*prompt injection*).
- **Visual Direction:** Three stacked horizontal cards with clean numbered badges (`01`, `02`, `03`) and simple geometric icons.

### Slide 4 — Controls & Explicit Limits
- **ID Headline:** Pertahanan Berlapis, Bukan Satu Pengaman Ajaib
- **ID Copy:**
  - **Least Privilege:** beri hak akses minimal untuk tiap *tool*.
  - **Human-in-the-Loop:** wajibkan konfirmasi sebelum aksi sensitif atau permanen.
  - **Batasannya:** tidak ada satu pengaman pun yang anti-gagal.
- **EN Headline:** Layered Controls, Not One Silver Bullet
- **EN Copy:**
  - **Least Privilege:** grant each tool only minimal access.
  - **Human-in-the-Loop:** require approval before sensitive or irreversible actions.
  - **The limit:** no single safeguard eliminates agent risk completely.
- **Visual Direction:** Progressive flow diagram: `Agent Action -> Least-Privilege Policy -> [Human Confirm?] -> Controlled Execution`.

### Slide 5 — Actionable Security Checklist (Primary Save Trigger)
- **ID Headline:** Checklist Aman Sebelum Pakai AI Agent
- **ID Copy:**
  - Batasi izin tiap *tool* ke kebutuhan minimal
  - Kunci aksi hapus data & kirim transaksi di balik izin manusia
  - Rekam seluruh pemanggilan *tool* di log audit
  - Uji alur kerja di *sandbox* terisolasi dulu
- **EN Headline:** 4-Step AI Agent Safety Checklist
- **EN Copy:**
  - Scope every tool to least-privilege permissions
  - Lock deletes & external sends behind human approval
  - Record every tool invocation in audit logs
  - Test workflows inside isolated sandboxes first
- **Visual Direction:** Scannable 4-row reference card with crisp checkmark-box glyphs designed specifically for saves and team DM shares (`B-14`, `B-19`).

### Slide 6 — Takeaway, Verified Sources & CTA
- **ID Headline:** Kendalikan Aksesnya, Bukan Sekadar Percaya Output-nya
- **ID Copy:** Simpan checklist ini sebelum membangun atau memakai AI agent. Aksi apa yang wajib tetap minta izin manusia menurutmu? Tulis di komentar!
- **ID Sources:** *Referensi: OWASP Top 10 for LLM Apps (2025/2026), OWASP Agentic Top 10 (2025), NIST AI RMF 1.0 & AI 600-1, NIST AI 100-2e2025.*
- **EN Headline:** Constrain Permissions—Don't Rely on Trust Alone
- **EN Copy:** Save this checklist for your next agent build. Which action would you never automate without human approval? Share below.
- **EN Sources:** *Sources: OWASP Top 10 for LLM Apps (2025/2026), OWASP Agentic Top 10 (2025), NIST AI RMF 1.0 & AI 600-1, NIST AI 100-2e2025.*
- **Visual Direction:** High-contrast closing takeaway card with compact source footer bar and brand mark (`The Digital Frontier — Understand Tomorrow, Today.`).

---

## 5. 9:16 Vertical Storyboard Table (2–4s Visual Beats, `B-01`, `B-02`, `B-10`, `B-16`)

Every visual beat shifts layout, node state, or callout every **2–4 seconds** with mute-first kinetic overlays (`3–5 words`, center safe zone, `<= 12` diagram words per frame).

| Time | Scene / Visual Beat | Visual Direction (1080×1920, 9:16) | On-Screen Overlay (Mute-First) |
|---|---|---|---|
| 00:00 – 00:02 | Beat 1 — Hook Open | Instant motion on frame 1 (no logo intro): central `AI Agent` node fires three crisp lines to `Files`, `Browser`, `API`. | **ID:** `AI Agent + Akses Tools` <br> **EN:** `AI Agents + Tool Access` |
| 00:02 – 00:05 | Beat 2 — Hook Tension | Amber highlight pulses over connector lines; subtle warning ring expands around the tool layer. | **ID:** `Di Sini Risiko Tersembunyi` <br> **EN:** `Where Hidden Risks Begin` |
| 00:05 – 00:09 | Beat 3 — API Definition | Top/bottom split appears: `Chatbot -> Text` dims at top; bottom expands `AI Agent -> APIs` with crisp acronym tag. | **ID:** `API = Penghubung Aplikasi` <br> **EN:** `APIs = App Interfaces` |
| 00:09 – 00:12 | Beat 4 — Real Action | Single error badge travels through API pipe and flips a real file/database state tile. | **ID:** `Salah Teks -> Aksi Nyata` <br> **EN:** `Bad Text -> Real Action` |
| 00:12 – 00:15 | Beat 5 — Driver 1 | Layout switches to 3-row stack; Row 1 snaps in: oversized skeleton key icon (`Broad Permissions`). | **ID:** `1. Izin Terlalu Luas` <br> **EN:** `1. Broad Permissions` |
| 00:15 – 00:18 | Beat 6 — Driver 2 | Row 2 slides in: unbounded multi-step loop arrow (`Excessive Autonomy`). | **ID:** `2. Otonomi Berlebihan` <br> **EN:** `2. Excessive Autonomy` |
| 00:18 – 00:22 | Beat 7 — Driver 3 | Row 3 slides in: external web/doc card reveals hidden conflicting directive icon (`Prompt Injection` — abstract visual, zero exploit strings). | **ID:** `3. Input Luar (Prompt Injection)` <br> **EN:** `3. Untrusted Inputs (Prompt Injection)` |
| 00:22 – 00:26 | Beat 8 — Control 1 | Zoom transition to defensive shield layout: oversized key shrinks into one narrow scoped keyhole (`Least Privilege`). | **ID:** `Least Privilege (Hak Minimal)` <br> **EN:** `Least Privilege Access` |
| 00:26 – 00:30 | Beat 9 — Control 2 | Bold pause checkpoint gate locks in front of `Delete / Send` actions showing a human-approval confirmation button. | **ID:** `Wajib Konfirmasi Manusia` <br> **EN:** `Human Approval Gate` |
| 00:30 – 00:34 | Beat 10 — Control 3 | Split frame shows clean chronological `Audit Log` entries on left + sealed `Sandbox` testing container on right. | **ID:** `Log Audit + Uji Terisolasi` <br> **EN:** `Audit Logs + Sandbox Tests` |
| 00:34 – 00:37 | Beat 11 — Layered Caveat | All four defensive layers stack into a single restrained defense-in-depth frame (`No Single Silver Bullet`). | **ID:** `Perlindungan Harus Berlapis` <br> **EN:** `Defense Must Be Layered` |
| 00:37 – 00:45 | Beat 12 — CTA End Card | Clean centered discussion prompt inside safe margins; crisp ending without drawn-out filler outro. | **ID:** `Aksi apa wajib izin manusia?` <br> **EN:** `Which actions need human approval?` |

### Asset Requirements & Production Notes
- Custom 1080×1920 minimalist vector motion graphics following `docs/BRAND_GUIDE.md`; zero third-party copyrighted clips.
- Keep all kinetic captions and graphics strictly inside center safe zones (avoid bottom 20% caption bar and right-hand engagement icons).

---

## 6. Platform Metadata (ID & EN, `B-13`–`B-18`)

### Indonesian (ID)

#### TikTok (ID)
- **Opening Frame (`00:00`):** `AI Agent + Tools = Risiko Nyata`
- **Caption:** AI agent bisa akses file, browser, dan API—tapi tanpa batas izin, satu error bisa jadi aksi nyata. Aksi apa yang wajib tetap minta izin manusia menurutmu?
- **Hashtags:** `#AIAgent #KeamananSiber #CybersecurityID #Teknologi #TheDigitalFrontier`

#### Instagram Reels (ID)
- **Cover Text (4:5 Grid-Safe):** `Risiko Tersembunyi AI Agent`
- **Caption:** Saat AI terhubung ke file, browser, dan API, model keamanannya ikut berubah. Simpan Reels ini (dan geser carousel pendampingnya) sebagai 4 kontrol dasar sebelum mengotomasi workflow:
  1. Terapkan *least privilege* (hak akses minimal)
  2. Wajibkan konfirmasi manusia untuk aksi sensitif
  3. Rekam semua pemanggilan *tool* di log audit
  4. Uji di *sandbox* terisolasi dulu
  Kirim ke rekan tim yang lagi bangun AI agent!
- **Hashtags:** `#AIAgent #CybersecurityIndonesia #AIIndonesia #TechExplainer #TheDigitalFrontier`

#### YouTube Shorts (ID)
- **Title:** `Risiko Tersembunyi AI Agent: Izin, Input, & Otonomi #Shorts` *(59 chars — within 100-char limit)*
- **Description:** AI agent yang terhubung ke file, browser, dan API membawa risiko berbeda dari chatbot biasa: izin terlalu luas, otonomi berlebihan (*Excessive Agency* — OWASP `LLM06:2025` / `LLM03:2026`), dan input luar tidak tepercaya (*prompt injection*). Tidak ada satu pengaman tunggal yang menghilangkan risiko sepenuhnya—keamanan harus berlapis lewat *least privilege*, konfirmasi manusia, log audit, dan pengujian terisolasi.

  Referensi sumber primer (diakses `2026-12-07`):
  - OWASP Top 10 for LLM Applications (2025/2026): https://genai.owasp.org/llm-top-10/
  - OWASP Top 10 for Agentic Applications (2025): https://genai.owasp.org/agentic-top-10/
  - NIST AI RMF 1.0 (2023): https://doi.org/10.6028/NIST.AI.100-1
  - NIST AI 600-1 Generative AI Profile (2024): https://doi.org/10.6028/NIST.AI.600-1
  - NIST AI 100-2e2025 Adversarial ML Taxonomy (2025): https://doi.org/10.6028/NIST.AI.100-2e2025
  - Anthropic, *Building effective agents* (2024): https://www.anthropic.com/engineering/building-effective-agents
  - OpenAI, *A practical guide to building agents* (2025): https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf
- **Tags:** `AI agent, risiko AI agent, cybersecurity, prompt injection, least privilege, excessive agency, The Digital Frontier`

### English (EN)

#### TikTok (EN)
- **Opening Frame (`00:00`):** `AI Agents + Tools = Real Risk`
- **Caption:** Giving an AI agent files, browsers, and APIs turns bad text into real system actions. Which agent action would you never run without human approval?
- **Hashtags:** `#AIAgents #Cybersecurity #AISecurity #TechExplained #TheDigitalFrontier`

#### Instagram Reels (EN)
- **Cover Text (4:5 Grid-Safe):** `The Hidden Risks of AI Agents`
- **Caption:** Connecting AI models to external tools changes the security equation. Save this checklist (and pair it with our 6-slide carousel) before deploying agentic workflows:
  1. Enforce least-privilege tool scoping
  2. Gate sensitive or irreversible actions behind human approval
  3. Maintain full tool-call audit logs
  4. Test inside isolated sandboxes before touching production
  No single safeguard eliminates risk—send this to a teammate building with agents.
- **Hashtags:** `#AIAgents #AISecurity #Cybersecurity #SoftwareEngineering #TheDigitalFrontier`

#### YouTube Shorts (EN)
- **Title:** `The Hidden Risks of AI Agents Explained #Shorts` *(47 chars — within 100-char limit)*
- **Description:** When AI agents connect to files, browsers, and APIs, mistakes become real system actions. This explainer covers three core drivers—broad permissions, excessive autonomy (*Excessive Agency*, OWASP `LLM06:2025` / `LLM03:2026`), and untrusted inputs (*prompt injection*)—plus layered defenses: least privilege, human approval gates, audit logs, and isolated testing. No single control eliminates agentic risk completely.

  Primary sources (accessed `2026-12-07`):
  - OWASP Top 10 for LLM Applications (2025/2026): https://genai.owasp.org/llm-top-10/
  - OWASP Top 10 for Agentic Applications (2025): https://genai.owasp.org/agentic-top-10/
  - NIST AI RMF 1.0 (2023): https://doi.org/10.6028/NIST.AI.100-1
  - NIST AI 600-1 Generative AI Profile (2024): https://doi.org/10.6028/NIST.AI.600-1
  - NIST AI 100-2e2025 Adversarial ML Taxonomy (2025): https://doi.org/10.6028/NIST.AI.100-2e2025
  - Anthropic, *Building effective agents* (2024): https://www.anthropic.com/engineering/building-effective-agents
  - OpenAI, *A practical guide to building agents* (2025): https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf
- **Tags:** `AI agents, AI security, cybersecurity, prompt injection, least privilege, excessive agency, The Digital Frontier`

---

## 7. Bilingual Parity Notes & Approval / Production Gates

### Bilingual Parity Notes
- **Factual Scope:** Both ID and EN versions cover the exact same scope: tool/API connection turning errors into real system actions, the same three risk drivers (broad permissions, excessive autonomy, untrusted inputs / prompt injection), and the same four defensive controls (least privilege, human approval for sensitive actions, audit logging, isolated sandbox testing).
- **Caveat Parity:** Both versions explicitly state that no single control eliminates risk and that protection must be layered; neither hard-codes a shifting OWASP rank in evergreen spoken narration.
- **Localization:** Natural Indonesian conversational phrasing (`kamu`, `bukan lagi sekadar teks keliru`, `anti-gagal`) matches `B-07`/`B-08` clarity while unpacking `API`, `prompt injection`, and `least privilege` on first use in both languages.

### Editorial & Script Approval Gate (Completed `2026-12-07`)
- [x] Research brief approved (primary sources verified against `research/sources/primary-sources-register.md`)
- [x] Claims checked against primary sources (`C02-2`, `C02-3`, `C02-4` verified; `C02-1` contextual; caveats preserved)
- [x] Strictly defensive framing verified (zero exploit payloads or instructions for abusing real services)
- [x] Bilingual factual parity confirmed (same scope, caveats, terminology, and localized phrasing across ID & EN)
- [x] Human script approval recorded (Repository Owner, `2026-12-07`)

### Pre-Recording, Production & Publishing Gate (Pending — Do Not Check Until Executed)
- [ ] Narration recorded (ID & EN voiceover pacing verified at 35–45s)
- [ ] Subtitles synced and bilingual pronunciation reviewed
- [ ] Assets licensed, rights cleared, and privacy/platform compliance checked
- [ ] Mobile export checked (9:16 safe zones, 2–4s visual beats legible on mute, 4:5 carousel cover crop)
- [ ] Published URL recorded in `analytics/CONTENT_TRACKER.csv`
