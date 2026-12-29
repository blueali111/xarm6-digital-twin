# xArm6 Digital Twin & Vision Perception

A ROS 2 / MoveIt 2 web digital twin for the xArm6, with an RGB-D vision and robot-communication practice on Orbbec Astra Pro Plus and Diana7.

**Scope:** simulation prototype for xArm6; Diana7 is read-only. Hand-eye calibration and PBVS are future work.

## What it does

- Streams xArm6 joint, gripper, planning-scene, and trajectory state to a browser.
- Provides 6-joint control, gripper control, obstacle synchronization, planning/execution visualization, and automatic avoidance demos.
- Calibrates the Astra Pro Plus camera and estimates ArUco 6D poses.
- Reads Diana7 joint and TCP state through a read-only DianaApi link.

## My contribution

### Frontend and system integration
- Built the browser view with **Three.js + urdf-loader**; loaded xArm6 URDF/STL.
- Connected **FastAPI + WebSocket** telemetry to ROS 2 / MoveIt 2 state.
- Implemented joint sliders, gripper state, obstacle sync, planned/executed trajectories, and avoidance demos.
- Debugged cross-layer issues: joint ordering, obstacle pose origin, target state vs actual state, and WebSocket state handling.

### Vision and robot communication
- Set up Astra Pro Plus RGB-D input through OpenNI 2.
- Ran chessboard intrinsics calibration with OpenCV.
- Implemented ArUco 6D pose estimation (DICT_6X6_250, ID 23).
- Set up Diana7 read-only communication (network, bridge, dynamic library) and read joint/TCP state.

## Results

| Item | Result |
|---|---|
| xArm6 digital twin | Joint/gripper/obstacle/trajectory synchronization verified |
| Camera calibration | 12 images -> RMS 1.0468 px; 8 selected -> RMS 0.8808 px |
| Intrinsic stability | fx varied from 454 to 689 px; prototype use only |
| ArUco 6D | Stable ID 23 pose at about 0.44 m |
| Diana7 | init/link/joint/TCP reads work; -10002 load warning recorded |

## Stack

`ROS 2 Humble` `MoveIt 2` `FastAPI` `WebSocket` `Three.js / urdf-loader` `OpenCV` `OpenNI 2` `Ubuntu 22.04` `VMware`

## Boundary

The xArm6 side uses the ROS 2 simulation stack; it is not connected to a physical xArm controller. Diana7 is read-only: no releaseBrake, changeControlMode, or motion commands are sent. The camera result is a prototype calibration and is not used as a high-precision grasp/servo measurement.
