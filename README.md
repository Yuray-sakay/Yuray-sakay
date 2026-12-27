# ![Juraj Sekej — an automated production line, a neural network and a robotic arm beside AVAIR](assets/banner.png)

**Artificial Intelligence | Automation | Robotics | Software Development | Digital Transformation**

I build software that automates work, from managing local AI models to controlling a Raspberry Pi vehicle. **How can I verify the decisions these systems make?** That question also drives my work with AI agents.

My approach draws on 14+ years in strategic procurement and operations across Europe and North America. In digital transformation, I start by tracing how information moves between people and systems, where delays occur and which decisions need human review.

[Projects](#featured-projects) · [AI agents](#ai-agents-and-harness-engineering) · [Research](#research-and-experimentation) · [Tools](#technology-stack-and-development-toolchain) · [LinkedIn](https://www.linkedin.com/in/juraj-sekej-1ab5a1196/)

<a name="featured-projects"></a>

## <img src="assets/projects.svg" width="24" alt=""> Featured projects

### AVAIR - Autonomous Vehicle AI Robot

`Public` · Robotics · Embedded Linux

AVAIR is my robotics platform for developing assisted driving and, ultimately, autonomous navigation. It pairs a Raspberry Pi 5 with a SunFounder PiCar-X and Robot HAT V4.

<p align="center"><img src="assets/AVAIR.webp" width="520" alt="AVAIR on the workbench with its camera, ultrasonic sensor and Raspberry Pi 5"></p>

I assembled the vehicle, configured Raspberry Pi OS and used VS Code Remote – SSH to work on Python motor calibration and control. **I tested keyboard driving and steering on the vehicle.** Hardware testing is paused after a boot failure, pending recovery or replacement of the Pi.

<details>
<summary><strong>Engineering roadmap · from manual control to autonomous navigation</strong></summary>

- **Motion control** — Separate steering and speed commands from hardware drivers so I can test control logic without powering the motors.
- **Perception and navigation** — Combine camera frames with ultrasonic distance readings to detect obstacles and plan a path.
- **Fault handling** — Add an emergency stop and a watchdog. Measure stopping time after a lost connection.
- **Edge AI and telemetry** — Compare onboard and remote inference latency while monitoring battery voltage and CPU temperature.
- **Integration testing** — Repeat the same steering, braking and sensor tests after software or hardware changes.

</details>

[Repository](https://github.com/Yuray-sakay/PiCar-X.V2-Raspberry-Pi5) · [Engineering journal](https://github.com/Yuray-sakay/PiCar-X.V2-Raspberry-Pi5/blob/main/PROJECT_STATE.md) · [Incident report](https://github.com/Yuray-sakay/PiCar-X.V2-Raspberry-Pi5/blob/main/docs/incidents/2026-12-20-rpi5.md)

### Base62 – URL Shortener & Link Analytics

`Public` · Running locally · **144 tests passed during migration**

Base62 started as a command-line encoder. I expanded it into a full-stack application with FastAPI, SQLite and JavaScript. Users can create custom short links, edit destinations and track clicks. Looking up a destination leaves the counter unchanged.

<p align="center"><img src="assets/Base62.jpg" width="520" alt="Base62 home screen with the custom short code field and a separate lookup form"></p>

<details>
<summary><strong>Migration and API validation</strong></summary>

The CLI encoded `10` as `A`, while the web app produced `a`. I kept the web app’s case-sensitive alphabet, verified every migrated database record and tested redirects on a copy. All existing links and click counts were preserved.

I use Swagger UI to send requests and ReDoc to inspect the OpenAPI specification. A regression test should check both the HTTP response and the database. A successful `GET /{code}` redirect adds one click. A `GET /lookup/{code}` request adds none.

</details>

[Repository](https://github.com/Yuray-sakay/Base62) · [Interactive API guide](https://github.com/Yuray-sakay/Base62#interactive-api-documentation)

![](assets/trace.svg)

### Automated AI Model Archiving and Management

`Private` · Workflow automation

I use Python, Bash and systemd timers to inventory, route and archive GGUF models. A shared SHA-256 registry helps identify duplicate files across storage locations. Nemo actions let me start an LM Studio import from the file manager.

**Verification** — I compared 84 deployment files with the reference archive and found no differences. This verifies file integrity only.

### Freya – OpenClaw Personal AI Assistant

`Private` · Local AI

I use Freya to explore how an assistant selects relevant context for a request. I verified the local OpenClaw gateway was running and prepared synthetic examples so I can test retrieval without exposing personal notes. My next evaluation will check which passages Freya selects and what it leaves out.

<a name="ai-agents-and-harness-engineering"></a>

## <img src="assets/agents.svg" width="24" alt=""> AI agents and harness engineering

I use OpenAI Codex and GitHub Copilot in VS Code and the terminal to break down requirements, compare implementations, generate tests and review changes.

The **agent harness** controls what context an agent receives, which tools it may use and how its output is checked. For Base62, a useful review asks whether a change preserves click counts as well as returning the expected response.

<details>
<summary><strong>Planned agent evaluation</strong></summary>

I plan to run the same tasks with different repository instructions, tool permissions and model choices. I’ll compare single-agent and coordinated workflows, local and hosted inference, and the points where human review catches errors. Measures include first-pass correctness, retries, total tokens and cost per accepted result.

</details>

<a name="research-and-experimentation"></a>

## <img src="assets/research.svg" width="24" alt=""> Research and experimentation

**AI Language Efficiency Research** · Can a more precise prompt use more tokens initially but reduce total cost by avoiding retries? My Slovak–English pilot informs a planned comparison across the EU’s 24 official languages, measuring task accuracy and total tokens per successful result.

**Local AI Hardware Benchmarking** · I measured memory bandwidth and prepared an inference benchmark to compare response latency and throughput across hardware configurations.

<a name="additional-projects"></a>

## <img src="assets/labs.svg" width="24" alt=""> Additional projects

- **VPN Watchdog · Automation and Notifications** — NordVPN monitoring with systemd and a Cinnamon applet. Deployment verification is pending.
- **Docker Development Lab** — Reproducing startup failures when a Node.js service connects before MySQL is ready.
- **Linux Mint Development Environment** — Checking tool versions and creating isolated Python environments.
- **Raspberry Pi Pico 2 W Lab** — First MicroPython LED test prepared for hardware validation.
- **Philosophical AI Companion** — Offline retrieval from study notes, with source passages for review.

Both research repositories and all five additional projects are private.

<a name="technology-stack-and-development-toolchain"></a>

## <img src="assets/tools.svg" width="24" alt=""> Technology stack and development toolchain

<details>
<summary><strong>Explore tools by domain</strong></summary>

| Domain | Tools and technologies |
| --- | --- |
| Local AI | OpenClaw · LM Studio · Ollama · llama.cpp · Hugging Face · GGUF |
| Coding agents | OpenAI Codex · Codex CLI · GitHub Copilot · GitHub Copilot CLI |
| Languages | Python · Bash · JavaScript · SQL |
| Web and APIs | HTML · CSS · Node.js · FastAPI · Uvicorn · Pydantic · REST · OpenAPI · Swagger UI · ReDoc |
| Data | SQLite · MySQL · JSON |
| Development | VS Code · Remote – SSH · Pylance · Python Debugger · uv |
| Version control and planning | Git · GitHub · GitHub CLI · GitHub Projects · GitHub Pull Requests and Issues |
| Containers | Docker · Docker Compose · Buildx · Docker Hub |
| Linux and automation | Linux Mint · Cinnamon · Raspberry Pi OS · systemd · Nemo |
| Robotics | Raspberry Pi 5 · PiCar-X · Robot HAT V4 · picar-x · robot_hat · vilib |
| Embedded lab | Raspberry Pi Pico 2 W · MicroPython (hardware validation pending) |
| Testing | pytest · unittest · HTTPX · FastAPI TestClient |

</details>

<a name="engineering-approach"></a>

## <img src="assets/process.svg" width="24" alt=""> Engineering approach

My PRINCE2 Foundation training informs how I define scope and acceptance criteria. I record a working baseline, test changes against it and document failures so I can reproduce them. For automation, I look for a measurable operational outcome, such as fewer manual steps or fewer retries.

[Connect on LinkedIn](https://www.linkedin.com/in/juraj-sekej-1ab5a1196/) · Slovakia
