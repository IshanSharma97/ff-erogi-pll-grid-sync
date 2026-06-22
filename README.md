# FF-EROGI In-Loop Filter PLL for Three-Phase Grid-Connected Converters

> **IEEE Publication · Presented at TPEC 2026.** A fast, robust **grid-synchronization
> PLL** that estimates grid-voltage **phase, amplitude, and frequency** under
> non-ideal, dynamically varying conditions. The proposed **Fixed-Frequency Enhanced
> Reduced-Order Generalized Integrator (FF-EROGI)** prefilter rejects DC offsets and
> harmonics and generates clean orthogonal signals, while a moving-average-filter
> (MAF) phase-lead PLL with a **linear-regression correction** compensates amplitude
> and phase errors under off-nominal frequency.

![Publication](https://img.shields.io/badge/Publication-IEEE-00629B)
![Venue](https://img.shields.io/badge/Presented-TPEC%202026-red)
![Area](https://img.shields.io/badge/Area-Power%20Electronics%20%2F%20Grid%20Sync-blue)
![Topic](https://img.shields.io/badge/Topic-PLL%20%7C%20ROGI%20%7C%20Frequency%20Estimation-success)

**📍 Presented by Ishan Sharma at the IEEE Texas Power and Energy Conference (TPEC) 2026, Texas A&M University, College Station, TX — February 8–10, 2026.**

![FF-EROGI PLL block diagram](assets/ff-erogi-pll-block-diagram.svg)

---

## 📝 Abstract

> Accurate and fast estimation of grid voltage attributes — namely phase, amplitude,
> and frequency — is very challenging, particularly under non-ideal and dynamically
> varying grid conditions. This paper presents an improved fast estimation technique
> based on a **fixed-frequency enhanced reduced-order generalized integrator
> (FF-EROGI)** as a pre-filter for harmonic rejection and orthogonal signal
> generation. A **moving average filter with phase-lead compensation** incorporated
> within the phase-locked loop (PLL) mitigates the effects of grid disturbances.
> However, fixed-frequency structures introduce estimation errors under off-nominal
> frequency conditions, necessitating an effective correction mechanism with a fast
> settling time. To address this limitation, the proposed FF-EROGI technique
> implements a **linear regression curve-fitting method** to correct the amplitude
> and phase errors. The proposed approach significantly improves the dynamic response
> and robustness of the estimator under adverse grid conditions. Experimental
> validation is carried out using a **dSPACE DS1104 real-time controller board**
> interfaced with MATLAB/Simulink, demonstrating the effectiveness of the proposed
> technique.

## 💡 In Plain Terms

Inverters that connect solar, wind, and HVDC systems to the grid must lock onto the
grid's phase, amplitude, and frequency **fast and accurately** — even when the grid
is distorted by DC offsets, harmonics, imbalance, and frequency drift. Classic
SOGI/ROGI-based PLLs trade speed for accuracy and struggle with DC offsets. This
work proposes an enhanced ROGI prefilter that:

- ✅ **Eliminates DC offset** (the all-pass/Padé delay term forces the DC gain to zero)
- ✅ **Rejects odd harmonics** and produces a *true* orthogonal (quadrature) signal pair
- ✅ **Corrects amplitude & phase errors** under off-nominal frequency via linear-regression curve fitting — without explicit closed-loop frequency adaptation
- ✅ **Responds fast** with improved robustness, verified on real hardware

## 🔑 Key Contributions

1. The existing ROGI structure cannot eliminate DC offset and is noise-sensitive — **FF-EROGI overcomes both** with an added gain term and phase-delay compensation.
2. Under grid frequency drift, the existing ROGI produces a quadrature signal with amplitude/phase errors — **FF-EROGI circumvents these** with a correction mechanism.
3. The MAF phase-lead PLL alone rejects only odd harmonics; **prefiltering** is added to handle combined disturbances.
4. Experimental results are compared against existing generalized-integrator structures under varied test conditions.

## 🔬 Method Highlights

- **FF-EROGI prefilter** with gain `k = 1/√2 ≈ 0.7071` for unit-magnitude, exact-quadrature output at the resonant frequency (Bode-verified band-pass / low-pass behavior).
- **T/4 transport delay** via a first-order Padé approximant, realized as an all-pass filter to satisfy the DC-rejection condition.
- **Instantaneous Symmetrical Components (Lyon transform)** + **Clarke transform** to extract the fundamental positive-sequence (FPS) component, with amplitude normalization for sag/swell robustness.
- **MAF + phase-lead compensated PLL** for in-loop filtering with corrected phase delay.

## 🧪 Experimental Validation

Validated in real time on a **dSPACE DS1104** controller board (host MATLAB/Simulink
control desk → DS1104 → CP1104 I/O with ADCs/DACs), with grid attributes captured on
a **4-channel oscilloscope** — confirming fast, accurate estimation of `v_abc`, `f_g`,
and the estimated amplitude/phase under adverse grid conditions.

## 📊 Presentation

The full conference presentation (15 slides) is included here:
👉 **[`docs/TPEC2026_Presentation.pdf`](docs/TPEC2026_Presentation.pdf)**

## 👥 Authors & My Role

| Author | Affiliation |
|--------|-------------|
| Sapram Giridhar | NIT Hamirpur, India |
| Chandrasekaran S | NIT Hamirpur, India |
| Ashwani Kumar | NIT Hamirpur, India |
| **Ishan Sharma** | **Texas A&M University, USA** |

**My role:** Co-author of the paper, and I **presented this work at TPEC 2026** at Texas A&M University.

<p align="left"><img src="assets/tpec2026-badge-of-attendance.jpg" width="60%" alt="TPEC 2026 Badge of Attendance — Ishan Sharma"/></p>

## 📚 Citation

> 🔗 **IEEE Xplore:** _link to be added_

```bibtex
@inproceedings{giridhar2026ferogipll,
  title     = {An In-loop Filter PLL with Fixed-Frequency Enhanced ROGI Prefilter
               for Three-Phase Grid-Connected Converters},
  author    = {Giridhar, Sapram and Chandrasekaran, S. and Kumar, Ashwani and Sharma, Ishan},
  booktitle = {2026 IEEE Texas Power and Energy Conference (TPEC)},
  year      = {2026},
  publisher = {IEEE},
  address   = {College Station, TX, USA},
  note      = {Paper ID 262}
}
```

## ⚖️ Copyright & Attribution

© 2026 IEEE. Personal use of this material is permitted. The **full published paper
is available on IEEE Xplore** (link above) and is **not redistributed here** in
accordance with IEEE copyright policy. This repository shares only the author's own
**conference presentation**, the **abstract**, and a plain-language summary, for
academic and portfolio purposes. All credit for the work is shared among the listed
authors.

---

*Showcased by Ishan Sharma · M.S. Electrical Engineering, Texas A&M University · Power Electronics, Control & Grid Synchronization.*
