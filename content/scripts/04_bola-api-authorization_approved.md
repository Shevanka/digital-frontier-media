# Approved Master Script Package: One API Authorization Bug Can Expose Other Users' Data

**Topic ID:** `04_bola-api-authorization`  
**Pillar:** Cybersecurity  
**Series:** Security in 40 Seconds  
**Audience:** Developers, IT students, security learners  
**Status:** APPROVED FOR RECORDING  
**Sign-off:** Repository Owner (2026-12-07) — primary sources verified & script approved  
**Target Duration:** 35–45 seconds  
**Format:** Short Video (9:16 Vertical) + Companion Carousel (ID & EN)  
**Idea Reference:** `content/ideas/04_bola-api-authorization.md`  
**Source Register Reference:** `research/sources/primary-sources-register.md` (`S-04-1`–`S-04-4`)  
**Benchmark Patterns Applied:** `research/sources/niche-benchmark-references.md` — `B-01` (2–4s visual beats, crisp declarative contrast), `B-03` (clear acronym onboarding for learners), `B-04` (calm, methodical defensive security breakdown), `B-07` & `B-08` (natural Indonesian developer voice), `B-13`–`B-18` (3-layer 0–3s Contrast hook & cross-platform packaging), `B-19`–`B-22` (6-slide high-save carousel playbook)

---

## 1. Canonical Research Brief

### Central Thesis
Authentication only confirms who is calling an API (*Application Programming Interface*), not which specific records they are allowed to access—so preventing Broken Object Level Authorization (BOLA) requires server-side ownership checks on every request, deny-by-default rules, and automated negative regression tests run strictly in local labs or explicitly authorized systems.

### Claim Register (Primary Sources Verified `2026-12-07`)

