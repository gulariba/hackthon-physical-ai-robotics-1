# 06-Exercises, Assignments & Projects

This chapter provides a comprehensive set of exercises, assignments, and projects designed to reinforce your understanding of Physical AI and Humanoid Robotics. The tasks range in difficulty from multiple-choice questions to full-scale research proposals, encouraging both theoretical comprehension and practical application.

## Multiple Choice Questions (20)

Select the best answer for each question.

1.  What is the primary distinction of Physical AI compared to software-based AI?
    a)  It uses more advanced algorithms.
    b)  It operates purely in simulated environments.
    c)  It interacts and acts within the physical world through an embodied form.
    d)  It is limited to data analysis tasks.
    *Answer: c)*

2.  Which of the following is an example of a proprioceptive sensor?
    a)  Depth camera
    b)  LiDAR
    c)  IMU
    d)  Microphone
    *Answer: c)*

3.  What does DoF stand for in robotics?
    a)  Digital Ocular Feedback
    b)  Degrees of Freedom
    c)  Dynamic Operational Function
    d)  Distributed Object Framework
    *Answer: b)*

4.  Which type of actuator provides the highest power-to-weight ratio for dynamic humanoid movements?
    a)  Pneumatic artificial muscles
    b)  Electric DC motors
    c)  Hydraulic actuators
    d)  Stepper motors
    *Answer: c)*

5.  What is the main purpose of Inverse Kinematics?
    a)  To calculate end-effector position from joint angles.
    b)  To determine joint angles for a desired end-effector position.
    c)  To measure forces applied at a joint.
    d)  To estimate the robot's center of mass.
    *Answer: b)*

6.  For a bipedal robot to maintain static stability, where must the vertical projection of its Center of Mass (CoM) lie?
    a)  Outside the support polygon
    b)  Exactly at the Zero Moment Point (ZMP)
    c)  Within the support polygon
    d)  Independent of foot placement
    *Answer: c)*

7.  Which control system type uses sensor feedback to adjust its actions?
    a)  Open-loop control
    b)  Feed-forward control
    c)  Closed-loop control
    d)  Bilateral control
    *Answer: c)*

8.  What component of a PID controller helps to eliminate steady-state error?
    a)  Proportional term
    b)  Integral term
    c)  Derivative term
    d)  Gain scheduling
    *Answer: b)*

9.  Which motion planning method explores configuration space by building a tree from random samples?
    a)  A\* Search
    b)  Rapidly-exploring Random Trees (RRT)
    c)  Dynamic Programming
    d)  Linear Programming
    *Answer: b)*

10. What is the primary advantage of Series Elastic Actuators (SEAs)?
    a)  Extremely high stiffness
    b)  Inherent compliance and force control
    c)  No need for gearboxes
    d)  Unlimited power output
    *Answer: b)*

11. Which robot is famous for its parkour and backflipping capabilities, primarily using hydraulic actuation?
    a)  Honda ASIMO
    b)  Agility Robotics Digit
    c)  Boston Dynamics Atlas
    d)  Tesla Optimus
    *Answer: c)*

12. The Kalman Filter is primarily used for what purpose in robotics?
    a)  Actuator control
    b)  Motion planning
    c)  Sensor fusion and state estimation
    d)  Human-robot interaction
    *Answer: c)*

13. Which ethical concern is most directly related to robots collecting personal data through cameras and microphones?
    a)  Job displacement
    b)  Accountability
    c)  Privacy
    d)  Bias and discrimination
    *Answer: c)*

14. What defines a "real-time control system" in robotics?
    a)  It processes data quickly, but without strict time guarantees.
    b)  It guarantees computations are completed within specified time constraints.
    c)  It operates only in simulated environments.
    d)  It uses human input for every control decision.
    *Answer: b)*

15. What is the role of embedded firmware in a humanoid robot?
    a)  High-level behavior planning
    b)  Low-level control of hardware components
    c)  User interface management
    d)  Cloud-based data storage
    *Answer: b)*

