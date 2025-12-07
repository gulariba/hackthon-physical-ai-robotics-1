# 02-Humanoid Robot Fundamentals

## Mechanical Structure of Humanoids

The mechanical structure of a **humanoid robot** is a complex interplay of skeletal design, actuation systems, and sensor integration, all mimicking the biological human body to achieve bipedal locomotion and manipulation. The goal is to replicate human-like movements and interaction capabilities. This involves careful consideration of materials, joint configurations, and weight distribution.

### Skeleton Design

The robot's **skeleton** provides the framework for all other components. Modern humanoids typically use lightweight, high-strength materials such as aluminum alloys, titanium, carbon fiber composites, and sometimes 3D-printed plastics. These materials are chosen to minimize weight, which is critical for dynamic movements and energy efficiency, while maximizing structural rigidity to withstand forces during motion. The skeleton houses the wiring, sensors, and actuators, often featuring modular designs for easier assembly, maintenance, and upgrades.

### Actuators and Servos

**Actuators** are the "muscles" of a humanoid robot, responsible for generating movement at the joints. They convert electrical, hydraulic, or pneumatic energy into mechanical force or torque.

-   **Electric Motors:** Most common in smaller or less powerful humanoids.
    -   **DC Motors:** Simple, but less precise.
    -   **Brushless DC (BLDC) Motors:** Offer high efficiency, power density, and precise control, often paired with **harmonic drives** or **planetary gears** for high torque output and minimal backlash.
-   **Hydraulic Actuators:** Used in high-performance, powerful humanoids like Boston Dynamics' Atlas. They provide very high power-to-weight ratio, enabling rapid and forceful movements, but are complex, require pumps and reservoirs, and can be noisy and messy.
-   **Pneumatic Actuators:** Less common for primary locomotion, but sometimes used for gripping or compliant interactions due to their inherent compliance and light weight.
-   **Servos:** Integrated units comprising a motor, gearbox, and control electronics, providing precise angular positioning. In advanced humanoids, custom-designed **Series Elastic Actuators (SEAs)** are often preferred. SEAs incorporate a spring element in series with the motor, allowing for compliant force control, shock absorption, and more natural, safer interactions with the environment and humans.

### Degrees of Freedom (DoF)

**Degrees of Freedom (DoF)** refer to the number of independent parameters that define the configuration of a robot in space. A higher number of DoF generally allows for more versatile and human-like movements. A typical human has over 200 DoF. Humanoid robots aim to approximate this with a manageable number of actuated joints.

#### Table: Typical Degrees of Freedom in Humanoid Robots

| Body Part       | Number of DoF (Approx.) | Description                                       |
| :-------------- | :---------------------- | :------------------------------------------------ |
| **Head**        | 2-3                     | Pitch (nod), Yaw (shake), Roll (tilt)             |
| **Torso/Waist** | 2-3                     | Pitch, Yaw, Roll for upper body articulation      |
| **Arm (each)**  | 6-7                     | Shoulder (3), Elbow (1-2), Wrist (2-3)            |
| **Hand (each)** | 5-20+                   | Fingers (flexion/extension), thumb articulation   |
| **Leg (each)**  | 5-6                     | Hip (3), Knee (1), Ankle (1-2)                    |
| **Total DoF**   | **20-60+**              | (Excluding detailed finger DoF for simplicity)    |

## Kinematics (Forward & Inverse)

**Kinematics** is the study of motion without considering the forces causing it.

-   **Forward Kinematics (FK):** Given the joint angles (or positions) of a robot, FK calculates the position and orientation of the end-effector (e.g., hand, foot) in Cartesian space. This is a straightforward mathematical calculation using transformation matrices.
    -   **Formula Example (simplified 2D arm):**
        Given link lengths \(L_1, L_2\) and joint angles \(\theta_1, \theta_2\), the end-effector (x, y) can be:
        \(x = L_1 \cos(\theta_1) + L_2 \cos(\theta_1 + \theta_2)\)
        \(y = L_1 \sin(\theta_1) + L_2 \sin(\theta_1 + \theta_2)\)
