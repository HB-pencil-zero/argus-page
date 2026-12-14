# Argus

**Self-improving Visual Agents from Unreliable Knowledge**

Bei Huang, Shaofei Wang, Gang Zeng, Yuru Pei, Hongbin Zha, Yixin Chen<sup>*†</sup>, Siyuan Huang<sup>†</sup>

<sup>*</sup>Project lead &nbsp; <sup>†</sup>Corresponding authors

[Project page](https://hb-pencil-zero.github.io/argus-page/) · [Preprint](https://hb-pencil-zero.github.io/argus-page/Argus.pdf) · [BibTeX](https://hb-pencil-zero.github.io/argus-page/assets/Argus.bib)

[![A rotating space station above Earth](assets/cover.jpg)](https://hb-pencil-zero.github.io/argus-page/#gallery)

How does Argus get better on its own? It reviews the video it rendered, looks up a fix or runs a small experiment, and compares the scene with and without the change. If the fix helps, it becomes a skill card for future scenes.

[Watch the sink improve over three attempts](https://hb-pencil-zero.github.io/argus-page/#comparisons) · [See results across nine models](https://hb-pencil-zero.github.io/argus-page/#results)

This branch hosts the website, paper and interactive demos. The Argus research implementation remains private.

Explore the [space station](https://hb-pencil-zero.github.io/argus-page/#orbit-station) or the [bronze portrait](https://hb-pencil-zero.github.io/argus-page/#orbit-silk) in Orbit. Drag to circle the subject and use the wheel or pinch to zoom. Orbit plays the station’s rotation and all 240 frames of the silk simulation in 3D. Scrub or pause the timeline to inspect a moment from any angle. The camera has a separate auto-orbit control. Film and 360° retain their rendered views.

The orbital scene uses adapted [Solar System Scope](https://www.solarsystemscope.com/textures/) Earth and cloud textures under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The textures were blended, color graded and lit in 3D. Font and viewer library licenses are included in `fonts/` and `vendor/`.
