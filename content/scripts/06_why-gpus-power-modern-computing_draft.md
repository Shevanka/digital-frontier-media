# Draft Script Package: Why GPUs Became the Engine of Modern Computing

**Topic ID:** `06_why-gpus-power-modern-computing`  
**Pillar:** Technology & Innovation  
**Series:** The Tech Brief  
**Audience:** General technology audience, students, developers  
**Status:** DRAFT — PENDING HUMAN EDITORIAL APPROVAL  
**Draft Created:** 2026-12-07  
**Human Editorial Sign-off:** Pending (Human Editor & Fact-Checker)  
**Target Duration:** 35–45 seconds  
**Format:** Short Video (9:16 Vertical) + Companion Carousel (ID & EN)  
**Idea Reference:** `content/ideas/06_why-gpus-power-modern-computing.md`  
**Benchmark Reference IDs Applied:** `B-01`, `B-02`, `B-09`, `B-12`, `B-13`, `B-14`, `B-15`, `B-16`, `B-17`, `B-18`, `B-19`, `B-20`, `B-21`, `B-22` *(see `research/sources/niche-benchmark-references.md`: Mechanism Curiosity Gap 3-layer opening gate, 2–4s visual beat cadence, hardware-accurate Indonesian phrasing, 6-slide saveable carousel blueprint, and cross-platform packaging matrix)*  
**Primary Source IDs Cited:** `S-06-1`, `S-06-2`, `S-06-3`, `S-06-4` *(verified on `2026-12-07` in `research/sources/primary-sources-register.md`)*  

> **Editorial Notice:** This package is a **DRAFT — PENDING HUMAN EDITORIAL APPROVAL**. Primary source URLs have been retrieved and logged in `research/sources/primary-sources-register.md`, but a human editor must still inspect every claim, verify exact supporting passages, confirm bilingual parity and timing, and sign off before any recording, export, or publication.

---

## 1. Canonical Research Brief

### Central Thesis
A **CPU** (*Central Processing Unit*) is engineered for low-latency sequential control, whereas a **GPU** (*Graphics Processing Unit*) dedicates far more silicon to parallel arithmetic and high memory bandwidth—making GPUs ideal for the dense matrix operations behind graphics, scientific simulations, and modern AI, even as CPUs remain essential for everyday sequential logic and specialized accelerators emerge alongside GPUs for targeted workloads.

### Claim Register

| Claim ID | Claim | Status | Caveats & Scope | Source ID & Exact Verified URL |
|---|---|---|---|---|
| `C06-1` | CPUs devote substantial silicon to complex flow control and large caches to minimize latency on sequential tasks, while GPUs devote far more transistors to arithmetic units to maximize parallel throughput across thousands of concurrent threads. | `VERIFIED_SOURCE_PENDING_HUMAN_APPROVAL` | Explain `CPU` and `GPU` on first use; avoid reducing computing performance solely to raw core counts. | `S-06-1` — NVIDIA CUDA Programming Guide: https://docs.nvidia.com/cuda/cuda-programming-guide/index.html |
| `C06-2` | Deep learning and modern graphics workloads are dominated by dense matrix multiplications, where both parallel compute throughput and high memory bandwidth (keeping compute units fed with data) critically determine real-world performance. | `VERIFIED_SOURCE_PENDING_HUMAN_APPROVAL` | Keep explanations architecture-general unless citing a specific hardware generation and numeric precision mode. | `S-06-1` — https://docs.nvidia.com/cuda/cuda-programming-guide/index.html <br> `S-06-2` — NVIDIA Deep Learning Performance Guide: https://docs.nvidia.com/deeplearning/performance/dl-performance-matrix-multiplication/index.html |
| `C06-3` | Despite GPU dominance in parallel math, CPUs still outperform GPUs on low-latency, branching, sequential control tasks such as everyday operating-system orchestration and general application logic. | `VERIFIED_SOURCE_PENDING_HUMAN_APPROVAL` | Frame CPUs and GPUs as complementary partners inside modern systems rather than framing GPUs as universal CPU replacements. | `S-06-1` — https://docs.nvidia.com/cuda/cuda-programming-guide/index.html <br> `S-06-3` — Hennessy & Patterson (CACM 2019): https://doi.org/10.1145/3282307 |
| `C06-4` | As traditional single-thread CPU scaling slowed (slowdown of Dennard scaling), domain-specific architectures and custom matrix accelerators—such as Tensor Processing Units (`TPU`) and other AI accelerators—emerged alongside general-purpose GPUs to optimize efficiency on neural-network workloads. | `VERIFIED_SOURCE_PENDING_HUMAN_APPROVAL` | Do not cite 2017 TPU v1 benchmark ratios as current-generation comparisons; use strictly for architectural principles and efficiency motivation. | `S-06-3` — https://doi.org/10.1145/3282307 <br> `S-06-4` — Jouppi et al. (ISCA 2017 / CACM 2018): https://arxiv.org/abs/1704.04760 ; https://doi.org/10.1145/3154484 |

