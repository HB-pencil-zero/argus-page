<h1 align="center">Argus</h1>
<p align="center"><strong>Self-improving Visual Agents from Unreliable Knowledge</strong></p>

<p align="center">
  Bei Huang<sup>1,2</sup> · Shaofei Wang<sup>2</sup> · Gang Zeng<sup>1</sup> · Yuru Pei<sup>1</sup><br>
  Hongbin Zha<sup>1,3</sup> · Yixin Chen<sup>2,*†</sup> · Siyuan Huang<sup>2,†</sup>
</p>
<p align="center">
  <sup>1</sup>Peking University &nbsp; <sup>2</sup>BIGAI &nbsp; <sup>3</sup>Anqing Normal University<br>
  <sup>*</sup>Project lead &nbsp; <sup>†</sup>Corresponding authors
</p>

<p align="center">
  <a href="https://hb-pencil-zero.github.io/argus-page/Argus.pdf"><img height="23" src="assets/paper.svg" alt="Paper"></a>
  <a href="https://hb-pencil-zero.github.io/argus-page/"><img height="23" src="assets/project.svg" alt="Project page"></a>
  <a href="https://hb-pencil-zero.github.io/argus-page/#gallery"><img height="23" src="assets/gallery.svg" alt="Interactive gallery"></a>
  <a href="https://hb-pencil-zero.github.io/argus-page/assets/Argus.bib"><img height="23" src="assets/bibtex.svg" alt="BibTeX"></a>
</p>

**Argus** helps visual agents learn from documentation, code and forum posts without updating model weights. It tests proposed fixes in the scene where an agent failed, then saves the skills that work for later tasks.

<p align="center">
  <a href="https://hb-pencil-zero.github.io/argus-page/#orbit-station"><img src="assets/station.webp" width="49%" alt="Orbit a rotating space station above Earth"></a>
  <a href="https://hb-pencil-zero.github.io/argus-page/#orbit-silk"><img src="assets/silk.webp" width="49%" alt="Orbit a bronze sculpture as red silk lifts away"></a>
</p>
<p align="center">
  <a href="https://hb-pencil-zero.github.io/argus-page/#orbit-station"><strong>Space station</strong></a> &nbsp; · &nbsp;
  <a href="https://hb-pencil-zero.github.io/argus-page/#orbit-silk"><strong>Silk reveal</strong></a> &nbsp; · &nbsp;
  <a href="https://hb-pencil-zero.github.io/argus-page/#explore">All 28 panoramas</a>
</p>

Drag around either scene as it plays, or pause to examine a single moment from any angle. The gallery showcases qualitative examples. The benchmark results below come from separate evaluations.

## How Argus works

![An agent attempts a task, a teacher identifies a failure, and a proposed fix is tested before it joins the skill library.](assets/method.png)

Suppose a row of blocks floats four centimeters above a board. A teacher identifies the gap, and the agent searches for a fix. The teacher compares attempts with and without that fix and tests proposed checks on correct and deliberately broken examples. Verified skills enter a library the agent can reuse.

## Results

All nine models improved their mean scores on both 4DCodeBench and ALE-3D. The table shows GPT-6 Astra.

| Evaluation | Metric | Agent alone | With Argus |
| --- | --- | ---: | ---: |
| 4DCodeBench | Mean of five reconstruction metrics | 0.77 | **0.83** |
| ALE-3D | Mean of eight continuous metrics | 0.54 | **0.67** |
| Held-out physics setup | Pass rate | 12.7% | **50.3%** |

On the first two benchmarks, agents worked on the scored tasks for ten rounds without seeing benchmark scores. In the physics experiment, the agent built a library on 11 tasks with grading feedback and was evaluated on 11 held-out tasks.

[Explore all nine models](https://hb-pencil-zero.github.io/argus-page/#results) · [Download results as CSV](https://hb-pencil-zero.github.io/argus-page/assets/results.csv)

## Citation

```bibtex
@misc{huang2026argus,
  title  = {{Argus}: Self-improving Visual Agents from Unreliable Knowledge},
  author = {Huang, Bei and
            Wang, Shaofei and
            Zeng, Gang and
            Pei, Yuru and
            Zha, Hongbin and
            Chen, Yixin and
            Huang, Siyuan},
  year   = {2026},
  note   = {Preprint}
}
```

[Download BibTeX](https://hb-pencil-zero.github.io/argus-page/assets/Argus.bib) · [Read the preprint](https://hb-pencil-zero.github.io/argus-page/Argus.pdf)

## Availability

This repository shares the paper, results and interactive demonstrations. The [gh-pages branch](https://github.com/HB-pencil-zero/argus-page/tree/gh-pages) hosts the website. The research implementation remains private.

The space station scenes use adapted Earth and cloud textures from [Solar System Scope](https://www.solarsystemscope.com/textures/) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
