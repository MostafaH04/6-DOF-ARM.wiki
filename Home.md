# 6-DOF Arm 🦾🤖

![](https://github.com/MostafaH04/6-DOF-ARM/blob/main/artifacts/new_cad/Render_GIF.gif)

## Introduction
Welcome to our 6-DOF Robot Arm project! We're developing a 6 Degree of Freedom (DOF) robotic arm using NEMA 17 motors and TMC2099 drivers. The primary goal of this project is to create a versatile desktop helper arm that can assist in various tasks.

Yes, we're that lazy. We don't want to reach for the switch to turn off the lights. We don't want to unplug our phones from charging. And most importantly, we're lonely enough to need a robotic arm to high-five 🙌

Photos of us using our prototype model for high fives:

<img src="https://github.com/MostafaH04/6-DOF-ARM/blob/main/artifacts/old_irl/6DOF%20-%20High%20Five%201.jpg" alt="GIF Example" width="49%" height="auto">
<img src="https://github.com/MostafaH04/6-DOF-ARM/blob/main/artifacts/old_irl/6DOF%20-%20High%20Five%202.jpg" alt="GIF Example" width="49%" height="auto">

## What we've accomplished

### **Hardware**:
We've engineered the robotic arm using NEMA 17 motors and TMC2099 drivers to ensure accurate and smooth movements. The choice of components allows for precise control and positioning while maximizing torque output.

### **Software **: 
To achieve seamless movements, we developed a multi-axis stepper motor control library that utilizes timer interrupts & motors are scheduled using a heap implementation. This approach ensures that the arm moves efficiently and smoothly across all six degrees of freedom with minimal latency.

### **Robot Kinematics**: 
We've also developed a custom forward and inverse kinematics library in Python **entirely from scratch** to enable accurate positioning as best we can. This library is crucial for translating desired end-effector positions to motor movements. All functions in this library were designed using the [Modern Robotics course](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) lecture notes & videos as a reference.

### **PCB Design**: 
The customization extends further - as we've designed a 4-layer PCB using Altium, which integrates the TMC2099 drivers, ATMEGA328 microcontroller, power management buck converters, and an FTDI chip to handle USB to Serial. This integration streamlines both the control and communication components of the arm.

**Gear Ratio**: Innovated custom gears designed to operate with a 51:1 gear ratio. We fine-tuned this choice, optimizing the arm's performance, and effectively balancing speed and torque for enhanced functionality.

## Hardware (in-depth)
TODO

## Software (in-depth)
Let's dive into the details of how we implemented the software to control our 6DOF arm.
Challenge: When attempting to control each motor separately, it can be challenging to ensure that they all move in perfect synchronization (an Arduino can't handle precise control of 6 stepper motors at different times). Timing differences in motor steps can quickly accumulate, leading to misalignment of the arm's end-effector and the desired target positions. This is problematic when executing complex movements that involve multiple axes moving simultaneously.

### Motor Control and Heap Scheduling
Our goal was to have a precise and coordinated motion while optimizing performance. We've constructed an elegant system of motor control using the classes defined in the `motor.hpp` and `motor.cpp` files. The key concept here is the management of motor tasks through a heap-based scheduling mechanism. Let's take a closer look at how this works:

### Motor Initialization and Heap Setup
Each motor is initialized using the `StepperMotor` class. We provide the necessary parameters such as step and direction pins and microstep configurations. An essential connection is established between each motor and a shared MotorHeap instance. This heap plays a big role in managing motor tasks with a time-based priority approach.

### Motor Control Functions
The `StepperMotor` class encompasses a set of member functions that facilitate dynamic motor control:

`init()`: Initializes the motor's pins for step and direction control.

`getAngle()` and `getAngleDeg()`: Provide the current angle of the motor in radians and degrees, respectively.

`controlMethod()`: Allows for different control modes, such as setting the motor's target position in degrees or radians, setting a specific step position, or controlling the motor's speed.

`driveSpeed()`: Adjusts the motor's target speed in rad/s.

`getRPM()`: Calculates and returns the motor's revolutions per minute (RPM) based on the current speed.

`stepMotor()` and `run()`: Control the actual stepping of the motor - managing step pulses, delays, and calculations based on the target speed.

`runHeap()`: Interfaces with the heap scheduling mechanism, determining when and how the motor should step, optimizing its timing and ensuring efficient execution.

### Motor Heap Scheduling
The magic happens with the `MotorHeap` class and its related member functions:

`dequeue()` and `enqueue()`: Manage the priority queue of motors waiting to execute their steps. Motors are dequeued from the heap when they're ready to step, and they're enqueued back with adjusted priority counts based on their timing needs.

`heapUp()` and `heapDown()`: Helper functions - maintain the heap structure by adjusting the order of motors based on their priority counts.

`decrement()`: Decrements the priority counts of motors still waiting to step, ensuring they move up in the heap queue over time.

### Multi-Motor Coordination
To drive multiple motors simultaneously, we've introduced the MultiStepperDrive class. This class encapsulates an array of motor pointers and provides functions to initialize and drive these motors concurrently - basically acts as a central coordinator for driving multiple motors simultaneously.

`init()`: Initializes Timer 1 and sets up the interrupt-driven mechanism for controlling motor steps.

`driveSpeed()`: Enables coordinated speed adjustments for multiple motors, ensuring synchronized motion across all six axes.

### Tying these custom libraries together
In our main `.ino` file have an ISR (Interrupt Service Routine) `TIMER1_COMPA_vect` which keeps time and manages motor priorities. It decrements priority counts for motors awaiting execution and dequeues motors when they're ready to step. This ensures that the motors move in choreographed way, executing complex tasks with precision.

## Constraints

**Mechanical Limitations**: The mechanical design of the arm imposed limitations on its reach and payload capacity. These constraints influenced the arm's overall dimensions and range of motion across the desk.

**Accuracy Trade-offs**: Achieving a balance between speed and accuracy was challenging - so we had to strike the right balance to ensure that the arm can perform tasks efficiently while maintaining precision. More testing is to be done to ensure extra-accurate motion.

**Cost Constraints**: The choice of materials, motors, sensors, and other components was influenced by budget limitations. This impacted the overall quality and performance of the arm, as higher-quality components might have been preferred but were restricted due to cost considerations.


## Future Plans