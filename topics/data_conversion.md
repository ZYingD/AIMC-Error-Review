# Data-conversion non-idealities

Data converters define how digital inputs become analog stimuli and how analog array outputs become digital partial sums. In analog in-memory computing (AIMC), converter precision is not determined by nominal bit count alone: range selection, clipping, transition-level errors, temporal uncertainty, output statistics, bit slicing, and reconstruction weights jointly determine the computational error.

This note separates converter behavior from upstream array and sensing-circuit errors. If comparator offset or reference noise is already included in an ADC transfer curve, it should not be counted again as a circuit-level error.

## Error taxonomy

| Conversion effect | Physical origin or definition | Computational consequence | Important dependency |
| --- | --- | --- | --- |
| Quantization | Finite number of output codes | Bounded in-range error for an ideal quantizer; reduced effective precision | Step size, rounding rule, signal distribution |
| Clipping or overload | Input outside the supported range | Large, biased error that is not bounded by half an LSB | Range, input tails, row activity, layer |
| Offset and gain error | Reference, comparator, capacitor, resistor, or current mismatch | Global or channel-dependent shift and scaling | PVT, channel, common mode, calibration |
| Differential nonlinearity (DNL) | Unequal code-bin widths | Nonuniform error, missing or excessively wide codes | Code, mismatch, reference ladder |
| Integral nonlinearity (INL) | Transition levels deviate from the ideal line | Signal-dependent deterministic distortion | Code and calibration endpoint definition |
| Conversion noise | Comparator, reference, sampling, and clock noise | Random code changes near thresholds | Bandwidth, conversion time, signal margin |
| DAC settling and glitch | Finite drive, switching skew, charge injection | Input-amplitude or pulse-area error before array computation | Code transition, load, evaluation time |
| Timing quantization and jitter | Finite time resolution and edge uncertainty | Amplitude-equivalent error in pulse-width or time-domain encoding | Slope, pulse width, clock quality |
| Channel mismatch | Per-column ADC/DAC differences | Spatially structured bias across columns or tiles | Physical channel and shared references |
| Reconstruction error | Bit-slice scaling, shift-and-add, finite digital accumulation | Unequal amplification of slice errors | Bit significance, number of slices, accumulator width |

A converter can exhibit several effects simultaneously. Increasing ADC resolution reduces the ideal quantization step but does not automatically reduce clipping, reference error, settling error, or upstream analog noise.

## Ideal uniform quantization

Consider a signed mid-rise quantizer with `B` bits and `L = 2^B` bins spanning `[V_min, V_max)`. The nominal step is:

```text
Δ = (V_max - V_min) / 2^B
```

For an in-range input `v`, define:

```text
k = floor((v - V_min) / Δ),  k ∈ {0, …, L - 1}
Q(v) = V_min + (k + 1/2)·Δ
e_q(v) = Q(v) - v
```

For this explicitly defined quantizer:

```text
|e_q(v)| ≤ Δ/2
```

except exactly at a convention-dependent boundary. This half-LSB bound applies only inside the supported range and only to the ideal transfer.

If the input is clipped to the edge bins, the total conversion error can be decomposed as:

```text
e_total(v) = e_clip(v) + e_q(clip(v))
```

The overload component `e_clip` is not bounded by half an LSB. Reporting rms quantization error while omitting clipping can therefore substantially understate AIMC error.

## When the Δ²/12 model is valid

For an ideal uniform quantizer, the familiar approximation

```text
E[e_q] ≈ 0
Var(e_q) ≈ Δ² / 12
```

requires the quantization error to sample the interval approximately uniformly and to behave nearly independently of the signal. This can be a useful high-resolution approximation, but it is not a universal noise law.

The approximation may fail when:

- AIMC outputs occupy only a small number of discrete or clustered levels;
- the signal is concentrated near one or more decision thresholds;
- clipping is present;
- quantization error is correlated across repeated inputs or bit slices;
- converter INL/DNL creates nonuniform bins;
- deterministic offset dominates random error.

For these cases, apply the actual transition thresholds to the actual output samples rather than injecting independent uniform noise.

The textbook relation `SQNR ≈ 6.02B + 1.76 dB` additionally assumes an ideal full-scale sinusoid and an ideal uniform quantizer. It should not be used as the expected SQNR of an arbitrary AIMC workload.

## Illustrative uniform-ADC example

Assume a 6-bit mid-rise ADC spans:

```text
V_min = -0.8 V
V_max = +0.8 V
B = 6
Δ = 1.6 V / 64 = 25 mV
```

For an in-range input `v = 0.213 V`:

