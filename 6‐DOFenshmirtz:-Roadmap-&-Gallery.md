# 6-DOF Arm Roadmap & History 🗺️
This document outlines the phases and progress made in the development of the 6DOF arm project.

# 🚧 UNDER DEVELOPMENT 🚧

## Phase 1 - Brainstorm:
Overview:
Objective: Brainstorm initial concepts and develop basic control for all 6 motors.
Concerns: Overloading drivers with excessive current.
Milestones:
Initial Sketches & CAD Models:

Created initial sketches and CAD models to conceptualize the design and dimensions of the 6DOF arm.
Motor Control Code:

Developed code to control all 6 motors simultaneously for basic movement and testing.
Current Concerns:

Encountered issues with excessive current being sent into drivers, leading to concerns about driver safety and reliability.

***

Phase 2 - Initial Testing:
Overview:
Objective: Conduct initial testing to evaluate the functionality of the 6DOF arm.
Result: Drivers malfunctioned due to excessive current.
Milestones:
CAD Sketch and Schematics:

Updated CAD sketches and schematics based on initial testing and feedback.
Testing and Result:

Conducted tests with the implemented code and hardware.
Drivers blew up due to the high current load, highlighting the need for better current management.

***

Phase 3 - What Can We Do Differently?
Overview:
Objective: Identify areas for improvement and implement necessary changes.
Approach: Focus on designing a new custom PCB and refining control algorithms.
Milestones:
New Custom PCB Design:

Designed a new custom PCB to address current management issues and enhance overall performance.
CAD Brainstorms:

Explored CAD brainstorming sessions to refine the design and optimize the arm's structure and components.
Forward & Inverse Kinematics Testing:

Conducted testing and validation of forward and inverse kinematics algorithms to ensure accurate arm positioning.
AccelStepper Library Integration:

Integrated the AccelStepper library to mitigate current-related risks and improve motor control precision.

***

Phase 4 - Rigorous Testing:
Overview:
Objective: Perform rigorous testing to validate the redesigned system and components.
Approach: Utilize simulation tools and refine communication protocols.
Milestones:
PyBullet Simulation:

Utilized PyBullet simulation to simulate arm movements and assess system dynamics.
URDF Model Development:

Created a URDF model of the arm for simulation and visualization purposes.
Final CAD Models:

Developed final CAD models based on feedback and testing results, ensuring optimal design and functionality.
UART Communication Integration:

Implemented UART communication via the serial port for reliable data transfer between components.

***

Phase 5 - Final Product:
Overview:
Objective: Achieve a stable and functional 6DOF arm ready for deployment.
Outcome: Completion of the final product meeting project requirements and objectives.
Milestones:
System Integration:

Integrated all components into the final assembly, ensuring compatibility and functionality.
Testing and Validation:

Conducted comprehensive testing and validation to verify performance and reliability.
Documentation and Deployment:

Prepared documentation and user guides for the final product and deployed the arm for use in intended applications.