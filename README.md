# Daifeng Li · 李岱峰

I’m a robotics R&D engineer at **Galaxea** in Shenzhen. I build systems that let people guide robot arms, feel what the grippers touch, and record demonstrations for robot learning.

[Portfolio](https://undefinedefity.github.io/en/) · [中文作品集](https://undefinedefity.github.io/) · [Experience](https://undefinedefity.github.io/en/about/)

## At Galaxea

- **[A1Z-T](https://github.com/userguide-galaxea/a1z-t)** — I built the teleoperation software, from joint calibration and automatic homing to gripper force feedback. Each arm runs its own control loop at around 200 Hz.
- **[LEMO](https://github.com/userguide-galaxea/galaxea_lemo)** — I integrated A1Z-T with this dual-arm platform and helped cut median tracking delay from 55 ms to 15 ms in fine-motion tests. I also built a [three-camera model for ROS 2](https://github.com/userguide-galaxea/robot_descriptions/commit/0d9bf39237d8926f36c4271773011bb2428ff1fa).

## Personal project · Beni Dance

What if a robot could tell you how well you kept the beat? In my rhythm game, Beni hangs its head when you miss and breaks into a solo after four Perfect hits. You can play on a phone or keyboard with a real robot or a Three.js simulation.

[![Beni beside the browser simulation — watch the demo](https://raw.githubusercontent.com/Undefinedefity/beni-dance/main/docs/images/hero-real-beni.jpg)](https://www.bilibili.com/video/BV1WeCezFECV/)

[Watch the demo](https://www.bilibili.com/video/BV1WeCezFECV/) · [Source and setup](https://github.com/Undefinedefity/beni-dance) · [How the game controls Beni](https://github.com/Undefinedefity/beni-dance/blob/main/docs/ARCHITECTURE.md)

## Research · SUSTech CLEAR Lab

I studied legged robotics and robot learning at SUSTech. My first-author *IEEE Access* paper, **[MDP3](https://doi.org/10.1109/ACCESS.2026.3693095)**, combines RGB images, 3D point clouds, and the robot’s own joint state to learn manipulation tasks. [Results across 14 simulated tasks](https://undefinedefity.github.io/en/projects/mdp3/)
