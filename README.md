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

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/thesis-chart-dark.png">
  <img src="images/thesis-chart.png" width="100%" alt="About 40 in every 100 pictures that the score called nearly clear still failed (39.9 percent). The best other measure reached an area under the curve of 0.686, where 0.5 is guessing and 1 is perfect.">
</picture>

- **Method:** dark-channel severity (ω = 0.95, 15×15 window), calibrated on 2,000 synthetic-fog images and tested on real fog. No training, no dehazing.
- **Data:** RTTS (RESIDE), 4,245 images after cleaning. Per-image recall from three clear-trained detectors (YOLO-nano, YOLOv8-S, RT-DETR-L) is the difficulty signal.
- **Headline result:** where the score reports "near-clear", **39.9%** of images are still detection failures. The best of 11 appearance cues separates them from truly clear scenes at only **AUC 0.686**.
- **Blind spot:** dark channel, saturation, contrast, entropy, upper-region contrast and the colour attenuation prior all share one blind spot, ordinary grey-daylight fog.

**Takeaway:** trust a high score, never a low one.

Python · PyTorch · Ultralytics (YOLO, RT-DETR) · OpenCV · pandas · scikit-learn · SciPy

[Code and figures](https://github.com/aaaraafaat/perception-difficulty-dve)

---

## Projects

Training, simulation and data tools I led or helped build in my flying career.

### Flight debrief app

2026, in progress. It replays a recorded training flight so an instructor and a student can go through it together.

<table>
  <tr>
    <td width="50%" align="center"><img src="images/debrief-mono.png" width="100%" alt="Debrief screen with a plain grey map. A blue flight path loops under the aircraft, a video window sits on the right and a timeline with flying phases runs along the bottom."></td>
    <td width="50%" align="center"><img src="images/debrief-terrain.png" width="100%" alt="The same demo flight over a satellite terrain view, with the whole path drawn above the ground."></td>
  </tr>
</table>

<sub>Demo data. No real flight or vehicle is shown.</sub>


**My part.** I set the requirements and the screen design, and I test the results. I direct the build with Claude Code. The app shows the flight on a three-dimensional map, scores the manoeuvres against the syllabus and writes a spoken debrief.

**One limit.** It is still being built.

<details><summary>In plain words</summary>

- **Debrief:** The talk after a flight about what went well and what to improve.
- **Recorded flight:** The aircraft's position and movement, saved while it flies.
- **Three-dimensional map:** A map that shows height as well as position.
- **Manoeuvre:** A planned movement of the aircraft, such as a turn.
- **Syllabus:** The list of what a student has to learn, in order.
- **Claude Code:** An AI (artificial intelligence) tool that writes program code from written instructions.

</details>

### Air training picture, design mock

2026, in progress. One screen that shows real aircraft, simulator aircraft and computer-made ones from a training flight together.

<table>
  <tr>
    <td width="50%" align="center"><img src="images/air-picture-1.png" width="100%" alt="Night view of an invented training area in three dimensions, with two groups of aircraft and ground markers and a timeline below."></td>
    <td width="50%" align="center"><img src="images/air-picture-2.png" width="100%" alt="Two aircraft selected, with the distance between them, how fast they close and the working of one angle shown at the side."></td>
  </tr>
</table>

<sub>Demo data. No real flight or vehicle is shown.</sub>


**My part.** I set the requirements and chose the screen design. I directed the build with Claude Code.

**One limit.** It is a clickable design mock with invented names, places and figures. It is not in use.

<details><summary>In plain words</summary>

- **Live, virtual, computer-made:** A real aircraft, a person in a simulator, and an aircraft the computer flies.
- **Design mock:** A clickable picture of a screen, made to settle the design before the working software.
- **Closure:** How fast two aircraft are getting nearer to each other.

</details>

### Ground and vehicle data link

2026, in progress. Software that sends a moving vehicle's position to a ground station, shows whether the link is healthy and puts every unit on one map.

<table>
  <tr>
    <td width="50%" align="center"><img src="images/link-map-day.png" width="100%" alt="Map screen over satellite imagery with simulated air, sea and ground units, each labelled with its trail, and a list of them at the side."></td>
    <td width="50%" align="center"><img src="images/link-map-night.png" width="100%" alt="The same simulated units on the night screen, with the map seen at an angle."></td>
  </tr>
</table>

<sub>Demo data. No real flight or vehicle is shown.</sub>


**My part.** I set the requirements and designed the screens for a desktop and a tablet. I directed the build with Claude Code, then tested it and wrote a test plan that goes step by step from the bench to a vehicle. The ground station answers each report and records every one for replay.

**One limit.** It is a proof of concept. Bench tests have run, and a first ground test over a radio link ran in November. It is not in use.

<details><summary>In plain words</summary>

- **Data link:** A connection that carries data, here between vehicles and a ground station.
- **Ground station:** The computer on the ground that receives the reports.
- **Link health:** Whether reports still arrive in time, judged by the software.
- **Proof of concept:** A first version made to show that an idea can work.
- **Bench test:** A test on a table before the equipment is taken out.

</details>

### Low-cost flight data logger

2026, in progress. A small device that records where it is and how it moves, so the journey can be studied afterwards.


**My part.** I set the requirements, chose the parts, planned the tests and studied the data. It records satellite positioning (GNSS), an inertial sensor and air pressure. A Kalman filter blends the satellite and pressure readings into height and climb rate. The circuit boards and their software were built with technical help and artificial intelligence (AI) assistance. In bench tests at rest, heading drift fell from about 6 degrees a minute to about 0.14.

**One limit.** It is a prototype, tested on the bench and on the road. It is not approved for flight.

<details><summary>In plain words</summary>

- **Data logger:** A device that saves measurements as they happen.
- **GNSS (Global Navigation Satellite System):** Positioning by satellites, as in a phone's map.
- **Inertial sensor:** A part that feels turning and speeding up.
- **Kalman filter:** A method that blends two imperfect readings into one better estimate.
- **Heading drift:** The slow error that makes the device think it is turning when it is still.
- **Prototype:** An early working version made to learn from.

</details>

### PC-based flight training device

2024 to 2025. A flight simulator built around ordinary computers, for practising on the ground.

<table>
  <tr>
    <td width="50%" align="center"><img src="images/pcatd-01.png" width="100%" alt="The cockpit seen from the seat, with a wide outside view and an instrument screen."></td>
    <td width="50%" align="center"><img src="images/pcatd-02.png" width="100%" alt="The training device in use."></td>
  </tr>
</table>


**My part.** I led the project. I studied seating and screen layouts, drew the design and had it approved. I managed buying and the budget and directed the build team. It uses off-the-shelf parts, with Prepar3D and Microsoft Flight Simulator (MSFS), and head and eye tracking. It cost about one hundredth of a full simulator. The work earned a Chief of Air Staff Commendation in 2026.

**One limit.** It is for basic practice and for practising parts of a flight. It does not replace a full simulator.

<details><summary>In plain words</summary>

- **PC-based:** It runs on ordinary personal computers.
- **Off-the-shelf parts:** Parts that anyone can buy ready made.
- **Prepar3D and MSFS:** Commercial programs that draw the world and copy how an aircraft flies.
- **Head and eye tracking:** Sensors that follow where the pilot is looking.
- **Full simulator:** A large and costly simulator that copies the whole aircraft closely.

</details>

### Virtual reality part-task trainer

2018\. A headset-based practice station for learning one part of flying at a time.

<table>
  <tr>
    <td width="50%" align="center"><img src="images/vr-01.png" width="100%" alt="Practice stations in use, with faces covered."></td>
    <td width="50%" align="center"><img src="images/vr-02.png" width="100%" alt="Practice stations with screens and control sticks."></td>
  </tr>
</table>


**My part.** I put forward the idea. Later I advised on the build of a virtual reality training device.

<details><summary>In plain words</summary>

- **Virtual reality (VR):** A computer-made world seen through a headset that follows your head.
- **Part-task trainer:** A trainer for one skill, not the whole flight.

</details>

### Flying schedule and trainee progress app

2023 to 2026. It builds each day's flying plan and shows how far every student has come through the syllabus.

<table>
  <tr>
    <td width="33%" align="center"><img src="images/ops-01.png" width="100%" alt="Screen for building the daily flying plan, with names covered."></td>
    <td width="33%" align="center"><img src="images/ops-02.png" width="100%" alt="Screen showing one student's progress, with names covered."></td>
    <td width="33%" align="center"><img src="images/ops-03.png" width="100%" alt="Calendar of flying days in a course, with names covered."></td>
  </tr>
</table>


**My part.** I designed it and set its scheduling rules. It began as a spreadsheet tracker. I then directed the build of a web app with Claude Code. The app respects the limits for aircraft, instructors and students.

<details><summary>In plain words</summary>

- **Web app:** A program you use inside a web browser.
- **Scheduling rules:** The conditions a plan must meet, such as how often a person may fly in a day.
- **Spreadsheet:** A table of cells that can calculate by itself.

</details>

### Route and navigation chart tool

2020\. A tool that helps prepare route maps for a flight.


**My part.** I was a team member. The tool used the Google Maps API (application programming interface) with our own chart layers.

The chart is not shown here, because it starts from a real airfield.

<details><summary>In plain words</summary>

- **Navigation chart:** A map marked with what a pilot needs to find the way.
- **Chart layers:** Extra sheets of information laid over a map.
- **Google Maps API:** The doorway that lets another program use Google's maps.

</details>

## Tools

`Python` · `PyTorch` · `OpenCV` · `pandas` · `scikit-learn` · `Ultralytics / YOLO` · `Git` · `LaTeX` · `Prepar3D / MSFS` · `Claude Code`

## Contact

I am happy to hear about PhD positions and about work in safe autonomy. Write to [aaaraafaat@outlook.com](mailto:aaaraafaat@outlook.com).

<sub>© 2026 Abu Jehad Arafat. All pictures on this page show my own work. Pictures marked as demo use made-up data, and identifying details are covered in the rest. Views here are my own and do not speak for any organisation.</sub>
