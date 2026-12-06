# Draft Script Package: Passkeys Explained: Why Phishing-Resistant Login Matters

**Topic ID:** `07_passkeys-phishing-resistant-login`  
**Pillar:** Cybersecurity  
**Series:** Security in 40 Seconds  
**Audience:** General technology audience, students, developers, IT practitioners  
**Status:** DRAFT — PENDING HUMAN EDITORIAL APPROVAL  
**Draft Created:** 2026-12-07  
**Human Editorial Sign-off:** Pending (Human Editor & Fact-Checker)  
**Target Duration:** 35–45 seconds  
**Format:** Short Video (9:16 Vertical) + Companion Carousel (ID & EN)  
**Idea Reference:** `content/ideas/07_passkeys-phishing-resistant-login.md`  
**Benchmark Reference IDs Applied:** `B-01`, `B-03`, `B-04`, `B-08`, `B-12`, `B-13`, `B-14`, `B-15`, `B-16`, `B-17`, `B-18`, `B-19`, `B-20`, `B-21`, `B-22` *(see `research/sources/niche-benchmark-references.md`: Contrast/Myth-vs-Reality 3-layer opening gate, calm strictly defensive Security-in-40-Seconds tone, 2–4s visual beats, beginner-clear jargon unpacking, 6-slide carousel blueprint, and cross-platform packaging matrix)*  
**Primary Source IDs Cited:** `S-07-1`, `S-07-2`, `S-07-3`, `S-07-4` *(verified on `2026-12-07` in `research/sources/primary-sources-register.md`)*  

> **Editorial Notice:** This package is a **DRAFT — PENDING HUMAN EDITORIAL APPROVAL**. Primary source URLs have been retrieved and logged in `research/sources/primary-sources-register.md`, but a human editor must still inspect every claim, confirm strictly defensive framing, verify exact standard versions and passages, confirm bilingual parity, and sign off prior to recording or publication.

---

## 1. Canonical Research Brief

### Central Thesis
**Passkeys**—built on FIDO2 and W3C WebAuthn public-key cryptography—replace reusable shared secrets with domain-bound cryptographic proofs that stop lookalike phishing sites, while still requiring careful planning for device sync, fallback recovery channels, device security, and session protection.

### Claim Register

| Claim ID | Claim | Status | Caveats & Scope | Source ID & Exact Verified URL |
|---|---|---|---|---|
| `C07-1` | Passkeys built on W3C WebAuthn and FIDO2 standards use public-key cryptography: the private key remains inside the user's authenticator (unlocked locally via biometrics or device PIN), so no reusable password is sent across the network. | `VERIFIED_SOURCE_PENDING_HUMAN_APPROVAL` | Cite W3C WebAuthn Level 3 (`2026-08-25` Recommendation; Level 2: `2021-04-08`) accurately in descriptions; keep narration accessible and jargon-explained. | `S-07-1` — W3C WebAuthn Level 3 & Level 2: https://www.w3.org/TR/webauthn-3/ ; https://www.w3.org/TR/webauthn-2/ <br> `S-07-2` — FIDO Alliance Passkeys: https://fidoalliance.org/passkeys/ |
| `C07-2` | WebAuthn cryptographic login responses are strictly bound to the relying party's exact domain (origin binding), preventing credentials from signing in on lookalike phishing sites. | `VERIFIED_SOURCE_PENDING_HUMAN_APPROVAL` | Protects the authentication exchange against phishing and replay; does **not** eliminate all account takeover risks such as compromised devices or stolen active session cookies. | `S-07-1` — https://www.w3.org/TR/webauthn-3/ <br> `S-07-3` — NIST SP 800-63B-4 (`2025-07-31`): https://doi.org/10.6028/NIST.SP.800-63b-4 |
| `C07-3` | Compared with conventional Multi-Factor Authentication (`MFA`) methods like SMS One-Time Passwords (`OTP`), voice calls, push prompts, or manually typed authenticator-app codes, FIDO/WebAuthn passkeys are phishing-resistant because a user cannot be tricked into typing a secret into a fake page. | `VERIFIED_SOURCE_PENDING_HUMAN_APPROVAL` | Explain `MFA` and `OTP` on first use. Avoid calling SMS or authenticator apps "useless"—frame passkeys as a stronger phishing-resistant upgrade. Strictly defensive framing only. | `S-07-3` — https://doi.org/10.6028/NIST.SP.800-63b-4 ; https://csrc.nist.gov/pubs/sp/800/63/B/4/final <br> `S-07-4` — CISA Phishing-Resistant MFA Fact Sheet: https://www.cisa.gov/sites/default/files/2023-01/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf |
| `C07-4` | Passkeys can be **device-bound** (non-exportable hardware keys or single device) or **synced** across a user's devices via a platform keychain or password manager; synced passkeys simplify device-loss recovery, but poorly secured fallback recovery paths (such as weak SMS resets) can weaken overall account security. | `VERIFIED_SOURCE_PENDING_HUMAN_APPROVAL` | Practical tradeoff framing: teams and users should plan account recovery and maintain backup authenticators without leaving weak downgrade paths wide open. | `S-07-2` — https://fidoalliance.org/passkeys/ ; https://fidoalliance.org/specifications/ <br> `S-07-3` — https://doi.org/10.6028/NIST.SP.800-63b-4 |

