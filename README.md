<!-- A custom engineering portfolio README. Images under assets/ are local to the profile repository. -->
<p align="center">
  <img src="assets/engineering-hero.png" width="100%" alt="Animish Murthy Nandula — Engineering Portfolio. Systems Engineering, Embedded Hardware, Digital Design. University of Victoria, FPGA Lead at UVic Satellite Design.">
</p><p align="center">
  <a href="#featured-engineering-work"><strong>Featured Work</strong></a> &nbsp;·&nbsp;
  <a href="#embedded-systems--verification"><strong>Embedded Systems</strong></a> &nbsp;·&nbsp;
  <a href="#research--automation"><strong>Research &amp; Automation</strong></a> &nbsp;·&nbsp;
  <a href="#energy--system-design"><strong>Energy Systems</strong></a>
</p>
<p align="center">
  <a href="https://www.linkedin.com/in/animishmurthy/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://orcid.org/0009-0008-5870-0321">ORCID</a> &nbsp;·&nbsp;
  <a href="https://github.com/AniMB?tab=repositories">Public Repositories</a>
</p>About me
I'm a Computer Engineering student at the University of Victoria with a particular interest in systems engineering, electronics, digital design and embedded systems. What excites me most is understanding how electrical, software and mechanical subsystems interact — and taking that understanding into the design, integration and verification of real hardware.

I currently serve as FPGA Lead at UVic Satellite Design, and my engineering work ranges from spacecraft avionics and custom PCB design to real-time firmware, test automation, resilient perception systems and energy-system analysis.

Seeking an 8-month engineering co-op starting Summer 2027.
Featured engineering work
Electrical Power System — UVic Satellite Design
<img src="assets/space.svg" height="27" alt="Space systems"> <img src="assets/hardware.svg" height="27" alt="Hardware design">
<p align="center">
  <img src="assets/uvsd-eps-reva.webp" width="88%" alt="Photograph of the fabricated UVic Satellite Design DOOMBalloon 2026 Electrical Power System Rev A PCB">
</p>
<p align="center"><sub>DOOMBalloon 2026 · Electrical Power System Rev A · Photograph of the actual team PCB</sub></p>
The Electrical Power System (EPS) is responsible for distributing regulated power to the flight computer, telemetry and communications electronics, and payload. My contribution was designing the four-layer PCB layout in KiCad from the provided schematics.
Design	Electrical integration	Layout considerations
Four-layer PCB, component placement, multilayer routing and copper planes	Two protection devices, three voltage regulators and three voltage sensors	Power distribution, thermal management, signal integrity and manufacturability
The design gave me hands-on experience translating electrical requirements and schematics into the physical implementation of a power-distribution subsystem, where reliable interfaces, component placement and routing matter just as much as the individual circuit elements.
Satellite team code and internal technical documentation are confidential and are not shared here.

Smart Clock Radio — Embedded Product Design
<img src="assets/hardware.svg" height="27" alt="Hardware design"> <img src="assets/embedded.svg" height="27" alt="Embedded systems">
<p align="center">
  <img src="https://github.com/AniMB/Clock-radio/blob/main/images/pcb_top_render.png?raw=true" width="46%" alt="Top-side KiCad render of the custom clock radio PCB">
  <img src="https://github.com/AniMB/Clock-radio/blob/main/images/final-prototype.jpg?raw=true" width="46%" alt="Photograph of the clock-radio prototype in its enclosure">
</p>
<p align="center"><sub>Actual KiCad PCB render and assembled clock-radio prototype</sub></p>
Our team developed a clock radio with FM reception, stereo audio, an OLED display, configurable alarms and a local Wi-Fi interface. A Raspberry Pi Pico W acts as both the embedded controller and web server, allowing the radio's settings to be configured from a browser without depending on a cloud service.

I contributed to schematic capture, the 100 × 100 mm two-layer PCB, component integration and modular MicroPython firmware. The project required coordinated electrical and mechanical integration, peripheral communication, interrupt-safe button handling and synchronization between the web interface and the device state.

