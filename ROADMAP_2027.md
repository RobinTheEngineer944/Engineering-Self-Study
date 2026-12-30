# Engineering & Human Augmentation — 2027 Roadmap

> **Goal:** Develop the foundations needed to design, simulate, build and control human-centred robotic systems, with a long-term focus on humanoid robotics, wearable robotics and exoskeletons.

**Period:** January–December 2027  
**Commitment:** 5–10 hours/week alongside university studies (8 hours in a normal week).  
**Approach:** Learn the theory, implement it independently, build prototypes, measure performance and document results.

## Learning tracks

| Track | Focus | Priority |
| --- | --- | --- |
| A — Robotics | Dynamics, simulation, control, RL, embedded systems and manipulation | Primary |
| B — Human–machine interfaces (HMI) | Biomechanics, biosignals, IMUs, EMG and machine learning | Secondary |
| C — Energy systems | Circuits, batteries, power electronics and power distribution | Secondary |

Brain–computer interfaces (EEG) are a longer-term goal; in 2027, the focus is on acquiring the signal-processing and wearable-sensing foundations required for more advanced BCI work.

## Weekly schedule

| Day | Study topic | Time |
| --- | --- | ---: |
| Monday | Robotics theory, mechanics and mathematics | 1.5 h |
| Tuesday | HMI, physiology, biosignals and sensors | 1 h |
| Wednesday | Robotics programming, simulation and control | 1.5 h |
| Thursday | Electronics, batteries and energy systems | 1 h |
| Friday | Revision, tests and documentation | 0.5 h |
| Saturday | Robotics project (1.5 h) + rotating HMI/energy project (1 h) | 2.5 h |
| Sunday | Rest, hobbies or optional exploration | — |
| **Total** | | **8 h** |

During exams, thesis deadlines or busy weeks, reduce to 5 hours or pause as necessary. Use extra time in quieter weeks for experiments, not extra compulsory topics.

## Roadmap — H1: January–June

**Theme:** From physical models to working mechatronic systems.

| Month | A — Robotics | B — HMI | C — Energy systems |
| --- | --- | --- | --- |
| January | Lagrangian mechanics, double pendulum, mass matrices; validate simulations | Muscle physiology, motor units and biosignals | DC circuits, Kirchhoff's laws, electrical power |
| February | State-space models, linearization, numerical integration | Sampling, aliasing, noise, FFT and basic filtering | RC/RL/RLC circuits, capacitors and inductors |
| March | PID, LQR, stability and controller comparison | Accelerometers, gyroscopes and IMU calibration | Batteries, capacity, chemistry and discharge characteristics |
| April | Microcontrollers, C/C++, PWM, encoders and timing | Orientation estimation and complementary filters | Voltage regulators and DC-DC converter simulations |
| May | Motor modelling, system identification and real-time control | Introductory EMG processing using recorded data | Voltage/current monitoring and battery protection concepts |
| June | Hardware validation and sim-to-real comparison | Wearable gesture recognition | Robot power and energy monitoring |

### H1 projects

#### A1 — Self-balancing robot (major)

- [ ] Derive and implement the nonlinear mechanical model.
- [ ] Validate the simulation through numerical and physical checks.
- [ ] Design and compare PID and LQR controllers.
- [ ] Build an embedded control loop using an IMU and encoders.
- [ ] Safely test a physical prototype and quantify simulation-to-hardware differences.
- [ ] Optional stretch goal: compare an RL controller in simulation.

**Deliverable:** Model derivation, simulation code, hardware prototype, controller comparison and test report.

#### B1 — Wearable gesture controller

- [ ] Build a sensor logger and digital inclinometer.
- [ ] Implement and compare orientation filters.
- [ ] Recognize a small set of arm or wrist gestures.
- [ ] Use gestures to control a virtual robot or computer interface.

**Deliverable:** Gesture classifier, sensor data plots and a demonstration.

#### C1 — Energy monitoring system

- [ ] Create a theoretical robot energy budget.
- [ ] Simulate basic current/voltage measurement circuits.
- [ ] Log voltage, current, power and accumulated energy from a protected low-voltage test system.
- [ ] Compare predicted and measured energy consumption.

**Deliverable:** Energy monitoring script/dashboard, plots and a comparison report.

## Roadmap — H2: July–December

**Theme:** Multi-joint robotic motion and muscle-controlled interfaces.

| Month | A — Robotics | B — HMI | C — Energy systems |
| --- | --- | --- | --- |
| July | Degrees of freedom, forward kinematics and rigid-body transformations | Surface EMG fundamentals and recorded datasets | Lithium battery characteristics and equivalent circuit models |
| August | Jacobians, velocity kinematics and inverse kinematics | EMG filtering, rectification and signal envelopes | State of charge, state of health and voltage sag |
| September | Multi-joint dynamics and trajectory planning | RMS, MAV, windowing and feature extraction | MOSFETs, switching and H-bridge concepts |
| October | Motor models, torque control and transmissions | Gesture classification and validation | Motor drivers, current measurement and power losses |
| November | ROS 2 basics, nodes, topics and subsystem communication | Combining IMU and EMG measurements | Power distribution, electrical noise and grounding |
| December | Closed-loop manipulation and integration testing | Real-time muscle-based control | Electrical subsystem validation and energy budgets |

