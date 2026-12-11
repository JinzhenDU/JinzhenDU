# Jinzhen Du | Robotics & Computer Vision

**M1 Mechanical Engineering student · The University of Tokyo · Yamakawa Laboratory**

Tokyo, Japan · Expected graduation: September 2028

I am a master's student exploring how visual perception can guide robotic motion. My background in surveying and mapping engineering includes 3D reconstruction, point cloud processing and LiDAR–camera calibration. I build experimental projects in robotic manipulation, computer vision and 3D perception, with an emphasis on measurable results and reproducibility.

**Open to paid research and engineering internships** in robotics, computer vision, machine learning and autonomous systems, including international and English-speaking teams.

## Featured Projects

### 01 · [Vision-Guided Robotic Arm Control & Obstacle Avoidance](https://github.com/JinzhenDU/vision-guided-robotic-arm)

[<img src="https://raw.githubusercontent.com/JinzhenDU/vision-guided-robotic-arm/main/videos/vision_guided_demo3_cropped.gif" alt="Simulated vision-guided Franka Panda arm avoiding two obstacles" width="720">](https://github.com/JinzhenDU/vision-guided-robotic-arm/blob/main/videos/vision_guided_demo3.mp4)

Simulation-based RGB-D perception and motion control for a 7-DOF Franka Panda arm. The pipeline integrates target localization, coordinate transformation, inverse kinematics, OMPL planning, sampled collision validation and trajectory execution.

| Experimental result | Measurement |
| --- | ---: |
| Optimized end-to-end success | 10/10 (baseline: 5/10) |
| Mean Cartesian positioning error, optimized trials | 4.98 mm |
| Motion planning benchmark | 90/90 successful plans |
| RRTConnect mean planning time | 14.63 ms |
| Two-obstacle demo: positioning error | 6.38 mm |
| Two-obstacle demo: invalid sampled states | 0/166 |

**Stack:** ROS 2 · MoveIt 2 · Gazebo · RViz2 · OMPL · OpenCV · Python

[Repository](https://github.com/JinzhenDU/vision-guided-robotic-arm) · [Demo 1](https://github.com/JinzhenDU/vision-guided-robotic-arm/blob/main/videos/vision_guided_demo1.mp4) · [Demo 2](https://github.com/JinzhenDU/vision-guided-robotic-arm/blob/main/videos/vision_guided_demo2.mp4) · **[Demo 3 — two obstacles](https://github.com/JinzhenDU/vision-guided-robotic-arm/blob/main/videos/vision_guided_demo3.mp4)** · [Demo 3 metrics](https://github.com/JinzhenDU/vision-guided-robotic-arm/blob/main/results/benchmarks/demo3_execution.json)

### 02 · [Real-Time Object Detection & Tracking](https://github.com/JinzhenDU/real-time-object-detection-tracking)

[<img src="https://raw.githubusercontent.com/JinzhenDU/real-time-object-detection-tracking/main/demo/tracking_demo.gif" alt="Recorded vehicle detection and multi-object tracking demonstration" width="720">](https://github.com/JinzhenDU/real-time-object-detection-tracking)

GPU-accelerated YOLO26n and ByteTrack pipeline for detection, multi-object tracking and trajectory visualization. Includes structured outputs, CPU/GPU benchmarking and transfer learning on VisDrone.

| Experimental result | Measurement |
| --- | ---: |
| End-to-end video tracking | 42.61 FPS |
| Peak detection-only throughput | 154.69 FPS |
| GPU inference speedup at 640 input size | 3.95× |
| VisDrone fine-tuning | 20 epochs |

**Stack:** PyTorch · YOLO · ByteTrack · OpenCV · CUDA · Python

[Repository & benchmarks](https://github.com/JinzhenDU/real-time-object-detection-tracking) · [Tracking GIF](https://github.com/JinzhenDU/real-time-object-detection-tracking/blob/main/demo/tracking_demo.gif)

### 03 · [3D Point Cloud Registration](https://github.com/JinzhenDU/3d-point-cloud-registration)

[<img src="https://raw.githubusercontent.com/JinzhenDU/3d-point-cloud-registration/main/results/global_benchmark/seed_42/alignment.png" alt="Real scan alignment before registration, after RANSAC and after ICP refinement" width="720">](https://github.com/JinzhenDU/3d-point-cloud-registration)

Rigid 3D alignment using point-to-point ICP, point-to-plane ICP and FPFH–RANSAC global registration. Evaluates pose errors, noise sensitivity, runtime and repeatability on synthetic clouds and a real scan pair.

| Experimental result | Measurement |
| --- | ---: |
| Synthetic ICP benchmark | 120 runs |
| Global registration repeatability | 10 seeds, one real scan pair |
| Final inlier fitness on that scan pair | 64.76% |
| Mean global registration pipeline time | 203.61 ms |

**Stack:** Open3D · NumPy · Matplotlib · Python

[Repository & methodology](https://github.com/JinzhenDU/3d-point-cloud-registration) · [Real scan alignment](https://github.com/JinzhenDU/3d-point-cloud-registration/blob/main/results/global_benchmark/seed_42/alignment.png)

---

The projects are learning-oriented implementations using established libraries and AI-assisted development. Results are specific to the documented experimental setups. The robotics results are simulation-based, with position estimated from joint feedback and forward kinematics; sampled collision checks are not a continuous safety guarantee. Tracking throughput is hardware-specific, and registration fitness is not ground-truth pose accuracy.

## Technical Background

| Area | Tools and topics |
| --- | --- |
| Robotics | ROS 2, MoveIt 2, Gazebo, RViz2, inverse kinematics, motion planning |
| Computer vision & ML | OpenCV, PyTorch, YOLO, object detection and tracking |
| 3D perception | Open3D, point cloud registration, LiDAR–camera calibration |
| Development | Python, C++ foundations, Linux, Git |

These are tools and topics I have worked with or am currently learning through academic and personal projects.

## Education & Research

**The University of Tokyo, Japan** — Master's studies, Mechanical Engineering (2026–2028 expected)  
Yamakawa Laboratory · Research interests: high-speed vision, vision-guided robotic manipulation, motion planning and obstacle avoidance.

**Northeastern University, China** — Bachelor's studies, Surveying and Mapping Engineering (2021–2025)  
Undergraduate research and project experience: UAV point cloud analysis for open-pit mine boundary extraction, LiDAR–camera mapping, SLAM and geological digital twin visualization.

## Languages

Chinese (native) · English (IELTS 7.0 overall) · Japanese (learning)