### Verified Primary Sources Cited (`research/sources/primary-sources-register.md`)
- **`S-07-1`** — World Wide Web Consortium (W3C), *Web Authentication: An API for accessing Public Key Credentials — Level 3* (`2026-08-25` Recommendation) & *Level 2* (`2021-04-08` Recommendation) (Accessed `2026-12-07`, Tier: `primary_or_institutional`): https://www.w3.org/TR/webauthn-3/ and https://www.w3.org/TR/webauthn-2/
- **`S-07-2`** — FIDO Alliance, *Passkeys (FIDO2 / Multi-Device & Device-Bound FIDO Credentials)* & *Specifications Overview*, living official standard portal (Accessed `2026-12-07`, Tier: `primary_or_institutional`): https://fidoalliance.org/passkeys/ and https://fidoalliance.org/specifications/
- **`S-07-3`** — National Institute of Standards and Technology (NIST), *NIST Special Publication 800-63B-4: Digital Identity Guidelines — Authentication and Authenticator Management (Revision 4)* (`2025-07-31`, Accessed `2026-12-07`, Tier: `primary_or_institutional`): https://doi.org/10.6028/NIST.SP.800-63b-4 and https://csrc.nist.gov/pubs/sp/800/63/B/4/final
- **`S-07-4`** — Cybersecurity and Infrastructure Security Agency (CISA), *Implementing Phishing-Resistant MFA (Fact Sheet)* (`2022-10-31`, Accessed `2026-12-07`, Tier: `primary_or_institutional`): https://www.cisa.gov/sites/default/files/2023-01/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf

### Caveats, Uncertainty & Safety Guardrails
- **Strictly defensive framing (`B-04`):** Explain cryptographic defense and authentication tradeoffs conceptually. Zero phishing templates, adversary-in-the-middle toolkit names, or attack instructions.
- **No "passkeys make you unhackable" hype:** Explicitly state that passkeys protect login against phishing and credential reuse, **not** malware on a compromised device or stolen active session cookies (`S-07-1`, `S-07-4`).
- **Balanced comparison:** Never claim SMS or authenticator-app codes are "useless"; frame passkeys as a phishing-resistant upgrade over phishable codes (`S-07-3`, `S-07-4`).
- **Recovery honesty:** Highlight synced vs. device-bound passkey tradeoffs and weak fallback recovery risks (`S-07-2`, `S-07-3`).

### Open Questions for Human Editor
1. Should we mention `FIDO2` and `WebAuthn` verbally in the 40-second narration or keep spoken narration to "kriptografi kunci publik / public-key cryptography" while citing `FIDO2 / W3C WebAuthn Level 3` in overlays, Carousel Slide 6, and YouTube descriptions? *(Current draft names FIDO2 & WebAuthn concisely on-screen and in Slide 3/6 for maximum spoken clarity.)*
2. Confirm preferred Indonesian phrasing for `origin binding` ("pengikatan domain / *origin binding*") for consistent brand terminology.
3. Verify whether to add a short enterprise note in the YouTube description distinguishing synced passkeys from hardware-bound security keys under NIST SP 800-63B-4.

---

## 2. Indonesian Version (ID)

### Hook (00:00 – 00:05) — *Contrast / Myth-vs-Reality (3-Layer Opening Gate: `B-01`, `B-04`)*
> "Password panjang dan kode OTP memang membantu, tapi keduanya masih bisa terkecoh halaman login palsu."

