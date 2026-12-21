
# AAIE — Adaptive Auditory Impulse Encoder

> **Status:** Research concept and software design specification (v0.1). No neural implant, clinical efficacy, or natural-hearing restoration is claimed.

## Overview

AAIE is an open research software project to investigate whether acoustic sound can be translated into a compact, adaptive representation of **simulated multichannel electrical pulse events** without first decoding the precise biological spike trains of the auditory nerve or cortex.

The long-term motivation is auditory restoration using neural interfaces, potentially including direct stimulation of auditory cortex or other central auditory targets. The near-term deliverable is **offline software** that processes recorded sound, produces constrained simulated pulse patterns, builds a reusable representation library, and measures information preservation and generalization. It does **not** generate stimulation commands for use on people or implanted devices.

## Scientific motivation

Hearing loss may involve damage beyond cochlear hair cells, including variable spiral ganglion neuron survival and changes in central auditory processing. Hair-cell regeneration alone may therefore be insufficient in some cases. Auditory cortical organization can exhibit plasticity after sensory deprivation, but its extent, functional significance, and reversibility vary. A central auditory interface could, in principle, bypass some peripheral structures, but direct cortical stimulation has not been demonstrated to restore rich, natural hearing.

**Central hypothesis:** A learned encoder may discover artificial, information-preserving pulse-pattern representations of sound. With future, separately validated neural or perceptual feedback, some representations might be adapted into an interpretable stimulation code. Acoustic fidelity alone does not demonstrate perceptual efficacy.

## Core design principles

1. **Do not require exact neural spike replication.** Learn a functional code instead of assuming a universal biological spike dictionary.
2. **Preserve relevant auditory information.** Represent spectral structure, temporal envelope, onsets, modulation, pitch cues, and potentially binaural cues.
3. **Use a continuous encoder, not only a lookup table.** A library should aid retrieval, comparison, clustering, and adaptation; novel sounds must still be encodable.
4. **Separate acoustic and neural objectives.** Successful sound reconstruction is not proof of meaningful perception from brain stimulation.
5. **Learn incrementally without uncontrolled drift.** Version models and datasets; use held-out evaluation, replay, and rollback.
6. **Keep the first release strictly non-clinical.** Output simulated events and analysis artifacts, not hardware stimulation instructions.

## Proposed architecture

```text
Audio file / microphone recording
             |
             v
   Audio ingestion & quality checks
   (sample rate, channels, clipping)
             |
             v
   Acoustic feature extraction
   (STFT/mel, envelope, onsets,
    modulation, optional binaural cues)
             |
             v
   Trainable representation encoder
   (latent acoustic features)
             |
             v
   Simulated pulse-event generator
   (channel x time event raster)
             |
             +----------------------------+
             |                            |
             v                            v
   Reconstruction / task heads     Representation library
   (audio features, phoneme or      (embeddings, prototypes,
    sound-class prediction)          metadata, version history)
             |                            |
             +-------------+--------------+
                           |
                           v
                Evaluation & learning
                (quality, robustness,
                 generalization, drift)
                           |
                           v
                Updated encoder version
```

### Modules

- **Ingestion:** Read WAV/FLAC files, normalize only when appropriate, record provenance and sampling parameters, handle mono/stereo inputs.
- **Analyzer:** Compute short-time Fourier transform (STFT), log-mel features, temporal envelope, onset strength, spectral centroid, modulation statistics, and optional binaural differences.
- **Encoder:** Map acoustic frames and context into continuous latent representations; start with deterministic baselines, then train a neural network.
- **Event simulator:** Transform latent features into discrete **simulated** pulse events across virtual channels. Record event time, channel index, and normalized abstract intensity; these are not safe or calibrated implant settings.
- **Library:** Index embeddings and prototypes, cluster recurring acoustic patterns, track confidence and novelty, and link representations to original recordings and model versions.
- **Decoder / auxiliary heads:** Attempt to reconstruct acoustic features or predict held-out sound attributes from event patterns, to test information retention.
- **Learning controller:** Update models using a curated dataset, replay examples, validation gates, and rollback; do not automatically promote every new model.
- **Visualizer:** Show waveform, spectrogram, channel-event raster, nearest library examples, and metrics.

