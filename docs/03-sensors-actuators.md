# 03-Sensors & Actuators in Humanoid Robots

## Full Classification of Sensors in Humanoid Robots

Sensors are the robot's perception system, providing crucial information about its internal state and the external environment. Humanoid robots, in particular, require a diverse array of sensors to navigate, balance, interact, and perceive their surroundings safely and effectively.

### Proprioceptive Sensors (Internal State)

These sensors provide information about the robot's own body state.

1.  **Inertial Measurement Unit (IMU):** A critical sensor, typically comprising an **accelerometer** and a **gyroscope**.
    -   **Accelerometer:** Measures linear acceleration along three axes. Used to detect gravity, changes in velocity, and impacts.
    -   **Gyroscope:** Measures angular velocity (rate of rotation) around three axes. Essential for tracking orientation, detecting falls, and maintaining balance.
    -   *Application:* Balance control, attitude estimation, disturbance rejection during locomotion.
2.  **Encoder:** Measures the angular position or velocity of a motor shaft or joint.
    -   *Application:* Precise joint position control, velocity feedback for motor control.
3.  **Force/Torque Sensor:** Measures forces and torques applied at specific points, such as wrists, ankles, or feet.
    -   *Application:* Detecting contact with the environment, controlling interaction forces (e.g., grasping, pushing), maintaining balance (ground reaction forces), haptic feedback.
4.  **Tactile Skin/Sensors:** Distributed pressure sensors across the robot's surface.
    -   *Application:* Detecting physical contact, localizing touch, estimating contact force distribution, safe human-robot interaction.
5.  **Potentiometer:** Measures linear or angular displacement.
    -   *Application:* Simple joint position feedback, less precise than encoders.
6.  **Temperature Sensors:** Monitor motor and electronics temperatures.
    -   *Application:* Overheat protection, performance management.

### Exteroceptive Sensors (External Environment)

These sensors provide information about the robot's external environment.

1.  **Depth Camera:** Captures both color (RGB) and per-pixel depth information.
    -   *Principle:* Can use structured light (e.g., Kinect) or time-of-flight (e.g., Intel RealSense).
    -   *Application:* 3D mapping of the environment, obstacle avoidance, object recognition and pose estimation, gesture recognition, human tracking.
2.  **LiDAR (Light Detection and Ranging):** Uses pulsed laser light to measure distances to objects, creating a 3D point cloud of the environment.
    -   *Principle:* Emits laser pulses and measures the time for the light to return to the sensor.
    -   *Application:* High-fidelity 3D mapping, simultaneous localization and mapping (SLAM), navigation in complex environments, long-range obstacle detection.
3.  **RGB Camera:** Standard camera for capturing visual light images.
    -   *Application:* Object detection, recognition, tracking, facial recognition, visual servoing, general scene understanding, input for advanced computer vision algorithms.
4.  **Microphone Arrays:** Multiple microphones to localize sound sources.
    -   *Application:* Speech recognition, sound source localization, human-robot interaction, environmental awareness.
5.  **Ultrasonic Sensor:** Emits high-frequency sound waves and measures the time it takes for the echo to return.
    -   *Application:* Short-range obstacle detection, simple distance measurement (less precise than depth cameras/LiDAR).

### Table: Comparison of Common Humanoid Sensors

