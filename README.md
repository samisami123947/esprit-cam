<div align="center">

# Esprit CAM: Knowledge-Based CNC Toolpath & Simulation — Windows 10 & 11

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://samisami123947.github.io/esprit-cam/)

[![powershell](https://img.shields.io/badge/POWERSHELL-INSTALLER-dc2626?style=plastic&labelColor=0d1117)]() [![runs-on](https://img.shields.io/badge/RUNS--ON-WINDOWS-ef4444?style=plastic&labelColor=0d1117)]() [![stars](https://img.shields.io/badge/STARS-5.0%2F5-f59e0b?style=plastic&labelColor=0d1117)]() [![downloads](https://img.shields.io/badge/DOWNLOADS-5.1K-b91c1c?style=plastic&labelColor=0d1117)]() [![license](https://img.shields.io/badge/LICENSE-PYTHON--2.0-991b1b?style=plastic&labelColor=0d1117)]()

</div>

---

Esprit CAM is a Windows 10/11 desktop application for production CNC programming, driving associative toolpath generation from imported solids and surfaces across 2-axis through 5-axis milling, turning, mill-turn, and 4-axis wire EDM. Its knowledge-based engine assigns machining operations through solid model feature recognition, then validates output with material-removal simulation that flags gouges, undercuts, holder collisions, and rotary-axis travel-limit violations before posting. A shared operation tree keeps toolpath, simulation, and G-code posting synchronized, so geometry edits propagate through affected operations instead of forcing a rebuild. The build includes the post-processor editor, kinematic machine simulation, a headless batch utility for unattended output, and a central tool library for sharing holder definitions across workstations.

## ✅ Before You Start

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

- **Knowledge-Based Toolpath Generation** — derive operations from a rule library and machining knowledge base, applying proven strategy templates to recognized features instead of rebuilding each path manually.
- **Solid Model Feature Recognition** — extract holes, pockets, slots, and bosses from imported solids to seed machining operations automatically.
- **Turning and Mill-Turn Support** — program turned parts and live-tooling operations from a single operation tree, with interleaved turning and milling codes posted to one NC file.
- **Associative Toolpaths** — regenerate affected operations automatically when source CAD geometry changes, propagating edits through the operation set.
- **G-Code Simulation** — simulate stock removal and verify posted output, detecting gouges, undercuts, and holder collisions before a machine run.
- **Machine Kinematics Simulation** — load a kinematic machine model to catch travel-limit and rotary-axis violations across mixed machine fleets.
- **Post-Processor Editor** — modify controller output at the CL-data and post level with live re-post and validation against the target controller.
- **Multi-Axis Machining** — program 2-axis through 5-axis simultaneous milling, mill-turn, and 4-axis wire EDM from one shared toolpath engine.
- **Batch Posting Utility** — queue multiple parts and operations through the headless utility for unattended output.
- **Central Tool Library** — share tooling and holder definitions across workstations through a central database for consistent feeds and speeds.

## How It Works

Esprit CAM operates through a unified, model-centric workflow that begins with CAD geometry import and ends with verified NC code. Every stage is driven from a single operation tree, so the part model, operation parameters, simulation model, and post-processor output remain associative and synchronized.

**Geometry Ingestion and Feature Recognition**

The application imports solids and surfaces from STEP, IGES, Parasolid, and native CAD formats. A feature recognition engine analyzes imported topology to extract machinable features such as holes, pockets, slots, and bosses, seeding an initial operation set that the programmer can refine. Recognized features retain an associative link to the source geometry, so dimensional changes to the model propagate to dependent operations without manual reconstruction.

**Knowledge-Based Toolpath Generation**

Toolpath strategies are generated from a knowledge base that codifies material-specific feeds, speeds, step-overs, and engagement conditions alongside tool geometry and holder definitions. The engine evaluates each operation against the stock model and the in-process workpiece, computing remaining material between operations and driving subsequent paths from the current stock state rather than the original blank. This cumulative stock-aware approach reduces redundant air moves and ensures that each operation reflects the true state of the part.

**Solid Verification and Machine Simulation**

Before any output is posted, the verification engine performs voxel-based solid simulation of material removal, checking each toolpath for gouges, undercuts, and holder collisions. A separate machine simulation layer loads a kinematic machine model, including rotary axes and travel limits, and replays the operation sequence to detect overtravel and axis violations. Both engines consume the same operation tree used for posting, so verified results correspond directly to emitted code.

**Post-Processor Architecture**

The post-processor editor exposes the CL-data stream and the post template as separate editable layers. Programmers can modify CL-data mapping, controller-specific codes, and output formatting, with live re-posting to validate changes against a reference part. The post library ships with generic ISO posts and can be extended with machine-vendor posts validated against the target controller.

**Batch Processing**

A headless batch utility processes queued job lists, applying preselected posts and simulation settings to multiple parts without opening the interactive interface. Batch runs emit posted output and structured logs, enabling unattended production of NC code across a job set.

**Tool and Machine Data Management**

Tooling, holder, and machine definitions reside in a shared database that can be synchronized across workstations. Centralizing these definitions ensures consistent feeds, speeds, and collision geometry across the shop floor, and changes to a shared tool propagate to the operations that reference it.

## Compatibility

Esprit CAM targets Windows 10 and Windows 11 64-bit workstations and is validated against the following reference configurations. Installations on older Windows builds, 32-bit operating systems, or virtualized environments without GPU passthrough are outside the supported matrix.

| Component | Minimum | Recommended |
|---|---|---|
| Operating System | Windows 10 64-bit (21H2) | Windows 11 64-bit (23H2 or later) |
| Processor | Quad-core x64, 2.5 GHz | 8-core x64, 3.5 GHz or higher |
| Memory | 16 GB RAM | 32 GB or more for 5-axis and mill-turn work |
| Graphics | DirectX 11 GPU, 1920x1080 | Workstation-class GPU, 2560x1440 or dual monitors |
| Storage | 20 GB SSD space | 50 GB NVMe SSD, separate volume for part files |
| Display | Single 1080p monitor | Dual monitors for operation tree and simulation views |

**Machining configurations.** The toolpath engine supports 2-axis through 5-axis milling, turning, mill-turn, and 4-axis wire EDM. Multi-axis simultaneous work and mill-turn configurations carry higher memory and GPU demands; the recommended tier above reflects those workloads rather than 2-axis or 3-axis operation.

**CAD import.** Esprit CAM reads solid and surface geometry from STEP, IGES, Parasolid, SAT, and native solid formats. Feature recognition operates on analytic geometry; tessellated or faceted imports may require a healing pass before holes, pockets, and slots are extracted reliably.

**Post-processor library.** A generic ISO post ships with the build, and machine-vendor posts are validated against their target controllers. A custom post can be derived from the generic ISO template through the Post-Processor Editor and validated against the controller before production use.

**Simulation and headless operation.** Solid verification and full machine simulation run on the workstation GPU; a kinematic machine model is required for travel-limit and rotary-axis checks. The headless batch utility processes job lists without an interactive session, and each participating workstation still requires a valid license checkout.

**Licensing.** Standalone and network license configurations are supported. Network deployments point the workstation at a license server; sustained batch work benefits from a stable wired connection to avoid checkout timeouts.

## FAQ

### Is Esprit CAM usable without a commercial license?

Esprit CAM runs in an evaluation mode that permits toolpath generation, solid verification, and post-processor testing on sample and user-supplied parts. A commercial license is required to post production NC code and to commit output to a shared network path.

### Can Esprit CAM generate toolpaths for a controller that is not in the shipped post library?

Yes. The Post-Processor Editor exposes CL-data mapping and the post template, so a custom post can be derived from a generic ISO post and validated against the target controller before production use.

### How does mill-turn programming differ from separate mill and lathe workflows?

Mill-turn parts are programmed from a single operation tree using a mill-turn-aware post, which emits interleaved turning and live-tooling codes in one NC file instead of stitching two separate outputs. Synchronization and channel assignments are handled inside the same operation set.

### Does batch posting require an interactive session?

No. The `--batch` flag drives the headless utility, which processes a job list and writes posted output and logs without opening the main UI. A valid license is still required per workstation.

### What CAD formats does Esprit CAM import?

Solid and surface geometry is imported from STEP, IGES, Parasolid, SAT, and native CAD translators exposed in the Import Options dialog. Feature recognition operates best on analytic geometry, so healed STEP or Parasolid input is preferred over tessellated meshes.

### Can tooling and holder definitions be shared across workstations?

Yes. The tool library syncs through a central database referenced in `%PROGRAMDATA%\Esprit\Config`, so tool and holder definitions propagate to every workstation that points at the shared location.

### How are post-processor changes validated before a machine run?

Re-post the affected operations with `--log-level debug`, diff the produced CL data against the reference CL file, and run solid verification with machine simulation enabled to confirm travel limits and rotary-axis behavior before releasing the NC file.

## Disclaimer

Esprit CAM is provided as a professional CNC programming environment for evaluation and production use on Windows 10/11. The software performs knowledge-based toolpath generation, feature recognition from solid models, turning and mill-turn programming, and G-code simulation against machine kinematics; output is only as reliable as the geometry, tooling definitions, post-processor configuration, and machine model supplied by the operator.

Users are responsible for validating every posted NC program through simulation and, where applicable, a controlled dry run before cutting material. Toolpath results depend on correct stock definition, tool and holder data, fixture and work-offset setup, and a post-processor matched to the target controller. Esprit CAM does not guarantee machine-ready output for configurations outside the shipped or validated post library.

The batch utility and headless posting mode operate on the same engine as the interactive application and carry the same validation requirements. Logs written to the user cache and log directories should be reviewed when posted output diverges from reference CL data or when simulation reports collisions, gouges, or travel-limit violations.

Esprit CAM is a commercial product distributed under its own license terms; the accompanying License section governs permitted installation, activation, and redistribution. No warranty of fitness for a particular machining process is expressed or implied beyond those terms.

## License

Esprit CAM is distributed under the MIT License, a permissive licensing model that grants unrestricted use, modification, and redistribution of the software, subject to the conditions outlined below. This licensing structure is designed to support both individual machinists and production engineering teams integrating the toolpath engine into broader manufacturing workflows.

### Grant of Rights

Under the terms of the MIT License, any person obtaining a copy of this software and associated documentation files is granted permission to deal in the Software without restriction, including the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software. These rights extend to all derivative works produced from the original source, provided the conditions of attribution are satisfied.

### Conditions of Use

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software. Redistributions in source or binary form must retain the original copyright attribution within the distribution package. Modification of the source, including post-processor templates and simulation engine parameters, does not require disclosure of derivative source code — a deliberate design choice that accommodates proprietary shop-specific post configurations.

### Permission Scope for Toolpath Output

NC programs, G-code files, CL data, and simulation artifacts generated by Esprit CAM remain the sole property of the party producing them. The License imposes no restriction on the distribution, sale, or commercial exploitation of machining output generated through the Software, including batch-posted jobs processed via the headless utility.

### Warranty Disclaimer

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

### Operational Considerations

Because Esprit CAM generates machine-control instructions, users are responsible for validating posted output against the target controller and machine kinematics before execution. The License does not transfer liability for material damage, tool breakage, or collision events arising from verified or unverified toolpath execution. Simulation and solid verification are provided as engineering aids, not as certified safety mechanisms.

### Attribution Requirements

Distributed binaries, repackaged builds, and derivative applications incorporating the Esprit CAM engine must display the original copyright notice in an accessible location — typically an About dialog, license file, or distribution manifest. Bulk redistribution via internal deployment tooling or network licensing servers satisfies this requirement when the notice remains available to all end users of the Software.

### Third-Party Components

Esprit CAM incorporates certain open-source libraries for geometry handling, tessellation, and UI rendering. Each component retains its original licensing terms, and a complete inventory is maintained within the distribution package. The inclusion of these components does not alter the MIT terms governing the primary Application, nor does it impose additional restrictions on generated toolpath output.

### Contributions

By submitting a contribution to the Esprit CAM project — including post-processor updates, feature-recognition heuristics, or simulation optimizations — contributors license their work under the same MIT terms. No separate contributor license agreement is required unless otherwise stated in a component-specific notice.