-   **Inverse Kinematics (IK):** Given a desired position and orientation of the end-effector, IK calculates the required joint angles to achieve that pose. This is a much more complex problem, often involving non-linear equations, multiple solutions, or no solutions, and typically solved using iterative numerical methods (e.g., Jacobian pseudoinverse) or analytical solutions for simpler robot configurations. IK is crucial for tasks like grasping an object at a specific location.

## Locomotion Basics (Walking, Running, Balance)

**Locomotion** in humanoids primarily focuses on **bipedalism**, replicating human walking and running.

-   **Walking:** A controlled fall and recovery process. It involves a **swing phase** (one foot in the air) and a **stance phase** (one or both feet on the ground). Maintaining balance is critical throughout.
-   **Running:** A more dynamic form of locomotion involving a **flight phase** where both feet are off the ground. It requires higher joint speeds, stronger actuators, and more robust balance control.
-   **Balance:** The most fundamental challenge. Humanoids achieve balance by actively shifting their **Center of Mass (CoM)** and manipulating their foot placement to maintain stability. Sensory feedback from **Inertial Measurement Units (IMUs)** and force/torque sensors is continuously used to adjust joint torques.

## Hands, Grippers, and Manipulation

The ability to interact with and manipulate objects is key to a humanoid's utility.

-   **Hands/Grippers:** Range from simple two-finger parallel grippers (for industrial tasks) to complex multi-fingered hands with dozens of DoF (mimicking human dexterity). Advanced hands can perform **power grasps** (holding securely) and **precision grasps** (manipulating with fingertips).
-   **Manipulation:** Involves tasks like picking up, placing, screwing, turning, and assembling. This requires a combination of precise force control, tactile sensing, and visual feedback. **Compliant manipulation**, often achieved with SEAs, allows robots to absorb impacts and interact gently with objects, which is essential for human-centric environments.

## Stability Models (ZMP, CoM, Friction Cone)

Maintaining stability during locomotion and manipulation is paramount.

-   **Zero Moment Point (ZMP):** A fundamental concept in bipedal robot stability. The ZMP is the point on the ground where the total moment due to gravity and inertia forces is zero. For stable walking, the ZMP must remain within the **support polygon** (the convex hull of the points where the feet touch the ground). Controllers actively adjust robot posture and foot placement to keep the ZMP within this region.
-   **Center of Mass (CoM):** The average position of all the mass of the robot. For static stability, the vertical projection of the CoM must be within the support polygon. For dynamic stability, the CoM's trajectory and velocity are carefully controlled relative to the ZMP.
-   **Friction Cone:** Represents the limits of force that can be applied at a contact point without slipping. For a foot to maintain contact and exert force on the ground, the resultant ground reaction force must lie within the friction cone at that contact point. This is crucial for pushing off, changing direction, and preventing slips.

### Diagram: ZMP and Support Polygon

```
       +-------+
       |   F   |  (Force Vector)
       |   ^   |
       |   |   |
       |   o   |  (ZMP)
       |-------|
      /         \
     /    Foot   \
    /------------- \
   |               |
   |   Support     |
   |   Polygon     |
   |               |
    \-------------/
     \           /
      +---------+
```
*The ZMP (marked 'o') must remain within the support polygon (the contact area of the foot/feet) for stable balance.*

## Real-World Examples

-   **Honda ASIMO:** Utilizes a high number of DoF (around 57) and advanced walking pattern generators to achieve stable bipedal locomotion. Its joint structure allows for smooth, human-like movements.
-   **Boston Dynamics Atlas:** Employs hydraulic actuators for powerful and dynamic movements, enabling feats like running, jumping, and intricate manipulation. Its mechanical design emphasizes ruggedness and agility in unstructured environments.
-   **Agility Robotics Digit:** Focuses on practical bipedal locomotion for logistics. Its leg design includes compliant elements to absorb impacts and handle uneven terrain, optimizing for energy efficiency and robust gait.

## Summary

