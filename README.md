# Mobile Robot Localization

A ROS-based implementation of a **Particle Filter (Monte Carlo Localization)** for simulated mobile robot localization on a known 2D map.

Developed as part of USC CSCI 545: Introduction to Robotics.

---

## Background

A robot navigating a known environment still faces a fundamental challenge: it does not know exactly where it is. Wheel odometry drifts, and sensor readings are noisy. **Monte Carlo Localization** (particle filter) addresses this by maintaining a probability distribution over possible robot poses, represented as a set of weighted hypotheses (particles).

At each timestep, a **motion model** propagates each particle forward according to the robot's commanded velocity, and a **sensor model** re-weights particles based on how well the simulated LIDAR scan matches the known map at each hypothesized pose. Particles are resampled proportional to their weight, converging toward the most likely location.

This project operates entirely in simulation using the course-provided ROS environment. The implementation progresses across three extra-credit variants, each building on the base approach with refinements to resampling strategies and costmap configurations.

## Structure

```
extra-credit-1/    Particle filter variant 1
extra-credit-2/    Particle filter variant 2
extra-credit-3/    Particle filter variant 3
docs/              Lab PDF and lab report
```

Each variant contains a `catkin_ws/` directory. Build and run from within it.

## Usage

Requires a Linux ROS environment (tested with ROS Noetic) or the course-provided Docker container.

```bash
cd extra-credit-1/catkin_ws
catkin_make
source devel/setup.bash
rosrun lab2 <node_script>.py
```

## Reference

Lab specification is in `docs/Lab2.pdf`. Results and analysis are in `docs/report.pdf`.
