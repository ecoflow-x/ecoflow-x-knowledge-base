# The Measurement Problem

Part of the [Ecoflow X Knowledge Base](../../README.md). Why low-cost consumer smart plugs are reliable for average energy but not for fine-grained power behaviour.

The technical explanation is by Ian Nock, and the diagram below is redrawn from his original sketch.

## Summary

Ecoflow X collects real-world power data from home streaming devices using low-cost consumer smart plugs (TP-Link Tapo P110). The data is useful, but only when it is read for what it actually is. A smart plug reports an *averaged* figure over a relatively long reporting interval. It is not an instrument for observing how power actually varies moment to moment inside a device.

The measurement problem, in one line: consumer smart plugs are built to estimate average power and cumulative energy where consumption is fairly steady. They miss real peaks, and they produce badly distorted results when a device's power varies quickly, because the variation happens faster than the plug can sample it. Read the data as an average and it holds up. Try to read fine-grained device behaviour from it and it misleads.

## The picture

One image captures the whole problem.

![Actual power vs apparent power under periodic sampling: a fast-varying actual power line, narrow integration windows, one sample per window, and the smooth apparent power line that joins the samples and misses the real peaks and troughs](./measurement-problem.png)

- **Actual power** (white line) is what the device really draws: it swings rapidly, with sharp peaks and deep troughs.
- **Measurement integration** (yellow bands) are the windows over which the plug integrates to produce a reading.
- **Sample** (cyan dots) is the single value the plug emits per window.
- **Apparent power** (thick cyan line) is what you get when those samples are joined up. It is a smooth, slow curve that rises and falls gently and misses almost every real peak and trough.

The curves are computed rather than hand-drawn: each sample is the mean of the actual signal across its window. The diagram is generated, so flag a change instead of editing the SVG.

The cyan line is the data we receive. The white line is the truth. They barely resemble each other, and that gap is the measurement problem.

## How a Tapo measures power

1. The plug samples over a very short window (well under a second) to determine average power during that window. Power is obtained by multiplying measured voltage by measured current, and each of those is itself an average (at best) over the sampling window.
2. Actual power variation caused by device behaviour happens far more erratically than that.
3. The averages the plug produces are therefore only *sort of* representative of what the device is really drawing.
4. The graphed behaviour you get out is something else entirely, because the reporting interval exposed through the API is much longer than a second, on the order of several seconds.

So there are two separate averaging steps at play: a sub-second sample that averages voltage and current, and a much longer reporting interval that determines how often a value actually reaches you. Neither is designed to capture rapid swings.

## Where the errors come from

The core mechanism is sampling. If a signal varies faster than you sample it, you cannot reconstruct it; you get an artefact instead. Above the Nyquist limit of the sampling rate, fast variation is aliased down into a slow, misleading wobble, which is exactly the green "apparent power" line in the diagram. Put in the frequency domain: precision falls apart when the frequency of power variation is a multiple of the sampling frequency, and the errors then become significant.

The independent evidence comes from a Colorado State University study (full citation below) that measured five smart plugs against a high-accuracy laboratory reference, driving them with loads switching between 0.01 Hz and 2 Hz as well as steady-state loads. Its findings:

- **Energy error is large for variable loads.** Only the Belkin WEMO stayed accurate, with maximum energy error never exceeding 1.7%. The other four brands reached maximum energy errors of **54% to 100%**.
- **Power error tracks load variability.** All units showed substantial power errors when the load varied, even at rates as low as **0.01 to 0.05 Hz**.
- **Above the Nyquist cutoff, readings become near-random.** The cutoff was 0.17 Hz for the Sonoff and 0.5 Hz for the others; beyond it the plugs produced essentially random power readings from aliasing.
- **Reporting delays are real and variable.** All units showed delays of **3 to 6 seconds**, some as high as **20 seconds**, typically three to six times the sampling interval. Some units failed to return to a correct low reading after a load switched off.
- **The devices are black boxes.** Their internal averaging and reporting algorithms are undocumented, so the distortion cannot be corrected after the fact.

The study's own conclusion: these devices give substantial, load-dependent errors for anything other than long-duration, steady-state loads, which calls their use for research data acquisition into question, particularly for the fast-varying power-electronic loads that consumer electronics present.

Note on device scope: the study tested TP-Link's Kasa KP115, not the Tapo P110 specifically. It is the same manufacturer and the same class of low-cost energy-monitoring plug, so the mechanism applies, but the exact error figures are not a direct measurement of the Tapo.

## What the data can and cannot be used for

**Can:** average power and cumulative energy over meaningful periods; aggregate consumption; comparisons and trends across devices and homes where the signal is a steady-state average.

**Cannot:** instantaneous peaks; fine-grained power dynamics; micro-behaviours such as how display power responds to on-screen content. A claim that smart plugs on TVs can reveal on-screen-content-related variation on displays is weak for exactly this reason: the plugs are not precise enough to resolve that variation.

## The recommendation

Only ever use the data from an average perspective. Do not try to understand micro-behaviours of power variation from smart-plug output.

To characterise device behaviour properly, at the level of peaks and rapid variation, use a calibrated meter connected to an oscilloscope. That is the right tool for capturing behaviour; the smart plug is not.

## Reference

Arthur Santos, Gerald P. Duggan, Jared Davis and Daniel Zimmerle (Colorado State University), "A Cautionary Note on Using Smart Plugs for Research Data Acquisition", *e-Prime, Advances in Electrical Engineering, Electronics and Energy* 4 (2023) 100137. Open access (CC BY-NC-ND). DOI: [10.1016/j.prime.2023.100137](https://doi.org/10.1016/j.prime.2023.100137).