```text
k = floor[(0.213 - (-0.8)) / 0.025] = 40
Q(v) = -0.8 + (40.5)(0.025) = 0.2125 V
e_q = 0.2125 - 0.213 = -0.5 mV
```

The error is within the `±12.5 mV` half-LSB bound.

For an overloaded input `v = 0.830 V`, the highest output level under this definition is:

```text
Q_max = -0.8 + (63.5)(0.025) = 0.7875 V
e_total = 0.7875 - 0.830 = -42.5 mV
```

This exceeds half an LSB because overload, not ordinary in-range quantization, dominates.

This is an illustrative calculation, not a simulated or measured ADC. The range, resolution, input values, and transfer definition are chosen only to demonstrate the distinction between quantization and clipping.

## ADC transition-level errors

Let the ideal transition between codes `k - 1` and `k` be `T_k,ideal`, and let the actual transition be:

```text
T_k = T_k,ideal + δ_k
```

Using a stated endpoint or best-fit convention, transition-based metrics can be expressed as:

```text
DNL[k] = (T_(k+1) - T_k) / Δ - 1
INL[k] = (T_k - T_k,ideal) / Δ
```

DNL describes local code-bin width error; INL describes accumulated deviation of the transfer from its ideal reference. Because INL definitions differ by endpoint or best-fit removal, the convention must be reported.

A single rms INL value is not enough for AIMC evaluation. Two ADCs with the same rms INL can affect inference differently if one has error near frequently used output levels while the other has error only in rarely visited tails.

## DAC and input-encoding model

For a voltage DAC driven by digital code `d`, a compact model is:

```text
v_DAC(d, t) =
    a_DAC·v_ideal(d)
    + b_DAC
    + ε_INL(d)
    + ε_settle(d, d_prev, t)
    + n_DAC(t)
```

The resulting row-input error is multiplied by the programmed conductances, so a shared DAC error can become correlated across many cells in the same row. A code-dependent settling error can also make the effective input depend on the previous code.

For pulse-width encoding with amplitude `V_p`, nominal duration `T(d)`, and approximately linear current `I`, the ideal delivered charge is:

```text
Q_ideal(d) = I(V_p)·T(d)
```

A small timing error `δT` and amplitude error `δV` give the first-order charge error:

```text
δQ ≈ I·δT + T·(∂I/∂V)·δV
```

This expression shows that time-domain encoding avoids neither amplitude sensitivity nor conversion error; it changes how those errors enter the computation. Clock jitter, edge skew, and device nonlinearity must be evaluated with the actual pulse and load.

## Bit slicing and weighted error propagation

High-precision operands are often decomposed into low-precision slices. Suppose digitized slice output `ŷ_p` has significance weight `α_p`:

```text
ŷ_total = Σ_p α_p·ŷ_p
ŷ_p = y_p + e_p
e_total = Σ_p α_p·e_p
```

A deterministic worst-case bound for in-range ideal quantizers is:

```text
|e_total| ≤ Σ_p |α_p|·Δ_p/2
```

provided each slice error is bounded by `Δ_p/2` and no slice clips.

If slice errors are zero mean with covariance matrix `C_e`, then:

```text
Var(e_total) = α^T C_e α
```

Only when errors are independent does this reduce to:

```text
Var(e_total) = Σ_p α_p²·σ_p²
```

This is important because an MSB-slice error is digitally amplified more strongly, and shared references or common input patterns can correlate errors across slices. Treating every slice error as independent and equally important can misestimate the reconstructed result.

Digital accumulation must also be checked for overflow, truncation, and rounding. These are system-level finite-precision effects, but they interact directly with the converter scaling and should be reported alongside the reconstruction rule.

## Choosing range and resolution

Converter design involves two coupled choices.

### Range too wide

A wide range reduces clipping but increases `Δ` for a fixed bit count, so central outputs receive coarser resolution. Many AIMC partial sums are concentrated near the center rather than uniformly filling the theoretical worst-case range.

### Range too narrow

A narrow range improves central resolution but clips tail events. Clipping creates biased errors and may disproportionately affect high-activity inputs or particular layers.

A reproducible range-selection study should therefore sweep both bit count and full-scale range using a held-out workload. For each setting, report:

- in-range quantization error;
- clipping rate and clipped-error magnitude;
- per-layer or per-channel distributions;
- converter energy, area, and latency;
- final task metric under identical mapping and preprocessing.

Selecting range on the same evaluation samples used to report accuracy can give optimistic results. Use separate calibration and evaluation sets or cross-validation.

## Uniform and nonuniform thresholds