### Verified Primary Sources Cited (`research/sources/primary-sources-register.md`)
- **`S-06-1`** — NVIDIA Corporation, *NVIDIA CUDA Programming Guide — Introduction (CPU vs. GPU Architecture, Parallel Throughput, & Memory Bandwidth)*, living official documentation (Accessed `2026-12-07`, Tier: `primary`): https://docs.nvidia.com/cuda/cuda-programming-guide/index.html
- **`S-06-2`** — NVIDIA Corporation, *NVIDIA Deep Learning Performance Guide — Matrix Multiplication Background User's Guide*, living official documentation (Accessed `2026-12-07`, Tier: `primary`): https://docs.nvidia.com/deeplearning/performance/dl-performance-matrix-multiplication/index.html
- **`S-06-3`** — John L. Hennessy & David A. Patterson, *A New Golden Age for Computer Architecture*, Communications of the ACM, Vol. 62, No. 2, pp. 48–60 (`2019-02`, Accessed `2026-12-07`, Tier: `primary`): https://doi.org/10.1145/3282307
- **`S-06-4`** — Norman P. Jouppi et al., *In-Datacenter Performance Analysis of a Tensor Processing Unit* (ISCA `2017-04`) & *A Domain-Specific Architecture for Deep Neural Networks* (CACM `2018`) (Accessed `2026-12-07`, Tier: `primary`): https://arxiv.org/abs/1704.04760 and https://doi.org/10.1145/3154484

### Caveats, Uncertainty & Editorial Guardrails
- **No raw-core-count reductionism:** Explicitly highlight memory bandwidth and architectural layout alongside parallel cores (`S-06-1`, `S-06-2`).
- **No "GPUs replaced CPUs" hype:** Clearly state where CPUs remain faster and indispensable (`S-06-1`, `S-06-3`).
- **No stale benchmark ratios:** Keep architectural framing evergreen; never quote 2017 TPU v1 speedups or unverified current-gen vendor percentages (`S-06-4`).
- **Acronyms unpacked on first use:** Explain `CPU`, `GPU`, and `TPU` clearly the first time each appears.

### Open Questions for Human Editor
1. Should we keep the spoken reference to specialized accelerators broad ("akselerator khusus seperti TPU / specialized accelerators like TPUs") or omit `TPU` from narration and reserve it for Carousel Slide 4 and YouTube descriptions?
2. Confirm preferred Indonesian phrasing for `memory bandwidth` ("*memory bandwidth* atau lebar jalur memori") for our hardware glossary.
3. Verify whether any specific current-generation chip names should remain excluded to maximize evergreen shelf life.

---

## 2. Indonesian Version (ID)

### Hook (00:00 – 00:05) — *Mechanism Curiosity Gap (3-Layer Opening Gate: `B-01`, `B-02`)*
> "Kenapa chip yang awalnya dibuat untuk grafis game sekarang justru jadi mesin utama komputasi AI?"

### Narration (00:05 – 00:37)
> "Rahasianya ada pada arsitektur. CPU—*Central Processing Unit*—dirancang untuk tugas berurutan yang rumit, seperti mengatur sistem operasi dan logika bercabang dengan respons cepat. Sebaliknya, GPU—*Graphics Processing Unit*—mengalokasikan jauh lebih banyak ruang chip untuk ribuan operasi matematika paralel sekaligus. Kebetulan, grafis game, simulasi sains, dan pelatihan AI sama-sama bertumpu pada perkalian matriks raksasa. Tapi kuncinya bukan cuma jumlah *core*, melainkan *memory bandwidth*—lebar jalur data agar mesin hitung tidak menunggu. CPU tetap unggul untuk kontrol harian, sementara akselerator khusus seperti TPU—*Tensor Processing Unit*—kini ikut hadir mendampingi GPU demi efisiensi beban kerja tertentu."

