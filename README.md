# Experimental Datasets: Lightweight FCS-SMPC for a Micro Low-Inductance BLDC Motor

This repository provides the hardware experimental datasets supporting the manuscript:

> **Finite-Control-Set Stochastic Model Predictive Control of a Brushless DC Motor Based on Online Residual Compensation and Statistical Margin Screening**

## Hardware Platform
- **Motor:** BM3040 micro low-inductance BLDC motor (Rs = 2 Ohm, Ls = 0.5 mH, equivalent flux linkage = 0.005 Wb, p = 3, 24 V DC bus)
- **Controller:** STM32F407 microcontroller (168 MHz) running at 10 kHz control frequency, 20 kHz symmetric PWM, and 1 kHz 36-channel JustFloat telemetry (`I0`–`I35`).

## Dataset Archives
| Archive | CSV Files | Size | Corresponding Paper Section | Description |
|---|---:|---:|---|---|
| `01_steady_and_d_axis_step.zip` | 4 | 3.7 MB | Section 5.1 (Tables 3–4, Figs. 5–6) | Constant-speed steady-state tracking (1,500, 2,500, and 3,500 r/min) and -0.25 A d-axis step tests |
| `02a_low_mid_speed_accel_045A.zip` | 12 | 9.7 MB | Section 5.2 (Table 5, Figs. 7–9) | 1,000 to 2,000 r/min acceleration under 0.45 A limit across Groups A, B, C, and D (n = 3 each) |
| `02b_low_mid_speed_accel_040A.zip` | 12 | 9.6 MB | Section 5.2 (Table 5, Figs. 7–10) | 1,000 to 2,000 r/min acceleration under 0.40 A limit across Groups A, B, C, and D (n = 3 each) |
| `03_high_speed_boundary.zip` | 17 | 13.7 MB | Section 5.3 (Table 6, Fig. 11) | Full-speed scan (`speed_sweep_1200_to_5600rpm.csv`) and 2,000 to 4,500 r/min boundary tests (`A`, `B`, `D80-NA`, `D80-SA`, `D90-NA`, `D90-SA`; NA: no attenuation, SA: smooth attenuation) |
| `04_inductance_mismatch.zip` | 9 | 2.6 MB | Section 5.4 (Table 7) | Twofold inductance-overestimation mismatch (2Ls = 1.0 mH) acceleration tests at 0.40 A (`A`, `B`, `D`; n = 3 each) |
| `05_dwt_realtime_profiling.zip` | 2 | 1.4 MB | Section 5.5 (Fig. 12) | Module-level STM32F407 DWT interrupt execution-time profiling for FCS-MPC and FCS-SMPC |

## Telemetry Channel Definitions (`I0`–`I35`)

Each CSV file is logged at 1 kHz (1 ms per row), while on-board cumulative metrics (`I22`–`I30`) are accumulated at the exact 10 kHz control rate (0.1 ms per tick).

| Channel | Variable | Unit / Encoding | Description |
|---|---|---|---|
| `I0` | `speed_fbk_rpm` | r/min | Measured mechanical rotor speed |
| `I1` | `speed_ref_rpm` | r/min | Speed reference |
| `I2` | `i_a` | A | Measured phase-A current |
| `I3` | `i_b` | A | Measured phase-B current |
| `I4` | `i_c` | A | Measured phase-C current |
| `I5` | `i_d` | A | Measured d-axis current |
| `I6` | `i_q` | A | Measured q-axis current |
| `I7` | `i_d_ref` | A | Reference d-axis current |
| `I8` | `i_q_ref` | A | Reference q-axis current |
| `I9` | `v_bus` | V | Measured DC-bus voltage |
| `I10` | `control_algorithm` | enum | Active algorithm: `0` = PI-FOC, `1` = FCS-SMPC, `2` = ADMPC, `3` = FCS-MPC |
| `I11` | `mpc_active` | 0 / 1 | Predictive controller takeover active flag |
| `I12` | `fault_code` | uint | Hardware/software fault code (`0` = no fault) |
| `I13` | `sample_limit_a` | A | Instantaneous current limit at sampling instant |
| `I14` | `two_step_limit_a` | A | Two-period-ahead dynamic current limit `I_lim(k+2\|k)` |
| `I15` | `selected_test_limit_a` | A | Target plateau limit for dynamic test event (0.45 A or 0.40 A) |
| `I16` | `chance_filter_enabled` | -1 / 0 / 1 | Statistical margin screening switch (`1` = on, `0` = off, `-1` = non-SMPC) |
| `I17` | `margin_raw_a` | A | Raw unclamped 1D empirical quantile margin `m_q` |
| `I18` | `margin_effective_a` | A | Effective applied safety margin `m_eff` (after attenuation and 30% cap) |
| `I19` | `smpc_feasible_mask` | bitmask | 7-bit feasibility mask for the 7 candidate voltage vectors |
| `I20` | `selected_vector` | 0–6 | Final executed candidate vector index |
| `I21` | `deterministic_vector` | 0–6 | Unconstrained deterministic-optimal candidate vector index |
| `I22` | `sample_tick` | ticks | Elapsed 10 kHz control ticks since dynamic event trigger (`t_ms = I22 / 10`) |
| `I23` | `valid_sample_count` | ticks | Cumulative valid closed-loop control ticks (`N`) |
| `I24` | `measured_exceed_count` | ticks | Cumulative measured current-magnitude exceedances (`sqrt(id^2 + iq^2) > I13`) |
| `I25` | `measured_peak_a` | A | Cumulative real-time peak measured current magnitude |
| `I26` | `max_exceed_run_ticks` | ticks | Longest consecutive exceedance run length |
| `I27` | `strict_reselection_count` | ticks | Cumulative constraint-induced candidate reselections |
| `I28` | `empty_set_count` | ticks | Cumulative empty feasible set fallback events |
| `I29` | `tracking_error_sq_sum` | A^2 | Cumulative squared tracking error sum; combined RMSE = `sqrt(I29 / I23)` |
| `I30` | `experiment_quality_flags` | bitmask | Test status & integrity flags (`bit0`: active, `bit1`: completed, `bit11`: triggered; normal completed = `2050`) |
| `I31` | `two_step_residual_d_a` | A | Aligned two-period d-axis prediction residual |
| `I32` | `two_step_residual_q_a` | A | Aligned two-period q-axis prediction residual |
| `I33` | `two_step_residual_valid` | 0 / 1 | Validity flag for aligned two-period residual pair (`I31`, `I32`) |
| `I34` | `irq_cycles_last` | cycles | Last TIM8 10 kHz interrupt execution time in CPU cycles (divide by 168 for microseconds) |
| `I35` | `irq_cycles_max` | cycles | Peak TIM8 10 kHz interrupt WCET in CPU cycles (divide by 168 for microseconds) |

### Note on `05_dwt_realtime_profiling/`
In the two module-level DWT profiling files (`dwt_profile_fcs_mpc.csv` and `dwt_profile_fcs_smpc.csv`), firmware profiling export mode remaps five diagnostic channels directly to module-level peak execution times in **microseconds (us)**:
- `I26`: ADC / Hall / speed-loop front-end peak time (us)
- `I31`: 7-candidate prediction & optimization core peak time (us)
- `I32`: 128-point empirical quantile update peak time at 1 kHz (us)
- `I33`: Telemetry latch peak time (us)
- `I34`: Total TIM8 interrupt WCET (us)

## License
These experimental datasets are released for academic research and reproducibility under the CC-BY-4.0 license.
