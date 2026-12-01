# Abu Jehad Arafat

Dhaka, Bangladesh · [aaaraafaat@outlook.com](mailto:aaaraafaat@outlook.com) · [Website](https://aaaraafaat.github.io) · [LinkedIn](https://linkedin.com/in/aaaraafaat) · [CV (PDF)](cv/Arafat_CV_Academic_2026.pdf)

I am a flying instructor and former fighter pilot with a Master of Science (MSc) in Data Science and Machine Learning.
As an instructor I taught students when to trust the autopilot and when to take control back.
I now study the same question for machine vision.
I am looking for a PhD position starting in autumn 2027.

---

## MSc thesis

### Perception-Difficulty Estimation in Degraded Visual Environments
**Paper**: Dark-Channel Fog Severity as a Safety Signal: Failure Modes and Limits on Real Fog

*MSc · State University of Bangladesh · Degree awarded September 2026 · Paper under review at IEEE Transactions on Intelligent Vehicles.*

Can a free, training-free physics score tell a camera-based vehicle when fog is hurting its object detector? I tested the dark-channel fog-severity score as a per-image warning of detection difficulty. Then I mapped where and why it fails on real fog.

- **Method:** dark-channel severity (ω = 0.95, 15×15 window), calibrated on 2,000 synthetic-fog images and tested on real fog. No training, no dehazing.
- **Data:** RTTS (RESIDE), 4,245 images after cleaning. Per-image recall from three clear-trained detectors (YOLO-nano, YOLOv8-S, RT-DETR-L) is the difficulty signal.
- **Headline result:** where the score reports "near-clear", **39.9%** of images are still detection failures. The best of 11 appearance cues separates them from truly clear scenes at only **AUC 0.686**.
- **Where the cues fail:** dark channel, saturation, contrast, entropy, upper-region contrast and the colour attenuation prior all share one blind spot, ordinary grey-daylight fog.

**Takeaway:** trust a high score, never a low one.

Python · PyTorch · Ultralytics (YOLO, RT-DETR) · OpenCV · pandas · scikit-learn · SciPy

[Code and figures](https://github.com/aaaraafaat/perception-difficulty-dve)

---

## Projects

Training and simulation tools I led or helped build in my flying career.

### PC-based flight-training device

<table>
  <tr>
    <td width="30%" align="center"><img src="images/pcatd-01.png" width="100%" alt="Training device, exterior view"></td>
    <td width="50%" align="center"><img src="images/pcatd-02.png" width="100%" alt="Training device, cockpit"></td>
  </tr>
</table>

2024 to 2025. Project lead. Off-the-shelf hardware with Prepar3D and MSFS, for basic and part-task flying practice. It cost about one hundredth of a full simulator.

### VR part-task trainer

<table>
  <tr>
    <td width="50%" align="center"><img src="images/vr-01.png" width="100%" alt="VR trainer rig"></td>
    <td width="50%" align="center"><img src="images/vr-02.png" width="100%" alt="VR trainer in use"></td>
  </tr>
</table>

2018. I delivered the concept for a VR part-task trainer. Later I consulted on the build of a VR-based training device.

### Flying schedule and trainee progress

<table>
  <tr>
    <td width="33%" align="center"><img src="images/ops-01.png" width="100%" alt="Screen for building the daily flying plan, names covered"></td>
    <td width="33%" align="center"><img src="images/ops-02.png" width="100%" alt="One student's progress, names covered"></td>
    <td width="33%" align="center"><img src="images/ops-03.png" width="100%" alt="Calendar of flying days, names covered"></td>
  </tr>
</table>

2023 to 2026. It began as a spreadsheet tracker. Now it is a web app that builds the daily flying schedule by its own rules, against aircraft, instructor and trainee limits. It tracks each trainee through the syllabus. I set the rules and directed the build with AI-assisted coding (Claude Code).

### Route and navigation chart tool

2020. Google Maps API with layered custom charts, for preparing route and navigation charts. I was a team member. The chart is not shown here, because it starts from a real airfield.

### Planning-tool interface prototypes

2026. Web prototypes of a planning tool's screens, used to agree the interface with its users before vendor development. Made-up data only. The screens are not shown here, because the tool is official work.

### In progress

A flight-debrief app that replays training flights in 3D and scores maneuvers against the syllabus. A proof-of-concept data link that sends a moving vehicle's position to a ground station and checks the link. I set the requirements and the screen design for both and direct the build with AI-assisted coding (Claude Code). Both are private for now.

## Tools

`Python` · `PyTorch` · `OpenCV` · `pandas` · `scikit-learn` · `Ultralytics / YOLO` · `Git` · `LaTeX` · `Prepar3D / MSFS` · `Claude Code`

<sub>All images and screenshots on this page are of my own work. Some use synthetic or illustrative data, and identifying details are covered. Nothing here represents the position of any other organisation.</sub>
