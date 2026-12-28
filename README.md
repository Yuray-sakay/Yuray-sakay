<p align="center"><img src="assets/banner.png" width="100%" alt="Juraj Sekej — automation, AI and robotics"></p>

<p align="center"><strong>Artificial Intelligence · Automation · Robotics · Software Development · Digital Transformation</strong></p>

I build tools that automate project setup and keep my local AI models backed up. I also write Python code to control a Raspberry Pi robot.

My approach draws on **14+ years in strategic procurement and operations** across Europe and North America. I trace how information moves through a process, where delays occur and which decisions need human review. That last question also guides my work with AI agents.

<p align="center"><a href="#featured-projects">Featured&nbsp;projects</a> · <a href="#ai-agents-and-harness-engineering">AI&nbsp;agents</a> · <a href="#research-and-experimentation">Research</a> · <a href="#additional-projects">Other&nbsp;projects</a> · <a href="#technology-stack-and-development-toolchain">Tools</a> · <a href="#engineering-approach">Approach</a> · <a href="https://www.linkedin.com/in/juraj-sekej-1ab5a1196/">LinkedIn</a></p>

<a name="featured-projects"></a>

## <img src="assets/projects.svg" width="24" alt=""> Featured projects

### AVAIR - Autonomous Vehicle AI Robot

`Public` · Robotics · Embedded Linux · Python

I started AVAIR to learn how Python commands translate into motion. I assembled a SunFounder PiCar-X with a Raspberry Pi 5 and Robot HAT V4, configured Raspberry Pi OS and used VS Code Remote – SSH to work on motor calibration and control.

<p align="center"><img src="assets/AVAIR.webp" width="560" alt="AVAIR on the workbench with its camera, ultrasonic sensor and Raspberry Pi 5"></p>

**I tested keyboard driving and steering on the vehicle.** This gave me a baseline for assisted driving and autonomous navigation.

Hardware testing is paused after a boot failure, pending recovery or replacement of the Pi.

