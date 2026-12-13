# Harmonic Canvas pattern parameters

Load any pattern from the app’s pattern library or enter its values manually. Lists follow oscillator order X₁, X₂, Y₁, Y₂.

| Pattern | Frequency (Hz) | Phase (°) | Damping (s⁻¹) | Trace colour | PNG |
|---|---|---|---|---|---|
| Lissajous Bloom | 3.00, 2.04, 2.00, 2.98 | 0, 38, 91, 270 | 0.024, 0.042, 0.023, 0.045 | #F0C579 | lissajous-bloom.png |
| Gyre Study | 1.05, 1.13, 1.05, 1.13 | 0, 0, 90, 270 | 0.029, 0.039, 0.029, 0.039 | #9EE2CF | gyre-study.png |
| Violet Weave | 4.00, 1.01, 5.00, 1.99 | 0, 33, 80, 349 | 0.034, 0.063, 0.035, 0.056 | #D0B8F3 | violet-weave.png |

Each oscillator contributes A × exp(−d × t) × sin(2πft + φ). Phase φ is converted to radians. The four amplitudes are 0.65, 0.35, 0.65 and 0.35. Each pattern samples 18,000 points across 45 simulated seconds. The 1,800 × 1,800 PNGs use a #152420 background.
