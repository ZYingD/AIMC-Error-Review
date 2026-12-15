# AIMC-Error-Review

An open, cross-layer guide to analog in-memory computing (AIMC/CIM) errors—from device variation and array IR drop to sensing, data conversion, system-level error propagation, calibration, and hardware-aware mitigation.

## About this repository

This repository provides a structured and continuously updated resource for understanding non-idealities in analog in-memory computing (AIMC). The focus is on how errors originate at different hardware abstraction levels, how they transform and propagate through the computation flow, and how cross-layer mitigation can improve robustness.

The repository is intended to grow over time with concise technical notes, updated references, original explanatory figures, and links to related work.

## Start here

- [Understand how AIMC errors propagate across layers](topics/error_propagation.md) — Follow an error from its physical origin through sensing, conversion, accumulation, and model output.
- [Compare cross-layer mitigation strategies](topics/mitigation.md) — Connect calibration, circuit techniques, mapping, and hardware-aware training to the errors they address.
- [Read the associated Journal of Semiconductors review](https://www.jos.ac.cn/en/article/doi/10.1088/1674-4926/26060006) — Access the official abstract, HTML article, citation export, and publication record.

## Guide map

Use the six notes as a staged workflow rather than as independent error lists:

| Note | Primary question | Boundary and key output |
| --- | --- | --- |
| [Device level](topics/device_level.md) | How does a programmed conductance depart from its target over devices, time, and operating point? | Ends at an effective cell conductance or current model, with variability, drift, nonlinearity, and read-disturb assumptions stated explicitly. |
| [Array level](topics/array_level.md) | How do interconnects and unintended paths transform cell-level currents during vector–matrix multiplication? | Produces delivered row voltages and column currents after IR drop, parasitics, coupling, and topology effects. |
| [Circuit level](topics/circuit_level.md) | How do sensing, integration, amplification, and reset circuits transform the array output? | Produces an analog readout distribution subject to offset, noise, finite gain, bandwidth, headroom, and mismatch. |
| [Data conversion](topics/data_conversion.md) | How do DAC/ADC encoding, finite range, and transfer nonlinearity alter inputs and readouts? | Produces digital codes and reconstructed values with quantization, clipping, DNL/INL, timing, and conversion-energy costs. |
| [Error propagation](topics/error_propagation.md) | How do those stage errors combine and affect layer outputs or task metrics? | Provides a common perturbation chain, sensitivity analysis, and end-to-end attribution workflow. |
| [Mitigation](topics/mitigation.md) | Which intervention targets the dominant error, and what does it cost? | Compares calibration, circuit, mapping, retraining, and co-design choices using accuracy and hardware overhead together. |

The recommended reading path is **device → array → circuit → data conversion → error propagation → mitigation**. For a design study, traverse the same path twice: first to define the non-ideal model and then to verify that the selected mitigation actually addresses the dominant end-to-end contribution.

## Related review paper

The scope of this repository is closely aligned with the following review:

**From device non-idealities to computation accuracy: A cross-layer review of error mechanisms and mitigation in analog in-memory computing**

Zeying Ding, Yantong Di, Haoran Du, Haoran Chen, Yaoru Hou, Bo Liu, and Hao Cai

*Journal of Semiconductors*, 2026, 47(12): 121201 (In Press; uncorrected proof posted 3 November 2026)

DOI: `10.1088/1674-4926/26060006`

Official article page: [Journal of Semiconductors](https://www.jos.ac.cn/en/article/doi/10.1088/1674-4926/26060006)

## Citation

If you use this repository's cross-layer error framework or technical notes in academic work, please cite the associated peer-reviewed review article:

Ding, Z., Di, Y., Du, H., Chen, H., Hou, Y., Liu, B., and Cai, H., "From device non-idealities to computation accuracy: A cross-layer review of error mechanisms and mitigation in analog in-memory computing," *Journal of Semiconductors*, vol. 47, no. 12, Art. no. 121201, 2026. DOI: [10.1088/1674-4926/26060006](https://www.jos.ac.cn/en/article/doi/10.1088/1674-4926/26060006).

```bibtex
@article{Ding2026AIMCErrors,
  author  = {Zeying Ding and Yantong Di and Haoran Du and Haoran Chen and Yaoru Hou and Bo Liu and Hao Cai},
  title   = {From device non-idealities to computation accuracy: A cross-layer review of error mechanisms and mitigation in analog in-memory computing},
  journal = {Journal of Semiconductors},
  year    = {2026},
  volume  = {47},
  number  = {12},
  pages   = {121201},
  note    = {In Press; uncorrected proof posted 3 November 2026},
  doi     = {10.1088/1674-4926/26060006},
  url     = {https://www.jos.ac.cn/en/article/doi/10.1088/1674-4926/26060006}
}
```

GitHub's **Cite this repository** feature uses the machine-readable [CITATION.cff](CITATION.cff) file, which sets the journal review as the preferred citation. The title, volume, issue, and article number above follow the current Journal of Semiconductors in-press record.

## Cross-layer AIMC error framework

AIMC non-idealities should not be viewed as isolated effects. Errors originate at different hardware abstraction levels, are transformed by subsequent computation stages, and eventually affect the accuracy of the final output.

```text
Device
  ↓
Array
  ↓
Circuit
  ↓
Data Conversion
  ↓
System
  ↓
Computation Accuracy
```

The framework organizes AIMC error sources into five hardware levels:

- **Device level**  
  Device-to-device variation, temporal fluctuation, conductance drift, retention effects, and nonlinear or asymmetric device behavior can perturb the programmed weight state.

- **Array level**  
  Interconnect resistance, IR drop, sneak paths, parasitic effects, and array-level coupling distort the effective input and accumulated current or voltage during vector-matrix multiplication.

- **Circuit level**  
  Peripheral circuits introduce additional non-idealities through sensing offset, noise, finite gain, limited swing, mismatch, and other analog circuit imperfections.

- **Data-conversion level**  
  DAC and ADC interfaces introduce quantization, saturation, finite resolution, nonlinear transfer characteristics, and conversion noise.

- **System level**  
  Mapping, tiling, accumulation, scheduling, and finite-precision digital processing determine how lower-level errors are combined, propagated, or amplified during system execution.

These physical non-idealities can be mapped into a common computational view, including:

- weight perturbations
- multiplicative distortions
- nonlinear transfer effects
- additive errors
- quantization and accumulation errors

The key point is that an error generated at one level does not necessarily remain local. Its form and impact may change as it passes through sensing, conversion, accumulation, and system-level processing. Therefore, robustness should be evaluated from a cross-layer perspective rather than by optimizing each layer independently.

## Technical notes

The following notes extend the cross-layer framework with concise technical explanations, evaluation questions, and mitigation considerations:

- [Device-level non-idealities](topics/device_level.md)
- [Array-level non-idealities](topics/array_level.md)
- [Circuit-level non-idealities](topics/circuit_level.md)
- [Data-conversion non-idealities](topics/data_conversion.md)
- [Cross-layer error propagation](topics/error_propagation.md)
- [Cross-layer error mitigation](topics/mitigation.md)

These reviewed educational notes complement the journal article; they do not reproduce the publisher-formatted review.

## Evidence and reproducibility policy

The notes use the following evidence labels and boundaries:

- **Analytical or illustrative calculation:** a hand-derived result under stated assumptions. Numerical values are examples, not measurements or claims about a particular chip.
- **Behavioral or compact-model simulation:** an abstracted device, array, circuit, converter, or system model. The model equations, parameter sources, random seeds, and sweep ranges should be reported.
- **Schematic-level simulation:** transistor- or circuit-level results before layout extraction, with process corner, supply, temperature, stimulus, and simulator settings identified.
- **Post-layout simulation:** results including extracted parasitics; the extraction scope and retained coupling should be stated.
- **Measurement:** data from fabricated hardware. Device count, sample count, operating conditions, calibration procedure, and uncertainty or distribution summaries should accompany point estimates.

For a reproducible ideal-versus-non-ideal comparison, keep inputs, weights, mapping, tiling, timing, and numerical precision fixed unless the changed quantity is the factor under study. Separate calibration fitting data from validation data, declare clipping and saturation conventions, and report random seeds or repeated-trial statistics where stochastic effects are present. A mitigation result should be reported together with relevant conversion, calibration, energy, latency, area, or memory overhead rather than accuracy alone.

This repository contains original explanatory text and equations. It does not host publisher-formatted PDFs or third-party composite figures.

## Articles & Technical Insights

Selected accessible articles discussing cross-layer non-idealities and error propagation in analog in-memory computing.

- [Why Errors in Analog In-Memory Computing Need a Cross-Layer View](https://medium.com/@zydd1921/why-errors-in-analog-in-memory-computing-need-a-cross-layer-view-27c714248e2b) — An introduction to why AIMC errors should be analyzed across hardware abstraction levels.

## Topics and search terms

This resource covers analog in-memory computing, compute-in-memory, cross-layer error modeling, device variation and conductance drift, array IR drop and parasitics, sensing offset and circuit noise, ADC/DAC quantization, error propagation, calibration, hardware-aware training, and algorithm–hardware co-design.