[Repository](https://github.com/Yuray-sakay/PiCar-X.V2-Raspberry-Pi5) · [Engineering journal](https://github.com/Yuray-sakay/PiCar-X.V2-Raspberry-Pi5/blob/main/PROJECT_STATE.md) · [Incident report](https://github.com/Yuray-sakay/PiCar-X.V2-Raspberry-Pi5/blob/main/docs/incidents/2026-12-20-rpi5.md)

<details>
<summary><strong>Engineering roadmap · from manual control to autonomous navigation</strong></summary>

- **Motion control** — Separate steering and speed commands from hardware drivers so I can test control logic without powering the motors.
- **Perception and navigation** — Combine camera frames with ultrasonic distance readings to detect obstacles and plan a path.
- **Fault handling** — Add an emergency stop and a watchdog. Measure stopping time after a lost connection.
- **Edge AI and telemetry** — Compare onboard and remote inference latency while monitoring battery voltage and CPU temperature.
- **Integration testing** — Repeat the same steering, braking and sensor tests after software or hardware changes.

</details>

<p align="center"><img src="assets/trace.svg" width="880" alt=""></p>

### Automated AI Model Archiving & Management

`Private` · Linux Mint · Python · Bash · systemd

A single AI model can have several GGUF variants, each taking up gigabytes. I needed to distinguish useful variants from duplicate downloads and keep a separate backup up to date.

We built a custom action for Nemo, the Linux Mint file manager. Once a download finishes, I right-click its folder in `~/Downloads` and choose **Move model to AI Incoming**. Our script moves the folder to `_incoming` on ARCH-TEMP and marks it ready for scanning.

<p align="center"><img src="assets/model-workflow.png" width="640" alt="The Nemo action moves Qwen-2B from Downloads to _incoming. Every ten minutes, the workflow checks for duplicates, sorts new models into Qwen/GGUF on ARCH-TEMP and copies them to the SAMSUNG external SSD."></p>

**One working copy, one backup.** With both drives mounted, the workflow checks for duplicates every ten minutes. It sorts new models by family and format on **ARCH-TEMP**, then copies missing models to the **SAMSUNG external SSD**. LM Studio uses the local files.

We packaged the workflow so I can restore it after a Linux Mint reinstall or set it up on another Linux Mint computer. I checked the package against the reference archive. **All 84 deployment files matched.**

<details>
<summary><strong>From Downloads to the external SSD · step by step</strong></summary>

**1. Download a model.** I save all files for one variant in a single folder under `~/Downloads`. The eight GGUF options below range from 1.70 GB to 3.90 GB. Similar names can refer to different versions worth keeping.

<p align="center"><img src="assets/model-variants.webp" width="520" alt="Eight GGUF download options with different quantization levels and file sizes"></p>

**2. Hand the folder to the automation.** In Nemo, I right-click the downloaded model folder and select **Move model to AI Incoming**.

<p align="center"><img src="assets/AI-Incoming-Nemo.png" width="365" alt="Nemo right-click menu with an arrow pointing to Move model to AI Incoming. The command label is translated into English."></p>

We added a `.nemo_action` file that passes the selected folder to Bash. Bash calls a Python script to stage the transfer and check that the file paths and sizes match. It then adds a `.ready` marker and moves the folder into `/media/yuray/ARCH-TEMP/AI_models/_incoming/`.

Bash logs the result and sends a desktop notification. The next scan looks for `.ready`. Downloading files or pasting a folder into `_incoming` alone does not create that marker.

**3. Check both drives.** In v2.3, a single systemd user timer schedules sorting and archive sync every ten minutes. Before scanning, the job checks that ARCH-TEMP and SAMSUNG are mounted, the master inventory is available and the required components are in place. If either drive is unavailable, the job stops before sorting.

**4. Check for duplicates.** The scanner compares the file sizes and SHA-256 hashes in each ready folder against the master archive inventory. A shared registry lets it reuse hashes for unchanged files.

- **Incomplete downloads** stay in `_incoming` until the ready marker is present and temporary files are gone.
- **Matching content** goes to `_incoming/_duplicates` for manual review, even if the folder names differ.
- **Unknown families, ambiguous formats and naming conflicts** go to `_incoming/_review`. The workflow excludes both review folders from the archive.

**5. Sort and move locally.** The router reads the model family from the folder name and the format from the file extensions. It moves a new model to `/media/yuray/ARCH-TEMP/AI_models/<family>/<format>/<model>/`. Archive sync then refreshes both inventories.

<p align="center"><img src="assets/model-folders.webp" width="820" alt="Nemo folder layout with Embeddings, Gemma, _inventory, Llama, Mistral, Other, Qwen and Vision"></p>

**6. Back up to the external SSD.** After sorting, the same job checks the local library for models missing from the archive. It skips matching content and blocks overwrites. It copies missing models to `/media/yuray/SAMSUNG/AI-Models/_staging/` and checks that the source stayed unchanged and the file paths and sizes match.

After those checks, the job moves the copy to `/media/yuray/SAMSUNG/AI-Models/<family>/<format>/<model>/` and updates the master inventory. **The working copy stays on ARCH-TEMP.**

</details>

<details>
<summary><strong>Two more right-click actions for LM Studio</strong></summary>

We added two optional commands to Nemo. The selection determines which one appears.

**Right-click one or more sorted GGUF files** and choose **Add model to LM Studio**. The action creates symbolic links to the working files, so LM Studio can use them without a third copy.

<p align="center"><img src="assets/LM-Studio-Add.png" width="232" alt="Nemo context menu with Add model to LM Studio highlighted. The command label is translated into English."></p>

**Right-click empty space in a folder** with nothing selected and choose **Refresh models in LM Studio**. The action checks where the links point and moves confirmed broken link sets out of the library.

<p align="center"><img src="assets/LM-Studio-Refresh.png" width="275" alt="Nemo context menu with Refresh models in LM Studio highlighted. The command label is translated into English."></p>

Both commands work independently of the scheduled backup.

</details>

<details>
<summary><strong>Linux Mint recovery and verification</strong></summary>

- **AI Model Workflow v2.3** restores the Nemo action, sorting, inventories, archive synchronization and timer.
- **LM Studio + Nemo v1.1** adds commands to link selected GGUF files and refresh the LM Studio library. It can also run independently.

To reuse the setup, I configure the storage paths and restore the model files from a separate backup.

We tested installation and recovery in isolation. Deployment on a second physical computer remains unverified.

</details>

<p align="center"><img src="assets/trace.svg" width="880" alt=""></p>

### EPM – Engineering Portfolio Management

`In development` · Developer tools · Python · GTK 3

I wanted to develop and explore ideas freely before deciding which projects to register. Turning an experiment into a project meant repeating the same setup steps in Git, VS Code and GitHub.

We mapped the setup steps, decided which ones should be optional and built a right-click action in Nemo. I choose **EPM – Register / Update Project** on a folder, and EPM opens the appropriate form.

<p align="center"><img src="assets/EPM-Nemo.png" width="365" alt="Nemo context menu with EPM – Register / Update Project highlighted below Move model to AI Incoming. The adjacent command has been translated into English."></p>

EPM suggests project details from the folder contents. **I choose which steps to automate** and can register a project locally without publishing it on GitHub.

**All 9 tests passed for EPM 0.2.** We tested it with local Git remotes and a simulated GitHub Projects API.

<details>
<summary><strong>How the right-click action works</strong></summary>

We created `epm.nemo_action` to pass one selected folder to Python. The script checks the project files and Git status, looks up the folder path in a local JSON registry and opens the appropriate GTK form.

<p align="center"><img src="assets/EPM-action.png" width="640" alt="Right-click a folder in Nemo and choose EPM – Register / Update Project. A new project opens the registration form. A registered project opens its saved details."></p>

We also added a VS Code task that opens the same form for the current workspace folder.

</details>

<details>
<summary><strong>Registration and update forms</strong></summary>

**Register a new project**

EPM suggests a name, description and technology from the folder, README and source files. I can initialize Git, create a README and `.gitignore`, add the folder to my VS Code workspace, create a GitHub repository or add a draft card to GitHub Projects.

<p align="center"><img src="assets/EPM-register.webp" width="480" alt="EPM registration form with optional Git, VS Code workspace and GitHub actions"></p>

**Update an existing project**

The same command loads the saved details for a registered folder. I can update the description and status locally. After the first commit, I use VS Code Source Control for subsequent commits and pushes.

<p align="center"><img src="assets/EPM-update.webp" width="480" alt="EPM update form for an existing test project with a reminder to use VS Code Source Control"></p>

</details>

<p align="center"><img src="assets/trace.svg" width="880" alt=""></p>

### Base62 – URL Shortener & Link Analytics

`Public` · Running locally · FastAPI · SQLite · JavaScript

Base62 began as a command-line encoding exercise in a tutorial. I realized I could use the codes to make long URLs easier to share, so I built a web app that shortens links and tracks clicks.

<p align="center"><img src="assets/Base62.jpg" width="560" alt="Base62 home screen with the custom short code field and a separate lookup form"></p>

I can change the destination without replacing a link I’ve already shared. Looking up the destination leaves the click count unchanged.

**144 tests passed during migration.** All existing links and click counts were preserved.

[Repository](https://github.com/Yuray-sakay/Base62) · [Interactive API guide](https://github.com/Yuray-sakay/Base62#interactive-api-documentation)

<details>
<summary><strong>Migration and API validation</strong></summary>

The command-line encoder turned `10` into `A`, while the web app produced `a`. Changing the alphabet could break existing links. I kept the web app’s case-sensitive alphabet, verified every migrated database record and tested redirects on a copy.

I use Swagger UI to send requests and ReDoc to inspect the OpenAPI specification. A regression test should check both the HTTP response and the database.

- `GET /{code}` redirects to the destination and adds one click.
- `GET /lookup/{code}` returns the destination without changing the count.

</details>

<p align="center"><img src="assets/trace.svg" width="880" alt=""></p>

### Freya – OpenClaw Personal AI Assistant

`Private` · Local AI Agent Harness

**Which notes does a personal assistant use to answer a question?** I verified that Freya’s local OpenClaw gateway was running and prepared synthetic notes to test retrieval without exposing personal information.

Next, I’ll check which relevant passages Freya retrieves and which it misses.

<a name="ai-agents-and-harness-engineering"></a>

## <img src="assets/agents.svg" width="24" alt=""> AI agents and harness engineering

I use OpenAI Codex and GitHub Copilot in VS Code and the terminal to break down requirements, compare implementations, generate tests and review changes.

An **agent harness** controls the context an agent receives, the tools it can use and how its output is checked. For example, when reviewing a Base62 change, I check both the destination the API returns and the click count it leaves in the database.

<details>
<summary><strong>Planned agent evaluation</strong></summary>

I plan to repeat the same tasks with different repository instructions, tool permissions and models. I’ll compare single-agent and coordinated workflows, local and hosted inference, and the points where human review catches errors.

I’ll measure first-pass correctness, retries, total tokens and cost per accepted result.

</details>

<a name="research-and-experimentation"></a>

## <img src="assets/research.svg" width="24" alt=""> Research and experimentation

`Private` · 2 research repositories

**AI Language Efficiency Research** · Can a longer, more precise prompt reduce total cost by avoiding retries? My Slovak–English pilot informs a planned comparison across the EU’s 24 official languages. I’ll measure task accuracy and total tokens per successful result.

**Local AI Hardware Benchmarking** · I measured memory bandwidth and prepared an inference benchmark to compare response latency and throughput across hardware configurations.

<a name="additional-projects"></a>

## <img src="assets/labs.svg" width="24" alt=""> Additional projects

`Private` · 5 projects

- **VPN Watchdog · Automation and Notifications** — NordVPN monitoring with systemd and a Cinnamon applet. Deployment verification is pending.
- **Docker Development Lab** — Reproducing startup failures when a Node.js service connects before MySQL is ready.
- **Linux Mint Development Environment** — Checking tool versions and creating isolated Python environments.
- **Raspberry Pi Pico 2 W Lab** — First MicroPython LED test prepared for hardware validation.
- **Philosophical AI Companion** — Offline retrieval from study notes, with source passages for review.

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

My PRINCE2 Foundation training informs how I define scope and acceptance criteria. I record a working baseline, test each change against it and document failures so I can reproduce them. For automation, I look for a measurable operational result, such as fewer manual steps or fewer retries.

<p align="center"><a href="https://www.linkedin.com/in/juraj-sekej-1ab5a1196/"><strong>Connect on LinkedIn</strong></a> · Slovakia · <a href="#featured-projects">Back&nbsp;to&nbsp;projects</a></p>