| Claim ID | Claim | Status | Verified Source ID & URL | Publication / Access Date | Caveats & Scope |
|---|---|---|---|---|---|
| `C04-1` | Broken Object Level Authorization (BOLA)—listed as `API1:2023` in the OWASP API Security Top 10 (2023) and closely linked with Insecure Direct Object Reference (IDOR) and MITRE `CWE-639`—occurs when an API handles a user-supplied object identifier without verifying that the authenticated caller is authorized to access that specific object. | `VERIFIED` | `S-04-1` (https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/), `S-04-3` (https://wstg.owasp.org/v4.2/4-Web_Application_Security_Testing/05-Authorization_Testing/04-Testing_for_Insecure_Direct_Object_References/), `S-04-4` (https://cwe.mitre.org/data/definitions/639.html) | `2023`, `WSTG v4.2`, living CWE catalog / Accessed `2026-12-07` | Strictly conceptual, fictional local-lab example; zero real endpoints or exploit payloads. |
| `C04-2` | Authentication verifies caller identity ("who you are"), whereas authorization determines permissions ("which specific objects or actions are allowed"); checking only a valid login token does not protect object-level boundaries across REST, GraphQL, or RPC APIs. | `CONTEXT_ONLY` | `S-04-2` (https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) | Living standard / Accessed `2026-12-07` | Foundational access-control distinction independent of API protocol or framework. |
| `C04-3` | Defensive remediation for BOLA requires enforcing server-side object ownership or access-policy checks on every request accessing data via user input, adopting deny-by-default authorization policies, and adding automated negative regression tests verifying unauthorized cross-user requests are rejected. | `VERIFIED` | `S-04-1` (https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/), `S-04-2` (https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html), `S-04-3` (https://wstg.owasp.org/v4.2/4-Web_Application_Security_Testing/05-Authorization_Testing/04-Testing_for_Insecure_Direct_Object_References/) | `2023`, living standard, `WSTG v4.2` / Accessed `2026-12-07` | Random/opaque IDs (such as UUIDs) reduce predictability as defense in depth, but **never** replace server-side object-level authorization checks. |
| `C04-4` | Any authorization verification or negative testing must be conducted strictly against local labs, fictional sample data, staging environments, or systems with explicit written authorization. | `CONTEXT_ONLY` | `S-04-3` (https://wstg.owasp.org/v4.2/4-Web_Application_Security_Testing/05-Authorization_Testing/04-Testing_for_Insecure_Direct_Object_References/) | `WSTG v4.2` / Accessed `2026-12-07` | Mandatory ethical and legal testing boundary; never test unauthorized third-party systems. |

### Verified Primary Source Register (Excerpt)
- **`S-04-1`:** OWASP Foundation — *OWASP API Security Top 10 (2023): API1:2023 Broken Object Level Authorization* (`2023`) — https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/ *(Accessed `2026-12-07`)*
- **`S-04-2`:** OWASP Cheat Sheet Series — *Authorization Cheat Sheet* (`unspecified`, living standard) — https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html *(Accessed `2026-12-07`)*
- **`S-04-3`:** OWASP Foundation — *Web Security Testing Guide (WSTG v4.2): Testing for Insecure Direct Object References (`WSTG-ATHZ-04`)* — https://wstg.owasp.org/v4.2/4-Web_Application_Security_Testing/05-Authorization_Testing/04-Testing_for_Insecure_Direct_Object_References/ *(Accessed `2026-12-07`)*
- **`S-04-4`:** MITRE Corporation — *CWE-639: Authorization Bypass Through User-Controlled Key* (`unspecified`, living catalog) — https://cwe.mitre.org/data/definitions/639.html *(Accessed `2026-12-07`)*

### Caveats, Uncertainty & Safety Guardrails
- **Fictional local-lab example only (`B-04`):** Illustrate using an abstract fictional local-lab invoice app (`User A` vs. `User B`); zero real URLs, live APIs, HTTP exploit scripts, or request-tampering tutorials.
- **Explicit authorization boundary:** Clearly remind learners never to test systems without explicit authorization.
- **UUIDs are not a fix:** Explicitly note in carousel/notes that non-sequential IDs never substitute for server-side ownership enforcement.

---

## 2. Indonesian Version (ID)

### 3-Layer 0–3s Hook Gate (`B-01`, `B-04`, `B-13`, `B-16`)
- **Hook Archetype:** Contrast / Myth-vs-Reality
- **Visual Hook (`00:00`):** Green `Token Login Valid` badge snaps in on frame 1 above user record tiles; subtle amber highlight flags missing per-record ownership locks.
- **Mute-First Text Hook (`00:00`):** `Token Valid ≠ Data Aman`
- **Verbal Hook (00:00 – 00:05):**
> "Sudah login dengan token yang valid bukan berarti data pengguna di API otomatis aman."

### Narration (00:05 – 00:37)
> "Celah ini disebut BOLA—*Broken Object Level Authorization*, yang kerap dikaitkan dengan IDOR (*Insecure Direct Object Reference*). Bayangkan aplikasi faktur fiktif di lab lokal: pengguna A sudah login untuk melihat faktur miliknya. Jika API—antarmuka aplikasi—hanya mengecek status login tanpa memverifikasi kepemilikan nomor faktur, permintaan dengan ID objek milik pengguna lain bisa lolos. Autentikasi hanya mengecek siapa kamu; otorisasi menentukan objek mana yang boleh kamu akses. Solusinya: wajibkan cek kepemilikan di server pada setiap request, terapkan *deny-by-default* (tolak otomatis tanpa izin eksplisit), dan jalankan tes negatif otomatis—hanya di lab lokal atau sistem yang memberimu izin eksplisit."

### Call to Action (00:37 – 00:45)
> "Apakah proyek API-mu sudah punya tes negatif otomatis untuk cek otorisasi antar pengguna? Tulis di komentar!"

### ID Production & Narration Notes (`B-07`, `B-08`)
- **Word count:** Hook 14 words | Narration 98 words | CTA 16 words | Total 128 words (~40–44s at natural conversational pace).
- **Acronyms / terms explained on first use:** `BOLA` (*Broken Object Level Authorization*), `IDOR` (*Insecure Direct Object Reference*), `API` (antarmuka aplikasi), `deny-by-default` (tolak otomatis tanpa izin eksplisit).
- **Pronunciation guide:** `BOLA` (bo-la), `IDOR` (ay-dor), `API` (ey-pi-ay), `deny-by-default` (di-nay bay di-folt).

---

## 3. English Version (EN)

### 3-Layer 0–3s Hook Gate (`B-01`, `B-04`, `B-13`, `B-16`)
- **Hook Archetype:** Contrast / Myth-vs-Reality
- **Visual Hook (`00:00`):** Green `Valid Login Token` badge locks onto frame 1 above user data tiles; amber warning ring spotlights unlocked individual records.
- **Mute-First Text Hook (`00:00`):** `Valid Login ≠ Safe API`
- **Verbal Hook (00:00 – 00:05):**
> "A valid login token does not automatically protect every user record behind an API."

### Narration (00:05 – 00:37)
> "This design flaw is called BOLA—Broken Object Level Authorization—often associated with IDOR, or Insecure Direct Object Reference. Picture a fictional invoice app in a local lab: User A logs in to view their invoice. If the API—Application Programming Interface—verifies login status without checking who owns that invoice ID, requesting another object identifier reveals the gap. Authentication only proves who you are; authorization decides which objects you can access. Fix it by enforcing server-side ownership checks on every request, using deny-by-default policies, and adding automated negative regression tests—strictly in local labs or systems with explicit authorization."

### Call to Action (00:37 – 00:45)
> "Do your API test suites include automated negative checks for cross-user access? Let us know in the comments."

### EN Production & Narration Notes (`B-01`, `B-03`, `B-04`)
- **Word count:** Hook 14 words | Narration 100 words | CTA 18 words | Total 132 words (~40–45s at natural editorial pace).
- **Acronyms / terms explained on first use:** `BOLA` (Broken Object Level Authorization), `IDOR` (Insecure Direct Object Reference), `API` (Application Programming Interface).
- **Delivery cadence:** Crisp contrast on "Authentication only proves who you are; authorization decides which objects you can access."

---

## 4. Companion Carousel Outline (6 Slides — ID & EN, `B-19`–`B-22`)

- **Format:** 4:5 portrait (`1080×1350`) minimalist editorial carousel; `<= 50 words` per slide, strictly schematic (zero exploit payloads or live URLs).
- **Status:** APPROVED FOR DESIGN & PRODUCTION.

### Slide 1 — Hook Cover
- **ID Headline:** Satu Bug Otorisasi API Bisa Bocorkan Data Pengguna Lain
- **ID Subtext:** Mengenal BOLA (*Broken Object Level Authorization*) dan cara menutupnya di sisi server. *(Geser ->)*
- **EN Headline:** One API Authorization Bug Can Expose Other Users' Data
- **EN Subtext:** Understanding BOLA (Broken Object Level Authorization) and fixing it at the server layer. *(Swipe ->)*
- **Visual Direction:** Clean dark-slate cover with minimalist record tiles (`Record A`, `Record B`) and a crisp shield-lock emblem (`Object-Level Check`).

### Slide 2 — Context / Contrast: AuthN vs. AuthZ
- **ID Headline:** Login Valid ≠ Izin Akses Semua Data
- **ID Copy:**
  - **Autentikasi:** memastikan *siapa* yang memanggil API.
  - **Otorisasi:** menentukan *objek spesifik mana* yang boleh diakses.
  Mengecek token login saja meninggalkan batas antar objek terbuka.
- **EN Headline:** Valid Login ≠ Access to Every Record
- **EN Copy:**
  - **Authentication:** confirms *who* is calling the API.
  - **Authorization:** decides *which specific objects* they may touch.
  Checking login status alone leaves object boundaries exposed.
- **Visual Direction:** Clean two-column visual metaphor: `ID Badge (Authentication)` vs. `Per-Room Keycard (Object Authorization)`.

### Slide 3 — Visual Mechanism (Fictional Local Lab)
- **ID Headline:** Cara Terjadinya BOLA (Contoh Lab Fiktif)
- **ID Copy:** Di aplikasi faktur fiktif, Pengguna A sudah login. Jika server hanya memvalidasi sesi login tanpa memastikan kepemilikan ID faktur, permintaan dengan ID objek pengguna lain menampakkan celah BOLA (sering dikaitkan dengan IDOR / `CWE-639`).
- **EN Headline:** How BOLA Happens (Fictional Local Lab)
- **EN Copy:** In a fictional invoice app, User A is logged in. If the server checks the session token without verifying ownership of the invoice ID, referencing another object identifier exposes BOLA (often linked with IDOR / `CWE-639`).
- **Visual Direction:** Clean schematic stamped `Fictional Local Lab`: `User A (Authenticated) -> Server Checks Login Only (No Owner Check) -> Cross-User Record Leak`. Zero real endpoints or HTTP commands.

### Slide 4 — Defensive Controls & Caveat
- **ID Headline:** Perbaikan Inti di Sisi Server
- **ID Copy:**
  - Cek kepemilikan atau hak akses objek di **server pada setiap request**.
  - Terapkan **deny-by-default** (tolak kecuali diizinkan eksplisit).
  - **Catatan:** ID acak (seperti UUID) membantu, tetapi **tidak menggantikan** cek otorisasi server.
- **EN Headline:** Core Server-Side Remediation
- **EN Copy:**
  - Enforce object ownership or policy checks **on the server for every request**.
  - Default to **deny-by-default** (reject unless explicitly allowed).
  - **Caveat:** random IDs (like UUIDs) help in depth, but **never replace** server-side authorization checks.
- **Visual Direction:** Clean architectural flow: `Request -> AuthN -> Server AuthZ (owner == caller?) -> Allow / Default Deny`.

### Slide 5 — Actionable Verification Checklist (Primary Save Trigger)
- **ID Headline:** Checklist Tes Negatif & Regresi API
- **ID Copy:**
  - Uji Pengguna A membaca objek miliknya -> **Diizinkan**
  - Uji Pengguna A meminta objek milik Pengguna B -> **Ditolak**
  - Jalankan tes negatif otomatis di setiap pipeline CI/staging
  - **Aturan etis:** uji hanya di lab lokal atau sistem berizin eksplisit
- **EN Headline:** Negative & Regression Testing Checklist
- **EN Copy:**
  - Test User A reading own record -> **Allowed**
  - Test User A requesting User B's record -> **Denied**
  - Automate negative cross-user assertions in CI/staging
  - **Ethical rule:** test strictly in local labs or explicitly authorized systems
- **Visual Direction:** Minimalist test-runner UI card showing green `[PASS]` assertions for both positive owner access and denied cross-user access.

### Slide 6 — Takeaway, Verified Sources & CTA
- **ID Headline:** Cek Identitas Sekali, Cek Otorisasi di Setiap Objek
- **ID Copy:** Simpan carousel ini untuk review keamanan API-mu. Apakah test suite proyekmu sudah punya tes negatif lintas pengguna? Tulis di komentar!
- **ID Sources:** *Referensi: OWASP API Security Top 10 (2023) API1:2023, OWASP Authorization Cheat Sheet, OWASP WSTG v4.2 (WSTG-ATHZ-04), MITRE CWE-639.*
- **EN Headline:** Verify Identity, Enforce Object Ownership Every Time
- **EN Copy:** Save this for your next API security review. Does your test suite run automated negative cross-user checks? Share below.
- **EN Sources:** *Sources: OWASP API Security Top 10 (2023) API1:2023, OWASP Authorization Cheat Sheet, OWASP WSTG v4.2 (WSTG-ATHZ-04), MITRE CWE-639.*
- **Visual Direction:** Clean brand closing card (`The Digital Frontier — Understand Tomorrow, Today.`) with compact source footer bar.

---

## 5. 9:16 Vertical Storyboard Table (2–4s Visual Beats, `B-01`, `B-03`, `B-04`, `B-16`)

Every beat advances every **2–4 seconds** with mute-first kinetic overlays (`3–5 words`, strictly fictional local-lab graphics, zero real endpoints or exploit syntax).

| Time | Scene / Visual Beat | Visual Direction (1080×1920, 9:16) | On-Screen Overlay (Mute-First) |
|---|---|---|---|
| 00:00 – 00:02 | Beat 1 — Hook Open | Instant frame-1 motion: green `Login Token Valid` check locks in over a clean API gateway bar. | **ID:** `Token Login Valid...` <br> **EN:** `Valid Login Token...` |
| 00:02 – 00:05 | Beat 2 — Hook Contrast | Camera pulls down to reveal multiple user folders underneath lacking individual locks; amber ring pulses. | **ID:** `Belum Tentu Aman` <br> **EN:** `Not Automatically Safe` |
| 00:05 – 00:09 | Beat 3 — Term Expand | Clean typography card unpacks `BOLA` cleanly, with subtle secondary pill `IDOR`. | **ID:** `BOLA: Broken Object Level AuthZ` <br> **EN:** `BOLA / IDOR Explained` |
| 00:09 – 00:13 | Beat 4 — Lab Setup | Blueprint card stamped `Fictional Local Lab` appears: `User A (Signed In)` -> `Invoice App`. | **ID:** `Contoh Lab Lokal Fiktif` <br> **EN:** `Fictional Local Lab` |
| 00:13 – 00:17 | Beat 5 — Missing Check | Schematic highlights API checking `Token OK` while an `Owner Check?` gate sits greyed-out/skipped. | **ID:** `Cek Login, Lupa Cek Pemilik` <br> **EN:** `Checks Login, Skips Owner` |
| 00:17 – 00:21 | Beat 6 — Object Scope Gap | Request pointer shifts from `User A Object` to `User B Object` with an amber `Authorization Gap` callout (pure schematic, zero URLs/payloads). | **ID:** `Celah Otorisasi Objek` <br> **EN:** `Object Authorization Gap` |
| 00:21 – 00:24 | Beat 7 — AuthN Side | Left half illuminates cleanly: `ID Badge` icon labeled `Authentication = Who You Are`. | **ID:** `Autentikasi = Siapa Kamu` <br> **EN:** `Authentication = Who You Are` |
| 00:24 – 00:27 | Beat 8 — AuthZ Side | Right half illuminates: `Keycard + Record Lock` labeled `Authorization = Which Object`. | **ID:** `Otorisasi = Objek Mana` <br> **EN:** `Authorization = Which Objects` |
| 00:27 – 00:31 | Beat 9 — Server Fix | Green shield snaps onto API server: `Verify Owner on Every Request`. | **ID:** `Cek Pemilik di Server` <br> **EN:** `Server Ownership Check` |
| 00:31 – 00:34 | Beat 10 — Deny-by-Default | Gate defaults to closed red `DENY` state unless explicit policy rule matches. | **ID:** `Prinsip Deny-by-Default` <br> **EN:** `Deny-by-Default Policy` |
| 00:34 – 00:37 | Beat 11 — Negative Tests | Clean CI test block displays `[PASS] Cross-User Request -> Denied` with badge `Authorized Labs Only`. | **ID:** `Tes Negatif (Lab Berizin)` <br> **EN:** `Negative Tests (Authorized Labs)` |
| 00:37 – 00:45 | Beat 12 — CTA End Card | Minimalist closing prompt inside center safe margins; clean abrupt end. | **ID:** `Sudah ada tes negatif di API-mu?` <br> **EN:** `Running negative API auth tests?` |

### Asset Requirements & Production Notes
- Custom 1080×1920 vector schematics; strictly fictional labels (`User A`, `User B`, `Fictional Local Lab`).
- Zero screenshots of live services, zero HTTP exploit strings, zero unauthorized testing prompts.

---

## 6. Platform Metadata (ID & EN, `B-13`–`B-18`)

### Indonesian (ID)

#### TikTok (ID)
- **Opening Frame (`00:00`):** `Token Valid ≠ Data Aman`
- **Caption:** Sudah login bukan berarti setiap data di API aman—kenali celah BOLA (*Broken Object Level Authorization*) dan cara menutupnya di server. Proyek API-mu sudah pakai tes negatif otomatis?
- **Hashtags:** `#CybersecurityID #APISecurity #BOLA #DeveloperIndonesia #TheDigitalFrontier`

#### Instagram Reels (ID)
- **Cover Text (4:5 Grid-Safe):** `Bug Otorisasi API (BOLA)`
- **Caption:** Autentikasi hanya menjawab *siapa kamu*; otorisasi menentukan *objek mana yang boleh kamu akses*. Simpan Reels + carousel pendamping ini sebagai checklist defensif keamanan API:
  1. Verifikasi kepemilikan objek di server pada setiap request
  2. Terapkan kebijakan *deny-by-default*
  3. Jangan hanya mengandalkan ID acak/UUID tanpa cek otorisasi
  4. Jalankan tes negatif otomatis di lab lokal atau sistem berizin eksplisit
- **Hashtags:** `#APISecurity #CybersecurityIndonesia #BackendDev #SecureCoding #TheDigitalFrontier`

#### YouTube Shorts (ID)
- **Title:** `Satu Bug Otorisasi API (BOLA) Bisa Bocorkan Data #Shorts` *(56 chars — within 100-char limit)*
- **Description:** Mengapa token login yang valid tidak cukup melindungi data tiap pengguna di API? Video defensif ini menjelaskan konsep BOLA (*Broken Object Level Authorization* — `API1:2023` di OWASP API Security Top 10, kerap dikaitkan dengan IDOR dan `CWE-639`) memakai contoh aplikasi faktur fiktif di lab lokal, serta langkah perbaikan: cek kepemilikan di server pada setiap request, *deny-by-default*, dan tes negatif otomatis. ID acak (seperti UUID) tidak menggantikan cek otorisasi server. Selalu lakukan pengujian hanya di lab lokal atau sistem dengan izin eksplisit.

  Referensi sumber primer (diakses `2026-12-07`):
  - OWASP API Security Top 10 (2023) — API1:2023 BOLA: https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/
  - OWASP Authorization Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
  - OWASP WSTG v4.2 — Testing for IDOR (`WSTG-ATHZ-04`): https://wstg.owasp.org/v4.2/4-Web_Application_Security_Testing/05-Authorization_Testing/04-Testing_for_Insecure_Direct_Object_References/
  - MITRE CWE-639: https://cwe.mitre.org/data/definitions/639.html
- **Tags:** `BOLA, IDOR, API security, cybersecurity, OWASP API1, CWE-639, secure coding, The Digital Frontier`

### English (EN)

#### TikTok (EN)
- **Opening Frame (`00:00`):** `Valid Login ≠ Safe API`
- **Caption:** A valid login token proves who you are—not which records you own. Here is how BOLA happens conceptually and how server-side checks stop it. Do your API suites run cross-user negative tests?
- **Hashtags:** `#APISecurity #Cybersecurity #AppSec #DevSecOps #TheDigitalFrontier`

#### Instagram Reels (EN)
- **Cover Text (4:5 Grid-Safe):** `One API Bug: BOLA Explained`
- **Caption:** Authentication checks identity; authorization protects individual objects. Save this defensive checklist (and swipe our companion 6-slide carousel) for your next API review:
  1. Enforce server-side object ownership checks on every request
  2. Default to deny-by-default authorization policies
  3. Never rely on random IDs/UUIDs alone without server-side checks
  4. Automate negative regression tests strictly in local labs or explicitly authorized systems
- **Hashtags:** `#APISecurity #Cybersecurity #SecureCoding #SoftwareEngineering #TheDigitalFrontier`

#### YouTube Shorts (EN)
- **Title:** `BOLA Explained: One API Authorization Bug #Shorts` *(49 chars — within 100-char limit)*
- **Description:** Why is a valid login token not enough to protect user records behind an API? This defensive explainer introduces Broken Object Level Authorization (BOLA — `API1:2023` in the OWASP API Security Top 10, closely linked to IDOR and MITRE `CWE-639`) using a fictional local-lab invoice example, then covers remediation: per-request server-side ownership checks, deny-by-default policies, and automated negative regression tests. Random/opaque IDs never replace server-side authorization checks. Test strictly in local labs or systems with explicit authorization.

  Primary sources (accessed `2026-12-07`):
  - OWASP API Security Top 10 (2023) — API1:2023 BOLA: https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/
  - OWASP Authorization Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
  - OWASP WSTG v4.2 — Testing for IDOR (`WSTG-ATHZ-04`): https://wstg.owasp.org/v4.2/4-Web_Application_Security_Testing/05-Authorization_Testing/04-Testing_for_Insecure_Direct_Object_References/
  - MITRE CWE-639: https://cwe.mitre.org/data/definitions/639.html
- **Tags:** `BOLA, IDOR, API security, Broken Object Level Authorization, OWASP API1, CWE-639, AppSec, The Digital Frontier`

---

## 7. Bilingual Parity Notes & Approval / Production Gates

### Bilingual Parity Notes
- **Factual Scope:** Both ID and EN versions introduce BOLA and IDOR conceptually via the exact same fictional local-lab invoice app, draw the exact same authentication vs. authorization distinction, and prescribe the exact same three defensive controls (per-request server-side ownership checks, deny-by-default, automated negative regression tests).
- **Caveat & Safety Parity:** Both versions preserve fictional-lab framing, the explicit authorization requirement for testing, and the carousel/description note that opaque IDs never replace server-side authorization checks.
- **Localization:** Conversational Indonesian developer voice (`B-07`/`B-08`: `sudah login`, `cek kepemilikan`, `tolak otomatis tanpa izin eksplisit`) avoids translation-ese while preserving exact technical meanings for `BOLA`, `IDOR`, `API`, and `deny-by-default`.

### Editorial & Script Approval Gate (Completed `2026-12-07`)
- [x] Research brief approved (primary sources verified against `research/sources/primary-sources-register.md`)
- [x] Claims checked against primary sources (`C04-1`, `C04-3` verified; `C04-2`, `C04-4` contextual; UUID caveat & ethical boundary preserved)
- [x] Strictly defensive framing verified (fictional local-lab example only; zero exploit payloads or unauthorized testing instructions)
- [x] Bilingual factual parity confirmed (same scope, caveats, terminology, and localized phrasing across ID & EN)
- [x] Human script approval recorded (Repository Owner, `2026-12-07`)

### Pre-Recording, Production & Publishing Gate (Pending — Do Not Check Until Executed)
- [ ] Narration recorded (ID & EN voiceover pacing verified at 35–45s)
- [ ] Subtitles synced and bilingual pronunciation reviewed
- [ ] Assets licensed, rights cleared, and privacy/platform compliance checked
- [ ] Mobile export checked (9:16 safe zones, 2–4s visual beats legible on mute, 4:5 carousel cover crop)
- [ ] Published URL recorded in `analytics/CONTENT_TRACKER.csv`