### Call to Action (00:37 – 00:45)
> "Menurutmu, di masa depan komputasi AI akan tetap didominasi GPU atau beralih ke chip khusus? Tulis di komentar!"

### ID Production & Narration Notes
- **Word count:** Hook 15 words | Narration 89 words | CTA 18 words | Total 122 words (~38–42s at crisp editorial cadence per `B-09`, `B-12`).
- **Acronyms explained on first use:** `CPU` (*Central Processing Unit*), `GPU` (*Graphics Processing Unit*), `TPU` (*Tensor Processing Unit*), `memory bandwidth` (lebar jalur data).
- **Pronunciation check:** `CPU` (si-pi-yu), `GPU` (ji-pi-yu), `TPU` (ti-pi-yu), `memory bandwidth` (me-mo-ri bend-wit), `core` (kor).
- **Tone (`B-09`, `B-12`):** Analytical, hardware-accurate, effortless modern Indonesian—zero stiff literal translation.

---

## 3. English Version (EN)

### Hook (00:00 – 00:05) — *Mechanism Curiosity Gap (3-Layer Opening Gate: `B-01`, `B-02`)*
> "Why does a chip originally built to render video games now power modern AI computing?"

### Narration (00:05 – 00:37)
> "It comes down to architecture. A CPU—Central Processing Unit—devotes silicon to complex control logic and caches for fast, sequential tasks like running your operating system. A GPU—Graphics Processing Unit—dedicates far more transistors to running thousands of math operations in parallel. Video graphics, scientific simulations, and neural networks all rely on massive matrix multiplications, which fit that design. Performance is not just raw core count, though: high memory bandwidth keeps those compute units fed. CPUs still win at everyday branching control, while specialized accelerators like TPUs—Tensor Processing Units—now work alongside GPUs for targeted efficiency."

### Call to Action (00:37 – 00:45)
> "Will general-purpose GPUs stay on top for AI, or will custom chips take more ground? Share your view below."

### EN Production & Narration Notes
- **Word count:** Hook 15 words | Narration 93 words *(target: 80–105 words)* | CTA 19 words | Total 127 words (~38–43s at natural editorial cadence per `B-01`, `B-02`).
- **Acronyms explained on first use:** `CPU` (Central Processing Unit), `GPU` (Graphics Processing Unit), `TPU` (Tensor Processing Unit).
- **Delivery tone:** Calm curiosity and architectural clarity; punch contrast cleanly between "sequential tasks" and "in parallel."

---

## 4. Companion Carousel Outline (6 Slides — ID & EN)

- **Format:** 4:5 Portrait (`1080×1350`) minimalist editorial carousel following the 6-Slide High-Save Blueprint (`B-19`–`B-22`).
- **Constraint Check:** Every slide strictly `<= 50 words` per language for crisp mobile legibility.
- **Status:** DRAFT — PENDING HUMAN EDITORIAL APPROVAL.

### Slide 1 — Hook Cover
- **ID Headline:** Kenapa GPU Jadi Mesin Komputasi Modern?
- **ID Subtext:** Dari grafis game ke pelatihan AI—semuanya berawal dari satu perbedaan arsitektur. Geser untuk pahami mekanismenya.
- **EN Headline:** Why GPUs Power Modern Computing
- **EN Subtext:** From game graphics to AI training—it all starts with one architectural difference. Swipe to see how it works.
- **Visual Direction:** Clean dark-slate cover showing a wireframe pixel cube transforming into an ordered matrix grid; crisp swipe cue in bottom corner.

