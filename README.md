<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/profile-header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/profile-header-light.svg">
  <img alt="Aldy Muardi — Electrical engineering, computer vision and machine learning" src="assets/profile-header-light.svg" width="100%">
</picture>

I'm a master's student at **Fırat University**, with an electrical engineering background
from **Universitas Tanjungpura**. I use Python to explore computer vision and machine
learning problems, with a current focus on understanding traffic video.

I like projects where I can follow the whole process: prepare the data, examine the
code, run the application, and explain where the results hold up or fall short.

[LinkedIn](https://www.linkedin.com/in/aldymuardi/)
· [Featured project](https://github.com/aldymuardi/bidirectional-vehicle-counting)
· [Demo & results](https://github.com/aldymuardi/bidirectional-vehicle-counting#key-results)

## Featured project

### Bidirectional Vehicle Counting

An application study of vehicle detection, tracking and IN/OUT counting across
urban daylight, divided-road daylight and night traffic.

<a href="https://github.com/aldymuardi/bidirectional-vehicle-counting">
  <img src="https://raw.githubusercontent.com/aldymuardi/bidirectional-vehicle-counting/cbf70c7f6290d5d729ac7639ee9c6b4d18655a8a/docs/visuals/readme_demo.gif" alt="Recorded vehicle-counting demo across three traffic scenes, with class-colored boxes, IN/OUT gates and saved counters" width="100%">
</a>

<sub>Recorded application preview. The animation shows saved results; playback speed is separate from inference performance. [Media credits](MEDIA_CREDITS.md).</sub>

| Vision pipeline | Evaluation | Reproducibility |
| :--- | :--- | :--- |
| Ultralytics YOLO26 + ByteTrack | Three traffic clips · 24 TEST runs | Saved-track replay · CPU checks |

The detector and tracker come from **Ultralytics**. My project layer adds finite
counting gates, saved-track replay, evaluation and an offline video interface.
The repository also examines an optional instance-segmentation variant and documents
counting errors, timing boundaries and limitations.

[**Explore the project →**](https://github.com/aldymuardi/bidirectional-vehicle-counting)
· [Visual gallery](https://github.com/aldymuardi/bidirectional-vehicle-counting/blob/main/docs/visual_gallery.md)
· [Code walkthrough](https://github.com/aldymuardi/bidirectional-vehicle-counting/blob/main/docs/code_walkthrough.md)
· [Release](https://github.com/aldymuardi/bidirectional-vehicle-counting/releases/tag/v1.0.0rc1)

## Areas I'm exploring

| Computer vision | Applied machine learning | Engineering practice |
| :--- | :--- | :--- |
| Object detection, tracking and traffic-scene analysis | Data preparation, model evaluation and error analysis | Reproducible experiments and clear technical documentation |

## Background

- **Graduate study — Fırat University:** Electrical and Electronics Engineering Technologies.
- **Undergraduate study — Universitas Tanjungpura:** Electrical Engineering, 2019–2024.
- **Electric Car Team, Universitas Tanjungpura, 2021–2023:** electrical, control and instrumentation work.
- **Earlier research:** Indonesian sign-language translation with machine learning, presented at the Indonesia Research and Innovation Fair in 2024.

## Tools used in recent work

<p>
  <img alt="Python" src="assets/tools/python.svg" height="32">
  <img alt="OpenCV" src="assets/tools/opencv.svg" height="32">
  <img alt="PyTorch" src="assets/tools/pytorch.svg" height="32">
  <img alt="Ultralytics" src="assets/tools/ultralytics.svg" height="32">
  <img alt="NumPy" src="assets/tools/numpy.svg" height="32">
  <img alt="Pandas" src="assets/tools/pandas.svg" height="32">
  <img alt="Matplotlib" src="assets/tools/matplotlib.svg" height="32">
  <img alt="GitHub Actions" src="assets/tools/github-actions.svg" height="32">
</p>

---

You can find more about my education and previous activities on
[LinkedIn](https://www.linkedin.com/in/aldymuardi/).