## Learning strategy

### Phase A: Acoustic self-supervision

Train an encoder and decoder to preserve useful acoustic information through a constrained representation:

`audio -> features -> latent code -> simulated events -> reconstructed features`

Potential objectives include spectral reconstruction error, temporal-envelope error, contrastive similarity across benign augmentations, and downstream classification accuracy. Avoid optimizing reconstruction alone: a representation can reconstruct audio yet discard perceptually important information or fail under unfamiliar conditions.

### Phase B: Incremental library construction

For each recording or segment:

1. Extract features and produce an embedding and event representation.
2. Compare the embedding with existing library prototypes.
3. Attach the sample to a matching cluster or propose a new prototype if sufficiently novel.
4. Store source metadata, model version, similarity, and uncertainty.
5. Periodically retrain on a mixture of new and replayed samples.
6. Promote a model only if it passes held-out regression and generalization tests.

This is **controlled continual learning**, not unrestricted recursive self-training. The library should not be treated as a set of proven neural stimulation recipes.

### Phase C: Future neural compatibility (research only)

A later research program might investigate whether a target-specific mapping from simulated events to measured neural or perceptual outcomes is learnable. This requires appropriate ethics, clinical collaborators, validated recording/stimulation hardware, and safety oversight. Different stimulation targets (cortex, thalamus, midbrain) cannot be assumed to share one interpretable code.

## Minimal data model

**Recording:** `recording_id`, source path/hash, duration, sample rate, channels, consent/license metadata, split.

**Segment:** `segment_id`, `recording_id`, start/end times, acoustic features, optional labels.

**Representation:** `segment_id`, `encoder_version`, embedding vector, event raster reference, uncertainty.

**Event:** `time_bin`, `virtual_channel`, `event` (0/1), optional normalized simulated magnitude.

**Prototype:** `prototype_id`, centroid embedding, member IDs, acoustic tags, support count, version.

**Evaluation:** model/dataset versions, reconstruction metrics, robustness tests, downstream scores, novelty/drift reports.

## Suggested mathematical formulation

Let `x` be a sound waveform and `A(x)` its acoustic feature sequence. A parameterized encoder `E_theta` generates a latent representation `z`, and a simulator `Q_phi` produces an abstract event raster `P`:

```text
z = E_theta(A(x))
P = Q_phi(z)                # time bins x virtual channels
A_hat = D_psi(P)            # reconstructed acoustic features
```

An initial training objective can combine:

```text
L = lambda_rec * L_reconstruction
  + lambda_temp * L_temporal_structure
  + lambda_task * L_auxiliary_task
  + lambda_sparse * L_event_sparsity
  + lambda_robust * L_robustness
```

All terms and weights are research choices to be tuned empirically. This objective measures **information preservation and software behavior**, not whether the brain hears the intended sound.

## MVP: Version 0.1

**Input:** User-selected WAV recordings, with a small, licensed public audio dataset for evaluation.

**Output:** (a) waveform and spectrogram; (b) simulated multichannel event raster; (c) reconstructed spectrogram or features; (d) library search results; (e) evaluation report.

**Baseline implementation:** Python; NumPy/SciPy; librosa or torchaudio; PyTorch for later trainable models; SQLite for metadata; NumPy arrays or Parquet for features/events; Streamlit or a lightweight web UI for exploration; pytest for tests.

**Initial algorithm:** Log-mel filterbank -> normalization -> deterministic threshold/rate-like event mapping -> simulated event raster -> approximate feature reconstruction. This establishes a measurable baseline before introducing a learned encoder.

**Suggested repository layout:**

```text
aaie/
  README.md
  LICENSE
  pyproject.toml
  configs/
  data/README.md
  src/aaie/
    audio.py
    features.py
    encoder.py
    events.py
    decoder.py
    library.py
    evaluation.py
  app/
  tests/
  notebooks/
  docs/
    scientific_assumptions.md
    safety_and_limitations.md
    roadmap.md
```