### Slide 2 — Context / Contrast (CPU ≠ GPU)
- **ID Headline:** CPU vs. GPU: Beda Desain, Beda Tugas
- **ID Copy:** **CPU** (*Central Processing Unit*): fokus pada kontrol rumit dan *cache* besar untuk tugas berurutan berlatensi rendah. **GPU** (*Graphics Processing Unit*): fokus pada ribuan unit hitung paralel untuk memproses banyak data sekaligus.
- **EN Headline:** CPU vs. GPU: Latency vs. Throughput
- **EN Copy:** **CPU** (Central Processing Unit): prioritizes complex control logic and large caches for low-latency sequential tasks. **GPU** (Graphics Processing Unit): devotes silicon to thousands of parallel math units for massive data throughput.
- **Visual Direction:** Two-column die-layout schematic (`CPU: Large Control + Cache / Few Fast Lanes` vs. `GPU: Compact Control / Dense Parallel ALU Grid`).

### Slide 3 — Visual Mechanism (Why Matrices & Bandwidth Matter)
- **ID Headline:** Mengapa AI Cocok dengan GPU?
- **ID Copy:**
  1. **Perkalian matriks:** Grafis 3D, simulasi sains, dan *neural network* sama-sama memecah kerja menjadi operasi matriks besar.
  2. **Eksekusi paralel:** GPU menghitung ribuan elemen bersamaan.
  3. **Memory bandwidth:** Jalur data lebar mencegah unit hitung menganggur.
- **EN Headline:** Why AI Fits GPU Architecture
- **EN Copy:**
  1. **Matrix math:** 3D graphics, scientific models, and neural networks rely on massive matrix multiplications.
  2. **Parallel execution:** GPUs compute thousands of elements simultaneously.
  3. **Memory bandwidth:** High-bandwidth memory feeds compute units without stalling.
- **Visual Direction:** 3-step progressive horizontal flow (`Step 1: Matrix Grid -> Step 2: Parallel Compute Lanes -> Step 3: High-Bandwidth Data Pipe`).

### Slide 4 — Limits & Tradeoffs (Beyond Raw Core Counts)
- **ID Headline:** 3 Catatan Penting Arsitektur Chip
- **ID Copy:**
  - **Bukan cuma jumlah core:** *Memory bandwidth* dan susunan data sama krusialnya.
  - **CPU tidak tergantikan:** Kontrol sistem operasi dan logika bercabang tetap lebih cepat di CPU.
  - **Akselerator khusus:** Chip seperti TPU (*Tensor Processing Unit*) hadir mendampingi GPU demi efisiensi.
- **EN Headline:** 3 Key Architectural Tradeoffs
- **EN Copy:**
  - **Beyond core count:** Memory bandwidth and data feeding matter just as much.
  - **CPUs still win:** OS orchestration and branching logic remain CPU strengths.
  - **Custom accelerators:** Domain-specific chips like TPUs complement GPUs for workload efficiency.
- **Visual Direction:** Three clean stacked tradeoff cards with minimalist geometric icons (bandwidth gauge, branching tree, modular ASIC chip).

### Slide 5 — Actionable Decision Matrix (Save Trigger)
- **ID Headline:** Panduan Ringkas: Pilih Mesin yang Tepat
- **ID Copy:**
  - **CPU:** Logika bercabang, manajemen sistem operasi, tugas harian respons cepat.
  - **GPU:** Grafis 3D, simulasi paralel, pelatihan & inferensi AI serbaguna.
  - **Akselerator Khusus (TPU/DSA):** Operasi matriks AI spesifik dengan target efisiensi daya tinggi.
- **EN Headline:** Quick Cheat Sheet: Matching Chip to Task
- **EN Copy:**
  - **CPU:** Branching logic, OS orchestration, low-latency sequential apps.
  - **GPU:** 3D graphics, parallel scientific compute, flexible AI training and inference.
  - **Specialized Accelerators (TPU/DSA):** Targeted neural-network matrix workloads prioritizing efficiency.
- **Visual Direction:** Scannable 3-row editorial reference table with subtle highlight borders—designed specifically for quick saving and bookmarking.

