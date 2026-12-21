[ROADMAP.md](https://github.com/user-attachments/files/36632238/ROADMAP.md)
# Auditory Cortex BCI — Research Roadmap

The project advances only when explicit evidence gates are met. The existing browser demo is retained; this roadmap does not imply these stages are implemented.

## Stage 0 — Scientific framing
- [x] Define the target as *synthetic auditory percept formation*, not speech-to-text.
- [x] Separate near-term computational claims from long-term cortical-perception hypotheses.
- [ ] Obtain external expert critique of target physiology and feasibility.

**Gate:** The hypothesis is falsifiable, distinct from existing implants without misrepresenting them, and its limitations are public.

## Stage 1 — Reproducible computational baseline
- [ ] Audit `index.html` and document only verified implemented functionality.
- [ ] Version audio, feature, event, and metadata schemas.
- [ ] Build fixed, semantic-only, and learned encoder baselines.
- [ ] Implement independent simulated receivers and held-out evaluation.
- [ ] Publish scripts, datasets/provenance, reproducibility instructions, and negative controls.

**Gate:** An independent researcher can reproduce benchmark outputs.

## Stage 2 — Perceptual information benchmarks
- [ ] Evaluate pitch contours, temporal envelope, onsets, timbre-related features, phonetic contrasts, and optional spatial cues.
- [ ] Separate train/test by speaker and recording session; include unseen environments.
- [ ] Quantify event-rate, channel-count, latency, jitter, and dropout tradeoffs.
- [ ] Compare to matched-budget baselines with uncertainty intervals.
- [ ] Test whether label-only optimization destroys perceptual detail.

**Gate:** Show meaningful, replicated improvements on predefined perceptual proxies, or document why H1 fails.

## Stage 3 — Physiological plausibility
- [ ] Collaborate with auditory neurophysiologists and neural-interface engineers.
- [ ] Identify candidate cortical target properties and realistic interface constraints.
- [ ] Replace abstract event assumptions with evidence-based receiver constraints.
- [ ] Define which physiological responses could and could not validate the hypothesis.

**Gate:** A qualified team judges the proposed neural mapping empirically testable. No stimulation protocols are provided here.

## Stage 4 — Perceptual feasibility (future external research)
- [ ] Determine whether controlled neural stimulation evokes reproducible *auditory* rather than generic sensations.
- [ ] Distinguish stimulus detection, learned association, and genuine perceptual qualities.
- [ ] Explore closed-loop calibration only with appropriate clinical/ethical oversight.
- [ ] Publish null results and participant-level variability.

**Gate:** Reproducible evidence of controlled perceptual dimensions, not just computer decoding or cortical activation.

## Stage 5 — Long-term vision
Only if earlier gates succeed: study whether an adaptive interface can support recognizable novel sounds and complex auditory scenes. This is not a near-term deliverable or clinical claim.

## Current priorities
(1) Clear documentation; (2) audit and benchmark the demo; (3) invite scientific critique; (4) publish evidence and failures. Do not treat code simulations as a substitute for human auditory perception.
