# Harmonic Canvas

An offline-capable, four-oscillator harmonograph styled as a retro scientific instrument. Built in vanilla HTML, CSS and JavaScript for **30 Days of Curiosity — Day 13/30**.

[Open Harmonic Canvas](https://siddsynth.github.io/harmonic-canvas/)

![Harmonic Canvas interface showing the Lissajous Bloom preset](assets/harmonic-canvas-interface.png)

## Features and usage

1. Open the live site or download and open `index.html` directly in a browser.
2. Choose a preset or select **Randomise**. Adjust the frequency, phase and damping of X₁, X₂, Y₁ and Y₂, then select a swatch or custom trace colour.
3. Select **Replay** to animate the trace. Use **Pause** and **Resume** to inspect the evolving pattern.
4. Select **Export PNG** to save the full drawing as a 1,800 × 1,800 image.

## Mathematics

Each oscillator contributes `A · exp(−d · t) · sin(2π · f · t + φ)`. Frequency `f` is in hertz, damping `d` is in inverse seconds, and phase `φ` is entered in degrees and converted to radians. Each axis sums two oscillators weighted 0.65 and 0.35. The app plots 18,000 samples across 45 seconds of simulated time. Damping shrinks the motion over time, while frequency and phase shape the relationships between the curves.

## Pattern gallery

| Lissajous Bloom | Gyre Study | Violet Weave |
| --- | --- | --- |
| ![Amber intersecting loops](assets/lissajous-bloom.png) | ![Mint spiral rosette](assets/gyre-study.png) | ![Violet interlaced loops](assets/violet-weave.png) |

The [preset parameter sheet](pattern-parameters.md) records the values for each exported image.
