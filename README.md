### One Smart Robot Guides a Simple One: LiDAR Quadruped Leads a Camera-Only Robot
**Real hardware** · *Master's thesis (2026), FAU Erlangen-Nürnberg, Institute for Factory Automation and Production Systems (FAPS)*

A sensor-rich quadruped guides a sensor-light robot that follows it by vision alone, with no communication
between the robots. Built and tested on real hardware: a physical **Unitree Go2 EDU** leading a physical
**NVIDIA JetBot**. The code stays with the project; this is a summary of my part.

**Leader: Unitree Go2 EDU**
- Designed the sensor mount and the AprilTag marker in Fusion 360 and 3D-printed them; wired a Hesai XT16 LiDAR,
  a RealSense D435i and a Jetson Orin NX, and checked payload and centre of gravity.
- Built the mapping and navigation pipeline in ROS 2: KISS-ICP LiDAR odometry, SLAM Toolbox (mapping and
  localization), Nav2 with NavFn (A*) and Regulated Pure Pursuit, layered costmaps from LiDAR and depth.
- People detection: YOLOv8n on the Jetson GPU turns detections plus depth into 3D obstacles for the costmaps;
  a wait-and-replan node stops the robot when a person blocks its path, waits, then replans.
- Auto-localization: scan-to-map matching sets the start pose by itself and turns the robot when the match is
  ambiguous, so no manual pose setting is needed.
- A bridge from Nav2's velocity commands to the Go2's Sport API.

**Follower: NVIDIA JetBot (one camera, nothing else)**
- Follows the AprilTag on the Go2's back: speed from the tag's size, steering from its position in the image,
  with deadbands, forward-only motion and a stop when the tag is lost.
- Made tag detection reliable through a marker redesign and image preprocessing.

**Integration and testing**
- Networking between the robot, the Jetson and a workstation (WSL2, CycloneDDS, QoS across ROS 2 Foxy and
  Humble); remote access and visualisation (RViz2, Foxglove); Docker.
- Tested the real Go2 and the real JetBot together indoors, from A to B around obstacles, and documented the
  limits: tag loss in sharp turns, no obstacle avoidance on the follower, few test runs.

**Stack:** ROS 2 · Nav2 · SLAM Toolbox · KISS-ICP · YOLOv8 · AprilTag · OpenCV · Jetson Orin NX / Nano · Fusion 360

---

### Go2 Hospital Convoy: a Quadruped Leads an Autonomous Hospital Bed
**Simulation only** · *my own follow-up project after the thesis* · [go2-hospital-convoy](https://github.com/Das2905/go2-hospital-convoy)

The thesis idea taken into a hospital, in simulation: a Go2 walks through a hospital imaging department built from
my CAD model, and an autonomous hospital bed follows its AprilTag. No real robots were used; every result in the
repository is measured in Gazebo and labelled as such.

- Adapted the Go2 navigation stack to 55 m hospital corridors (KISS-ICP and SLAM Toolbox settings, a map within a
  few centimetres of the CAD).
- Added a convoy pacer: the Go2 watches the bed in its own LiDAR and waits for it, so it never leaves a patient's bed
  behind.
- Logged and evaluated convoy runs with people and equipment in the corridors, against Gazebo's true poses.

**Stack:** ROS 2 Jazzy · Gazebo Harmonic · Nav2 · SLAM Toolbox · KISS-ICP · YOLOv8 · AprilTag · RViz
