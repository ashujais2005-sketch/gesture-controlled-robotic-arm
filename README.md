# Gesture-controlled robotic arm

**[Watch the 21-second demo](https://ashutosh-jaiswal-robotics.roanforum10.chatgpt.site/#arm)** · [Open video directly](https://ashutosh-jaiswal-robotics.roanforum10.chatgpt.site/demo.mp4)

I built a webcam controller for a three-axis arm in Gazebo. My hand sets the target position, and opening or closing my fingers controls the gripper. Watch the laptop screen as I move my hand in the first few seconds.

[![Lab recording of a hand controlling the simulated robotic arm](preview.jpg)](https://ashutosh-jaiswal-robotics.roanforum10.chatgpt.site/#arm)

## From a camera frame to a joint command

1. MediaPipe locates 21 hand landmarks in the webcam image.
2. Python smooths the target coordinates and sends them to ROS 2 over UDP.
3. The inverse kinematics solver calculates the base, shoulder and elbow angles.
4. Gazebo shows how the simulated arm responds to the joint commands.

## What kept the motion stable

A single switch point can make the gripper chatter when fingers hover near it. I used a different threshold for each direction. Between the thresholds, the gripper keeps its last state.

I capped commanded reach at **1.60 m**. That leaves **5 cm** before full extension, where small changes in position can require large joint adjustments.

| Signal or measurement | How I used it |
| --- | --- |
| `/hand_pose` | Hand target sent into the controller |
| `/arm_controller/joint_trajectory` | Joint commands for the three axes |
| 20 Hz | Rate at which I logged both topics for comparison |
| About 133 ms | Estimated delay from the camera to a command |

The recording shows a simulation. Measuring a physical arm’s response would require joint feedback from the hardware.

---

[Ashutosh Jaiswal](https://github.com/ashujais2005-sketch) · [Portfolio](https://ashutosh-jaiswal-robotics.roanforum10.chatgpt.site/)
