# Jinzhen Du

**Mechanical Engineering Master's Student | Robotics · Computer Vision · 3D Perception**

The University of Tokyo (UTokyo) · Yamakawa Laboratory · Tokyo, Japan  
Expected graduation: September 2028

I am a Mechanical Engineering master's student at the University of Tokyo, exploring the intersection of visual perception and robotic motion. My background in surveying and mapping engineering includes 3D reconstruction, point cloud processing and LiDAR–camera calibration. My current projects focus on robotic manipulation, collision-aware motion planning and GPU-accelerated computer vision.

## Featured Projects

### [Vision-Guided Robotic Arm Control and Obstacle Avoidance](https://github.com/JinzhenDU/vision-guided-robotic-arm)

RGB-D perception-to-motion pipeline for a simulated Franka Panda robot, including 3D target localization, coordinate transformations, inverse kinematics, motion planning and sampled collision validation.

- 10/10 successful optimized end-to-end simulation trials, compared with 5/10 baseline trials.
- 4.98 mm mean Cartesian positioning error estimated from joint feedback and forward kinematics.
- 90 motion planning experiments comparing RRTConnect, RRT* and PRM.
- Latest local multi-obstacle simulation trial: 2.96 mm Cartesian positioning error and zero invalid states across 286 sampled configurations (supporting results and third video not yet published).
- Next development focus: implementing a custom joint-space RRT planner and investigating visual feedback control.

**Tools:** ROS 2 · MoveIt 2 · Gazebo · OMPL · OpenCV · Python

[System architecture](https://github.com/JinzhenDU/vision-guided-robotic-arm/blob/main/figures/00_system_architecture.png) · [Demo 1](https://github.com/JinzhenDU/vision-guided-robotic-arm/blob/main/videos/vision_guided_demo1.mp4) · [Demo 2](https://github.com/JinzhenDU/vision-guided-robotic-arm/blob/main/videos/vision_guided_demo2.mp4)

### [Real-Time Object Detection and Tracking](https://github.com/JinzhenDU/real-time-object-detection-tracking)

GPU-accelerated detection and multi-object tracking with YOLO26n and ByteTrack, including transfer learning on VisDrone and inference performance evaluation.

- 42.61 FPS end-to-end video tracking throughput in the fine-tuned model experiment.
- 3.95× GPU inference speedup over CPU at input size 640 in the tested configuration.
- 20-epoch VisDrone fine-tuning and validation.

**Tools:** PyTorch · YOLO · ByteTrack · OpenCV · CUDA · Python

[Tracking demo](https://github.com/JinzhenDU/real-time-object-detection-tracking/blob/main/demo/tracking_demo.gif)

[![Object detection and tracking demonstration](https://raw.githubusercontent.com/JinzhenDU/real-time-object-detection-tracking/main/demo/tracking_demo.gif)](https://github.com/JinzhenDU/real-time-object-detection-tracking)

### [3D Point Cloud Registration](https://github.com/JinzhenDU/3d-point-cloud-registration)

Rigid registration of synthetic and real-world point clouds using point-to-point ICP, point-to-plane ICP, FPFH and RANSAC.

- 120 synthetic benchmark runs comparing pose errors, noise sensitivity and runtime.
- Ten global registration trials on one real scan pair without a manually supplied initial pose.
- Consistent final fitness of 64.76% and mean processing time of 203.61 ms across those trials.

**Tools:** Open3D · NumPy · Matplotlib · Python

[Alignment example](https://github.com/JinzhenDU/3d-point-cloud-registration/blob/main/results/global_benchmark/seed_42/alignment.png)

The projects are learning-oriented implementations using established libraries and AI-assisted development. Results reflect the documented experimental configurations, rather than general performance guarantees. Each repository includes methodology, experimental results and limitations.

## Technical Background

| Area | Tools and topics |
| --- | --- |
| Programming & development | Python, C++ foundations, Linux, Git |
| Robotics | ROS 2, MoveIt 2, Gazebo, RViz2, motion planning |
| Computer vision & machine learning | OpenCV, PyTorch, YOLO, object detection and tracking |
| 3D perception | Open3D, point cloud registration, LiDAR–camera calibration |

## Education

- **The University of Tokyo** — Master's studies in Mechanical Engineering, 2026–2028 (expected)
- **Northeastern University, China** — Bachelor's studies in Surveying and Mapping Engineering, 2021–2025

During my undergraduate studies, I worked on UAV point cloud analysis for my thesis, developing methods to extract blasting-related boundaries in an open-pit mine. I also participated in projects involving LiDAR–camera mapping and SLAM, and built 3D models and visualizations for a geological digital twin. These experiences strengthened my skills in spatial data processing, programming and research-driven problem solving.

## Research Interests

- High-speed vision and vision-guided robot control
- Robotic manipulation, motion planning and obstacle avoidance
- 3D perception and machine learning for robotics

## Opportunities

**Open to paid research and engineering internships** in robotics, computer vision, AI/ML and autonomous systems. Interested in English-speaking and international teams.

Languages: Chinese (native), English (IELTS 7.0 overall), Japanese (currently learning).
