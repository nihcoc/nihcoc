# Alfred Vipin

Embedded systems, RF, FPGA hardware, LLMs, ML and NNs.

[GitHub](https://github.com/nihcoc) · [Instagram](https://www.instagram.com/alf.rde/)

---

## Hardware

| Project | Status | Description | Stack |
| --- | --- | --- | --- |
| [**PeriR**](https://github.com/nihcoc/PeriR) | In progress | Software-defined radio for the Raspberry Pi CM4, built around an Artix-7 50T FPGA and the AD9364 RF transceiver, with PCIe 2.0 support. | `Verilog` `FPGA` `RF` `PCIe` `Raspberry Pi` |
| **STMflow** | In progress | STM32-based reflow oven controller. | `STM32` `Power Electronics` |
| [**EchoSign**](https://github.com/nihcoc/EchoSign) | Completed | Wearable glove that translates hand gestures into text and speech. | `KiCad` `Machine Learning` `Arduino` `Bluetooth` `UART` |
| [**WCIS**](https://github.com/nihcoc/WCIS) | Completed | ESP32-based irrigation controller with a custom enclosure and plumbing integration. | `C/C++` `ESP32` `WiFi` `CAD` `Power Electronics` |
| [**PCBCLOCK**](https://github.com/nihcoc/PCBCLOCK) | Completed | STM32-based LED-matrix analog clock with a 32.768 kHz TCXO. | `C` `STM32` `RTC` `Custom LED Matrix` |

## Software and ML

| Project | Status | Description | Stack |
| --- | --- | --- | --- |
| [**Gourd**](https://github.com/nihcoc/gourd) | In progress | Pooled training across ordinary computers: a master, nodes and volunteer workers over HTTP, with speed-based data sharding, median-rule rejection of bad results and FedAvg-style averaging. Proof of concept on a small CNN; the goal is community fine-tuning of open LLMs. | `Python` `PyTorch` `Flask` `Federated Learning` |
| [**Anadog**](https://github.com/nihcoc/anadog) | In progress | Pattern-based DAW for Windows in C++20: real-time engine with sample-accurate scheduling, piano roll, playlist, routable mixer, 12 instruments, 27 effects and VST3 hosting. | `C++20` `JUCE` `DSP` `CMake` `VST3` |
| [**PassTrace**](https://github.com/nihcoc/ADIS-HACKME) | Completed | Live OSINT puzzle game run for 1,000+ participants, teaching how much personal data people leak online. Express backend streaming real-time updates over SSE, admin console for scheduled starts and live hints, proximity scoring on wrong guesses, time-ranked leaderboards and CSV export. Hardened with rate limiting, Helmet, signed cookies and server-side-only answer checks. | `Node.js` `Express` `SSE` `Security` `Render` `Tailscale` |
| [**CASMI 2026**](https://github.com/nihcoc/casmi-2026) | Completed | Kaggle entry ranking candidate molecules for unknown MS/MS spectra. Added an isomer-judging bi-encoder (IsoJudge v3) and a CatBoost + LightGBM meta-ranker (Meta38/TourRank) to a credited public pipeline. Private LB 0.380 MRR. | `Python` `PyTorch` `RDKit` `LightGBM` `CatBoost` |