## Evaluation and acceptance criteria

- **Reproducibility:** Same input/config/model seed yields reproducible simulated outputs.
- **Information retention:** Compare original and reconstructed spectral envelopes, modulation structure, and relevant acoustic features.
- **Generalization:** Hold out speakers, phonemes/words, sound classes, noise conditions, and recording environments.
- **Robustness:** Test noise, reverberation, level changes, sampling-rate changes, and unseen sounds.
- **Event efficiency:** Quantify virtual-channel count, event density, latency, and information retained per event.
- **Library quality:** Measure retrieval precision, clustering stability, novelty detection, and duplicate handling.
- **Continual learning:** Verify new learning does not degrade previous held-out performance; track catastrophic forgetting.
- **Negative controls:** Compare learned methods with simple deterministic filterbank encoders and randomized event assignments.

Do not claim neural interpretability, restoration of natural hearing, or clinical benefit based on these software metrics.

## Roadmap

**Milestone 1 — Baseline:** Audio loader, spectrogram, deterministic event encoder, event-raster visualization, tests.

**Milestone 2 — Reconstruction:** Decode event rasters to acoustic features and establish baseline evaluation metrics.

**Milestone 3 — Learned encoder:** Train a constrained neural encoder and compare with deterministic baselines on held-out sounds.

**Milestone 4 — Adaptive library:** Embedding search, prototype clustering, novelty detection, versioned continual learning.

**Milestone 5 — Robustness:** Evaluate speech, music, noise, spatial cues, generalization, and ablations.

**Milestone 6 — Translational research plan:** Review target-specific neuroscience, feasibility, neural-feedback requirements, and ethical/safety constraints with qualified collaborators.

## Scientific limitations and open questions

1. **No universal cortical code is established.** Neural representations are distributed, context-dependent, and vary across individuals.
2. **Acoustic coding is not perceptual coding.** A highly accurate artificial representation may not be intelligible to a stimulated cortex.
3. **Electrical stimulation is not natural synaptic input.** Current spread, electrode placement, tissue response, and network dynamics affect recruited populations.
4. **Cortical plasticity is not unlimited.** Co-adaptation might help, but learning time, perceptual quality, and stability are unknown.
5. **Target selection is unresolved.** Cortex is not automatically preferable to thalamic, midbrain, or peripheral targets.
6. **A self-improving library needs grounded objectives.** Self-consistency alone cannot establish that a code corresponds to a useful percept.
7. **No direct hardware control in the MVP.** Abstract event rasters must not be interpreted as patient-specific stimulation parameters.

## Peer-reviewed scientific foundations

The references below support **specific background claims**, not clinical efficacy of AAIE. Bibliographic details and links should be independently checked before formal publication.

