# Circuit-level non-idealities

Circuit-level errors arise when array currents, charges, voltages, or delays are driven, integrated, amplified, compared, sampled, and held by non-ideal peripheral circuits. Even with an ideal device matrix and interconnect network, finite gain, offset, noise, limited bandwidth, nonlinear transfer, supply coupling, and saturation can change the computed result.

This note focuses on the analog signal path between the array terminals and the data converter or digital decision. Converter quantization, DNL, and INL are treated separately in [Data-conversion non-idealities](data_conversion.md).

## Error taxonomy

| Circuit effect | Physical origin | Computational consequence | Important dependency |
| --- | --- | --- | --- |
| Gain error | Finite amplifier gain, current-mirror ratio error, feedback-factor error | Multiplicative distortion of a column or channel | Signal level, PVT, load, calibration state |
| Offset and mismatch | Device mismatch, comparator offset, reference mismatch, charge injection | Additive and often column-dependent bias | Channel, polarity, common-mode voltage, temperature |
| Thermal and flicker noise | Transistors, resistors, references, bias circuits | Sample-to-sample uncertainty and reduced effective precision | Bandwidth, integration time, bias current |
| Finite bandwidth and settling | Limited transconductance, output resistance, parasitic capacitance | Timing-dependent gain error and memory of the previous operation | Load, evaluation window, initial condition |
| Nonlinearity | Limited output resistance, signal-dependent transconductance, switch resistance | Input- and activity-dependent distortion | Signal amplitude, common mode, output swing |
| Saturation and headroom loss | Supply limits, cascode headroom, current or voltage range | Clipping and many-to-one output mapping | PVT, accumulated current, reference level |
| Supply and reference coupling | Shared supplies, ground bounce, reference impedance | Correlated error across columns or cycles | Simultaneous activity, package impedance, decoupling |
| Sampling disturbance | Clock feedthrough, charge injection, droop, leakage | Code-dependent offset or time-varying stored value | Switch size, hold time, sampling phase |
| Metastability and decision uncertainty | Small differential input at a regenerative sense amplifier or comparator | Discrete decision errors near thresholds | Input margin, regeneration time, offset and noise |

Some effects are partly shared with adjacent layers. For example, array loading changes the input presented to the readout, while ADC comparator offset belongs to the converter if it is inseparable from the quantizer. The boundary should be stated explicitly rather than counting the same error twice.

## A compact circuit model

Let `s` denote the ideal analog output of an array after array-level effects have either been excluded or modeled separately. A useful first-order circuit model is:

```text
z = a·s + b + n
e_circuit = z - s = (a - 1)·s + b + n
```

where:

- `a` is gain;
- `b` is input- or output-referred offset;
- `n` is a zero-mean random term only when that assumption is supported by characterization.

A more realistic transfer includes dynamic and nonlinear behavior:

```text
z[k] = clip(
    f_circuit(s[k], V_CM[k], PVT, state[k - 1], t_eval)
    + b_channel
    + n[k]
)
```

Here, `V_CM` is common-mode voltage, `state[k - 1]` represents residual charge or circuit history, and `t_eval` is the available evaluation time. This form makes clear that circuit error may depend on the input, channel, previous cycle, operating condition, and sampling instant.

For small perturbations around an operating point `s0`, local linearization gives:

```text
z(s0 + Δs) ≈ z(s0) + A_local·Δs
A_local = (∂f_circuit/∂s) evaluated at s0
```

The local gain `A_local` should not be assumed constant across the full signal range. Sweeping only a single operating point can hide compression or polarity asymmetry.

## Current integration and error decomposition

For a current-mode column integrated on capacitance `C_int` over a window `T_int`, the ideal voltage change is:

```text
ΔV_ideal = I_sig·T_int / C_int
```

A first-order non-ideal result can be written as:

```text
ΔV_actual =
    (a_I·I_sig + I_off)·T_int / C_int
    + V_off
    + V_settle
    + n_V
```

Thus:

```text
e_V =
    (a_I - 1)·I_sig·T_int / C_int
    + I_off·T_int / C_int
    + V_off
    + V_settle
    + n_V
```

This decomposition is useful because the terms scale differently. Increasing `T_int` enlarges both the signal and current-offset contributions, but a sampled voltage offset may remain approximately constant. Increasing `C_int` reduces current-to-voltage gain and may improve headroom while increasing the required signal or integration time.

If independent input-current noise with standard deviation `σ_I` and sampled voltage noise `σ_V` are both modeled as Gaussian, the illustrative output variance is:

```text
σ_out² = (T_int / C_int)²·σ_I² + σ_V²
```

Independence and Gaussian statistics are assumptions, not default facts. Supply noise, shared references, and clock feedthrough can create correlation across channels and cycles.

