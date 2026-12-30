# Flyback Transformer Insulation & High-Voltage Winding Checklist (1–150 W)

Reference guide: [https://hyh-global.com/resources/flyback-transformer-insulation-design/](https://hyh-global.com/resources/flyback-transformer-insulation-design/)  
Interactive 1–150 W Spec Generator: [https://hyh-global.com/resources/transformer-spec-generator/](https://hyh-global.com/resources/transformer-spec-generator/)

## 1. Margin Tape vs. Triple-Insulated Wire (TIW)
- [ ] **Check usable bobbin window width** before locking the build:
  - **Enamelled wire + margin tape** (~3 mm/side on compact cores) lowers wire cost, but shrinks active window width and can force extra primary layers (higher leakage inductance `Lk`). Best on medium/larger bobbins.
  - **Triple-insulated wire (`TIW-B` / `TEX-E`) + extended lead sleeving** keeps the full bobbin width active for tighter coupling and lower MOSFET drain turn-off spikes. Preferred on compact vertical/low-profile cores (`EE13`, `EE16`, `EFD15`, `EFD20`, `RM6`).

## 2. Four Details That Prevent Hi-Pot & Safety Failures
- [ ] **Extended crossover sleeving:** Route secondary start/finish leads inside insulating tubing so leads cannot contact primary turns near bobbin pins.
- [ ] **Core grounding & boundary-specific hi-pot limits:** Specify whether the ferrite core is floating or tied to primary/secondary return, and state separate hi-pot limits for `PRI–SEC`, `SEC–CORE`, and `PRI–CORE`.
- [ ] **Matched UL Insulation System:** Avoid mixing unverified tape, varnish, bobbin, and wire. Under Shenzhen GaoChangSheng's UL Class B (130 °C) system **GCS130 (UL File E513119)**, bobbin, magnet wire, TIW, tape, sleeving, and vacuum varnish are pre-qualified together. *(Note: a UL-recognised insulation system supports compliance but does not remove the need for end-product safety evaluation.)*
- [ ] **Solder control below bobbin flange:** Ensure solder does not wick onto the bobbin flange and shorten creepage distance near the pins.

## 3. Anonymized Production Benchmark (Vertical EE16 5+2+1, UL Class B 130 °C)
- **Materials:** `2UEW-F` primary & aux, `TIW-B` secondary, `T375J V-0` phenolic bobbin, 3 turns `CT-280` interlayer Mylar tape, `24L × 38 mm` crossover sleeving, vacuum varnish (`UL File E513119`).
- **100% Production Test Limits:**
  - `PRI–SEC` hi-pot: `3750 VAC` (`50 Hz, 5 mA, 60 s`)
  - `SEC–CORE` hi-pot: `2000 VAC` (`50 Hz, 5 mA, 60 s`)
  - `PRI–CORE` hi-pot: `1000 VAC` (`50 Hz, 5 mA, 60 s`)
  - Insulation resistance: `≥ 100 MΩ @ 500 VDC`
  - Inductance & leakage: `Lp 1.2 mH ±7%`, `Lk ≤ 50 µH @ 10 kHz / 0.25 V @ 25 °C`