Uniform quantization is simple and predictable. Nonuniform thresholds can reduce expected distortion when outputs are strongly nonuniform, but their value depends on how well the calibration distribution represents deployment.

For thresholds `T_k` and reconstruction levels `r_k`, the empirical mean-squared distortion is:

```text
D = (1/N) Σ_n [r_code(v_n) - v_n]²
```

Optimizing `T_k` and `r_k` on calibration samples minimizes distortion for that sample distribution, not necessarily for a shifted workload, new layer, temperature change, or device state. Report model mismatch and threshold-update overhead.

Nonuniform conversion should also be evaluated for monotonicity, minimum bin width, calibration storage, reference generation, and robustness to threshold variation.

## Conversion noise versus upstream noise

Let the analog value reaching an ADC be:

```text
v_in = v_ideal + e_array + e_circuit
```

and let the ADC transfer be `Q_actual(·)`. The digital output error is:

```text
e_digital =
    Q_actual(v_ideal + e_array + e_circuit)
    - v_ideal
```

It is generally incorrect to compute this as the sum of independently measured rms errors because quantization is nonlinear. A small upstream error may have no digital effect when it stays within a code bin, or may cause a full-code change when it crosses a threshold.

A useful ablation is:

```text
Ideal ADC on ideal analog values
→ Actual ADC on ideal analog values
→ Ideal ADC on non-ideal analog values
→ Actual ADC on non-ideal analog values
```

The four cases separate converter-only effects, upstream-only effects, and their interaction without assuming additivity.

## Static and dynamic evaluation

### ADC characterization

For the operating range, common mode, sampling rate, and load used in AIMC:

- sweep or histogram every transition level;
- report DNL, INL, offset, gain error, missing codes, and monotonicity;
- measure code-repeatability and noise near representative thresholds;
- evaluate reference and supply sensitivity;
- include channel-to-channel mismatch;
- report conversion latency, energy per conversion, and idle/reference overhead.

A ramp or code-density test characterizes the converter transfer, but representative AIMC output distributions are still needed to determine computational impact.

### DAC characterization

For every relevant input code and transition:

- measure or simulate static output, DNL, INL, and offset;
- evaluate settling at the actual array-evaluation instant;
- include capacitive and resistive array load;
- test major-carry transitions and code-dependent glitch;
- evaluate pulse-width, amplitude, or charge error for the chosen encoding;
- preserve shared-row correlation when propagating DAC errors.

### PVT, mismatch, and time

Separate global PVT shifts, local mismatch, temporal noise, and calibration residuals. Report whether reference generation and clock variation are included. If calibration values are fitted at one temperature, voltage, layer, or workload, validate them independently elsewhere.

## Recommended reproducible workflow

1. **Define the transfer.** State signed or unsigned encoding, bit count, thresholds, reconstruction levels, range, rounding rule, and saturation rule.
2. **Define converter boundaries.** State whether sampling, references, comparator offset, digital correction, and reconstruction logic are included.
3. **Collect representative distributions.** Preserve layer, channel, tile, row activity, bit slice, and operating condition.
4. **Establish ideal baselines.** Evaluate ideal floating-point, ideal fixed-point, and ideal converter-limited results separately.
5. **Characterize DACs and ADCs.** Use full-code sweeps plus workload-weighted evaluation.
6. **Sweep range and precision.** Do not report only the selected optimum.
7. **Evaluate coupling.** Combine measured or simulated upstream analog values with actual converter thresholds.
8. **Propagate slice errors.** Apply real significance weights, covariance, shift-and-add, saturation, and accumulator width.
9. **Validate calibration independently.** Separate threshold/range selection data from final evaluation data.
10. **Account for overhead.** Include references, clocks, calibration logic, storage, shared routing, inactive power, and extra conversion cycles.
11. **Label evidence.** Identify analytical calculations, behavioral models, schematic simulations, extracted simulations, and measurements.
12. **Release reproducibility details.** Provide transition tables or fitted models, units, seeds, workload sampling method, and reconstruction code when permitted.

## Useful metrics

No single metric is sufficient. Useful complementary measures include:

- LSB size and supported input range;
- clipping rate and clipped-error percentiles;
- DNL, INL, offset, gain error, missing codes, and monotonicity;
- signal-to-quantization-noise ratio under the actual workload;
- signal-to-noise-and-distortion ratio with stated stimulus and bandwidth;
- effective number of bits, with the derivation and stimulus stated;
- code-change rate caused by upstream analog error;
- per-slice and reconstructed partial-sum error;
- energy per conversion and conversions per MAC or output;
- converter area per column or amortized across shared columns;
- latency, throughput, reference power, and calibration overhead;
- task accuracy under identical model, mapping, and preprocessing.