Eight existing host-side firmware tests pass. Full on-device validation and final KiCad ERC/DRC sign-off remain outstanding.

Project files, schematic, demonstration and verification notes
Maritime LiDAR Security — Undergraduate Research
<img src="assets/research.svg" height="27" alt="Research"><p align="center">
  <img src="assets/lidar-maritime.webp" width="36%" alt="Maritime sensing scene used as a research illustration">
  <img src="assets/lidar-point-cloud.webp" width="36%" alt="Example LiDAR point cloud visual">
</p>
<p align="center"><sub>Maritime sensing context and example point-cloud visualization</sub></p>My research examines how autonomous maritime perception systems can identify adversarial interference in LiDAR data. Rather than relying exclusively on computationally expensive deep-learning models, the work explores scene-level feature extraction: representing point clouds using compact descriptors and applying machine-learning classifiers to identify abnormal sensor observations.

The objective is resilient perception — detecting abnormal sensor input even in a challenging maritime environment characterized by sparse observations and reflective surroundings.

Recognition: Jamie Cassels Undergraduate Research Award.

Research repository — SOLIDS Lab
Space systems and digital design
Satellite Avionics, Telemetry & Ground Station
<img src="assets/space.svg" height="27" alt="Space systems"> <img src="assets/embedded.svg" height="27" alt="Embedded systems">

As part of UVic Satellite Design, I have contributed to the development of flight and ground systems, including debugging high-altitude balloon firmware, designing compact communications protocols and working on the architecture of a satellite ground station. My work also includes RTOS-based telemetry development, team coordination and engineering design reviews. I currently serve as FPGA Lead.
MarmotSat Telemetry Board Bring-up
<img src="assets/verification.svg" height="27" alt="Verification">I worked on bringing up and testing an embedded telemetry PCB based on the ATSAMC21G18A-AUT microcontroller. The work included JTAG debugging, fault identification, component rework and interface-level verification, including SPI, I²C and CAN. This developed my understanding of the gap between a schematic, a populated board and functioning firmware.
Digital Logic & FPGA Design
<img src="assets/hardware.svg" height="27" alt="Hardware design">My digital-design work includes Verilog and VHDL, finite-state machines, sequential logic and FPGA development using Xilinx Vivado. During VLSI training, I designed an 8-bit ALU in Verilog; I continue developing my digital-design skills through coursework and satellite-team FPGA work.
Embedded systems & verification
Hardware-in-the-Loop Firmware Testing
<img src="assets/verification.svg" height="27" alt="Verification"> <img src="assets/embedded.svg" height="27" alt="Embedded systems">

I developed a workflow that connects GitHub Actions to an STM32 board through a Raspberry Pi, a self-hosted runner and an ST-LINK programmer. The aim was to make firmware deployment repeatable and remotely accessible, using UART communication and Linux automation to reduce manual flashing and testing effort. This project combines embedded development with CI/CD and hardware verification.

Project repository
TNBC — Patient Monitor Firmware Prototype
<img src="assets/embedded.svg" height="27" alt="Embedded systems"> <img src="assets/verification.svg" height="27" alt="Verification">

An embedded systems research prototype designed around an nRF52840 and FreeRTOS. It organizes sensor acquisition, display, telemetry, storage and power monitoring into separate scheduled tasks, with event-driven processing, bounded buffers and mechanisms for maintaining data integrity between sessions.

The firmware compiles for the target platform and its core logic has passed host-side unit tests. Physical bench verification is still pending; this is a research prototype, not a validated or certified medical device, and is not for clinical use.

Project repository
STM32 Signal Measurement & Control
<img src="assets/embedded.svg" height="27" alt="Embedded systems">Using register-level Embedded C on the STM32F051x8, I configured system clocks, GPIO, timers, ADC and DAC peripherals. I implemented interrupt-driven frequency measurement and ADC-to-DAC signal processing, with a push-button-driven signal selection mechanism. The SPI OLED interface was developed for live measurement display; display integration remains in progress.