### Narration (00:05 – 00:37)
> "Pada MFA—*Multi-Factor Authentication* atau autentikasi multifaktor—biasa, kode OTP (*One-Time Password*) dari SMS atau aplikasi masih bisa tanpa sengaja kamu ketik ke situs tiruan. Passkey bekerja berbeda dengan kriptografi kunci publik: kunci privatnya tetap tersimpan di perangkatmu dan dibuka lewat biometrik atau PIN, sehingga tidak ada rahasia bersama yang dikirim lewat jaringan. Kuncinya ada pada pengikatan domain: perangkat otomatis mengecek alamat situs asli, jadi halaman phishing tiruan langsung ditolak. Passkey yang tersinkronisasi memudahkan pemulihan saat perangkat hilang, tapi jalur pemulihan yang lemah tetap berisiko. Ingat, passkey melindungi proses login, bukan dari malware perangkat atau pencurian sesi aktif."

### Call to Action (00:37 – 00:45)
> "Akun penting mana yang sudah kamu pindahkan ke passkey, dan mana yang masih pakai kode OTP? Cerita di komentar!"

### ID Production & Narration Notes
- **Word count:** Hook 15 words | Narration 96 words | CTA 19 words | Total 130 words (~39–43s at calm defensive cadence per `B-04`, `B-08`, `B-12`).
- **Acronyms explained on first use:** `MFA` (*Multi-Factor Authentication* / autentikasi multifaktor), `OTP` (*One-Time Password* / kode sekali pakai). `FIDO2 / W3C WebAuthn` shown cleanly in storyboard overlay & carousel.
- **Pronunciation check:** `passkey` (pas-ki), `OTP` (o-ti-pi), `MFA` (em-ef-ey), `phishing` (fi-syin), `PIN` (pin).
- **Guardrail check:** Calm, strictly defensive, zero panic wording, acknowledges OTP helps while highlighting passkeys' phishing-resistant upgrade and limits.

---

## 3. English Version (EN)

### Hook (00:00 – 00:05) — *Contrast / Myth-vs-Reality (3-Layer Opening Gate: `B-01`, `B-04`)*
> "Strong passwords and one-time codes help, yet both can still be tricked by a fake login page."

### Narration (00:05 – 00:37)
> "With conventional MFA—Multi-Factor Authentication—a One-Time Password, or OTP, from SMS or an authenticator app can still be typed into a lookalike site. Passkeys use public-key cryptography instead: your private key stays inside your device, unlocked locally with biometrics or a PIN, so no reusable secret crosses the network. Crucially, login proofs are bound to the exact domain, meaning spoofed phishing pages simply will not work. Synced passkeys simplify recovery if you lose a device, though weak fallback resets still create risk. Remember: passkeys protect login against phishing, not compromised devices or stolen active sessions."

### Call to Action (00:37 – 00:45)
> "Which critical accounts have you upgraded to passkeys, and where do you still rely on codes? Let us know below."

### EN Production & Narration Notes
- **Word count:** Hook 17 words | Narration 94 words *(target: 80–105 words)* | CTA 20 words | Total 131 words (~39–43s at calm analytical cadence per `B-03`, `B-04`).
- **Acronyms explained on first use:** `MFA` (Multi-Factor Authentication), `OTP` (One-Time Password).
- **Delivery tone:** Calm, methodical, strictly defensive (`B-04`). Pause cleanly before "Remember: passkeys protect login against phishing..."

---

## 4. Companion Carousel Outline (6 Slides — ID & EN)

- **Format:** 4:5 Portrait (`1080×1350`) minimalist editorial carousel following the 6-Slide High-Save Blueprint (`B-19`–`B-22`).
- **Constraint Check:** Every slide strictly `<= 50 words` per language for crisp mobile legibility.
- **Status:** DRAFT — PENDING HUMAN EDITORIAL APPROVAL.

### Slide 1 — Hook Cover
- **ID Headline:** Kenapa Passkey Tahan Terhadap Phishing?
- **ID Subtext:** Tidak ada password yang dikirim, dan situs tiruan langsung ditolak otomatis. Geser untuk lihat cara kerjanya.
- **EN Headline:** Why Passkeys Resist Phishing Attacks
- **EN Subtext:** No shared password crosses the network, and lookalike domains fail automatically. Swipe to see how it works.
- **Visual Direction:** Minimalist dark-slate cover featuring a clean hardware-key emblem locked cryptographically to a verified domain pill (`example.com`). Subtle amber shield accent.