### Slide 6 — Takeaway, Verified Sources & CTA
- **ID Headline:** Masa Depan Komputasi Itu Hibrida, Bukan Satu Chip
- **ID Copy:** Simpan ringkasan ini sebagai referensi arsitektur dasar. Menurutmu chip khusus akan menyalip GPU, atau keduanya tetap berjalan berdampingan?
- **ID Sources:** NVIDIA CUDA & DL Performance Guides; Hennessy & Patterson (CACM, 2019); Jouppi et al. (ISCA 2017 / CACM 2018).
- **EN Headline:** Modern Computing Is Hybrid—Not One-Chip-Fits-All
- **EN Copy:** Save this as a quick hardware architecture reference. Will custom accelerators outpace GPUs, or will hybrid systems remain the standard?
- **EN Sources:** NVIDIA CUDA & DL Performance Guides; Hennessy & Patterson (CACM, 2019); Jouppi et al. (ISCA 2017 / CACM 2018).
- **Visual Direction:** High-contrast takeaway card with compact source footer box and clean brand mark ("The Digital Frontier — Understand Tomorrow, Today.").

---

## 5. 9:16 Vertical Storyboard Table (2–4s Visual Beats: `B-01`, `B-02`, `B-16`)

| Time | Scene | Visual | On-Screen Overlay |
|---|---|---|---|
| 00:00 – 00:03 | Hook Layer 1–3: Gaming to AI | Immediate frame-1 motion: glowing 3D game wireframe snaps into an AI matrix grid inside center safe zone. No logo intro. | **ID:** `Chip Game Jadi Mesin AI?` <br> **EN:** `Gaming Chip to AI Engine?` |
| 00:03 – 00:05 | Hook Payoff: Architecture Clue | Split divider sweeps vertically down center, revealing minimalist silicon die outlines labeled `CPU` and `GPU`. | **ID:** `Jawabannya: Arsitektur Chip` <br> **EN:** `The Answer: Architecture` |
| 00:05 – 00:09 | CPU Acronym & Role | Top die zooms in: large Control & Cache blocks illuminate; single high-speed task lane completes branching arrows rapidly. | **ID:** `CPU: Central Processing Unit` <br> **EN:** `CPU: Central Processing Unit` |
| 00:09 – 00:13 | CPU Strength Callout | Minimal OS/app icons flow sequentially through the CPU lane with a crisp low-latency badge. | **ID:** `Cepat untuk Tugas Berurutan` <br> **EN:** `Built for Sequential Control` |
| 00:13 – 00:17 | GPU Acronym & Parallelism | Bottom die expands into a dense grid of hundreds of crisp amber arithmetic tiles firing simultaneously. | **ID:** `GPU: Graphics Processing Unit` <br> **EN:** `GPU: Graphics Processing Unit` |
| 00:17 – 00:21 | Shared Workload Match | Three clean icons morph into identical matrix grids: Game Shader, Science Sim, Neural Network. | **ID:** `Grafis + Sains + AI = Matriks` <br> **EN:** `Graphics + Science + AI = Matrices` |
| 00:21 – 00:25 | Matrix Multiplication Beat | Two compact matrix blocks multiply smoothly in parallel rows across the GPU grid. | **ID:** `Ribuan Hitungan Bersamaan` <br> **EN:** `Thousands of Math Ops at Once` |
| 00:25 – 00:29 | Bandwidth Caveat Beat | Wide animated memory bus feeds data packets into compute tiles; a "Core Count Only" badge gets gently crossed out. | **ID:** `Bukan Cuma Core: Memory Bandwidth` <br> **EN:** `Not Just Cores: Memory Bandwidth` |
| 00:29 – 00:33 | Hybrid Reality: CPU Still Wins | Camera pulls back: CPU orchestrates control flow while GPU accelerates heavy parallel math beside it. | **ID:** `CPU Tetap Unggul di Kontrol Harian` <br> **EN:** `CPUs Still Win Sequential Logic` |
| 00:33 – 00:37 | Specialized Accelerators | Third sleek modular chip (`TPU`) slides next to CPU and GPU forming a balanced 3-chip ecosystem. | **ID:** `TPU: Tensor Processing Unit` <br> **EN:** `TPU: Tensor Processing Unit` |
| 00:37 – 00:41 | Takeaway Card | Three chips lock into a single clean "Hybrid Computing" schematic frame inside center safe zone. | **ID:** `Komputasi Modern = Hibrida` <br> **EN:** `Modern Compute = Hybrid` |
| 00:41 – 00:45 | Discussion CTA & End Frame | Minimal editorial prompt centered with safe clearance for TikTok/Reels/Shorts bottom & side UI chrome. | **ID:** `GPU vs Chip Khusus? Komentar!` <br> **EN:** `GPUs vs. Custom Chips? Comment!` |