16. Which of these is a key strength of Agility Robotics Digit?
    a)  Unparalleled acrobatic skills
    b)  Mass production for domestic use
    c)  Purpose-built for commercial logistics
    d)  Highly realistic facial expressions
    *Answer: c)*

17. What is the main idea behind Whole-Body Control (WBC)?
    a)  Controlling only the robot's arms and legs independently.
    b)  Coordinating all joints and end-effectors simultaneously for multiple tasks.
    c)  Focusing solely on balance without considering manipulation.
    d)  Using separate controllers for each body part without coordination.
    *Answer: b)*

18. Inverse dynamics calculates:
    a)  The resulting motion from given joint torques.
    b)  The joint torques required for a desired motion.
    c)  The power consumption of actuators.
    d)  The collision points with obstacles.
    *Answer: b)*

19. Which of the following is *not* typically a part of an IMU?
    a)  Accelerometer
    b)  Gyroscope
    c)  Magnetometer
    d)  LiDAR
    *Answer: d)*

20. What is a key focus for Tesla Optimus (Tesla Bot)?
    a)  Becoming the fastest running humanoid.
    b)  Mass production of a general-purpose humanoid for mundane tasks.
    c)  Exclusive use in space exploration.
    d)  Developing advanced prosthetic limbs.
    *Answer: b)*

## Short Questions (10)

1.  Briefly explain the concept of **Zero Moment Point (ZMP)** in humanoid stability.
2.  List three critical challenges in developing Physical AI compared to software agents.
3.  Name five real-world humanoid robots and one key characteristic for each.
4.  Describe the primary function of an **encoder** in a robot joint.
5.  What is the difference between **Path Planning** and **Trajectory Planning**?
6.  Why is **sensor fusion** important for humanoid robots?
7.  Give two advantages and two disadvantages of **hydraulic actuators**.
8.  How does a **derivative term** (\(K_d\)) contribute to a PID controller's performance?
9.  What are **Series Elastic Actuators (SEAs)**, and what is their main benefit?
10. Name three ethical concerns associated with the widespread deployment of humanoid robots.

## Long Questions (10)

1.  Discuss the evolution of humanoid robotics from 1980 to the present day, highlighting key technological breakthroughs and the capabilities of robots in each era.
2.  Elaborate on the challenges of achieving stable bipedal locomotion in humanoid robots. Explain how concepts like CoM, ZMP, and friction cone are used in balance control.
3.  Design a conceptual sensor architecture for a humanoid robot intended for home assistance. Justify your choice of sensors, their placement, and how sensor fusion might be applied.
4.  Compare and contrast open-loop and closed-loop control systems. Provide examples of where each might be appropriately used in a humanoid robot, and explain why closed-loop is generally preferred for complex dynamic tasks.
5.  Explain the components and function of a **PID controller** in detail. Discuss the impact of tuning \(K_p\), \(K_i\), and \(K_d\) values on the system's response (e.g., overshoot, steady-state error, settling time).
6.  Describe the various types of actuators used in humanoid robots. Analyze their respective advantages and disadvantages in terms of power, precision, compliance, and suitability for different tasks (e.g., high-speed running vs. delicate manipulation).
7.  Discuss the ethical and safety implications of deploying humanoid robots in public and private spaces. What measures can be taken to mitigate these risks?
8.  Outline a high-level behavior plan for a humanoid robot tasked with "fetching a drink from the refrigerator." Use a **Finite State Machine (FSM)** concept to illustrate the different states and transitions.
9.  Explain the concept of **Whole-Body Control (WBC)** in humanoid robotics. Why is it a more suitable approach for complex, multi-task operations than independent joint control?
10. Research and discuss the **future roadmap of Physical AI and humanoid robotics** for the period 2025–2040. Identify potential breakthroughs and transformative applications in various sectors.

## Practical Robotics Exercises (10)