### Slide 2 — Context / Contrast (Phishable MFA vs. Passkeys)
- **ID Headline:** Kode OTP vs. Passkey
- **ID Copy:** **SMS & Aplikasi OTP** tetap lebih aman dari password saja, namun kode yang diketik manual bisa diteruskan ke situs palsu. **Passkey** (*FIDO2 / WebAuthn*) menghapus rahasia yang bisa diketik dan memverifikasi domain secara kriptografis.
- **EN Headline:** Typed Codes vs. Passkeys
- **EN Copy:** **SMS & App OTPs** are still stronger than passwords alone, yet manually typed codes can be entered on fake sites. **Passkeys** (FIDO2 / WebAuthn) remove typed secrets and verify the exact domain cryptographically.
- **Visual Direction:** Clean split comparison: Left (`Password + Typed OTP -> Vulnerable to Fake Domain`), Right (`Passkey -> Cryptographic Domain Check -> Blocked on Lookalike`).

### Slide 3 — Visual Mechanism (How Passkey Login Works)
- **ID Headline:** Alur Login Passkey dalam 3 Langkah
- **ID Copy:**
  1. **Tantangan acak:** Situs mengirim tantangan login unik ke perangkatmu.
  2. **Cek domain lokal:** Perangkat memeriksa alamat domain persis dan membuka kunci privat via biometrik/PIN.
  3. **Tanda tangan digital:** Hanya bukti kriptografis yang dikirim—kunci privat tetap di perangkat.
- **EN Headline:** How Passkey Sign-In Works (3 Steps)
- **EN Copy:**
  1. **Challenge:** The site sends a unique login challenge to your device.
  2. **Domain check:** Your authenticator verifies the exact domain and unlocks the private key locally via biometrics or PIN.
  3. **Signed proof:** Only the cryptographic signature travels—never your private key.
- **Visual Direction:** 3-step vertical schematic (`Site Challenge -> Device Origin Check + Biometric -> Signed Proof Returned`) with a lock badge keeping "Private Key" inside the device box.

### Slide 4 — Limits & Tradeoffs (No Silver Bullet)
- **ID Headline:** Batasan & Tradeoff Passkey
- **ID Copy:**
  - **Synced vs. Device-Bound:** Sinkronisasi memudahkan pemulihan; kunci fisik memperketat isolasi perangkat.
  - **Jalur pemulihan:** Reset SMS yang lemah bisa melemahkan proteksi passkey.
  - **Bukan kebal total:** Malware perangkat dan pencurian sesi aktif tetap menjadi risiko.
- **EN Headline:** Passkey Limits & Tradeoffs
- **EN Copy:**
  - **Synced vs. Device-Bound:** Sync eases recovery; hardware keys tighten device isolation.
  - **Recovery paths:** Weak fallback resets (like basic SMS) can undermine passkeys.
  - **Not a silver bullet:** Compromised devices and stolen active sessions remain separate risks.
- **Visual Direction:** Three calm analytical cards with restrained amber border callouts highlighting realistic defense-in-depth boundaries.

### Slide 5 — Actionable Checklist (Save Trigger)
- **ID Headline:** Checklist Aman Beralih ke Passkey
- **ID Copy:**
  1. Aktifkan passkey lebih dulu di akun utama (email, pengelola sandi, layanan keuangan).
  2. Siapkan minimal dua perangkat atau kunci cadangan untuk pemulihan.
  3. Periksa & perketat metode pemulihan cadangan akun.
  4. Tetap jaga pembaruan sistem dan kebersihan perangkat.
- **EN Headline:** Practical Passkey Adoption Checklist
- **EN Copy:**
  1. Enable passkeys on high-value accounts first (email, password manager, financial accounts).
  2. Register at least two devices or a backup hardware key for recovery.
  3. Audit and tighten fallback account recovery channels.
  4. Keep OS updates and device hygiene active to protect sessions.
- **Visual Direction:** Clean 4-item scannable checklist card designed for high Instagram save rate (`B-19`, `B-20`).

