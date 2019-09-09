# WALKING BOT-

Legged robots are a type of mobile robot, which use articulated limbs, such as leg mechanisms, to provide locomotion. They are more versatile than wheeled robots and can traverse many different terrains, though these advantages require increased complexity and power consumption. Legged robots often imitate legged animals, such as humans or insects, in an example of biomimicry.
To achieve statically stable walking a robot must have a minimum number of four legs, because during walking at least one leg is in the air. Statically stable walking means that all robots' motion can be stopped at every moment in the gait cycle without overturning.
A robot leg (or robotic leg) is a mechanical leg that performs the same functions that a human leg can. The robotic leg is typically programmed to execute similar functions as a human leg. A robotic leg is similar to a prosthetic leg. However, a robotic leg can be controlled electrically or mechanically.

![](https://slideplayer.com/slide/10426926/35/images/11/Locomotion+Concepts%3A+Principles+Found+in+Nature.jpg)



Classification of Robotic Manipulators
Power source
Electric (AC/DC motors)
Cheaper, cleaner, and quieter (popular)
Hydraulic
Large payload
Maintenance issue: leaking
Pneumatic
Inexpensive and simple, but cannot be precisely controlled

* ### Classification of Robotic Manipulators
* Arm Geometry (Joints)
* Serial link robots
* Articulated (RRR)
* Spherical (RRP)
* SCARA (RRP)
* Cylindrical (RPP)
* Cartesian (PPP)
* Parallel robot
* Closed chain
* R: Revolute
* P: Prismatic

* ### Number of joints determines the number of DOFs.
* 6 joints = 6 DOFs
* J1: waist
* J2: shoulder
* J3: elbow
* J4: wrist rotation
* J5: wrist bend
* J6: Flange rotation

### Properties of Manipulators
The most important considerations for the application of an industrial robot are:
Manipulator performance
* System integration
* Reconfigurability/modularity
* Manipulator performance is defined as:
* Reach (size of workspace), and dexterity (angular displacement of individual joints). Some robots can have unusable workspace due to dead-zones, singular poses, wrist-wrap poses.
* Payload (weight that can be carried). Inertial loading for rotational wrist axes can be specified for extreme velocity and reach conditions.
* Quickness (how fast it can move). Critical in determining robot throughput but rarely specified. Maximum speeds of joints are usually specified, but average speeds while carrying payloads in a working cycle is of interest.
* Duty-cycle (how fast it can repeat motions without breaking down).

### Mobile Robots Combination of various physical (hardware) and computational (software) components 
* A collection of subsystems: 
* –Locomotion: how the robot moves through its environment 
* –Sensing: how the robot measures properties of itself and its environment 
* –Control: how the robot generate physical actions 
* –Reasoning: how the robot maps measurements into actions 
* –Communication: how the robots communicate with each other or with an outside operator
* Locomotion — the process of causing an robot to move. –In order to produce motion, forces must be applied to the robot –Motor output, payload 
* Kinematics – study of the mathematics of motion without considering the forces that affect the motion. –Deals with the geometric relationships that govern the system –Deals with the relationship between control parameters and the behavior of a system. 
* Dynamics – study of motion in which these forces are modeled –Deals with the relationship between force and motions.

### Locomotion 
First, any robot needs to be stable (i.e., not wobble and fall over easily). There are two kinds of stability: –static and –dynamic. A statically stable robot can stand still without falling over. This is a useful feature, but a difficult one to achieve: – it requires that there be enough legs/wheels on the robot to provide sufficient static points of support.

### Control of a Walking Robot
* 3 things that control must consider for walking:
* Gait: the sequence of leg movements
* Foot placement
* Body movement for supporting legs
* Leg control patterns
* Legs have 2 major states:
* Stance: On the ground
* Fly: In the air moving to a new position
* Fly state has 3 major components:
* Lift phase: leaving the ground
* Transfer: moving to a new position
* Landing: smooth placement on the ground
* More DOF for the legs means
* Smoother movement, but
* Increasingly complex controls










### resources
1. https://slideplayer.com/slide/7361998/
1. http://www2.cs.siu.edu/~hexmoor/classes/CS404-S09/RobotLocomotion.pdf
1. https://slideplayer.com/slide/4894749/

