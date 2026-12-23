<!-- Engineering portfolio README: native HTML for GitHub; all local image paths use assets/*.png. --><h1 align="center">
  <img src="assets/engineering-hero.png" width="100%" alt="Animish Murthy Nandula — Engineering Portfolio. Systems Engineering, Embedded Hardware, Digital Design. University of Victoria. Design, integration and verification.">
</h1><p align="center">
  <a href="#about"><strong>👋 About</strong></a> &nbsp;·&nbsp;
  <a href="#featured-work"><strong>⭐ Featured Work</strong></a> &nbsp;·&nbsp;
  <a href="#space-work"><strong>🛰️ Space Systems</strong></a> &nbsp;·&nbsp;
  <a href="#embedded-work"><strong>💻 Embedded Systems</strong></a>
</p>
<p align="center">
  <a href="#research-work"><strong>🔬 Research &amp; Automation</strong></a> &nbsp;·&nbsp;
  <a href="#energy-work"><strong>⚡ Energy Systems</strong></a> &nbsp;·&nbsp;
  <a href="#toolkit"><strong>🛠️ Technical Toolkit</strong></a>
</p>
<p align="center">
  <a href="https://www.linkedin.com/in/animishmurthy/">💼 LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://orcid.org/0009-0008-5870-0321">🔍 ORCID</a> &nbsp;·&nbsp;
  <a href="https://github.com/AniMB?tab=repositories">📂 Public Repositories</a>
</p><a name="about"></a>
<h2>👋 About Me</h2>
<p>I'm a Computer Engineering student at the <strong>University of Victoria</strong> interested in <strong>systems engineering, electronics, digital design and embedded systems</strong>. I enjoy understanding how electrical, software and mechanical subsystems work together, then applying that understanding to the design, integration and verification of real hardware.</p>
<p>Through UVic Satellite Design and other engineering projects, I have worked across spacecraft avionics, custom PCB design, real-time firmware, test automation, resilient perception systems and energy-system analysis.</p>
<p>🎯 <strong>Availability:</strong> Seeking an 8-month engineering co-op starting Summer 2027.</p><hr />
<a name="featured-work"></a>
<h2>⭐ Featured Engineering Work</h2><h3>⚡ Electrical Power System — UVic Satellite Design</h3>
<p align="center">
  <img src="assets/uvsd-eps-reva.png" width="88%" alt="Photograph of the fabricated UVic Satellite Design DOOMBalloon 2026 Electrical Power System Rev A PCB">
</p>
<p align="center"><sub>DOOMBalloon 2026 · Electrical Power System Rev A · Photograph of the actual team PCB</sub></p><p>The Electrical Power System (EPS) is responsible for distributing regulated power to the flight computer, telemetry and communications electronics, and payload. My contribution was designing the <strong>four-layer PCB layout in KiCad</strong> from the provided schematics.</p><table>
<thead>
<tr>
<th align="left">🧩 <strong>Design</strong></th>
<th align="left">⚡ <strong>Electrical integration</strong></th>
<th align="left">🔧 <strong>Layout considerations</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">Four-layer PCB, component placement, multilayer routing and copper planes</td>
<td align="left">Two protection devices, three voltage regulators and three voltage sensors</td>
<td align="left">Power distribution, thermal management, signal integrity and manufacturability</td>
</tr>
</tbody>
</table>
<p>The design gave me hands-on experience translating electrical requirements and schematics into the physical implementation of a power-distribution subsystem, where reliable interfaces, component placement and routing matter just as much as the individual circuit elements.</p><blockquote>
<p>🔒 Satellite team code and internal technical documentation are confidential and are not shared here.</p>
</blockquote><h3>📻 Smart Clock Radio — Embedded Product Design</h3>
<p align="center">
  <img src="https://github.com/AniMB/Clock-radio/blob/main/images/pcb_top_render.png?raw=true" width="46%" alt="Top-side KiCad render of the custom clock radio PCB">
  <img src="https://github.com/AniMB/Clock-radio/blob/main/images/final-prototype.jpg?raw=true" width="46%" alt="Photograph of the clock-radio prototype in its enclosure">
</p>
<p align="center"><sub>Actual KiCad PCB render and assembled clock-radio prototype</sub></p><p>Our team developed a clock radio with FM reception, stereo audio, an OLED display, configurable alarms and a local Wi-Fi interface. A Raspberry Pi Pico W acts as both the embedded controller and web server, allowing the radio's settings to be configured from a browser without depending on a cloud service.</p>
<p>I contributed to schematic capture, the <strong>100 × 100 mm two-layer PCB</strong>, component integration and modular MicroPython firmware. The project required coordinated electrical and mechanical integration, peripheral communication, interrupt-safe button handling and synchronization between the web interface and the device state.</p>
<p>🧪 <strong>Verification:</strong> Eight existing host-side firmware tests pass. Full on-device validation and final KiCad ERC/DRC sign-off remain outstanding.</p>
<p><a href="https://github.com/AniMB/Clock-radio"><strong>🔗 Project files, schematic, demonstration and verification notes</strong></a></p><h3>🌊 Maritime LiDAR Security — Undergraduate Research</h3>
<p align="center">
  <img src="assets/lidar-maritime.png" width="36%" alt="Maritime sensing scene used as a research illustration">
  <img src="assets/lidar-point-cloud.png" width="36%" alt="Example LiDAR point cloud visual">
</p>
<p align="center"><sub>Maritime sensing context and example point-cloud visualization</sub></p><p>My research examines how autonomous maritime perception systems can identify adversarial interference in LiDAR data. Rather than relying exclusively on computationally expensive deep-learning models, the work explores scene-level feature extraction: representing point clouds using compact descriptors and applying machine-learning classifiers to identify abnormal sensor observations.</p>
<p>The objective is resilient perception — detecting abnormal sensor input even in a challenging maritime environment characterized by sparse observations and reflective surroundings.</p>
<p>🏆 <strong>Recognition:</strong> Jamie Cassels Undergraduate Research Award.</p>
<p><a href="https://github.com/solids-lab/Animish"><strong>🔗 Research repository — SOLIDS Lab</strong></a></p><hr />
<a name="space-work"></a>
<h2>🛰️ Space Systems &amp; Digital Design</h2><h3>📡 Satellite Avionics, Telemetry &amp; Ground Station</h3>
<p>As part of UVic Satellite Design, I have contributed to the development of flight and ground systems, including debugging high-altitude balloon firmware, designing compact communications protocols and working on the architecture of a satellite ground station. My work also includes RTOS-based telemetry development, team coordination and engineering design reviews.</p><h3>🔧 MarmotSat Telemetry Board Bring-up</h3>
<p>I worked on bringing up and testing an embedded telemetry PCB based on the ATSAMC21G18A-AUT microcontroller. The work included JTAG debugging, fault identification, component rework and interface-level verification, including SPI, I²C and CAN. This developed my understanding of the gap between a schematic, a populated board and functioning firmware.</p><h3>🧩 Digital Logic &amp; FPGA Design</h3>
<p>My digital-design work includes Verilog and VHDL, finite-state machines, sequential logic and FPGA development using Xilinx Vivado. During VLSI training, I designed an 8-bit ALU in Verilog; I continue developing my digital-design skills through coursework and satellite-team FPGA work.</p><hr />
<a name="embedded-work"></a>
<h2>💻 Embedded Systems &amp; Verification</h2><h3>🧪 Hardware-in-the-Loop Firmware Testing</h3>
<p>I developed a workflow that connects GitHub Actions to an STM32 board through a Raspberry Pi, a self-hosted runner and an ST-LINK programmer. The aim was to make firmware deployment repeatable and remotely accessible, using UART communication and Linux automation to reduce manual flashing and testing effort. This project combines embedded development with CI/CD and hardware verification.</p>
<p><a href="https://github.com/AniMB/hardware_in-loop-testing"><strong>🔗 Project repository</strong></a></p><h3>🩺 TNBC — Patient Monitor Firmware Prototype</h3>
<p>An embedded systems research prototype designed around an nRF52840 and FreeRTOS. It organizes sensor acquisition, display, telemetry, storage and power monitoring into separate scheduled tasks, with event-driven processing, bounded buffers and mechanisms for maintaining data integrity between sessions.</p>
<p>The firmware compiles for the target platform and its core logic has passed host-side unit tests. Physical bench verification is still pending. This is a research prototype, not a validated or certified medical device, and is <strong>not for clinical use</strong>.</p>
<p><a href="https://github.com/AniMB/TNBC"><strong>🔗 Project repository</strong></a></p><h3>📈 STM32 Signal Measurement &amp; Control</h3>
<p>Using register-level Embedded C on the STM32F051x8, I configured system clocks, GPIO, timers, ADC and DAC peripherals. I implemented interrupt-driven frequency measurement and ADC-to-DAC signal processing, with a push-button-driven signal selection mechanism. The SPI OLED interface was developed for live measurement display; display integration remains in progress.</p>
<p><a href="https://github.com/AniMB/ece355_PWM_control_ba"><strong>🔗 Project repository</strong></a></p><h3>📨 Embedded C++ Message Sharing</h3>
<p>I built a C++ library to exchange messages between threads while following embedded development principles. The project explores how concurrent software components can exchange data through a shared messaging abstraction instead of relying on tightly coupled direct calls.</p>
<p><a href="https://github.com/AniMB/Embedded_MessageSharing"><strong>🔗 Project repository</strong></a></p><h3>⚙️ SENTINEL — Concurrent Linux Systems</h3>
<p>A systems-programming lab project centered on collecting and processing data from multiple sensor-reporting processes. I worked with Linux process creation, pipes, a shared work queue, worker threads, mutexes and semaphores to coordinate communication and concurrent processing. GNU Make, GCC and automated tests supported a modular implementation and verification workflow.</p><hr />
<a name="research-work"></a>
<h2>🔬 Research &amp; Automation</h2><h3>🏭 Industrial Process Pump Test Automation</h3>
<p>During my Process Pumps internship, I developed Python-based automation for pump testing using Arduino sensor acquisition, a graphical interface, data logging and visualization. The system was intended to reduce repetitive manual test procedures and streamline the conversion of measured sensor data into useful engineering reports.</p>
<p><a href="https://github.com/AniMB/ProcessPumps_Automation"><strong>🔗 Project repository</strong></a></p><h3>🧫 Visual Chromatography Automation</h3>
<p>Our team developed a Raspberry Pi-based cyber-physical system for automating steps in visual chromatography. I worked with MicroPython, multiple sensing inputs and JavaScript-based web functionality to connect physical measurements with a digital user interface.</p>
<p><a href="https://github.com/AniMB/visual-chromatography"><strong>🔗 Project repository</strong></a></p><h3>🛠️ Hovercraft Mechatronics Platform</h3>
<p>I worked on the electronics and control of a student hovercraft project involving two brushless DC motors and four servo motors controlled by an Arduino. My contributions covered circuitry, motor control, direction control and CAD-based component development using CATIA V5.</p><hr />
<a name="energy-work"></a>
<h2>⚡ Energy &amp; System Design</h2><h3>🔋 Rural Power Distribution Optimization</h3>
<p align="center">
  <img src="assets/rural-distribution-concept.png" width="100%" alt="Project concept diagram showing a rural feeder with voltage regulators, STATCOM, TCSC, batteries, distributed solar and remote monitoring">
</p>
<p align="center"><sub>Conceptual layout of the proposed rural distribution modernization strategy</sub></p><p>Our project developed a staged modernization strategy for a <strong>25 kV rural distribution feeder</strong> by combining reactive-power compensation, distributed solar generation, battery energy storage and remote monitoring. My analysis evaluated a 1 MVAr STATCOM and estimated approximately 10% lower upstream current when correcting power factor from 0.90 to unity under the assumed peak-load conditions.</p>
<p>The project also considered lifecycle economics using a 25-year discounted cash-flow analysis, staged capital expenditure and the potential to defer feeder reconductoring. These are engineering-study results based on modeled assumptions, not measured field performance.</p><h3>☀️ Sola Magna — Agentic AI for Solar System Design</h3>
<p>We developed an eight-agent design workflow to evaluate an off-grid residential solar system supporting a 400 A service, including solar generation, energy storage and a backup generator. Parallel agents evaluated generation, equipment selection, costs and overall feasibility. We implemented an n8n workflow that updated the bill of materials as design parameters changed.</p>
<p>🏆 <strong>Result:</strong> Second place in the project competition.</p><hr />
<a name="toolkit"></a>
<h2>🛠️ Technical Toolkit</h2><table>
<thead>
<tr>
<th align="left">Engineering area</th>
<th align="left">Tools and technologies</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">⚡ Electrical &amp; PCB design</td>
<td align="left">KiCad, circuit schematics, multilayer PCB layout, soldering and board bring-up</td>
</tr>
<tr>
<td align="left">💻 Embedded firmware</td>
<td align="left">C, C++, MicroPython, STM32, RP2040, nRF52840, FreeRTOS</td>
</tr>
<tr>
<td align="left">🧩 Digital design</td>
<td align="left">Verilog, VHDL, FPGA, Xilinx Vivado, finite-state machines</td>
</tr>
<tr>
<td align="left">📡 Communication interfaces</td>
<td align="left">SPI, I²C, CAN, UART</td>
</tr>
<tr>
<td align="left">🔧 Verification &amp; instrumentation</td>
<td align="left">JTAG, ST-LINK, oscilloscopes, logic analyzers, multimeters, DC power supplies, function generators</td>
</tr>
<tr>
<td align="left">⚙️ Systems &amp; automation</td>
<td align="left">Linux, Git, GitHub Actions, GNU Make, Python, MATLAB, SQL</td>
</tr>
</tbody>
</table><hr />
<p align="center">
  <strong>Interested in designing, integrating and validating engineering systems.</strong>
</p>
<p align="center">
  <a href="https://www.linkedin.com/in/animishmurthy/">🤝 Let's connect on LinkedIn</a>
</p>