## Illustrative numerical example

Assume an ideal column current is integrated with:

```text
I_sig = 2.00 µA
T_int = 10 ns
C_int = 200 fF
```

The ideal voltage change is:

```text
ΔV_ideal = 2.00 µA · 10 ns / 200 fF = 100 mV
```

Now assume, only for illustration:

```text
current-path gain a_I = 0.97
input-referred current offset I_off = +20 nA
sampled voltage offset V_off = +1.5 mV
V_settle = 0
n_V = 0 for this deterministic calculation
```

Then:

```text
ΔV_actual
  = (0.97·2.00 µA + 0.02 µA)·10 ns / 200 fF + 1.5 mV
  = 98.0 mV + 1.5 mV
  = 99.5 mV

e_V = -0.5 mV
relative error = -0.5%
```

The small total error does not mean that each circuit error is small. The gain contribution is `-3.0 mV`, the current-offset contribution is `+1.0 mV`, and the sampled voltage offset is `+1.5 mV`; they partially cancel at this operating point. A calibration fitted only at this current could therefore fail at another current because the gain term scales with signal while the voltage offset does not.

For a separate noise illustration, let `σ_I = 10 nA` and `σ_V = 0.8 mV`. Under the independent-Gaussian assumption:

```text
σ_out
  = sqrt[(10 ns / 200 fF · 10 nA)² + (0.8 mV)²]
  = sqrt[(0.5 mV)² + (0.8 mV)²]
  ≈ 0.94 mV
```

This example is an explanatory calculation, not a simulated or measured circuit. Actual values must come from transistor-level simulation, extracted-layout simulation, silicon measurement, or a compact model validated against one of them.

## From analog error to decision error

When a comparator decides between two neighboring levels, let `M` be the signed distance from the noiseless input to the decision threshold after deterministic offset. If the remaining input-referred noise is zero-mean Gaussian with standard deviation `σ`, the conditional error probability is:

```text
P_error = Q(M / σ)
```

This relation explains why reporting only rms noise is insufficient: the decision error also depends on the signal distribution, threshold placement, static offset, and available regeneration time. Non-Gaussian tails or metastability require direct transient-noise or measured error-rate evaluation rather than this approximation.

For multi-level outputs, evaluate every adjacent boundary. The smallest margin can dominate the failure probability even when average separation is large.

## Static, dynamic, and statistical evaluation

### Static transfer

Sweep the complete intended input range and report:

- gain and offset before and after calibration;
- local slope and nonlinearity;
- common-mode and polarity dependence;
- saturation points and usable dynamic range;
- channel-to-channel mismatch;
- supply and temperature sensitivity.

A linear fit should state its fitting range. Residual error after fitting is more informative than gain and offset alone when the transfer is nonlinear.

### Transient operation

Simulate or measure the complete sequence, including reset, precharge, evaluation, integration, sampling, and regeneration. Report:

- initial conditions;
- evaluation and integration windows;
- sampling instant;
- residual error from the previous cycle;
- settling error versus time;
- regeneration time and unresolved-decision rate;
- clock-feedthrough and charge-injection effects where relevant.

A DC operating-point result cannot establish accuracy for a circuit sampled before settling.

### Variability and noise

Separate global process corners from local mismatch and temporal noise.

1. Use PVT sweeps for systematic operating-range shifts.
2. Use Monte Carlo mismatch for channel and device spread.
3. Use transient-noise or repeated measurement for sample-to-sample uncertainty.
4. Preserve shared variation and correlation across columns when propagating results.
5. Validate calibration on samples or conditions not used to select its parameters.

Reporting a single combined standard deviation can hide whether the error is calibratable, trackable, or irreducibly random.

## Recommended reproducible workflow

1. **Define the boundary.** State which array, reference, integrator, amplifier, sampler, comparator, and converter blocks are included.
2. **Establish the ideal reference.** Use identical input vectors, programmed weights, timing, and output normalization.
3. **Extract a transfer surface.** Sweep signal amplitude, common mode, row activity or load, PVT, and timing.
4. **Separate error classes.** Quantify gain, offset, nonlinearity, settling, saturation, mismatch, and temporal noise individually before combining them.
5. **Use post-layout parasitics.** Repeat critical simulations after extraction, including reference and supply routing when available.
6. **Evaluate distributions.** Report median, tails, yield criterion, sample count, and random seeds or model settings.
7. **Apply calibration without leakage.** Fit calibration parameters on a training set of conditions and verify on independent conditions.
8. **Propagate circuit outputs.** Measure ADC code changes, clipping, partial-sum error, and task accuracy without double counting converter error.
9. **Account for overhead.** Include reference generation, storage, test time, extra phases, area, energy, and latency.
10. **Label evidence.** Identify every result as analytical calculation, behavioral model, schematic simulation, extracted simulation, or measurement.