### Asset Requirements & Visual Notes
- Custom minimalist vector motion graphics (`1080×1920`, 9:16), strictly adhering to `<= 12 words` per diagram frame and 2–4s visual beat cadence (`B-01`, `B-02`).
- Keep all kinetic captions and diagram nodes inside center safe zone (clearing bottom ~20% caption zone and right-hand icons).
- Manual bilingual subtitle proofreading required before export.

---

## 6. Platform Metadata (ID & EN — Tailored per `B-13`–`B-18`)

### Indonesian (ID)

#### TikTok (ID)
- **Opening Frame / Cover Text (`00:00`):** `Chip Game Jadi Mesin AI?`
- **Caption:** Dari grafis game sampai AI, kunci dominasi GPU bukan cuma jumlah *core*, tapi arsitektur paralel plus *memory bandwidth*. Menurutmu chip khusus seperti TPU bakal menggantikan GPU atau tetap jalan bareng?
- **Hashtags:** `#GPU #ArsitekturKomputer #TeknologiAI #TechExplainerID #TheDigitalFrontier`

#### Instagram Reels (ID)
- **Cover Text (4:5 Grid-Safe):** `Kenapa GPU Jadi Mesin AI?`
- **Caption:** CPU dan GPU tidak sedang saling menghapus—keduanya dibangun untuk pekerjaan berbeda. Simpan video ini (dan cek carousel pendamping 6 slide) sebagai ringkasan cepat:
  - CPU unggul di kontrol berurutan & logika bercabang
  - GPU unggul di perkalian matriks paralel + *memory bandwidth* tinggi
  - Akselerator khusus seperti TPU hadir melengkapi demi efisiensi
  Kirim ke teman kampus atau tim dev yang sering bahas spek chip!
- **Hashtags:** `#Teknologi #ArsitekturKomputer #GPUvsCPU #AIIndonesia #TheDigitalFrontier`

#### YouTube Shorts (ID)
- **Title:** `Kenapa GPU Jadi Mesin Utama Komputasi AI? #Shorts` *(49 chars — within 100-char limit)*
- **Description:** Mengapa Graphics Processing Unit (GPU) yang awalnya dibuat untuk merender grafis game kini menjadi tulang punggung komputasi AI dan sains? Video singkat ini membahas perbedaan arsitektur CPU vs. GPU, peran perkalian matriks dan memory bandwidth, mengapa CPU tetap unggul untuk tugas kontrol harian, serta hadirnya akselerator khusus seperti Tensor Processing Unit (TPU).

  Catatan editorial: Draf menunggu peninjauan editor manusia sebelum publikasi.
  Sumber primer terverifikasi (diakses 2026-12-07):
  - NVIDIA CUDA Programming Guide: https://docs.nvidia.com/cuda/cuda-programming-guide/index.html
  - NVIDIA Deep Learning Performance Guide (Matrix Multiplication): https://docs.nvidia.com/deeplearning/performance/dl-performance-matrix-multiplication/index.html
  - Hennessy & Patterson, A New Golden Age for Computer Architecture (CACM, 2019): https://doi.org/10.1145/3282307
  - Jouppi et al., In-Datacenter Performance Analysis of a TPU (ISCA 2017 / CACM 2018): https://arxiv.org/abs/1704.04760
- **Tags:** `GPU vs CPU, arsitektur GPU, kenapa GPU untuk AI, memory bandwidth, TPU, komputasi paralel, The Digital Frontier`

### English (EN)

#### TikTok (EN)
- **Opening Frame / Cover Text (`00:00`):** `Gaming Chip to AI Engine?`
- **Caption:** GPUs power modern AI not just because of core counts, but because parallel matrix math and high memory bandwidth match the workload. Do custom accelerators take more share, or do GPUs stay central?
- **Hashtags:** `#GPU #ComputerArchitecture #AIHardware #TechExplained #TheDigitalFrontier`