Project repository
Embedded C++ Message Sharing
<img src="assets/embedded.svg" height="27" alt="Embedded systems">I built a C++ library to exchange messages between threads while following embedded development principles. The project explores how concurrent software components can exchange data through a shared messaging abstraction instead of relying on tightly coupled direct calls.

Project repository
SENTINEL — Concurrent Linux Systems
<img src="assets/embedded.svg" height="27" alt="Embedded systems"> <img src="assets/verification.svg" height="27" alt="Verification">

A systems-programming lab project centered on collecting and processing data from multiple sensor-reporting processes. I worked with Linux process creation, pipes, a shared work queue, worker threads, mutexes and semaphores to coordinate communication and concurrent processing. GNU Make, GCC and automated tests supported a modular implementation and verification workflow.
Research & automation
Industrial Process Pump Test Automation
<img src="assets/automation.svg" height="27" alt="Automation">During my Process Pumps internship, I developed Python-based automation for pump testing using Arduino sensor acquisition, a graphical interface, data logging and visualization. The system was intended to reduce repetitive manual test procedures and streamline the conversion of measured sensor data into useful engineering reports.

Project repository
Visual Chromatography Automation
<img src="assets/automation.svg" height="27" alt="Automation"> <img src="assets/embedded.svg" height="27" alt="Embedded systems">

Our team developed a Raspberry Pi-based cyber-physical system for automating steps in visual chromatography. I worked with MicroPython, multiple sensing inputs and JavaScript-based web functionality to connect physical measurements with a digital user interface.

Project repository
Hovercraft Mechatronics Platform
<img src="assets/mechanical.svg" height="27" alt="Mechatronics">I worked on the electronics and control of a student hovercraft project involving two brushless DC motors and four servo motors controlled by an Arduino. My contributions covered circuitry, motor control, direction control and CAD-based component development using CATIA V5.
Energy & system design
Rural Power Distribution Optimization
<img src="assets/energy.svg" height="27" alt="Energy systems"><p align="center">
  <img src="assets/rural-distribution-concept.webp" width="100%" alt="Project concept diagram showing a rural feeder with voltage regulators, STATCOM, TCSC, batteries, distributed solar and remote monitoring">
</p>
<p align="center"><sub>Conceptual layout of the proposed rural distribution modernization strategy</sub></p>Our project developed a staged modernization strategy for a 25 kV rural distribution feeder by combining reactive-power compensation, distributed solar generation, battery energy storage and remote monitoring. My analysis evaluated a 1 MVAr STATCOM and estimated approximately 10% lower upstream current when correcting power factor from 0.90 to unity under the assumed peak-load conditions.

The project also considered lifecycle economics using a 25-year discounted cash-flow analysis, staged capital expenditure and the potential to defer feeder reconductoring. These are engineering-study results based on modeled assumptions, not measured field performance.
Sola Magna — Agentic AI for Solar System Design
<img src="assets/energy.svg" height="27" alt="Energy systems"> <img src="assets/automation.svg" height="27" alt="Automation">

We developed an eight-agent design workflow to evaluate an off-grid residential solar system supporting a 400 A service, including solar generation, energy storage and a backup generator. Parallel agents evaluated generation, equipment selection, costs and overall feasibility. We implemented an n8n workflow that updated the bill of materials as design parameters changed.

Result: Second place in the project competition.
Technical toolkit
Engineering area	Tools and technologies
Electrical & PCB design	KiCad, circuit schematics, multilayer PCB layout, soldering and board bring-up
Embedded firmware	C, C++, MicroPython, STM32, RP2040, nRF52840, FreeRTOS
Digital design	Verilog, VHDL, FPGA, Xilinx Vivado, finite-state machines
Communication interfaces	SPI, I²C, CAN, UART
Verification & instrumentation	JTAG, ST-LINK, oscilloscopes, logic analyzers, multimeters, DC power supplies, function generators
Systems & automation	Linux, Git, GitHub Actions, GNU Make, Python, MATLAB, SQL
<p align="center">
  <strong>Interested in designing, integrating and validating engineering systems.</strong></p><p align="center">
  <a href="https://www.linkedin.com/in/animishmurthy/">Let's connect on LinkedIn</a>
</p>
