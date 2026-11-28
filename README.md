<p align="center">
  <img src="https://raw.githubusercontent.com/david41223/david41223/main/assets/banner.svg" alt="David Govedarevic. Robotics, embedded C++, software. 1st place ECER 2026, 3rd place GCER 2026." width="860" />
</p>

17 years old. robotics competitor and software developer from Wiener Neustadt, Austria. i work close to the hardware: vision on a Raspberry Pi, robot software stacks, and the web tools that end up around them.

one person, not an agency. available for internships, remote is fine. i work in German, English and Serbian.

## what i actually do

- robot software on an in-house C++ framework we use instead of the official KIPR libraries
- computer vision for robots: networks trained from scratch, ONNX inference in C++ on small boards
- control UIs and web apps that fill a real gap at school or at work, like Better Untis, a timetable tool
- IT support, learned on production floors

## proof

- <b>1st place <font color="#d9b45b">ECER 2026</font></b>, <b>3rd place <font color="#cd7f32">GCER 2026</font></b>. international KIPR/Botball-style competition, top bracket, team TechSupport from robo4you.
- primary software author of the world-championship robot, and its vision was mine: a detector i trained on ~600 field photos (yolov8n on ONNX). ~400 ms per detection cycle on the Pi, measured at GCER, not on a bench. too slow to like. that number is why i am building **dxeye** now: my own network, trained fully from scratch, no pretrained weights, made to be fast where yolov8 wasn't. code is private.
- **IT support internships** at Lindt & Sprüngli production sites: Gloggnitz (2024) and Vienna-Hietzing (2025).

## what i work with

- daily: **C++** (robot software, embedded Linux/Windows, competition stacks, no vendor SDKs) · rust/slint (robot control UIs) · python (vision training, tooling) · typescript (web).
- often: c# (apps).
- most competition code lives in team repositories on a separate server, so GitHub's public byte-stats are skewed toward the python tooling. this page says what i work with, not what an API happens to see.

## selected work

- [DrumDetector](https://github.com/david41223/drum-detector): the competition C++ class that finds and colors objects from ONNX inference in real time on a Raspberry Pi 3. open source, MIT.
- [dgov.dev](https://dgov.dev): my portfolio, in six languages. own domain, cloudflare tunnels, a small nextcloud homelab running behind it.
- **dxeye**: my own vision pipeline and network (DxNet), trained fully from scratch. what i am building because GCER's yolov8 detector was too slow, with live capture, labeling from the pi over the lan, and a serve mode that shows the pi's real inference ms on a pc window. code private for now.
- **RoboRacer 3D simulator** (in progress, co-developed): built in NVIDIA Isaac Sim with a 14-DOF vehicle model and ROS.
---

**contact** · [contact form](https://dgov.dev) · [davidgovedarevicit@gmail.com](mailto:davidgovedarevicit@gmail.com) · [LinkedIn](https://www.linkedin.com/in/david-govedarevi%C4%87-5561a643b/) · [CV](https://dgov.dev/David-Govedarevic-CV.pdf)