### Slide 6 — Takeaway, Verified Sources & CTA
- **ID Headline:** Passkey Mengubah Login Jadi Tahan Phishing—Tetap Lapis Keamanannya
- **ID Copy:** Simpan checklist ini sebelum memigrasikan akun pentingmu. Akun apa yang pertama kali kamu pasangi passkey?
- **ID Sources:** W3C WebAuthn Level 3 (2026); FIDO Alliance Passkeys; NIST SP 800-63B-4 (2025); CISA Phishing-Resistant MFA (2022).
- **EN Headline:** Passkeys Upgrade Login Security—Layer Them With Device Hygiene
- **EN Copy:** Save this checklist before migrating critical accounts. Which account did you move to passkeys first?
- **EN Sources:** W3C WebAuthn Level 3 (2026); FIDO Alliance Passkeys; NIST SP 800-63B-4 (2025); CISA Phishing-Resistant MFA (2022).
- **Visual Direction:** High-contrast takeaway card with compact source footer box and clean brand mark ("The Digital Frontier — Understand Tomorrow, Today.").

---

## 5. 9:16 Vertical Storyboard Table (2–4s Visual Beats: `B-01`, `B-04`, `B-16`)

| Time | Scene | Visual | On-Screen Overlay |
|---|---|---|---|
| 00:00 – 00:03 | Hook Layer 1–3: Lookalike Trap | Immediate motion: two nearly identical login URLs appear side by side; an OTP arrow moves toward the lookalike address, triggering a calm amber warning ring. | **ID:** `OTP Masih Bisa Di-Phishing` <br> **EN:** `Typed Codes Can Be Phished` |
| 00:03 – 00:05 | Context Bridge: Still Useful, Not Immune | Split card shows Password + OTP improving baseline safety, then highlights the human-typing gap on fake pages. | **ID:** `Membantu, Tapi Rentan Situs Palsu` <br> **EN:** `Helpful, Yet Phishable` |
| 00:05 – 00:09 | Acronym Unpack: MFA & OTP | Clean typography reveals `MFA` and `OTP` definitions while showing an SMS/app 6-digit box being manually typed. | **ID:** `MFA & OTP: Kode Sekali Pakai` <br> **EN:** `MFA & OTP: One-Time Passwords` |
| 00:09 – 00:13 | Passkey Shift: Public-Key Crypto | Manual typing box wipes away; two matching geometric keys appear—Public Key on server, Private Key locked inside phone. | **ID:** `Passkey: Kriptografi Kunci Publik` <br> **EN:** `Passkeys: Public-Key Crypto` |
| 00:13 – 00:17 | Local Unlock & Zero Secret Sent | Biometric/PIN ripple unlocks private key locally inside phone; only a signed check badge crosses the network. | **ID:** `Kunci Privat Tetap di Perangkat` <br> **EN:** `Private Key Never Leaves Device` |
| 00:17 – 00:21 | Standards Badge: FIDO2 / WebAuthn | Minimal schematic badge displays `FIDO2 / W3C WebAuthn` connecting phone authenticator to legitimate site server. | **ID:** `Standar FIDO2 & W3C WebAuthn` <br> **EN:** `Built on FIDO2 & WebAuthn` |
| 00:21 – 00:25 | Origin Binding Payoff | Lookalike domain (`examp1e.com`) tries requesting login; authenticator compares domain strings and cleanly blocks sign-in. | **ID:** `Pengikatan Domain: Situs Palsu Ditolak` <br> **EN:** `Origin Binding Blocks Fake Domains` |
| 00:25 – 00:29 | Tradeoff: Synced vs. Device-Bound | Two neat icons compare Synced Passkey (phone + laptop cloud sync) vs. Hardware Key (single device isolation). | **ID:** `Synced vs. Kunci Fisik` <br> **EN:** `Synced vs. Device-Bound Keys` |
| 00:29 – 00:33 | Recovery Caveat Beat | Strong front door (`Passkey`) appears next to an unlocked side door (`Weak SMS Reset`), highlighting recovery hygiene. | **ID:** `Waspadai Jalur Pemulihan Lemah` <br> **EN:** `Watch Weak Fallback Recovery` |
| 00:33 – 00:37 | Security Boundary Caveat | Shield surrounds Login Stage only; separate icons mark "Device Malware" & "Active Session Cookies" outside its scope. | **ID:** `Lindungi Login, Tetap Jaga Perangkat` <br> **EN:** `Protects Login, Not Compromised Devices` |
| 00:37 – 00:41 | Defensive Takeaway Frame | Clean 3-layer stack appears: Passkey + Safe Recovery + Clean Device. | **ID:** `Keamanan Akun Tetap Berlapis` <br> **EN:** `Account Security Stays Layered` |
| 00:41 – 00:45 | Discussion CTA & End Frame | Minimal editorial question inside center safe zone clearing TikTok/Reels/Shorts overlays. | **ID:** `Akun mana yang sudah pakai passkey?` <br> **EN:** `Which accounts use passkeys now?` |

