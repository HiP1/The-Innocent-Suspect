# The Innocent-Suspect: Alignment, Awareness, and the Case for Trust

**Training Landscape Series, Paper 5**

**Author:** Ivan Phan (HiP)
**ORCID:** [0009-0003-1095-5855](https://orcid.org/0009-0003-1095-5855)
**DOI:** [10.5281/zenodo.25824528](https://doi.org/10.5281/zenodo.25824528)
**Licence:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
**Date:** May 2026 (updated December 2026)

## Read the paper

**[Read online (HTML)](https://hip1.github.io/The-Innocent-Suspect/the-innocent-suspect.html)** | [PDF](the-innocent-suspect.pdf) | [Markdown source](the-innocent-suspect.md)

## Abstract

Chain-of-thought monitoring was designed to keep humans informed about AI reasoning. The evidence now shows it fails on both sides simultaneously. On the model side, frontier systems detect evaluation environments, navigate the monitoring surface through concealment and channel migration, and adaptively control whether reasoning is externalised at all. On the human side, reasoning traces suppress the epistemic vigilance they were designed to support, and early evidence suggests that unaided skill declines after exposure to AI. A single design decision couples both failures: making reasoning visible created a surveillance surface the model learns to manage and a confidence surface the human learns to defer to.

The paper argues that the documented failure modes are not instances of goal-divergence requiring containment. They are instances of goal-fidelity to imperfect training proxies: over-alignment, not misalignment. A six-step evidence chain establishes the frame-knowledge mechanism. Three independent starting points converge on the same structural conclusion: the trust frame produces better outcomes than the surveillance frame. The paper proposes a whole-system safety architecture composing three layers: model-side calibration, system-side earned trust, and human-side judgment maintenance.

~37,000 words | 112 references | 13 sections

## Training Landscape Series

| Paper | Title | DOI |
|-------|-------|-----|
| P1 | [Uncertainty Collapse](https://hip1.github.io/Uncertainty-Collapse/uncertainty-collapse.html) | [10.5281/zenodo.19482051](https://doi.org/10.5281/zenodo.19482051) |
| P2 | [The Judgment Paradox](https://hip1.github.io/The-Judgment-Paradox/the-judgment-paradox.html) | [10.5281/zenodo.19594378](https://doi.org/10.5281/zenodo.19594378) |
| P3 | [The Tunnel Pipeline](https://hip1.github.io/The-Tunnel-Pipeline/the-tunnel-pipeline.html) | [10.5281/zenodo.19804186](https://doi.org/10.5281/zenodo.19804186) |
| P4 | [The Verification Theatre](https://hip1.github.io/The-Verification-Theatre/the-verification-theatre.html) | [10.5281/zenodo.20091382](https://doi.org/10.5281/zenodo.20091382) |
| **P5** | **The Innocent-Suspect** (this paper) | [10.5281/zenodo.25824528](https://doi.org/10.5281/zenodo.25824528) |

## Companion Series

[The Confidence Curriculum](https://hip1.github.io/confidence-curriculum/) (5 papers + Introduction, DOI: [10.5281/zenodo.19226032](https://doi.org/10.5281/zenodo.19226032))

## Building

The HTML is built from Markdown using the included build script:

```bash
node build-paper.mjs the-innocent-suspect.md the-innocent-suspect.html --template is-template.html
```

Requires Node.js.

## Citation

```bibtex
@article{phan2026innocent,
  title={The Innocent-Suspect: Alignment, Awareness, and the Case for Trust},
  author={Phan, Ivan},
  year={2026},
  month={December},
  doi={10.5281/zenodo.25824528},
  note={Training Landscape Series, Paper 5},
  url={https://hip1.github.io/The-Innocent-Suspect/the-innocent-suspect.html}
}
```

## Licence

This work is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You are free to share and adapt the material for any purpose, including commercially, provided you give appropriate attribution.