Humanoid robot fundamentals encompass a sophisticated blend of mechanical engineering and control theory. The robot's skeleton, constructed from lightweight, strong materials, provides the foundation for movement. Actuators, particularly electric motors with gear reduction or high-power hydraulics, drive the joints, enabling a wide range of motion defined by its Degrees of Freedom. Kinematics, both forward and inverse, are essential for understanding and controlling the robot's pose. Locomotion, especially stable bipedal walking and running, relies on precise balance control informed by models like the Zero Moment Point and Center of Mass. Finally, dexterous hands and grippers, combined with sophisticated manipulation strategies, allow humanoids to interact effectively with their environment.

## Key Terms

-   **Humanoid Robot**: A robot designed to resemble the human body, typically with a torso, head, two arms, and two legs.
-   **Skeleton**: The structural framework of a robot, typically made of lightweight, high-strength materials.
-   **Actuators**: Components that convert energy into mechanical motion, like robot "muscles."
-   **Servos**: Integrated motor, gearbox, and control electronics for precise angular positioning.
-   **Series Elastic Actuators (SEAs)**: Actuators with a spring in series to provide compliance and force control.
-   **Degrees of Freedom (DoF)**: The number of independent parameters that define a robot's configuration.
-   **Kinematics**: The study of motion without considering forces.
-   **Forward Kinematics (FK)**: Calculates end-effector position given joint angles.
-   **Inverse Kinematics (IK)**: Calculates joint angles for a desired end-effector position.
-   **Locomotion**: The act of moving from one place to another.
-   **Bipedalism**: The ability to walk on two legs.
-   **Swing Phase**: The period when a foot is in the air during walking.
-   **Stance Phase**: The period when a foot is on the ground during walking.
-   **Center of Mass (CoM)**: The average position of all mass in an object.
-   **Zero Moment Point (ZMP)**: A point on the ground where the total moment of all forces is zero, critical for bipedal stability.
-   **Support Polygon**: The convex hull of the contact points of a robot's feet with the ground.
-   **Friction Cone**: The region of forces that can be applied at a contact point without slipping.
-   **Power Grasp**: Holding an object securely with the palm and fingers.
-   **Precision Grasp**: Manipulating an object with fingertips.

## References

1.  Barth, J., Bär, A., & Kröger, T. (2020). From motion planning to dynamic walking on uneven terrain: A review of humanoid robot locomotion. *Robotics and Autonomous Systems*, 134, 103632.
2.  Behnke, S. (2020). Humanoid robots: Towards human-like performance. In *Springer Handbook of Robotics* (pp. 953-991). Springer, Cham.
3.  Carbone, G., & Ceccarelli, M. (2019). Review of the state of the art in robotic grippers. *Mechanism and Machine Theory*, 137, 241-262.
4.  Englsberger, J., Wensing, F., & Ott, C. (2018). The whole-body control framework of the humanoid robot TORO. *Robotics and Autonomous Systems*, 108, 11-23.
5.  Honda Global. (2020). *ASIMO: The World's Most Advanced Humanoid Robot*. Retrieved from [https://global.honda/innovation/robotics/ASIMO.html](https://global.honda/innovation/robotics/ASIMO.html)
6.  Kim, D. H., Song, S. H., & Kim, J. H. (2019). A review of design and control strategies for humanoid robot arms. *International Journal of Precision Engineering and Manufacturing*, 20(1), 167-180.
7.  Ott, C., Wensing, F., & Englsberger, J. (2018). Balance and locomotion control of humanoid robots. *IEEE Transactions on Robotics*, 34(2), 311-325.
8.  Pratt, J., & Tedrake, R. (2019). High-performance humanoid control. *Annual Review of Control, Robotics, and Autonomous Systems*, 2, 297-320.
9.  Sensors in Humanoid Robots. (2021). *Encyclopedia of Robotics*.
10. Takenaka, T., Kanehira, N., & Kim, S. W. (2019). Humanoid robot development: Past, present, and future. *Robotics and Biomimetics*, 6(1), 1-15.
11. Wensing, F., & Ott, C. (2020). A survey on full-body control of humanoid robots. *IEEE Transactions on Human-Machine Systems*, 50(2), 125-139.
12. Xu, Y., & Li, Z. (2022). Compliant actuators for human-robot interaction: A review. *Robotica*, 40(6), 1157-1175.

---