#### Instagram Reels (EN)
- **Cover Text (4:5 Grid-Safe):** `Why GPUs Power Modern AI`
- **Caption:** GPUs did not replace CPUs—they solve a fundamentally different computing problem. Save this quick breakdown (and pair it with our 6-slide carousel):
  - CPUs win low-latency sequential control and branching logic
  - GPUs excel at massively parallel matrix math + high memory bandwidth
  - Domain-specific accelerators like TPUs add efficiency alongside GPUs
  Share this with a CS student or teammate comparing hardware architectures.
- **Hashtags:** `#ComputerArchitecture #GPU #AIInfrastructure #TechExplained #TheDigitalFrontier`

#### YouTube Shorts (EN)
- **Title:** `Why GPUs Power Modern AI Computing Explained #Shorts` *(52 chars — within 100-char limit)*
- **Description:** Why did a Graphics Processing Unit (GPU) originally designed for rendering video games become central to scientific computing and AI? We break down CPU vs. GPU architecture, matrix multiplication, memory bandwidth, why CPUs still dominate everyday sequential logic, and why specialized accelerators like Tensor Processing Units (TPUs) work alongside GPUs.

  Editorial note: Draft pending human editorial sign-off prior to publication.
  Primary sources (accessed 2026-12-07):
  - NVIDIA CUDA Programming Guide: https://docs.nvidia.com/cuda/cuda-programming-guide/index.html
  - NVIDIA Deep Learning Performance Guide (Matrix Multiplication): https://docs.nvidia.com/deeplearning/performance/dl-performance-matrix-multiplication/index.html
  - Hennessy & Patterson, A New Golden Age for Computer Architecture (CACM, 2019): https://doi.org/10.1145/3282307
  - Jouppi et al., In-Datacenter Performance Analysis of a TPU (ISCA 2017 / CACM 2018): https://arxiv.org/abs/1704.04760
- **Tags:** `GPU vs CPU, why GPUs for AI, computer architecture, matrix multiplication, memory bandwidth, TPU, The Digital Frontier`

---

## 7. Bilingual Parity Notes & Human Approval Checklist

### Bilingual Parity Notes
- **Factual Scope:** Both ID and EN explain the exact same architectural contrast (CPU sequential control & caches vs. GPU parallel arithmetic throughput), the role of matrix multiplications and memory bandwidth, continued CPU strengths, and the complementary role of specialized accelerators (`TPU`).
- **Caveat Parity:** Both languages explicitly warn against reducing performance to raw core counts alone, confirm CPUs remain superior for sequential control, and frame specialized accelerators as complements rather than universal replacements.
- **Localization:** Indonesian script uses natural hardware-explainer phrasing (`Rahasianya ada pada arsitektur`, `bukan cuma jumlah core`, `lebar jalur data`) per `B-09` and `B-12` while unpacking `CPU`, `GPU`, and `TPU` on first mention in both languages.
- **Zero Added Claims:** Zero benchmark percentages, unverified chip comparisons, or stale 2017 speedup ratios appear in either language.

### Bilingual Parity Review (Unchecked — Human Reviewer Required)
- [ ] Same factual scope across ID and EN scripts, 6-slide carousel, storyboard overlays, and platform metadata
- [ ] Same architectural caveats preserved in both languages (memory bandwidth, CPU strengths, complementary accelerators)
- [ ] Acronyms (`CPU`, `GPU`, `TPU`) explained accurately on first use in both languages
- [ ] Indonesian phrasing sounds natural and idiomatic (zero translation-ese) without altering technical meaning
- [ ] Zero unverified statistics or added claims in either language

### Human Editorial Approval & Pre-Publish Checklist (Unchecked — Do Not Record or Publish Until Complete)
- [ ] Human editor reviewed every `VERIFIED_SOURCE_PENDING_HUMAN_APPROVAL` claim against exact passages in `S-06-1` through `S-06-4`
- [ ] Confirmed zero stale vendor benchmarks or raw-core-count oversimplifications
- [ ] Confirmed all URLs in Claim Register and YouTube descriptions match `research/sources/primary-sources-register.md`
- [ ] Spoken cadence (35–45s), pronunciation, and mute-first 9:16 storyboard beats reviewed
- [ ] Companion 6-slide carousel copy (`<= 50 words/slide`) and mobile legibility checked
- [ ] Asset rights, subtitles, safe zones, and platform policy compliance verified
- [ ] Human editorial sign-off recorded (Name & Date: `Pending`)