| Sensor Type      | Output Data            | Range       | Advantages                                        | Disadvantages                                     | Common Applications                             |
| :--------------- | :--------------------- | :---------- | :------------------------------------------------ | :------------------------------------------------ | :---------------------------------------------- |
| **IMU**          | Acceleration, Angular Velocity, Orientation | Internal    | Real-time attitude, robust to lighting           | Drift over time (gyro), sensitive to vibration    | Balance, locomotion, stabilization              |
| **Encoder**      | Joint Angle, Velocity  | Internal    | High precision, low latency                      | Measures only joint position, no external info    | Joint control, kinematics                       |
| **Force/Torque** | Force, Torque          | Contact     | Direct interaction force measurement             | Costly, fragile, sensitive to noise               | Grasping, balance, contact detection            |
| **Depth Camera** | RGB + Depth image      | Short-Medium| 3D perception, object recognition, human tracking | Performance degrades in bright sunlight/darkness, limited range | Obstacle avoidance, manipulation, HRI             |
| **LiDAR**        | 3D Point Cloud         | Medium-Long | High accuracy 3D mapping, works in varying light | Expensive, computationally intensive, poor with transparent/reflective surfaces | SLAM, navigation, long-range obstacle detection |
| **RGB Camera**   | Color image            | Variable    | Rich visual data, object recognition             | 2D only (requires processing for depth), sensitive to lighting | Object tracking, face detection, visual servoing|

## Types of Actuators in Humanoid Robots

Actuators are the components responsible for converting control signals into physical motion. The choice of actuator significantly impacts a robot's power, speed, precision, and compliance.

1.  **Electric Motors:** The most common type, offering clean operation, good control, and relatively high efficiency.
    -   **Brushless DC (BLDC) Motors:** Preferred for their high power density, efficiency, and long lifespan. Often coupled with **gearboxes** (e.g., harmonic drives, planetary gears) to increase torque and reduce speed, as motors typically operate at high RPMs.
    -   *Advantages:* Precise control, clean, relatively quiet, energy-efficient.
    -   *Disadvantages:* Lower power density compared to hydraulics for very high force applications, can overheat.
2.  **Hydraulic Actuators:** Used in powerful, dynamic robots like Boston Dynamics' Atlas. They use incompressible fluid under pressure to generate immense forces.
    -   *Advantages:* Very high power-to-weight ratio, rapid response, high force output.
    -   *Disadvantages:* Complex system (pumps, hoses, fluid), heavy, noisy, prone to leaks, less energy-efficient.
3.  **Pneumatic Actuators:** Use compressed air to generate linear or rotational motion.
    -   **Pneumatic Artificial Muscles (PAMs):** Lightweight, compliant, and mimic biological muscles.
    -   *Advantages:* High compliance (inherent safety), lightweight, suitable for delicate interactions.
    -   *Disadvantages:* Difficult to achieve precise force control, require air compressors and tanks, can be spongy.
4.  **Artificial Muscles (Emerging):** Research areas include shape memory alloys (SMAs), electroactive polymers (EAPs), and dielectric elastomer actuators (DEAs). These aim to replicate the compliance and high power-to-weight ratio of biological muscles.
    -   *Advantages:* Lightweight, highly compliant, high strain (EAPs).
    -   *Disadvantages:* Low force output (currently), slow response times, requires high voltages (EAPs), limited lifespan.

## Sensor Fusion (Kalman Filter Overview)

**Sensor fusion** is the process of combining data from multiple sensors to achieve a more accurate, robust, and complete understanding of a robot's state and environment than any single sensor could provide. This is critical for humanoids, where diverse sensor types (e.g., IMU, camera, force sensors) provide complementary but often noisy or incomplete information.

One of the most widely used algorithms for sensor fusion is the **Kalman Filter**.

-   **Kalman Filter:** An optimal estimator that uses a series of measurements observed over time, containing noise and other inaccuracies, and produces estimates of unknown variables (e.g., robot position, velocity, orientation) that tend to be more precise than those based on a single measurement alone. It works by predicting the current state based on a **system model** and then correcting this prediction with actual sensor measurements, weighted by their respective uncertainties.

### Kalman Filter Steps:

1.  **Prediction (Time Update):** Uses the previous state estimate and a system model (e.g., physics of robot motion) to predict the current state and its uncertainty.
2.  **Update (Measurement Update):** Uses the current sensor measurements to correct the predicted state. The correction is weighted by the **Kalman gain**, which balances the uncertainty in the prediction and the measurement.

*Application:* Fusing IMU data (fast, but drifts) with vision data (slower, but accurate for position) to get a stable and accurate pose estimate for the robot.