1.  **Kinematics Calculation (Forward):** Given a simplified 2-DoF planar robotic arm with link lengths \(L_1 = 0.5m\), \(L_2 = 0.3m\), and joint angles \(\theta_1 = 30^\circ\), \(\theta_2 = 60^\circ\). Calculate the (x, y) position of the end-effector.
2.  **Kinematics Calculation (Inverse - Conceptual):** For the same 2-DoF arm, if the desired end-effector position is (0.6m, 0.4m), describe an iterative approach to find the joint angles \(\theta_1, \theta_2\). You don't need to solve it numerically, but outline the steps (e.g., Jacobian-based method).
3.  **PID Tuning Simulation:** Simulate a simple motor position control system. Implement a basic PID controller. Experiment with different \(K_p\), \(K_i\), \(K_d\) values to observe their effects on step response (overshoot, rise time, steady-state error).
4.  **IMU Data Interpretation:** Given raw accelerometer and gyroscope data from a simulated IMU during a robot's forward fall, describe how you would process this data to estimate the robot's orientation and rate of fall.
5.  **Force Sensor Data for Grasping:** A robot hand with a force sensor in its gripper attempts to pick up a fragile object. Outline a control strategy using the force sensor to ensure a firm grip without crushing the object.
6.  **Obstacle Detection Logic:** A simple mobile robot uses a single ultrasonic sensor. Design a basic algorithm (pseudocode) for obstacle avoidance, including stopping and turning, based on the sensor's distance readings.
7.  **ZMP Calculation (Simplified):** For a 2D bipedal robot with mass M and feet at \(x_L\) and \(x_R\), and a single point CoM at \(x_{CoM}\), derive a simplified formula for ZMP assuming only gravity and ground reaction forces.
8.  **Joint Limit Implementation:** Write pseudocode for a function that takes a desired joint angle and the joint's min/max limits, returning a clamped angle and a warning if the limit is exceeded.
9.  **Basic State Machine for Door Opening:** Design a simple FSM for a robot to open a door. Define at least three states (e.g., "Approach Door," "Grasp Handle," "Push Door") and their transitions.
10. **Actuator Selection Justification:** You need to design an arm for a humanoid that will perform both heavy lifting (up to 10 kg) and delicate assembly tasks. Which type(s) of actuators would you recommend for different joints (shoulder, elbow, wrist) and why?

## Simulation Tasks (5)

1.  **Bipedal Walker in Webots/Gazebo:** Using a humanoid robot model in a simulator (e.g., Webots, Gazebo, PyBullet), implement a basic open-loop bipedal walking gait. Observe its stability and identify factors causing it to fall.
2.  **PID Control for a Leg Joint:** Select a single leg joint of a simulated humanoid. Implement a PID controller to accurately track a desired trajectory (e.g., a sinusoidal movement). Tune the PID gains for optimal performance (minimal error, no overshoot).
3.  **Object Manipulation with Force Control:** In a physics simulator, control a robot arm with a gripper to pick up a lightweight, fragile object and place it on a shelf. Implement a simple force-feedback mechanism to prevent crushing the object during grasping.
4.  **SLAM with a Mobile Robot:** Use a simulated mobile robot equipped with LiDAR or a depth camera to perform Simultaneous Localization and Mapping (SLAM) in an unknown environment. Visualize the generated map and the robot's estimated trajectory.
5.  **Humanoid Balance using ZMP Control:** For a simulated humanoid, implement a basic ZMP-based balance controller. Introduce external disturbances (e.g., a push) and observe how the controller attempts to maintain stability by adjusting the CoM or foot placement.

## Mini-Projects (5)