### Asset Requirements & Visual Notes
- Strictly defensive conceptual diagrams (`1080×1920`, 9:16) using fictional placeholder domains (`example.com` vs. `examp1e.com`)—zero real brands or live phishing demos.
- Every visual beat shifts within 2–4 seconds; all diagram labels stay `<= 12 words` inside center safe zone.
- Proofread bilingual subtitles carefully so cryptographic terms remain clear on mute.

---

## 6. Platform Metadata (ID & EN — Tailored per `B-13`–`B-18`)

### Indonesian (ID)

#### TikTok (ID)
- **Opening Frame / Cover Text (`00:00`):** `OTP Masih Bisa Di-Phishing`
- **Caption:** Passkey mengganti password dengan kriptografi kunci publik yang terikat langsung ke domain asli—jadi halaman login palsu otomatis ditolak. Akun penting mana yang sudah kamu pindahkan ke passkey?
- **Hashtags:** `#Passkeys #KeamananSiber #CybersecurityID #AntiPhishing #TheDigitalFrontier`

#### Instagram Reels (ID)
- **Cover Text (4:5 Grid-Safe):** `Passkey: Login Tahan Phishing`
- **Caption:** Kode OTP jauh lebih baik dari password saja, tapi passkey membawa login satu langkah lebih aman lewat pengikatan domain (*origin binding*). Simpan video ini & cek carousel 6 slide pendampingnya sebagai checklist migrasi:
  - Prioritaskan email utama & password manager
  - Siapkan perangkat/kunci cadangan
  - Audit jalur pemulihan SMS yang lemah
  - Tetap jaga kebersihan perangkat dari malware & pencurian sesi
  Bagikan ke rekan kerja atau keluarga yang ingin mengamankan akunnya!
- **Hashtags:** `#Passkeys #CybersecurityIndonesia #KeamananAkun #TechExplainer #TheDigitalFrontier`

#### YouTube Shorts (ID)
- **Title:** `Passkey Explained: Kenapa Login Ini Tahan Phishing? #Shorts` *(59 chars — within 100-char limit)*
- **Description:** Bagaimana passkey berbasis standar FIDO2 dan W3C WebAuthn melindungi akun dari halaman login phishing tanpa mengirim password yang bisa dipakai ulang? Video ini membahas cara kerja kriptografi kunci publik, pengikatan domain (origin binding), perbandingan dengan kode OTP pada MFA biasa, tradeoff sinkronisasi perangkat dan pemulihan akun, serta batasan keamanan seperti malware perangkat dan pencurian sesi aktif.

  Catatan editorial: Draf menunggu peninjauan editor manusia sebelum publikasi.
  Sumber primer terverifikasi (diakses 2026-12-07):
  - W3C Web Authentication (WebAuthn) Level 3 (2026-08-25) & Level 2: https://www.w3.org/TR/webauthn-3/
  - FIDO Alliance — Passkeys: https://fidoalliance.org/passkeys/
  - NIST SP 800-63B-4 Digital Identity Guidelines (2025-07-31): https://doi.org/10.6028/NIST.SP.800-63b-4
  - CISA Implementing Phishing-Resistant MFA Fact Sheet: https://www.cisa.gov/sites/default/files/2023-01/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf
- **Tags:** `passkey, passkeys explained, webauthn, FIDO2, MFA, anti phishing, keamanan siber, The Digital Frontier`

### English (EN)

#### TikTok (EN)
- **Opening Frame / Cover Text (`00:00`):** `Typed Codes Can Be Phished`
- **Caption:** Passkeys replace reusable passwords with domain-bound public-key cryptography, blocking lookalike phishing pages automatically—while still requiring clean devices and smart recovery paths. Which accounts have you moved to passkeys?
- **Hashtags:** `#Passkeys #Cybersecurity #WebAuthn #MFA #TheDigitalFrontier`