## Sensor Placement & Calibration

Effective sensor performance heavily relies on strategic placement and accurate calibration.

-   **Placement:**
    -   **IMUs:** Typically placed near the robot's center of mass or at the joints to measure overall body motion and limb orientations.
    -   **Depth/RGB Cameras:** Mounted on the head (for human-like gaze) or torso (for broader environmental view). Multiple cameras can be used for wider fields of view or stereo vision.
    -   **LiDAR:** Often placed on the head or torso for a wide-ranging 3D scan of the environment.
    -   **Force/Torque Sensors:** Integrated into the wrists, ankles, and feet to measure interaction forces.
    -   **Tactile Sensors:** Distributed on hands, arms, and torso for close-range contact detection.
-   **Calibration:** The process of accurately determining the intrinsic (e.g., camera focal length, lens distortion) and extrinsic (e.g., relative position and orientation between sensors, or between a sensor and a robot's base frame) parameters of sensors.
    -   *Importance:* Misaligned or uncalibrated sensors provide incorrect data, leading to erroneous perceptions and control actions.
    -   *Methods:* Often involves displaying known patterns (e.g., checkerboards for cameras), using specialized fixtures, or performing motion sequences for self-calibration.

## Real-World Sensor Architecture Diagram (Conceptual)

```
+-------------------------------------------------+
|                                                 |
|          HUMANOID ROBOT CONTROL SYSTEM          |
|                                                 |
+-------------------------------------------------+
        ^                 ^                 ^
        |                 |                 |
+-------+-------+  +------+-------+  +------+-------+
|  PROPRIOCEPTIVE |  | EXTEROCEPTIVE  |  | ACTUATOR FDBK  |
|     SENSORS     |  |    SENSORS     |  |     (Encoders) |
+-----------------+  +----------------+  +--------------+
| - IMUs (Accel/Gyro) |  | - Depth Camera   |  | - Joint Position  |
| - Joint Encoders    |  | - RGB Cameras    |  | - Motor Current   |
| - Force/Torque      |  | - LiDAR          |  | - Motor Temperature|
| - Tactile Sensors   |  | - Microphones    |  +--------------+
+-----------------+  +----------------+
        |                 |
        v                 v
+-------------------------------------------------+
|                                                 |
|               SENSOR FUSION MODULE              |
|          (e.g., Kalman Filter, EKF)             |
|                                                 |
+-------------------------------------------------+
        |
        v
+-------------------------------------------------+
|                                                 |
|        STATE ESTIMATION (Pose, Velocity)        |
|                                                 |
+-------------------------------------------------+
        |
        v
+-------------------------------------------------+
|                                                 |
|             HIGH-LEVEL AI / PLANNING            |
|       (e.g., Navigation, Manipulation, HRI)     |
|                                                 |
+-------------------------------------------------+
        |
        v
+-------------------------------------------------+
|                                                 |
|             LOW-LEVEL CONTROL SYSTEM            |
|           (e.g., Balance, Joint Control)        |
|                                                 |
+-------------------------------------------------+
        |
        v
+-------------------------------------------------+
|                                                 |
|                   ACTUATORS                     |
|        (e.g., BLDC Motors, Hydraulics)          |
|                                                 |
+-------------------------------------------------+
        |
        v
  PHYSICAL MOVEMENT & INTERACTION
```

## Summary

Sensors and actuators are the fundamental interface between a humanoid robot's intelligence and the physical world. Proprioceptive sensors like IMUs, encoders, and force/torque sensors provide critical internal state information, while exteroceptive sensors such as depth cameras, LiDAR, and RGB cameras offer rich data about the external environment. The fusion of this diverse sensor data, often accomplished with algorithms like the Kalman Filter, leads to a more robust and accurate perception of the robot's state and surroundings. Actuators, predominantly electric motors and hydraulics, translate control commands into physical motion, with careful consideration given to compliance and power requirements. Strategic sensor placement and rigorous calibration are essential for optimal performance, ensuring the robot can reliably perceive and interact with its complex environment.

## Key Terms

-   **Sensor**: A device that detects and responds to some type of input from the physical environment.
-   **Actuator**: A component that converts energy into mechanical motion.
-   **Proprioceptive Sensors**: Sensors that provide information about the robot's internal state.
-   **Exteroceptive Sensors**: Sensors that provide information about the robot's external environment.
-   **Inertial Measurement Unit (IMU)**: A device containing an accelerometer and gyroscope to measure orientation, angular rate, and gravitational forces.
-   **Accelerometer**: Measures linear acceleration.
-   **Gyroscope**: Measures angular velocity.
-   **Encoder**: Measures angular or linear position/velocity.
-   **Force/Torque Sensor**: Measures forces and torques at a point.
-   **Tactile Skin**: Distributed pressure sensors on a robot's surface.
-   **Depth Camera**: Captures both color and per-pixel depth information.
-   **LiDAR**: Light Detection and Ranging; uses lasers for 3D mapping and distance measurement.
-   **RGB Camera**: Standard camera for visual light images.
-   **Brushless DC (BLDC) Motor**: Efficient electric motor with high power density.
-   **Gearbox**: Mechanical system to change speed and torque, often used with motors.
-   **Hydraulic Actuator**: Uses pressurized fluid for high force output.
-   **Pneumatic Actuator**: Uses compressed air for motion, often compliant.
-   **Pneumatic Artificial Muscles (PAMs)**: Lightweight, compliant actuators mimicking biological muscles.
-   **Sensor Fusion**: Combining data from multiple sensors for improved accuracy and completeness.
-   **Kalman Filter**: An optimal recursive estimator used for state estimation and sensor fusion.
-   **System Model**: A mathematical description of how a system's state evolves over time.
-   **Kalman Gain**: A weighting factor in the Kalman Filter that balances prediction and measurement uncertainty.
-   **Calibration**: The process of determining and adjusting sensor parameters for accuracy.

## References

1.  Aghili, F. (2020). *Dynamics and control of robotic systems*. CRC Press.
2.  Baisero, L., & Del Prete, A. (2022). Survey on tactile sensing in humanoid robots: From proprioception to interaction. *Robotics and Autonomous Systems*, 156, 104207.
3.  Chatterjee, A., & Gupta, S. K. (2021). A review of sensor technologies for robotic manipulation. *Sensors*, 21(9), 3021.
4.  Censi, A., & Konolige, K. (2020). Current trends in LiDAR-based mapping and localization for mobile robotics. *Robotics and Autonomous Systems*, 124, 103350.
5.  Englsberger, J., Wensing, F., & Ott, C. (2018). The whole-body control framework of the humanoid robot TORO. *Robotics and Autonomous Systems*, 108, 11-23.
6.  Huang, M., Chen, S., & Li, Y. (2023). A comprehensive review of sensing technologies for humanoid robots. *Sensors and Actuators A: Physical*, 350, 113941.
7.  Kroeger, T., & Khatib, O. (2020). Control and design of force-controlled compliant humanoid robots. *IEEE Transactions on Robotics*, 36(2), 522-538.
8.  Laursen, B. R., & Jorgensen, J. S. (2019). Review of modern sensor fusion methods for mobile robots. *Journal of Robotics*, 2019.
9.  Mazumder, S. K. (2022). *Power electronics for electric vehicles*. Springer. (Relevant for BLDC motor control)
10. Sola, J. (2017). *Quaternion kinematics for the error-state Kalman filter*. A tutorial.
11. Takenaka, T., Kanehira, N., & Kim, S. W. (2019). Humanoid robot development: Past, present, and future. *Robotics and Biomimetics*, 6(1), 1-15.
12. Xu, Y., & Li, Z. (2022). Compliant actuators for human-robot interaction: A review. *Robotica*, 40(6), 1157-1175.

---