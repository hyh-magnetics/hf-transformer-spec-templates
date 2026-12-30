# Common Mode Choke Conducted EMI Selection Checklist (150 kHz–30 MHz)

Reference guide: [https://hyh-global.com/resources/common-mode-choke-emi-selection/](https://hyh-global.com/resources/common-mode-choke-emi-selection/)  
Interactive Spec Generator: [https://hyh-global.com/resources/transformer-spec-generator/](https://hyh-global.com/resources/transformer-spec-generator/)

## 1. Five Core Specification Checks
- [ ] **Inductance, tolerance, L1/L2 balance & test condition:** Specify minimum inductance or asymmetric tolerance (e.g. `−30% / +50%`) at low excitation (`10 kHz / 0.1–0.25 V` or `100 kHz`), plus L1/L2 inductance balance to avoid DM-to-CM conversion.
- [ ] **Rated RMS current, DCR & temperature rise:** Size wire diameter for continuous RMS line current at maximum **enclosure ambient temperature** (not 25 °C bench air).
- [ ] **Core saturation margin:** Balanced 50/60 Hz load currents cancel magnetically, but high crest-factor rectifier charging pulses or inrush create localized uncoupled leakage flux on sectional windings. Combined with winding asymmetry, large CM currents, and elevated core temperature (where MnZn ferrite `Bsat` drops vs. 25 °C), undersized high-µ cores can partially saturate.
- [ ] **Single-layer sectional winding with insulating separator:**
  - The physical **insulating separator** between L1 and L2 provides Line-to-Neutral creepage, clearance, and winding-to-winding hi-pot isolation.
  - **Single-layer sectional spacing** with well-separated start and finish turns minimizes **intra-winding distributed capacitance (`Cp`)** and raises the **self-resonant frequency (`SRF`)**.
- [ ] **Leakage inductance & mounting style:** Sectional windings typically provide `~0.5%–2%` leakage inductance to work with X-capacitors for DM attenuation. Specify vertical or horizontal THT mounting (with or without insulating base) and 100% hi-pot test limits.

## 2. Lab Verification & Troubleshooting Rules
- [ ] **150 kHz – 1 MHz failure:** Verify CM inductance using **rated symmetric opposing AC/DM load current at operating temperature** — **never apply single-winding DC bias**, which saturates a common mode choke immediately.
- [ ] **5 – 30 MHz failure:** Usually driven by high **intra-winding (turn-to-turn) capacitance (`Cp`)** pulling down SRF and/or high-µ MnZn ferrite permeability roll-off. Switch to single-layer sectional spacing with well-separated start/finish turns or pair with a lower-µ HF second stage.
- [ ] **DM peak near switching frequency:** Tightly coupled bifilar windings have minimal leakage; switch to sectional winding (with X-caps) or add a dedicated DM inductor.
