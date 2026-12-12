### Hi, I'm Taha

I build small, tested tools: a tariff code checker that cites CBP rulings, a webcam eye-gaze keyboard, a robot policy you can read in an evening, pool robot navigation, a braille display controller, crash diagnostics for microcontrollers, a finder for code that an API change breaks, checks for robots and FPGAs, and things you can print. Each repo tries to do one job, says what was measured, and says what was not.

| project | what it does |
|---|---|
| [dgakit](https://github.com/tahakocp/dgakit) | Transformer oil gas analysis: Duval triangles and pentagons, IEC 60599 and Rogers ratios, IEEE C57.104-2019 status. Scored on 116 inspected IEC TC10 faults (Triangle 1 right on 87.9%). Rust, [browser demo](https://tahakocp.github.io/dgakit/). |
| [htscite](https://github.com/tahakocp/htscite) | Check an HTS code against the CBP rulings that already classified goods like yours. 25k CROSS rulings, offline, every answer cited; 90% right at 6 digits on 2025 rulings when the precedent agrees. Python, [browser demo](https://tahakocp.github.io/htscite/). |
| [exparte](https://github.com/tahakocp/exparte) | Medicaid renewals and the 2027 work requirement, decided from data the agency already has. Every step quotes the exact 42 CFR 435 sentence, checked against pinned official text. TypeScript, [browser demo](https://tahakocp.github.io/exparte/). |
| [callshift](https://github.com/tahakocp/callshift) | An API changed: find the lines in your code that break and apply the renames that are safe. Diffs OpenAPI specs, scans a dozen-plus languages, CLI, GitHub Action and [browser demo](https://tahakocp.github.io/callshift/). 44/44 correct on 115 real files. |
| [lookspeak](https://github.com/tahakocp/lookspeak) | Type and speak with your eyes, one switch or a long blink, using any webcam, in the browser. Optional on-device language model, seven languages, nothing leaves the device. |
| [picovla](https://github.com/tahakocp/picovla) | A vision-language-action robot policy from scratch in ~530 lines of PyTorch, with a flow-matching head (81% vs 78.8% for L1 on 600 unseen scenes). Trains on a CPU; both heads run in the browser in plain JS. Trained from scratch for 12,000 steps, flow with 1 Euler step gets 80.3% vs 75.5% on unseen phrasing; 10 steps drop to 71.2%. On a task with two right answers flow samples the side (53% left, expert 51%); L1 picks it per image. |
| [brailleline](https://github.com/tahakocp/brailleline) | Controller core for DIY refreshable braille displays: moves only the dots that change, within your power budget. C99, 1.8 KB on a Cortex-M0+, browser simulator. Nothing built in hardware yet. |
| [poolnav](https://github.com/tahakocp/poolnav) | Coverage navigation for a pool cleaning robot that only has a gyro and motor current. no_std Rust, 4 KB on an RP2040, simulator and browser demo. |
| [lifecited](https://github.com/tahakocp/lifecited) | Practical life guide in plain English, every claim quoted from WHO, NHS, CDC, Cochrane or a regulator. |
| [lastwords](https://github.com/tahakocp/lastwords) | The last log lines and the fault that killed your Cortex-M or RV32 core, still in RAM after the reset. TrustZone-aware on ARMv8-M (Secure handler, Non-secure faults, SecureFault). Crash loops collapse into 17-byte repeats. Two C files, a `no_std` Rust crate over the same code (export bytes checked against C), and a [browser symbolizer](https://tahakocp.github.io/lastwords/) (ELF + export in, function and line out, nothing uploaded). |
| [urdflint](https://github.com/tahakocp/urdflint) | Catches broken URDF robot descriptions before your simulator does. One Rust binary. |
| [hollowstar](https://github.com/tahakocp/hollowstar) | Tells whether a GitHub repo's stars were earned or bought, from public data only. |
| [tinyraster](https://github.com/tahakocp/tinyraster) | Triangle rasterizer in SystemVerilog, pixel-exact against a C model. |
| [planet17](https://github.com/tahakocp/planet17) | Parametric 3D-printable planetary gearbox for NEMA 17 steppers, with collision checks in CI. |
| [alertpages](https://github.com/tahakocp/alertpages) | Earthquake and disaster alerts relayed by GitHub Actions to an offline web page and Telegram. No server. |

Hardware projects here are verified in simulation unless the README says otherwise. If you build one for real, or try lookspeak with a real webcam, I would like to hear how it went: open an issue in that repo.