1.  **Humanoid Arm Inverse Kinematics:** Implement a 3-DoF or 4-DoF planar or spatial robotic arm. Develop an inverse kinematics solver (e.g., an iterative Jacobian method) to allow the end-effector to reach arbitrary target positions in its workspace.
2.  **IMU-based Orientation Estimation:** Write a program (e.g., in Python) that simulates IMU data (accelerometer, gyroscope) from a robot undergoing rotation. Implement a **complementary filter** or a simplified **Kalman filter** to fuse this data and estimate the robot's stable orientation (roll, pitch, yaw).
3.  **Basic Gait Pattern Generator:** Develop a program that generates a parameterized walking gait pattern (joint angles over time) for a simplified 2D bipedal robot. Integrate this with a simple CoM trajectory to achieve forward movement.
4.  **Object Recognition and Grasping:** Using a simulated robot with a camera, implement a basic object recognition system (e.g., color-based detection) to identify a target object. Then, plan and execute a grasping motion to pick up the object.
5.  **Humanoid-like Robot Simulation:** Create a simplified, bipedal "humanoid-like" robot model in a simulator. Focus on defining its mechanical structure, joints, and basic motor controllers. The goal is to set up a functional, if rudimentary, bipedal platform.

## Full-Scale Semester Projects (5)

1.  **Dynamic Bipedal Walking with Disturbance Rejection:** Implement a full dynamic bipedal walking controller for a simulated humanoid robot. This project should include a gait pattern generator, a **Zero Moment Point (ZMP)** controller, and a mechanism for reacting to and recovering from external disturbances (e.g., pushes, uneven terrain).
2.  **Humanoid Teleoperation with Impedance Control:** Develop a system to teleoperate a simulated humanoid robot arm using a human input device (e.g., joystick, motion controller). Incorporate **impedance control** to allow for compliant interaction with the environment, where the robot arm "gives way" gracefully when encountering obstacles or external forces.
3.  **Vision-Based Navigation in Unstructured Environments:** Equip a simulated humanoid robot with a depth camera and RGB camera. Implement a vision-based navigation system that allows the robot to explore an unknown, unstructured environment, detect obstacles, build a local map, and navigate to a specified goal location. This could involve visual SLAM and reactive avoidance.
4.  **Humanoid for Collaborative Assembly Task:** Design and implement a system where a simulated humanoid robot collaborates with a human (or another simulated robot) to perform a simple assembly task (e.g., inserting a peg into a hole, assembling two block parts). Focus on human-robot interaction safety, task allocation, and compliant physical interaction.
5.  **Reinforcement Learning for Humanoid Locomotion:** Use **reinforcement learning (RL)** techniques to train a simplified humanoid robot model to walk or run. This project would involve defining a reward function, choosing an appropriate RL algorithm (e.g., PPO, SAC), and training the agent in a physics simulator. Analyze the emergent gaits and their robustness.

## Research Proposal Ideas (5)

1.  **"Towards Adaptive Humanoid Locomotion on Highly Deformable Terrain using Compliant Actuation and Tactile Sensing."** Propose a research plan to investigate how a humanoid robot can adapt its walking gait and balance control to navigate surfaces like deep sand, mud, or thick carpet, leveraging novel compliant actuators and distributed tactile skin.
2.  **"Leveraging Foundation Models for General-Purpose Humanoid Task Execution in Open-World Environments."** Outline a proposal to research how large language models (LLMs) and other foundation models can be integrated with humanoid robot control architectures to enable the robot to understand and execute complex, novel tasks described in natural language within highly varied, unstructured real-world settings.
3.  **"Real-time Humanoid Safe Interaction via Predictive Collision Avoidance and Adaptive Impedance Control."** Propose a research project focused on developing advanced algorithms for predicting potential collisions with humans in shared workspaces and implementing adaptive impedance control strategies to ensure inherently safe and compliant physical human-robot interaction.
4.  **"Energy-Efficient Dynamic Humanoid Locomotion through Biomimetic Leg Design and Optimized Control."** Detail a research plan to explore how biomimetic leg designs (e.g., incorporating passive compliance, spring-mass models) combined with energy-optimized control strategies can significantly improve the energy efficiency and endurance of dynamic humanoid walking and running.
5.  **"Robust Humanoid Manipulation of Unknown, Deformable Objects using Multi-Modal Sensing and Learned Models."** Propose a research project to address the challenge of humanoids manipulating objects that are unknown, have variable properties, or are deformable (e.g., fabric, soft food). The research would focus on integrating advanced multi-modal sensing (vision, tactile, force) with learned object models and compliant manipulation strategies.