### H2 projects

#### A2 — Multi-joint robotic arm (major)

- [ ] Design a 2–3 DOF robotic arm.
- [ ] Derive forward and inverse kinematics.
- [ ] Implement joint trajectories and closed-loop control.
- [ ] Validate the simulation, then build or assemble a bench prototype.
- [ ] Measure tracking error, repeatability and response time.
- [ ] Optional stretch goal: integrate ROS 2 and a learning-based controller.

**Deliverable:** CAD/model files, simulation, firmware, physical prototype and performance report.

#### B2 — EMG-controlled robotic gripper

- [ ] Implement an EMG processing pipeline using NinaPro or another documented dataset.
- [ ] Compare simple classifiers before using neural networks.
- [ ] Evaluate on held-out trials or participants without data leakage.
- [ ] Recognize opening/closing intentions and control a simulated or low-force bench gripper.
- [ ] Optional: integrate IMU data with a purpose-built, body-safe EMG acquisition device.

**Deliverable:** Signal-processing pipeline, classification metrics, confusion matrix and demonstration.

#### C2 — Robotic power distribution demonstrator

- [ ] Estimate loads and peak versus average power demand.
- [ ] Model battery behaviour and voltage regulation.
- [ ] Draw a system-level power distribution schematic.
- [ ] Implement monitored, protected low-voltage subsystems using commercial modules.
- [ ] Compare energy consumption across different arm trajectories.

**Deliverable:** Power architecture, simulation, monitored bench demonstrator and electrical test documentation.

## Recommended learning resources

| Track | Resource | Use |
| --- | --- | --- |
| A | [MIT — Underactuated Robotics](https://underactuated.mit.edu/) | Dynamics, pendulums, stability and LQR |
| A | [Modern Robotics — Northwestern](https://modernrobotics.northwestern.edu/) | Kinematics, dynamics, trajectories and control |
| A | [Michigan — Control Tutorials](https://ctms.engin.umich.edu/CTMS/) | Applied PID and state-space control |
| A | [Python Control](https://python-control.readthedocs.io/en/stable/) | Control analysis and implementation |
| A | [Arduino](https://docs.arduino.cc/) / [ESP32](https://docs.espressif.com/projects/arduino-esp32/en/latest/getting_started.html) | Embedded programming and hardware interfaces |
| A | [ROS 2 documentation](https://docs.ros.org/) | Robotics architecture and communication |
| B | [OpenStax — Anatomy & Physiology](https://openstax.org/books/anatomy-and-physiology-2e/pages/1-introduction) | Muscles, joints and motor control |
| B | [DSP Guide](https://www.dspguide.com/) | Sampling, FFT and filtering |
| B | [AHRS — Complementary Filter](https://ahrs.readthedocs.io/en/latest/filters/complementary.html) | IMU sensor fusion |
| B | [NinaPro](https://ninapro.hevs.ch/) | EMG research datasets |
| B | [SciPy Signal](https://docs.scipy.org/doc/scipy/reference/signal.html) / [scikit-learn](https://scikit-learn.org/) | Signal processing and classification |
| C | [MIT — Circuits and Electronics](https://ocw.mit.edu/courses/6-002-circuits-and-electronics-spring-2007/) | Electrical foundations |
| C | [LTspice](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html) | Circuit simulation |
| C | [CU Boulder — Power Electronics](https://www.colorado.edu/ali/power-electronics-specialization) | Power conversion |
| C | [CU Boulder — Introduction to BMS](https://www.colorado.edu/ecee/academics/online-programs/ms-ee-coursera/curriculum/power-electronics/ecea-5730-introduction-battery) | Battery systems |

Use selected lessons rather than attempting to finish every course. Some course platforms may charge for enrollment or certificates.

## Six-month development cycle

| Weeks | Focus |
| --- | --- |
| 1–6 | Theory, exercises and foundations |
| 7–10 | Requirements, modelling and design |
| 11–18 | Development and smaller experiments |
| 19–22 | Hardware/software integration |
| 23–24 | Testing, evaluation and documentation |
| 25–26 | Buffer, exams or recovery |

## Progress tracker

| Milestone | Target | Status |
| --- | --- | --- |
| A1 — Self-balancing robot | June | Planned |
| B1 — Wearable gesture controller | June | Planned |
| C1 — Energy monitoring | June | Planned |
| A2 — Multi-joint robotic arm | December | Planned |
| B2 — EMG-controlled gripper | December | Planned |
| C2 — Power distribution | December | Planned |

For each project, record requirements, equations, design decisions, code, tests, results, limitations and the next improvements. Keep hardware experiments on protected low-voltage bench systems, use purpose-built devices for body-contact sensing, and keep experimental wearables separate from life-critical equipment.

**End-of-year objective:** Independently model and control basic robotic mechanisms, process human movement and muscle signals, and understand how to supply and monitor the electrical energy needed for an integrated mechatronic system. The projects are targets, not rigid deadlines; scope may be reduced during university exam and thesis periods.