The common estimate `ENOB = (SNDR - 1.76)/6.02` inherits the full-scale-sinusoid assumptions behind the corresponding ideal-ADC relation. It should not be presented as workload-effective precision without qualification.

## Mitigation options and trade-offs

| Mitigation | Primary benefit | Main cost or limitation |
| --- | --- | --- |
| Increase resolution | Smaller ideal quantization step | Rapidly increasing energy, area, and latency depending on converter type |
| Adapt full-scale range | Better use of available codes | Range-control logic, calibration, clipping risk under distribution shift |
| Nonuniform thresholds | Finer resolution in dense output regions | Threshold generation, storage, calibration, mismatch sensitivity |
| Per-layer or per-channel scaling | Matches heterogeneous distributions | Metadata, switching overhead, control complexity |
| Dynamic or mixed precision | Avoids unnecessary high-resolution conversions | Scheduling, multiple modes, verification effort |
| Split accumulation or reduce active rows | Prevents converter overload | More cycles, digital accumulation, lower throughput |
| Offset/gain/transition calibration | Corrects repeatable converter error | Test time, reference quality, storage, update cost |
| ADC sharing | Amortizes area and references | Multiplexing latency, bandwidth demand, crosstalk |
| Analog or temporal accumulation before conversion | Reduces conversion count | Retention, saturation, noise accumulation, state management |
| Hardware-aware training or quantization | Improves tolerance to residual conversion error | Retraining and model-mismatch risk |

Reducing the number of conversions can be more valuable than improving energy per conversion, but only if the additional analog storage or accumulation error is included.

## Reporting checklist

- Are converter range, resolution, signed encoding, thresholds, and rounding rules stated?
- Are clipping and in-range quantization reported separately?
- Are DNL, INL, offset, gain, missing codes, and monotonicity evaluated?
- Are workload distributions shown by layer, channel, tile, or slice where relevant?
- Is the `Δ²/12` approximation justified rather than assumed?
- Are DAC settling, glitch, load, and previous-code dependence included?
- Are ADC transition noise and channel mismatch included?
- Are bit-slice weights, correlations, reconstruction, and accumulator width specified?
- Are converter-only, upstream-only, and coupled results separated?
- Is calibration evaluated on data or conditions not used to fit it?
- Are PVT, mismatch, reference, clock, and temporal effects distinguished?
- Are energy, area, latency, references, storage, calibration, and conversion count included?
- Are analytical, simulated, extracted, and measured results clearly labeled?
- Are task-level comparisons made with identical model, mapping, preprocessing, and retraining conditions?

## Further reading

1. Z. Ding *et al.*, “From device non-idealities to computation accuracy: A cross-layer review of error mechanisms and mitigation in analog in-memory computing,” *Journal of Semiconductors*, 2026. [Official article page](https://www.jos.ac.cn/en/article/doi/10.1088/1674-4926/26060006), DOI: [10.1088/1674-4926/26060006](https://doi.org/10.1088/1674-4926/26060006).
2. P. Mannocci *et al.*, “Achieving high precision in analog in-memory computing systems,” *npj Unconventional Computing*, 2026. DOI: [10.1038/s44335-025-00044-2](https://doi.org/10.1038/s44335-025-00044-2).
3. H. Jiang *et al.*, “Analog-to-digital converter design exploration for compute-in-memory accelerators,” *IEEE Design & Test*, 2022. DOI: [10.1109/MDAT.2021.3050715](https://doi.org/10.1109/MDAT.2021.3050715).
4. S. Kim *et al.*, “Scaling-CIM: eDRAM in-memory-computing accelerator with dynamic-scaling ADC and adaptive analog operation,” *IEEE Journal of Solid-State Circuits*, 2024. DOI: [10.1109/JSSC.2024.3362699](https://doi.org/10.1109/JSSC.2024.3362699).
5. H. Hong *et al.*, “Memristor-based adaptive analog-to-digital conversion for efficient and accurate compute-in-memory,” *Nature Communications*, 2025. DOI: [10.1038/s41467-025-65233-w](https://doi.org/10.1038/s41467-025-65233-w).
6. B. Murmann, “Mixed-signal computing for deep neural network inference,” *IEEE Transactions on Very Large Scale Integration Systems*, 2021. DOI: [10.1109/TVLSI.2020.3020286](https://doi.org/10.1109/TVLSI.2020.3020286).

See [Circuit-level non-idealities](circuit_level.md), [Error propagation](error_propagation.md), [Mitigation](mitigation.md), and the [repository overview](../README.md).
