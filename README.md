# Alfred Vipin

Embedded systems, RF, FPGA hardware, LLMs, ML and NNs.

[GitHub](https://github.com/nihcoc) · [Instagram](https://www.instagram.com/alf.rde/)

## Hardware

### Currently working on

**[PeriR](https://github.com/nihcoc/PeriR)**
Software-defined radio for the Raspberry Pi CM4, built around an Artix-7 50T FPGA and the AD9364 RF transceiver, with PCIe 2.0 support.
`Verilog` `FPGA` `RF` `PCIe` `Raspberry Pi`

**STMflow**
STM32-based reflow oven controller.
`STM32` `Power Electronics`

### Completed

**[EchoSign](https://github.com/nihcoc/EchoSign)**
Wearable glove that translates hand gestures into text and speech.
`KiCad` `Machine Learning` `Arduino` `Bluetooth` `UART`

**[WCIS](https://github.com/nihcoc/WCIS)**
ESP32-based irrigation controller with a custom enclosure and plumbing integration.
`C/C++` `ESP32` `WiFi` `CAD` `Power Electronics`

**[PCBCLOCK](https://github.com/nihcoc/PCBCLOCK)**
STM32-based LED-matrix analog clock with a 32.768 kHz TCXO.
`C` `STM32` `RTC` `Custom LED Matrix`

## Software and ML

### Currently working on

**[Gourd](https://github.com/nihcoc/gourd)**
Proof of concept for pooled ML training across ordinary computers: one master, several nodes and volunteer workers over HTTP. Nodes size data shards to each worker's measured speed, reject outlier results with a median rule and average the rest (FedAvg-style); the master validates and averages the node models. Currently trains a small CNN on handwritten digits; the long-term goal is community fine-tuning of open LLMs.
`Python` `PyTorch` `Flask` `Distributed Training` `Federated Learning`

**[Anadog](https://github.com/nihcoc/anadog)**
Open-source, pattern-based DAW for Windows written in C++20: real-time engine with sample-accurate scheduling, piano roll, playlist, routable mixer, 12 built-in instruments, 27 effects and VST3 hosting. Early development (0.1.0-dev).
`C++20` `JUCE` `DSP` `CMake` `VST3`

### Completed

**[CASMI 2026](https://github.com/nihcoc/casmi-2026)**
Kaggle entry for Enveda CASMI 2026, ranking candidate molecular structures for unknown MS/MS spectra. Built on a credited public notebook pipeline, adding IsoJudge v3 (a same-formula isomer bi-encoder) and Meta38/TourRank (a CatBoost + LightGBM top-25 meta-ranker). Best private leaderboard score 0.380 MRR.
`Python` `PyTorch` `RDKit` `LightGBM` `CatBoost` `Kaggle`