| Research question | Peer-reviewed source | What it supports / does not establish |
|---|---|---|
| Can electrical sound coding convey useful auditory information? | Wilson BS, Dorman MF. *Cochlear implants: a remarkable past and a brilliant future.* Hearing Research (2008). [DOI: 10.1016/j.heares.2008.06.005](https://doi.org/10.1016/j.heares.2008.06.005) | Demonstrates the foundation of cochlear-implant coding; **does not** validate direct cortical encoding. |
| Can hearing loss alter cortical tonotopy? | Dietrich V et al. *Cortical reorganization in patients with high frequency cochlear hearing loss.* Hearing Research (2001). [DOI: 10.1016/S0378-5955(01)00282-9](https://doi.org/10.1016/S0378-5955(01)00282-9) | Evidence of auditory cortical reorganization in some hearing-loss contexts; not universal or necessarily irreversible. |
| How plastic are cortical frequency maps? | Pienkowski M, Eggermont JJ. *Cortical tonotopic map plasticity and behavior.* Neuroscience & Biobehavioral Reviews (2011). [DOI: 10.1016/j.neubiorev.2011.02.002](https://doi.org/10.1016/j.neubiorev.2011.02.002) | Reviews cortical plasticity and behavioral implications; does not identify a stimulation code. |
| Does long-term deafness always eliminate spiral ganglion neurons? | *The effect of organ of Corti loss on ganglion cell survival in humans.* (2006). [PubMed: 16885783](https://pubmed.ncbi.nlm.nih.gov/16885783/) | Human histopathology highlights variability; avoid assuming duration alone predicts neuronal survival. |
| Can stimulation of human auditory cortex evoke percepts? | *Neural response properties predict perceived contents and locations elicited by intracranial electrical stimulation of human auditory cortex.* (2024). [PubMed: 38185991](https://pubmed.ncbi.nlm.nih.gov/38185991/) | Direct human evidence of elicited auditory experiences; **not** restoration of natural continuous hearing. |
| Can cortical stimulation disrupt as well as evoke hearing? | *Hearing suppression induced by electrical stimulation of human auditory cortex.* (2006). [PubMed: 16979144](https://pubmed.ncbi.nlm.nih.gov/16979144/) | Stimulation effects depend on site and circuitry; reinforces target-selection challenges. |
| Are central targets other than cortex worth investigating? | *The first successful case of hearing produced by electrical stimulation of the human midbrain.* (2007). [PubMed: 17195744](https://pubmed.ncbi.nlm.nih.gov/17195744/) | Supports exploration of central auditory prostheses; does not establish superiority to other targets. |
| Why explore feedback-driven adaptation? | Zrenner C et al. *Closed-loop neuroscience and non-invasive brain stimulation: a tale of two loops.* Frontiers in Cellular Neuroscience (2016). [DOI: 10.3389/fncel.2016.00092](https://doi.org/10.3389/fncel.2016.00092) | General closed-loop stimulation concepts, **not** a demonstration of AAIE's learning algorithm. |

### Evidence interpretation

- **Established:** Acoustic signals can be transformed into electrical stimulation patterns; cochlear implants can convey useful speech information.
- **Supported with qualifications:** Hearing loss may cause cortical reorganization, and direct stimulation of auditory cortex can elicit auditory percepts.
- **Proposed and unvalidated:** A recursively learned, non-biological pulse code could become interpretable as natural hearing through cortical stimulation or co-adaptation.
- **Important distinction:** An impulse *response* in signal-processing terminology is the output of a system to a unit impulse. AAIE instead generates an **event train / simulated electrical pulse pattern** from acoustic input; these should not be conflated.

### Textbook background

- Brian C. J. Moore, *An Introduction to the Psychology of Hearing* — psychoacoustic coding and perception.
- James O. Pickles, *An Introduction to the Physiology of Hearing* — peripheral and central auditory physiology.

## Proposed research contribution

The project does **not** claim to discover the brain's natural auditory code. Its distinctive contribution would be a reproducible testbed for learning **artificial, compressed, adaptive acoustic-to-event representations**, then systematically separating acoustic information preservation from future neural interpretability.

## Immediate next step

Implement Milestone 1 as an installable Python package with a CLI that takes a WAV file and writes a spectrogram image, simulated event raster, and machine-readable event array. Include a toy audio fixture, unit tests, and reproducible configuration. This is the first meaningful software deliverable.

---

**Project status:** Concept specification only. **Clinical status:** None. **License:** To be selected. **Author/contributors:** To be filled by repository owner.
## Founder and Research Lead

**Ryan Lee, [Doctor of Audiology, MBA**

Audiologist | Independent Researcher
Australia

### Research interests

- Auditory neuroscience
- Computational audiology
- Artificial intelligence
- Adaptive neural encoding
- Auditory neuroprosthetics
- Brain–computer interfaces

### Research independence

AAIE is an independent research initiative.
The views expressed and research conducted within this
project are personal and do not represent any affiliated
institution or employer.

### Collaborative research

Interdisciplinary collaboration, scientific criticism
and experimental proposals are welcome.

Interested researchers and developers are encouraged
to initiate a discussion through GitHub Issues.
