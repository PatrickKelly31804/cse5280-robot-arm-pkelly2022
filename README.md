# CSE5280 Robot Arm Crowd Interference

This project extends a crowd evacuation simulation by introducing a robotic arm that interferes with evacuation flow. The robot observes particles near exits, detects clusters of escaping individuals, predicts their motion, and moves its end-effector to disrupt evacuation streams.

## Overview

The simulation models particles moving toward exits using cost minimization and social forces. A robot arm is added as a dynamic obstacle that reacts to crowd behavior in real time.

## Key Components

- Particle simulation with obstacle avoidance
- Detection of particles near exits
- Clustering of evacuation streams
- Prediction of cluster motion
- Robot arm inverse kinematics control
- Dynamic interaction between robot and crowd

## Method

1. Particles near exits are identified using a distance threshold
2. These particles are grouped into clusters
3. The largest cluster is selected as the main evacuation stream
4. The future position of the cluster is predicted
5. The robot moves its end-effector toward the predicted position

## Experiments

Several experiments were conducted to evaluate the system:

- Baseline (no robot)
- Robot with clustering (k = 2)
- Robot with different cluster counts
- Robot with different prediction horizons

## Results

The robot successfully interferes with evacuation flow by acting as a dynamic obstacle. It causes particles to slow down, change direction, and form new local clusters.

Increasing the number of clusters makes the robot react to more localized flows. Increasing the prediction horizon results in more aggressive interception behavior.

## Conclusion

This project demonstrates a closed-loop system where perception, prediction, and control interact dynamically. Even a simple prediction model allows the robot to meaningfully disrupt evacuation behavior.

## Video
Submitted separately as required by the assignment.
