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

How do you get a visual agent to build a convincing 3D scene when its first render goes wrong?

**Argus** learns the way a 3D artist might. It looks up a fix, tries it in Blender and checks the result. It saves what works as a skill card the agent can use in the next scene. The model weights stay fixed.

<p align="center">
  <a href="https://hb-pencil-zero.github.io/argus-page/#orbit-station"><img src="assets/station.webp" width="49%" alt="Orbit a rotating space station above Earth"></a>
  <a href="https://hb-pencil-zero.github.io/argus-page/#orbit-silk"><img src="assets/silk.webp" width="49%" alt="Orbit a bronze sculpture as red silk lifts away"></a>
</p>
<p align="center">
  <a href="https://hb-pencil-zero.github.io/argus-page/#orbit-station"><strong>Space station</strong></a> &nbsp; · &nbsp;
  <a href="https://hb-pencil-zero.github.io/argus-page/#orbit-silk"><strong>Silk reveal</strong></a> &nbsp; · &nbsp;
  <a href="https://hb-pencil-zero.github.io/argus-page/#explore">All 28 panoramas</a>
</p>

Fly around the rotating station or pause the silk as it slips off a bronze portrait. The [gallery](https://hb-pencil-zero.github.io/argus-page/#gallery) also includes sparkling water pouring over lemon and ice, a flag snapping in a sea wind and a porcelain vase shattering on impact.

## How does Argus get better on its own?

![An agent attempts a task, a teacher identifies a failure, and a proposed fix is tested before it joins the skill library.](assets/method.png)

When a 3D artist gets stuck, they turn to the Blender manual, Q&A sites, tutorials, or even research papers. Argus does the same.

1. **Check** the skill library for ideas that fit the scene.
2. **Build** the scene and render a video.
3. **Review** the video with a teacher, a fresh instance of the same model.
4. **Fix** each issue by looking up a solution or running a small experiment.
5. **Verify** the change by rendering the same scene with and without it. Keep only the skill cards that help.

[Watch three attempts at a kitchen sink](https://hb-pencil-zero.github.io/argus-page/#comparisons). At first the water is barely visible and the stopper lands on the counter. On the second try, the water is visible but the stopper floats like a dinner plate. On the third, it fits the drain. The scene passes one of four checks, then three, then all four. The basin is still too shallow.

## Does Argus help other models?

All nine models scored higher with Argus on both 4DCodeBench and ALE-3D, including DeepSeek, Gemini, Qwen and GLM. These evaluations are separate from the gallery demos. Here’s how GPT-6 Astra performed.

| Evaluation | Metric | Agent alone | With Argus |
| --- | --- | ---: | ---: |
| 4DCodeBench | Mean of five reconstruction metrics | 0.77 | **0.83** |
| ALE-3D | Mean of eight continuous metrics | 0.54 | **0.67** |
| Held-out physics setup, round 4 | Pass rate | 12.7% | **50.3%** |

On the first two benchmarks, agents worked on the scored tasks for ten rounds without seeing benchmark scores. In the physics experiment, the agent built a library on 11 tasks with grading feedback. We tested it on 11 new tasks.

Skills from 4D reconstruction also helped with 3D grounding, 3D question answering and physics video generation. On NewtonGen, GPT-6 Astra produced 20 physically valid videos out of 24 with the library, up from 10 on its own.

[Explore all nine models](https://hb-pencil-zero.github.io/argus-page/#results) · [Download results as CSV](https://hb-pencil-zero.github.io/argus-page/assets/results.csv)

## Citation

```bibtex
@misc{huang2026argus,
  title = {{Argus}: Self-improving Visual Agents from Unreliable Knowledge},
  author = {Huang, Bei and
            Wang, Shaofei and
            Zeng, Gang and
            Pei, Yuru and
            Zha, Hongbin and
            Chen, Yixin and
            Huang, Siyuan},
  year = {2026},
  howpublished = {Preprint},
  url = {https://hb-pencil-zero.github.io/argus-page/Argus.pdf}
}
```

[Download BibTeX](https://hb-pencil-zero.github.io/argus-page/assets/Argus.bib) · [Read the preprint](https://hb-pencil-zero.github.io/argus-page/Argus.pdf)

## Availability

This repository shares the paper, results and interactive demonstrations. The [gh-pages branch](https://github.com/HB-pencil-zero/argus-page/tree/gh-pages) hosts the website. The research implementation remains private.

The space station scenes use adapted Earth and cloud textures from [Solar System Scope](https://www.solarsystemscope.com/textures/) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
