# MOSFET-Based Automatic Gain Control (AGC) Amplifier

A closed-loop Automatic Gain Control (AGC) amplifier designed and simulated in **eSim** using **Ngspice**. The circuit dynamically regulates voltage gain using negative feedback to prevent output distortion and saturation across varying input signal amplitudes.

---

## 📌 Overview

In analog signal processing and communication front-ends, large fluctuations in input signal strength can clip or saturate downstream stages. This project implements an analog AGC feedback loop that monitors the output signal envelope and automatically attenuates the input drive as signal amplitude increases.

### Closed-Loop Feedback Mechanism
```text
Vin (↑) ──► M1 Common-Source Amp ──► Vout,AC (↑) ──► Schottky Envelope Detector
                 ▲                                              │
                 │                                              ▼
        M2 Shunt Attenuation (↑) ◄── LM741 Control Amp ◄── Venv (↑)
