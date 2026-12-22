<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-v2-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-v2-light.svg" />
    <img src="assets/banner-v2-dark.svg" alt="Galen Coulter-Ledbetter: Emergency RN, Paramedic, Clinical AI Evaluation and Bedside Workflow Software" width="100%" />
  </picture>
</div>

**Emergency RN and paramedic building clinical AI evaluations and bedside software.**

Across 10+ civilian and military hospitals in five states, I watched clinical software fail under real emergency acuity while top-down fixes added clicks without solving the problem. I build clinical tools and AI evaluations to test what actually holds up in emergency care: I set the clinical requirements, direct software implementation, run deterministic checks, and publish the failures alongside the results.

## Clinical AI Evaluations

| Project | Clinical problem | Decision and proof |
| :--- | :--- | :--- |
| [ED Availability Intake Evaluation](https://github.com/Ledbetter117/ed-availability-intake-eval) | Can vision LLMs extract shift availability from monthly calendars without inventing coverage? | Froze 12 synthetic calendars across 3 render slices (`36` paired local runs: `4/12` typed, `3/12` handwriting-font, `3/12` degraded exact calendars); separated `UNAVAILABLE -> available` flips from day accuracy; kept `15/36` schema failures in the denominator, published public corrections, and shipped an 8-page simulation pilot PDF (MIT) |
| [ED Roster Gap Lab](https://github.com/Ledbetter117/ed-roster-gap-lab) | Do local LLMs catch ED staffing-rule gaps better than raw accuracy suggests? | Tested 10 synthetic rules across 336 shift units; exposed an `86.31%` constant-baseline accuracy trap (`0/46` gaps) and local-LLM failure modes (`BoltBF16` `1/46` gaps; `FlintUD-Q3KXL` `32/46` with `219` false positives and `71` invalid outputs) while deterministic code matched the separate software reference (`46/46`, `0` false positives, `10/10` mutants caught) with an 8-page manuscript PDF (MIT) |

## Bedside Software and Local LLM Benchmarks

| Project | Operational or engineering problem | Architecture and verification |
| :--- | :--- | :--- |
| [LotusPay Native](https://github.com/Ledbetter117/lotuspay-native) | Nurses working across multiple hospitals, PRN, and agency contracts struggle to audit complex shift differentials and overtime | Offline-first multi-facility nurse shift and paycheck planner PWA ([1-scan QR iPhone Safari install](https://ledbetter117.github.io/lotuspay-native/)) and native SwiftUI iOS 26.5 app using `BigInt` integer-cent FLSA (`29 CFR 778.207`, `7(j)`) and California (`CA Labor Code 510`/`556`/`Alvarado`) math with zero cloud sync; verified across Windows (`99` Vitest, `23` Chromium Playwright, `34` Python verifiers, WCAG 2.2 AA scans) and local macOS Xcode 26.6 / iOS 26.5 Simulator (`73/73` Swift tests, `Release` iOS Archive, `10/10` XCUITests) (MIT) |
| [RTX 5090 Local LLM Benchmarks](https://github.com/Ledbetter117/rtx5090-local-llm-benchmarks) | Does raw local token speed (`tok/s`) actually predict verified tool-calling reliability on a 24 GB laptop GPU? | Controlled `llama.cpp b13121` 3-stage throughput and latency benchmark suite across 6 VRAM-fit models on RTX 5090: measured `2.34x` causal MTP-4 (`76.32` tok/s) and `2.88x` DFlash (`208.18` tok/s), while slowest `Qwen3.8-27B` (`32.52` tok/s) scored `15/15` (`100%`) on `tool-eval-bench` beating `6x`-faster `GPT-OSS-20B` (`11/15`), paired with an offline receipt verifier and `33` mutation canaries (MIT) |
| **Penlight** *(private; release review pending)* | Early-career bedside nurses face 03:00 operational verification friction during EHR downtimes and ambiguous digital order displays | Offline-first non-prescriptive 03:00 bedside operational workflow PWA (`Clinical Daylight` and `03:00 Obsidian`), native SwiftUI iOS 26.5 demo, zero-query-text failed-search privacy (`[no-text:v1]`), shared-workstation RAM-only custody, token-gated preview, and hardened Supabase backend; verified locally across `17` automated suites (`106` Chromium, `19` WebKit `390x844` iPhone Safari, `20` `@axe-core` WCAG 2.2 AA scans, `16` 2,000-card stress/chaos/IndexedDB custody gates, `33` JS-Swift parity vectors, `8/8` `PenlightCore` + `6/6` XCUITests on Xcode 26.6 / iOS 26.5 Simulator, and `59` Edge Function tests) while keeping private clinical content off-repo (private repository; release review pending) |

## Working Manuscripts (Preprint Pending)

| Work | Focus | Scope and status |
| :--- | :--- | :--- |
| **Correct Advice, Justified Action** | *Judging Nurses' Reliance on Generative AI Advice One Decision at a Time* | Working manuscript (preprint pending; not yet peer-reviewed or published) |
| **Teaching and Assessing Clinical Use of Generative AI** | *When the Preceptor Is Also Learning* | Working manuscript (preprint pending; not yet peer-reviewed or published) |
| **Adaptive In-Workflow Onboarding for Clinical AI** | *Clinical AI Features Behind a Complete-Mediation Execution Gate* | Working manuscript (preprint pending; not yet peer-reviewed or published) |

## What you want to inspect

| If you want to inspect | Start here |
| :--- | :--- |
| Run a 60-second offline replay without an API key | [Intake replay guide](https://github.com/Ledbetter117/ed-availability-intake-eval/blob/main/simulation/README.md) ([scorer](https://github.com/Ledbetter117/ed-availability-intake-eval/blob/main/simulation/score_simulation.py)) · [Roster gap replay guide](https://github.com/Ledbetter117/ed-roster-gap-lab/blob/main/simulation/README.md) ([detector](https://github.com/Ledbetter117/ed-roster-gap-lab/blob/main/simulation/detector.py)) |
| Study methods, frozen inputs, and scoring rules | [Intake study](https://github.com/Ledbetter117/ed-availability-intake-eval/blob/main/docs/SIMULATION-STUDY.md) · [Roster gap manuscript](https://github.com/Ledbetter117/ed-roster-gap-lab/blob/main/simulation/paper/MANUSCRIPT.md) |
| Adverse runs, schema failures, and public corrections | [Intake corrections](https://github.com/Ledbetter117/ed-availability-intake-eval/blob/main/docs/CORRECTIONS.md) · [Roster gap results JSON](https://github.com/Ledbetter117/ed-roster-gap-lab/blob/main/simulation/analysis/final/RESULTS.json) |
| Scope limits and what was not evaluated | [Intake limitations](https://github.com/Ledbetter117/ed-availability-intake-eval/blob/main/docs/LIMITATIONS.md) · [Roster gap protocol](https://github.com/Ledbetter117/ed-roster-gap-lab/blob/main/simulation/PROTOCOL.json) |

## Clinical background and credentials

My frontline background spans 10+ civilian and military hospitals across five states, covering rural critical-access emergency rooms, metropolitan trauma and pediatric EDs, ICU/CCU, rapid response, charge-nurse assignments, and austere military field care (Role 1 through Role 3 and statewide COVID-19 medical strike-team mobilization). Working across those environments gave me clinical end-user experience in **Epic** (Hyperdrive and ASAP), **Cerner / MHS Genesis (Oracle Health)**, **Meditech**, and **CPSI**, as well as acute-care floor tools including **Sunquest LIS**, **Responder 5**, **BD Pyxis**, and **Omnicell**.

I hold an `NLC` compact **Registered Nurse** license, a **Florida Paramedic** license, and IBSC board certifications as a **Tactical Paramedic (`TP-C`)** and **Wilderness Paramedic (`WP-C`)**. In the Iowa Air National Guard (132nd Wing), I serve as **EMS Site Coordinator** and **DHA Tier 3** TCCC Instructor: I stood up the wing's first standardized Tier 1 Tactical Combat Casualty Care training program, taught the first few hundred personnel solo, and then qualified an instructor cadre to manage and scale training (**`500+`** personnel trained). On the civilian side, I serve as an **Iowa EMS Instructor and Evaluator** (adjunct EMS faculty since 2020), **NAEMT Instructor** (`PHTLS`, `TECC`, `AMLS`) training hospital critical care paramedics, EMS cohorts, and municipal SWAT medics, and prior **AHA BLS Instructor**.

## Working together

I bring frontline clinical failure-mode recognition to AI evaluation and pair it with reproducible Python eval suites. Targeting **Clinical AI Evaluation**, **Healthcare AI Product & Workflow**, and **Clinical Implementation & Education** roles. Reach me on LinkedIn: [in/galen-coulter-ledbetter-964a2043](https://www.linkedin.com/in/galen-coulter-ledbetter-964a2043).

<sub>Personal time and personal equipment (clinical requirements and verification by author; AI-assisted tooling disclosed per repository); views and code are my own and not endorsed by the DoD, Iowa Air National Guard, or any civilian employer. Public repositories use synthetic data only with zero protected health information (PHI) and zero employer systems.</sub>
