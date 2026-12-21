[RESEARCH_CONCEPT.md](https://github.com/user-attachments/files/36632220/RESEARCH_CONCEPT.md)
# Auditory Cortex BCI — Research Concept v2.0

## Working title
**Synthetic Auditory Percept Formation: A Receiver-Adaptive Cortical BCI Encoding Hypothesis**

## Abstract
We propose an exploratory framework for investigating whether artificial spatiotemporal patterns delivered through a future auditory cortical interface could support coherent, recognizable auditory experiences. The aim is not merely to decode sound, classify speech, or imitate the auditory nerve. Instead, the research asks whether an adaptive encoder can preserve the multidimensional structure of sound and eventually learn a receiver-specific mapping between candidate neural patterns and subjective auditory percepts. The immediate scope is computational: acoustic representation learning, constrained event encoding, simulated-receiver evaluation, and reproducible falsification tests. Cortical stimulation and percept induction are future research questions requiring independent neurophysiological and psychophysical evidence.

## 1. The intended experience: an “image of sound”
An **auditory image** is used here as a metaphor for an organized, consciously experienced sound scene. The ambition is to evoke *hearing-like phenomenology*: a voice has pitch, timbre, prosody, timing, and apparent location; a musical phrase has contour and rhythm; an environmental sound has texture and spatial context. This differs from producing a text label such as “dog barking” or activating a category associated with a sound. Semantic identity alone is not auditory perception.

This project does not assume the cortex contains a single image-like sound map. Auditory perception depends on distributed, dynamic, hierarchical circuits and their interactions. The appropriate neural target, code, and adaptation mechanism remain unknown.

## 2. Central hypothesis
**H1 — Computational:** A learned, constrained, time-varying event representation can preserve selected perceptual properties of sounds more effectively than specified fixed, label-only, or rate-matched baseline encoders on held-out data.

**H2 — Neural feasibility (unproven):** There may exist receiver-specific stimulation-to-percept mappings through which controlled artificial cortical activation can produce repeatable auditory qualities.

**H3 — Adaptive percept formation (unproven):** If informative and reliable neural/perceptual feedback becomes available, a closed-loop encoder may be optimized for perceptual outcomes rather than acoustic reconstruction alone.

H1 is testable in software. H2 and H3 are not established by software experiments and require specialized research partnerships. H1 succeeding would **not** imply H2 or H3.

## 3. Relationship to existing implants
Cochlear implants and auditory brainstem implants already induce auditory percepts and are established clinical approaches for different indications. They generally transform acoustic information into stimulation patterns at peripheral or brainstem auditory structures. This proposal differs by asking about *direct cortical percept formation* and adaptive, percept-centered codes. It is not an assertion that CIs/ABIs are merely amplifiers or that they do not produce meaningful hearing. Nor is the proposal necessarily independent of tonotopy or auditory physiology; physiological constraints may prove indispensable.

## 4. Conceptual pipeline
### A. Sound acquisition and consent
Record or import appropriately consented audio with sample rate, provenance, conditions, optional annotations, and separated train/test groups. Avoid storing unnecessary personally identifiable speech metadata.

### B. Acoustic and perceptual descriptors
Extract time-frequency structure (e.g., STFT), temporal envelope and onsets, pitch/voicing, modulation patterns, spectral shape, and—where available—binaural/spatial information. Retain acoustic variability rather than collapsing every utterance to a word label.

### C. Adaptive representation learning
Learn structured embeddings that balance identity invariance (e.g., same word across speakers) with preservation of perceptual differences (e.g., pitch, accent, voice quality, rhythm). Test explicitly for information lost through invariance.

### D. Artificial event-code proposal
Map representations into abstract multichannel, time-varying events with declared limits on channel count, event budget, timing precision, latency, and robustness. These are **simulation constraints**, not safe electrical stimulation settings.

### E. Independent simulated receiver
Use a held-out decoder or generative surrogate to estimate retained acoustic/perceptual information. Include fixed encoders, matched-rate baselines, semantic-only controls, and deliberately scrambled codes. A simulated receiver does not experience sound and is not evidence of human hearing.

### F. Future neurophysiological and perceptual loop
A qualified partner would first investigate whether controlled stimulation can reliably evoke reportable auditory qualities and whether neural responses can be measured. Only then could receiver-specific closed-loop learning be meaningfully studied. This document deliberately specifies no electrode location, stimulation waveform, or human experiment protocol.

## 5. Experimental predictions and failure conditions
1. **Perceptual preservation:** At matched event rates, the learned code improves held-out prediction/reconstruction of pitch trajectories, envelope timing, spectral texture, or spatial cues against fixed baselines. Failure to improve challenges H1.
2. **Discrimination:** A separate decoder distinguishes minimally different phonemes and non-speech sound pairs without access to labels at test time.
3. **Generalization:** Performance remains measurable on speaker-, session-, and ideally corpus-disjoint test data; large drops expose memorization.
4. **Robustness:** Performance under event dropout, jitter, channel reduction, and latency constraints is quantified, not assumed.
5. **Ablation:** Removing perceptual-feature objectives should worsen perceptual-feature metrics if those objectives are meaningful; otherwise their necessity is unsupported.
6. **Neural gate:** If future stimulation yields no stable auditory percepts or no learnable relationship between input patterns and reported qualities, the cortical percept-formation hypothesis is not supported for that interface and target.

## 6. Evaluation design
Publish datasets or reproducible access instructions; preprocessing, splits, seeds, hyperparameters, model sizes, and event budgets; uncertainty intervals and failure cases. Report phoneme and sound-category discrimination, pitch contour error, onset timing error, modulation/spectral distances, spatial-cue retention where applicable, robustness curves, and information-rate tradeoffs. Avoid claiming perceptual validity solely from reconstruction scores.

## 7. Scientific obstacles
- Artificial cortical stimulation may produce simple, inconsistent, or non-auditory experiences rather than recognizable sound.
- Cortical representations are distributed, nonlinear, plastic, and dependent on context and individual physiology.
- Current spatial/temporal stimulation selectivity and stable long-term recording may be insufficient.
- The brain may require organized developmental or long-term experience; adaptation is not guaranteed.
- A representation optimized for a computer decoder may be unusable by a biological receiver.
- Cortical stimulation could interfere with existing activity or recruit unintended populations.
- Clinical, surgical, ethics, and regulatory barriers are substantial.

## 8. Scope and contribution
The near-term contribution is a **falsifiable computational research program** and precise articulation of a distinct cortical percept-generation objective. It is not a working auditory prosthesis. AAIE is the candidate event-encoding module; Auditory Cortex BCI is the overall hypothesis and collaboration program.

## 9. Collaboration questions
What auditory perceptual dimensions can existing cortical interfaces evoke reliably? What recording/stimulation resolution is achievable? Which physiologically grounded constraints should be included in simulations? What feedback would distinguish true auditory perception from detection or learned category association? What negative findings would rule out a proposed mapping?

See [Scientific Positioning](SCIENTIFIC_POSITIONING.md), [Roadmap](ROADMAP.md), and [References](REFERENCES.md).