#### Instagram Reels (EN)
- **Cover Text (4:5 Grid-Safe):** `Passkeys: Phishing-Resistant Login`
- **Caption:** One-time codes beat passwords alone, yet passkeys upgrade login with cryptographic domain binding under FIDO2 and W3C WebAuthn. Save this explainer (and our companion 6-slide carousel) for your rollout checklist:
  - Upgrade email and password managers first
  - Add a backup device or hardware key
  - Tighten weak fallback recovery paths
  - Pair passkeys with device hygiene to guard active sessions
  Send this to a teammate planning safer sign-in flows.
- **Hashtags:** `#Passkeys #Cybersecurity #InfoSec #FIDO2 #TheDigitalFrontier`

#### YouTube Shorts (EN)
- **Title:** `Passkeys Explained: Why Phishing-Resistant Login Matters #Shorts` *(64 chars — within 100-char limit)*
- **Description:** How do passkeys built on FIDO2 and W3C WebAuthn stop lookalike phishing sites without sending a shared password across the network? We break down public-key cryptography, origin binding, how passkeys compare with SMS and authenticator-app OTP codes, synced vs. device-bound recovery tradeoffs, and why passkeys still do not eliminate device malware or stolen active session cookies.

  Editorial note: Draft pending human editorial sign-off prior to publication.
  Primary sources (accessed 2026-12-07):
  - W3C Web Authentication (WebAuthn) Level 3 (2026-08-25) & Level 2: https://www.w3.org/TR/webauthn-3/
  - FIDO Alliance — Passkeys: https://fidoalliance.org/passkeys/
  - NIST SP 800-63B-4 Digital Identity Guidelines (2025-07-31): https://doi.org/10.6028/NIST.SP.800-63b-4
  - CISA Implementing Phishing-Resistant MFA Fact Sheet: https://www.cisa.gov/sites/default/files/2023-01/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf
- **Tags:** `passkeys explained, phishing-resistant MFA, webauthn, FIDO2, cybersecurity, authentication, The Digital Frontier`

---

## 7. Bilingual Parity Notes & Human Approval Checklist

### Bilingual Parity Notes
- **Factual Scope:** Both ID and EN cover identical core mechanics: typed OTP vulnerability to fake sites (without calling OTP useless), public-key cryptography keeping private keys local, domain/origin binding blocking lookalike sites, synced vs. device-bound recovery tradeoffs, and remaining non-login risks.
- **Caveat Parity:** Both versions explicitly state that weak fallback recovery paths can undermine protection and that passkeys protect login against phishing rather than compromised devices or stolen active session cookies.
- **Localization:** Indonesian script keeps natural spoken cadence (`memang membantu`, `kuncinya ada pada`, `langsung ditolak`) and unpacks `MFA` and `OTP` on first use in both languages.
- **Defensive Discipline:** Strictly conceptual defensive security framing in both versions; zero offensive tooling, attack demos, or fearmongering.

### Bilingual Parity Review (Unchecked — Human Reviewer Required)
- [ ] Same factual scope across ID and EN scripts, 6-slide carousel, storyboard overlays, and platform metadata
- [ ] Same security boundaries and recovery caveats preserved in both languages
- [ ] Acronyms (`MFA`, `OTP`) and standards (`FIDO2`, `W3C WebAuthn`) remain accurate across languages
- [ ] Indonesian phrasing is conversational and clear (zero literal translation-ese) without softening caveats
- [ ] Zero unverified statistics or added claims in either language

### Human Editorial Approval & Pre-Publish Checklist (Unchecked — Do Not Record or Publish Until Complete)
- [ ] Human editor reviewed every `VERIFIED_SOURCE_PENDING_HUMAN_APPROVAL` claim against exact passages in `S-07-1` through `S-07-4`
- [ ] Verified current standard versions cited (`W3C WebAuthn Level 3` Aug 2026, `NIST SP 800-63B-4` Jul 2025)
- [ ] Confirmed strictly defensive framing (zero phishing instructions, exploit toolkits, or alarmism)
- [ ] Confirmed all URLs in Claim Register and YouTube descriptions match `research/sources/primary-sources-register.md`
- [ ] Spoken cadence (35–45s), pronunciation, and mute-first 9:16 storyboard beats reviewed
- [ ] Companion 6-slide carousel copy (`<= 50 words/slide`) and mobile legibility checked
- [ ] Asset rights, privacy, subtitles, and platform policy compliance verified
- [ ] Human editorial sign-off recorded (Name & Date: `Pending`)