## Useful metrics

Complementary metrics include:

- input- and output-referred offset;
- gain error and residual nonlinearity;
- rms noise with stated bandwidth or integration time;
- signal-to-noise-and-distortion ratio;
- saturation or clipping rate under workload distributions;
- settling error at the actual sampling instant;
- decision error rate or yield at each threshold;
- channel-to-channel covariance and worst-percentile error;
- energy and latency per evaluated output;
- calibration time, storage, area, and update frequency.

Signal-to-noise-and-distortion ratio should be computed from a stated stimulus and bandwidth. It should not be compared across works with different signal ranges, row parallelism, output precision, or inclusion of converter error.

## Mitigation options and trade-offs

| Mitigation | Primary target | Main cost or limitation |
| --- | --- | --- |
| Differential sensing | Common-mode supply and reference disturbance | Extra cells or channels, matching and current overhead |
| Auto-zero or offset sampling | Static amplifier and comparator offset | Extra phase, capacitors, charge injection, residual noise |
| Chopping or polarity reversal | Low-frequency offset and flicker noise | Switching energy, ripple, timing and filtering |
| Negative feedback or regulated cascode | Gain accuracy and linearity | Headroom, stability, bandwidth, bias power |
| Larger devices or averaging | Mismatch and random noise | Area, capacitance, latency, energy |
| Adaptive reference or body/bias tuning | PVT- or activity-dependent decision margin | Reference generation, control, characterization |
| Background calibration | Slow drift and operating-condition change | Monitor power, convergence time, interference risk |
| Range scaling or operation splitting | Saturation and headroom loss | Extra cycles, lower throughput, reconstruction overhead |
| Digital gain/offset correction | Repeatable channel error | Calibration storage, digital energy, limited nonlinear correction |

Calibration must be evaluated at the timescale of the error. A stored one-time offset code can correct static mismatch but not fast supply noise; continuous tracking may waste power when the dominant error is fixed.

## Reporting checklist

- Is the circuit boundary separated from array and converter effects?
- Are gain, offset, nonlinearity, noise, settling, and saturation reported separately?
- Are common-mode voltage, load, row activity, and signal polarity swept?
- Are PVT variation, local mismatch, and temporal noise distinguished?
- Is the complete reset-to-sample timing sequence evaluated?
- Are pre-layout, post-layout, and measured results clearly labeled?
- Are Monte Carlo sample count, yield criterion, and tail behavior reported?
- Is calibration validated on independent operating points or samples?
- Are shared-reference, supply, and channel correlations preserved?
- Are energy, area, latency, reference, storage, and calibration overhead included?
- Are downstream converter-code changes and task accuracy evaluated without double counting?
- Are all numerical examples identified as illustrative, simulated, or measured?

## Further reading

1. Z. Ding *et al.*, “From device non-idealities to computation accuracy: A cross-layer review of error mechanisms and mitigation in analog in-memory computing,” *Journal of Semiconductors*, 2026. [Official article page](https://www.jos.ac.cn/en/article/doi/10.1088/1674-4926/26060006), DOI: [10.1088/1674-4926/26060006](https://doi.org/10.1088/1674-4926/26060006).
2. P. Mannocci *et al.*, “Achieving high precision in analog in-memory computing systems,” *npj Unconventional Computing*, 2026. DOI: [10.1038/s44335-025-00044-2](https://doi.org/10.1038/s44335-025-00044-2).
3. S. K. Roy *et al.*, “Compute SNDR-boosted 22-nm MRAM-based in-memory computing macro using statistical error compensation,” *IEEE Journal of Solid-State Circuits*, 2025. DOI: [10.1109/JSSC.2024.3442013](https://doi.org/10.1109/JSSC.2024.3442013).
4. P. Deaville, B. N. Zhang, and N. Verma, “A fully row/column-parallel in-memory computing macro in foundry MRAM with differential readout for noise rejection,” *IEEE Journal of Solid-State Circuits*, 2024. DOI: [10.1109/JSSC.2024.3386462](https://doi.org/10.1109/JSSC.2024.3386462).
5. S. Myung *et al.*, “A 14 nm MRAM-based multi-bit analog in-memory computing with process-variation calibration for 72 macros-based accelerator,” *IEEE Solid-State Circuits Letters*, 2024. DOI: [10.1109/LSSC.2024.3465595](https://doi.org/10.1109/LSSC.2024.3465595).

See [Array-level non-idealities](array_level.md), [Data-conversion non-idealities](data_conversion.md), [Error propagation](error_propagation.md), and [Mitigation](mitigation.md).
