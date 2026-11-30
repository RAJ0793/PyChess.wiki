<html>
<body>
<!--StartFragment--><h1><span>Developer Documentation</span></h1><blockquote><p><span>Technical documentation for developers contributing to, extending, debugging, and researching PyChess.</span></p></blockquote><p><strong><span>Project:</span></strong><span> PyChess</span><br><strong><span>Developer:</span></strong><span> RAJ0793</span><br><strong><span>Repository:</span></strong><span> </span><code><span>RAJ0793/PyChess</span></code><br><strong><span>Project Status:</span></strong><span> Active Development</span><br><strong><span>Primary Language:</span></strong><span> Python</span><br><strong><span>Python Version Used During Development:</span></strong><span> 3.12.10</span></p><div><hr></div><h2><span>Table of Contents</span></h2><ol start="1"><li><p><a href="#1-introduction"><span>Introduction</span></a></p></li><li><p><a href="#2-development-philosophy"><span>Development Philosophy</span></a></p></li><li><p><a href="#3-project-architecture"><span>Project Architecture</span></a></p></li><li><p><a href="#4-development-environment"><span>Development Environment</span></a></p></li><li><p><a href="#5-technology-stack"><span>Technology Stack</span></a></p></li><li><p><a href="#6-code-organization"><span>Code Organization</span></a></p></li><li><p><a href="#7-python-development"><span>Python Development</span></a></p></li><li><p><a href="#8-jarvis-engine-architecture"><span>Jarvis Engine Architecture</span></a></p></li><li><p><a href="#9-position-evaluation-and-pcp-research"><span>Position Evaluation and PCP Research</span></a></p></li><li><p><a href="#10-teacher-engine-integration"><span>Teacher Engine Integration</span></a></p></li><li><p><a href="#11-dataset-generation"><span>Dataset Generation</span></a></p></li><li><p><a href="#12-c-integration"><span>C++ Integration</span></a></p></li><li><p><a href="#13-rust-integration"><span>Rust Integration</span></a></p></li><li><p><a href="#14-uci-protocol-integration"><span>UCI Protocol Integration</span></a></p></li><li><p><a href="#15-hardware-awareness"><span>Hardware Awareness</span></a></p></li><li><p><a href="#16-testing-and-validation"><span>Testing and Validation</span></a></p></li><li><p><a href="#17-debugging-and-performance-analysis"><span>Debugging and Performance Analysis</span></a></p></li><li><p><a href="#18-coding-standards"><span>Coding Standards</span></a></p></li><li><p><a href="#19-contribution-workflow"><span>Contribution Workflow</span></a></p></li><li><p><a href="#20-build-and-release-engineering"><span>Build and Release Engineering</span></a></p></li><li><p><a href="#21-security-and-reliability"><span>Security and Reliability</span></a></p></li><li><p><a href="#22-development-roadmap"><span>Development Roadmap</span></a></p></li></ol><div><hr></div><h1><span>1. Introduction</span></h1><p><span>PyChess is an open-source chess software project focused on chess gameplay, engine development, computational evaluation, and AI-assisted chess research.</span></p><p><span>The project combines conventional chess-engine infrastructure with experimental intelligent evaluation systems.</span></p><p><span>Its development direction includes:</span></p><ul><li><p><span>Chess gameplay and position management.</span></p></li><li><p><span>UCI-compatible chess-engine integration.</span></p></li><li><p><span>Jarvis, the project's intelligent chess-engine component.</span></p></li><li><p><span>Position evaluation and strategic analysis.</span></p></li><li><p><span>Machine-learning-based evaluation research.</span></p></li><li><p><span>Teacher-engine-based dataset generation.</span></p></li><li><p><span>Hardware-aware execution.</span></p></li><li><p><span>Native performance components.</span></p></li><li><p><span>Cross-platform development.</span></p></li></ul><p><span>PyChess is designed as an extensible software project rather than a single-purpose chess engine.</span></p><h2><span>1.1 Core Components</span></h2>
Component | Responsibility
-- | --
PyChess Application | Main chess software and application infrastructure
Jarvis | Chess-engine and intelligent-analysis component
PCP Bridge | Research and evaluation integration layer
Teacher Engines | Reference engines for evaluation and dataset generation
HardwareProfile | Hardware capability detection
Native Runtime | Planned performance-oriented C++ integration
Rust Components | Planned systems-level integration

<p><span>These are project configuration decisions and should be verified against the current installer script.</span></p><h2><span>20.2 Installer Requirements</span></h2><p><span>The installer should consider:</span></p><ul><li><p><span>Application files.</span></p></li><li><p><span>Required runtimes.</span></p></li><li><p><span>Configuration directories.</span></p></li><li><p><span>User data.</span></p></li><li><p><span>Model files.</span></p></li><li><p><span>Engine executables.</span></p></li><li><p><span>PATH integration.</span></p></li><li><p><span>Uninstallation behavior.</span></p></li></ul><h2><span>20.3 User Data Protection</span></h2><p><span>Uninstallation should clearly distinguish application files from user-generated data.</span></p><p><span>Users should be informed before personal game data, configuration, or datasets are removed.</span></p><h2><span>20.4 Release Validation</span></h2><p><span>Before publishing a release:</span></p><ul><li><p><span>Run automated tests.</span></p></li><li><p><span>Verify the installer.</span></p></li><li><p><span>Test installation on a clean environment.</span></p></li><li><p><span>Verify application startup.</span></p></li><li><p><span>Verify engine communication.</span></p></li><li><p><span>Check dependency availability.</span></p></li><li><p><span>Validate uninstallation.</span></p></li><li><p><span>Review release notes.</span></p></li></ul><div><hr></div><h1><span>21. Security and Reliability</span></h1><p><span>Security and reliability are important for a desktop application that may execute external engines and load model files.</span></p><h2><span>21.1 External Engine Execution</span></h2><ul><li><p><span>Validate executable paths.</span></p></li><li><p><span>Avoid unsafe shell command construction.</span></p></li><li><p><span>Handle process termination.</span></p></li><li><p><span>Apply reasonable timeouts.</span></p></li><li><p><span>Keep engine output isolated.</span></p></li><li><p><span>Avoid executing untrusted downloaded binaries.</span></p></li></ul><h2><span>21.2 Model Loading</span></h2><ul><li><p><span>Validate model metadata.</span></p></li><li><p><span>Check expected tensor shapes.</span></p></li><li><p><span>Handle corrupted files.</span></p></li><li><p><span>Avoid trusting unknown model sources.</span></p></li><li><p><span>Keep model loading errors recoverable.</span></p></li></ul><h2><span>21.3 Filesystem Operations</span></h2><ul><li><p><span>Avoid hard-coded user-specific paths.</span></p></li><li><p><span>Validate file locations.</span></p></li><li><p><span>Protect user data.</span></p></li><li><p><span>Handle permission errors.</span></p></li><li><p><span>Avoid silently overwriting existing files.</span></p></li></ul><h2><span>21.4 Failure Isolation</span></h2><p><span>A failure in an experimental research component should not unnecessarily crash the entire application.</span></p><p><span>Where practical, isolate optional components and provide clear error reporting.</span></p><div><hr></div><h1><span>22. Development Roadmap</span></h1><p><span>The following roadmap describes development directions, not guaranteed release commitments.</span></p><h2><span>Phase 1 — Core Infrastructure</span></h2><ul><li><p><span>Establish stable application architecture.</span></p></li><li><p><span>Improve subsystem separation.</span></p></li><li><p><span>Standardize configuration.</span></p></li><li><p><span>Improve diagnostics.</span></p></li><li><p><span>Expand automated testing.</span></p></li></ul><h2><span>Phase 2 — Chess Engine Integration</span></h2><ul><li><p><span>Strengthen engine management.</span></p></li><li><p><span>Improve UCI integration.</span></p></li><li><p><span>Validate reference-engine communication.</span></p></li><li><p><span>Build reproducible engine tests.</span></p></li></ul><h2><span>Phase 3 — Jarvis Evaluation</span></h2><ul><li><p><span>Refine position representation.</span></p></li><li><p><span>Improve feature extraction.</span></p></li><li><p><span>Develop evaluation validation.</span></p></li><li><p><span>Compare experimental models with reference evaluations.</span></p></li></ul><h2><span>Phase 4 — PCP Research</span></h2><ul><li><p><span>Implement and validate the PCP pipeline.</span></p></li><li><p><span>Improve dataset generation.</span></p></li><li><p><span>Establish evaluation benchmarks.</span></p></li><li><p><span>Investigate phase-aware evaluation.</span></p></li></ul><h2><span>Phase 5 — Native Runtime</span></h2><ul><li><p><span>Profile Python bottlenecks.</span></p></li><li><p><span>Introduce C++ components where justified.</span></p></li><li><p><span>Define stable interfaces.</span></p></li><li><p><span>Evaluate Rust integration where useful.</span></p></li></ul><h2><span>Phase 6 — Cross-Platform Reliability</span></h2><ul><li><p><span>Validate Windows support.</span></p></li><li><p><span>Develop Linux compatibility.</span></p></li><li><p><span>Investigate macOS compatibility.</span></p></li><li><p><span>Verify external engine availability and permissions.</span></p></li></ul><div><hr></div><h1><span>Final Developer Notes</span></h1><p><span>PyChess should be developed as a modular chess application with a clear boundary between application infrastructure, chess-engine execution, and experimental AI research.</span></p><p><span>The most important engineering priorities are:</span></p><ol start="1"><li><p><span>Correctness before optimization.</span></p></li><li><p><span>Reproducible experiments.</span></p></li><li><p><span>Explicit subsystem interfaces.</span></p></li><li><p><span>Reliable engine communication.</span></p></li><li><p><span>Measured performance improvements.</span></p></li><li><p><span>Verified third-party licensing.</span></p></li><li><p><span>Clear documentation of implemented versus planned functionality.</span></p></li></ol><p><strong><span>Development principle: Build small, keep the architecture clear, measure performance, and validate every important change.</span></strong></p><!--EndFragment-->
</body>
</html># Developer Documentation

> Technical documentation for developers contributing to, extending, debugging, and researching PyChess.

**Project:** PyChess  
**Developer:** RAJ0793  
**Repository:** `RAJ0793/PyChess`  
**Project Status:** Active Development  
**Primary Language:** Python  
**Python Version Used During Development:** 3.12.10

---

## Table of Contents

1. [[Introduction](https://github.com/RAJ0793/PyChess/wiki/_new#1-introduction)](#1-introduction)
2. [[Development Philosophy](https://github.com/RAJ0793/PyChess/wiki/_new#2-development-philosophy)](#2-development-philosophy)
3. [[Project Architecture](https://github.com/RAJ0793/PyChess/wiki/_new#3-project-architecture)](#3-project-architecture)
4. [[Development Environment](https://github.com/RAJ0793/PyChess/wiki/_new#4-development-environment)](#4-development-environment)
5. [[Technology Stack](https://github.com/RAJ0793/PyChess/wiki/_new#5-technology-stack)](#5-technology-stack)
6. [[Code Organization](https://github.com/RAJ0793/PyChess/wiki/_new#6-code-organization)](#6-code-organization)
7. [[Python Development](https://github.com/RAJ0793/PyChess/wiki/_new#7-python-development)](#7-python-development)
8. [[Jarvis Engine Architecture](https://github.com/RAJ0793/PyChess/wiki/_new#8-jarvis-engine-architecture)](#8-jarvis-engine-architecture)
9. [[Position Evaluation and PCP Research](https://github.com/RAJ0793/PyChess/wiki/_new#9-position-evaluation-and-pcp-research)](#9-position-evaluation-and-pcp-research)
10. [[Teacher Engine Integration](https://github.com/RAJ0793/PyChess/wiki/_new#10-teacher-engine-integration)](#10-teacher-engine-integration)
11. [[Dataset Generation](https://github.com/RAJ0793/PyChess/wiki/_new#11-dataset-generation)](#11-dataset-generation)
12. [[C++ Integration](https://github.com/RAJ0793/PyChess/wiki/_new#12-c-integration)](#12-c-integration)
13. [[Rust Integration](https://github.com/RAJ0793/PyChess/wiki/_new#13-rust-integration)](#13-rust-integration)
14. [[UCI Protocol Integration](https://github.com/RAJ0793/PyChess/wiki/_new#14-uci-protocol-integration)](#14-uci-protocol-integration)
15. [[Hardware Awareness](https://github.com/RAJ0793/PyChess/wiki/_new#15-hardware-awareness)](#15-hardware-awareness)
16. [[Testing and Validation](https://github.com/RAJ0793/PyChess/wiki/_new#16-testing-and-validation)](#16-testing-and-validation)
17. [[Debugging and Performance Analysis](https://github.com/RAJ0793/PyChess/wiki/_new#17-debugging-and-performance-analysis)](#17-debugging-and-performance-analysis)
18. [[Coding Standards](https://github.com/RAJ0793/PyChess/wiki/_new#18-coding-standards)](#18-coding-standards)
19. [[Contribution Workflow](https://github.com/RAJ0793/PyChess/wiki/_new#19-contribution-workflow)](#19-contribution-workflow)
20. [[Build and Release Engineering](https://github.com/RAJ0793/PyChess/wiki/_new#20-build-and-release-engineering)](#20-build-and-release-engineering)
21. [[Security and Reliability](https://github.com/RAJ0793/PyChess/wiki/_new#21-security-and-reliability)](#21-security-and-reliability)
22. [[Development Roadmap](https://github.com/RAJ0793/PyChess/wiki/_new#22-development-roadmap)](#22-development-roadmap)

---

# 1. Introduction

PyChess is an open-source chess software project focused on chess gameplay, engine development, computational evaluation, and AI-assisted chess research.

The project combines conventional chess-engine infrastructure with experimental intelligent evaluation systems.

Its development direction includes:

- Chess gameplay and position management.
- UCI-compatible chess-engine integration.
- Jarvis, the project's intelligent chess-engine component.
- Position evaluation and strategic analysis.
- Machine-learning-based evaluation research.
- Teacher-engine-based dataset generation.
- Hardware-aware execution.
- Native performance components.
- Cross-platform development.

PyChess is designed as an extensible software project rather than a single-purpose chess engine.

## 1.1 Core Components

| Component | Responsibility |
|---|---|
| PyChess Application | Main chess software and application infrastructure |
| Jarvis | Chess-engine and intelligent-analysis component |
| PCP Bridge | Research and evaluation integration layer |
| Teacher Engines | Reference engines for evaluation and dataset generation |
| HardwareProfile | Hardware capability detection |
| Native Runtime | Planned performance-oriented C++ integration |
| Rust Components | Planned systems-level integration |

---

# 2. Development Philosophy

PyChess follows several development principles.

## 2.1 Modular Architecture

Each major subsystem should have a clearly defined responsibility.

For example:

- User interface code should not contain chess-evaluation algorithms.
- Chess rules should not depend on GUI implementation.
- Engine communication should be separated from engine evaluation.
- Dataset generation should be independent of the user interface.
- Hardware detection should be reusable across subsystems.

## 2.2 Separation of Responsibilities

The application infrastructure and chess intelligence are separate architectural concerns.

**Application infrastructure:**
- Application lifecycle.
- Configuration.
- User interface.
- Game management.
- Hardware detection.
- Logging and diagnostics.

**Chess intelligence:**
- Position evaluation.
- Search algorithms.
- Engine communication.
- Strategic analysis.
- Machine-learning experiments.

This separation helps developers modify one subsystem without unnecessarily affecting another.

## 2.3 Experimental Features

Experimental algorithms should be isolated from stable application functionality.

An experimental model should not silently replace a stable evaluation system.

Every experimental feature should have:

1. A defined objective.
2. A documented input format.
3. A documented output format.
4. A validation method.
5. A fallback or disable mechanism where appropriate.

---

# 3. Project Architecture

The intended high-level architecture is:

```text
                    PyChess
                       |
          +------------+------------+
          |                         |
    Application Core           Chess Core
          |                         |
    +-----+------+           +------+------+
    |            |           |             |
   GUI       Game Manager   Board       Engine Manager
    |            |           |             |
    +------------+-----------+-------------+
                       |
                 Jarvis Engine
                       |
           +-----------+-----------+
           |           |           |
       Evaluation   Search      Analysis
           |           |           |
           +-----------+-----------+
                       |
                  PCP Bridge
                       |
            +----------+----------+
            |                     |
       Teacher Engines       ML Research
            |                     |
            +----------+----------+
                       |
                Evaluation Data
```

This is a conceptual architecture. It describes the intended subsystem boundaries, not a guarantee that every connection is already implemented.

## 3.1 Application Layer

The application layer manages the user-facing software.

Responsibilities:

- Application startup and shutdown.
- Window and interface management.
- Game-session lifecycle.
- Configuration management.
- User input.
- Error reporting.
- Application-level logging.

## 3.2 Chess Core

The chess core handles chess-specific functionality.

Responsibilities:

- Board representation.
- FEN handling.
- Move representation.
- Legal move validation.
- Position state.
- Game history.
- Engine communication.

The chess rules and position representation should remain independent of the GUI.

## 3.3 Engine Layer

The engine layer manages chess-engine functionality.

Responsibilities:

- Engine initialization.
- Position evaluation.
- Search execution.
- Move selection.
- Engine configuration.
- UCI communication.
- Engine lifecycle management.

## 3.4 Research Layer

The research layer contains experimental evaluation and machine-learning systems.

Responsibilities:

- Feature extraction.
- Dataset generation.
- Evaluation-model training.
- Model validation.
- Performance benchmarking.
- Experimental analysis.

---

# 4. Development Environment

## 4.1 Development Configuration

The development environment previously used for PyChess:

| Component | Version / Configuration |
|---|---|
| Operating System | Windows |
| Python | 3.12.10 |
| Virtual Environment | `chessenv` |
| Chess Library | python-chess |
| Numerical Computing | NumPy |
| Optimization | Optuna |
| JIT Compilation | Numba |
| ONNX Runtime | onnxruntime |
| Model Serialization | Safetensors |
| GUI | PySide6 / Pygame |
| Testing | pytest |
| Profiling | VizTracer / SnakeViz |

Versions and dependencies should be verified against the current project configuration before reproducing this environment.

## 4.2 Environment Setup

Open PowerShell in the project directory:

```powershell
cd D:\Projects\PyChess
```

Create a virtual environment if one does not already exist:

```powershell
python -m venv chessenv
```

Activate it:

```powershell
.\chessenv\Scripts\Activate.ps1
```

Verify Python:

```powershell
python --version
```

Verify pip:

```powershell
python -m pip --version
```

## 4.3 Dependency Installation

Install dependencies from the project's dependency file when available:

```powershell
python -m pip install -r requirements.txt
```

If the project does not yet have a finalized dependency file, install individual packages according to the relevant subsystem's requirements.

Do not install every optional research dependency into the production environment unnecessarily.

## 4.4 Environment Validation

Run:

```powershell
python -m pip check
```

This checks installed package dependency compatibility.

For import validation:

```powershell
python -c "import chess, numpy, numba, onnxruntime, optuna, safetensors, pygame, PySide6; print('Imports successful')"
```

---

# 5. Technology Stack

## 5.1 Python

Python is the primary development language.

It is suitable for:

- Application logic.
- Chess-engine orchestration.
- Dataset processing.
- Machine-learning experimentation.
- Model management.
- Tooling and automation.
- Testing.

## 5.2 python-chess

The python-chess ecosystem provides chess-related functionality, including:

- Board representation.
- Move generation and validation.
- FEN parsing.
- PGN handling.
- UCI engine communication.

Developers should avoid duplicating existing chess-rule functionality without a clear technical reason.

## 5.3 NumPy

NumPy is used for numerical operations and feature processing.

Potential applications:

- Feature vectors.
- Evaluation matrices.
- Statistical normalization.
- Dataset transformations.
- Numerical analysis.

## 5.4 Numba

Numba can accelerate suitable numerical Python functions through JIT compilation.

It should be used selectively.

Not every Python function benefits from JIT compilation, particularly functions dominated by I/O or external process communication.

## 5.5 PyTorch

PyTorch is intended for deeper neural-network and strategic-analysis research.

Potential applications:

- Neural evaluation models.
- Position representation learning.
- Training pipelines.
- Model experimentation.
- Strategic feature analysis.

## 5.6 ONNX Runtime

ONNX Runtime is a potential inference backend.

Its use should depend on:

- Model compatibility.
- Available execution providers.
- Hardware support.
- Measured performance.
- Memory requirements.

Do not assume that ONNX Runtime automatically accelerates every system.

## 5.7 Safetensors

Safetensors is intended for safe and efficient model-weight serialization.

Model loading should validate:

- File existence.
- Model architecture compatibility.
- Tensor names.
- Tensor shapes.
- Expected data types.

---

# 6. Code Organization

The exact directory structure should be synchronized with the actual repository.

A conceptual organization is:

```text
PyChess/
|
+-- src/
|   |
|   +-- application/
|   |   +-- main.py
|   |   +-- config/
|   |   +-- ui/
|   |   +-- game/
|   |
|   +-- chess_core/
|   |   +-- board/
|   |   +-- moves/
|   |   +-- position/
|   |
|   +-- engine/
|   |   +-- manager/
|   |   +-- uci/
|   |   +-- evaluation/
|   |   +-- search/
|   |
|   +-- jarvis/
|   |   +-- core/
|   |   +-- analysis/
|   |   +-- models/
|   |
|   +-- pcp/
|   |   +-- bridge/
|   |   +-- features/
|   |   +-- datasets/
|   |
|   +-- hardware/
|   +-- utilities/
|
+-- native/
|   +-- cpp/
|   +-- rust/
|
+-- tests/
|
+-- models/
|
+-- datasets/
|
+-- docs/
|
+-- scripts/
|
+-- requirements.txt
+-- README.md
+-- LICENSE
```

This is a suggested logical organization, not a claim about the repository's current physical folders.

## 6.1 Directory Responsibilities

| Directory | Responsibility |
|---|---|
| `application/` | Application lifecycle and interface |
| `chess_core/` | Chess rules and position representation |
| `engine/` | Engine execution and communication |
| `jarvis/` | Intelligent chess-engine components |
| `pcp/` | Position-evaluation research |
| `hardware/` | Hardware capability detection |
| `native/` | Native-language components |
| `tests/` | Automated tests |
| `models/` | Model files and metadata |
| `datasets/` | Training and evaluation datasets |
| `docs/` | Technical documentation |
| `scripts/` | Development and maintenance scripts |

---

# 7. Python Development

## 7.1 Python Responsibilities

Python acts as the primary orchestration and development layer.

It is responsible for:

- Coordinating application subsystems.
- Managing engine processes.
- Preparing chess positions.
- Processing evaluation data.
- Running research experiments.
- Managing model interfaces.
- Connecting native components.

## 7.2 Coding Guidelines

Prefer:

- Small, focused functions.
- Explicit return types.
- Type hints.
- Meaningful names.
- Centralized configuration.
- Structured logging.
- Exception handling at appropriate boundaries.

Avoid:

- Large functions with unrelated responsibilities.
- Global mutable state.
- Silent exception handling.
- Hard-coded machine-specific paths.
- Repeated hardware detection.
- Repeated expensive initialization.

## 7.3 Error Handling

Expected failures should be handled explicitly.

Examples include:

- Engine executable not found.
- Invalid FEN.
- Unsupported model format.
- Insufficient memory.
- Engine process termination.
- Invalid UCI response.
- Dataset corruption.

An error should provide enough context to identify the failing subsystem.

---

# 8. Jarvis Engine Architecture

Jarvis is the chess-engine and intelligent-analysis component within PyChess.

Its development direction combines conventional chess-engine techniques with experimental position-evaluation systems.

## 8.1 Core Responsibilities

- Position analysis.
- Evaluation.
- Search integration.
- Engine communication.
- Strategic analysis.
- Model-assisted evaluation.
- Research experimentation.

## 8.2 Evaluation and Search

Evaluation and search are separate responsibilities.

**Evaluation** estimates the value of a position.

**Search** explores possible continuations to identify promising moves.

A useful conceptual pipeline:

```text
FEN Position
     |
Position Parser
     |
Feature Extraction
     |
Position Evaluation
     |
Search Algorithm
     |
Candidate Moves
     |
Move Selection
     |
UCI / Application Output
```

The implementation should keep evaluation independent enough to test it without running a complete search.

## 8.3 Conventional and Learned Evaluation

Jarvis may use multiple evaluation approaches:

1. Conventional chess evaluation.
2. Feature-based evaluation.
3. Statistical evaluation.
4. Neural-network evaluation.
5. Experimental strategic analysis.

Each evaluation method should have a documented input/output contract.

## 8.4 Evaluation Output

A consistent evaluation interface should define:

- Position input.
- Perspective.
- Score unit.
- Score sign convention.
- Search depth, if applicable.
- Model or evaluator identity.
- Error conditions.

Centipawn scores should use a clearly defined perspective and sign convention.

---

# 9. Position Evaluation and PCP Research

PCP is a research and integration area for position evaluation within PyChess.

Its implementation details should be documented alongside the actual source code and research specifications.

## 9.1 Research Objectives

- Extract meaningful features from chess positions.
- Normalize numerical features.
- Study phase-dependent evaluation.
- Compare predicted scores with reference-engine scores.
- Investigate feature contributions.
- Evaluate generalization across positions.

## 9.2 Feature Extraction

Input positions can be represented through FEN.

The feature-extraction stage converts a position into numerical values.

Potential feature groups include:

- Material balance.
- Piece activity.
- King safety.
- Pawn structure.
- Mobility.
- Center control.
- Development.
- Endgame characteristics.

The exact feature list should be defined by the active PCP specification.

## 9.3 Feature Normalization

The research design uses z-score normalization:

```text
z_j = (x_j - mu_j) / (sigma_j + epsilon)
```

Where:

- `x_j` = original feature value.
- `mu_j` = feature mean.
- `sigma_j` = feature standard deviation.
- `epsilon` = small numerical stabilizer.
- `z_j` = normalized feature.

A clipping or min-max guard can be used to control extreme values.

Normalization parameters must be fitted using training data and then reused for validation and testing data. Do not independently fit normalization statistics on the test set.

## 9.4 Game-Phase Awareness

The evaluation research considers different coefficients for:

- Opening.
- Middlegame.
- Endgame.

The phase calculation should be deterministic and documented.

Phase-dependent evaluation should be tested against positions near phase boundaries to identify discontinuities.

## 9.5 Evaluation Calibration

A model's raw output is not automatically a calibrated centipawn score.

Calibration should consider:

- Reference score distribution.
- Score perspective.
- Evaluation scale.
- Position phase.
- Model bias.
- Validation performance.

## 9.6 Evaluation Metrics

Useful metrics include:

| Metric | Purpose |
|---|---|
| MAE | Average absolute prediction error |
| RMSE | Penalizes larger prediction errors |
| Correlation | Measures association with reference evaluations |
| Sign Accuracy | Measures agreement on evaluation direction |
| Phase-wise MAE | Compares accuracy across game phases |
| Inference Latency | Measures evaluation speed |

No performance or accuracy number should be published without reproducible measurements.

---

# 10. Teacher Engine Integration

Teacher engines provide reference evaluations and can support dataset generation.

Stockfish is the project's reference teacher engine.

## 10.1 Integration Requirements

Each external engine should have:

- Verified source.
- Verified version.
- Verified platform compatibility.
- Verified licensing terms.
- Explicit permission for the intended use.
- Documented executable location.
- Tested UCI communication.

## 10.2 Engine Registry

A future engine registry should track:

| Field | Description |
|---|---|
| Engine ID | Unique identifier |
| Engine Name | Display name |
| Version | Engine version |
| Platform | Supported operating systems |
| Architecture | CPU architecture |
| Protocol | Supported communication protocol |
| License | License information |
| Permission | Verified usage permission |
| Executable | Local executable path |
| Status | Available, unavailable, or unsupported |

The planned collection of 105 teacher engines should not be represented as fully integrated until each engine has been individually verified.

## 10.3 Reference Evaluation

Teacher evaluations can be used to compare the project's evaluation models.

The collection process must record:

- FEN.
- Teacher engine.
- Engine version.
- Search depth or time limit.
- Evaluation score.
- Score perspective.
- Principal variation, where available.
- Collection timestamp.

---

# 11. Dataset Generation

Dataset generation is an important part of PCP and machine-learning research.

## 11.1 Data Pipeline

```text
Chess Positions
      |
FEN Validation
      |
Position Filtering
      |
Teacher Engine Evaluation
      |
Score Normalization
      |
Feature Extraction
      |
Dataset Serialization
      |
Training / Validation / Test
```

## 11.2 Data Quality

Before training, validate:

- Invalid FEN entries.
- Duplicate positions.
- Missing evaluations.
- Inconsistent score perspectives.
- Incorrect score units.
- Incompatible engine versions.
- Corrupted records.

## 11.3 Dataset Splitting

Avoid placing near-identical positions from the same game into both training and test sets when that could create data leakage.

Prefer splitting by game or another meaningful source grouping.

## 11.4 Reproducibility

Each dataset should include metadata:

```text
Dataset Name
Dataset Version
Creation Date
Source Engines
Engine Versions
Generation Configuration
Position Count
Feature Schema Version
Score Convention
Train / Validation / Test Split
```

---

# 12. C++ Integration

C++ is planned as a native performance-oriented layer.

Its intended responsibilities may include:

- Performance-critical evaluation.
- Native inference.
- Search-related computation.
- Efficient memory handling.
- UCI-compatible executable components.

## 12.1 Integration Architecture

```text
Python Application
       |
Python Engine Interface
       |
Native Interface
       |
C++ Runtime
       |
Evaluation / Computation
```

## 12.2 Interface Design

The Python-to-C++ boundary should define:

- Input format.
- Output format.
- Memory ownership.
- Error propagation.
- Threading behavior.
- Initialization and shutdown.
- Version compatibility.

## 12.3 Performance Validation

Native code should be introduced only when profiling identifies a meaningful bottleneck.

Benchmark:

- Python baseline.
- C++ implementation.
- Data-transfer overhead.
- Initialization time.
- Memory usage.
- End-to-end latency.

A faster internal function does not necessarily produce a faster application if serialization and cross-language communication dominate execution time.

---

# 13. Rust Integration

Rust is part of the planned systems-level development direction.

Potential responsibilities include:

- Safe systems programming.
- High-performance utilities.
- Data-processing components.
- Reliable native interfaces.

## 13.1 Integration Pipeline

The intended multi-language direction is:

```text
Python
   |
C++
   |
Rust
```

This represents a planned integration direction, not a requirement that every operation must pass through all three languages.

## 13.2 Integration Principles

- Keep interfaces explicit.
- Avoid unnecessary serialization.
- Define ownership boundaries.
- Handle errors across language boundaries.
- Document ABI and version assumptions.
- Benchmark the complete pipeline.

Use Rust only where its safety or performance benefits justify the additional integration complexity.

---

# 14. UCI Protocol Integration

UCI (Universal Chess Interface) is the standard communication protocol used by many chess engines.

## 14.1 Important Commands

| Command | Purpose |
|---|---|
| `uci` | Initialize UCI mode |
| `isready` | Check readiness |
| `ucinewgame` | Notify the engine of a new game |
| `position` | Set the current position |
| `go` | Start searching |
| `stop` | Stop searching |
| `quit` | Terminate the engine |

## 14.2 Important Responses

| Response | Purpose |
|---|---|
| `uciok` | UCI initialization complete |
| `readyok` | Engine is ready |
| `info` | Search information |
| `bestmove` | Selected move |

## 14.3 UCI Integration Requirements

A robust UCI implementation should:

- Read output continuously.
- Handle unexpected process termination.
- Avoid blocking the GUI thread.
- Support clean shutdown.
- Validate engine responses.
- Handle timeouts.
- Separate diagnostic output from protocol output.

UCI output should not be polluted with unrelated debug messages.

---

# 15. Hardware Awareness

PyChess development includes a hardware-aware execution strategy.

A HardwareProfile component is intended to detect system capabilities and provide that information to relevant subsystems.

## 15.1 HardwareProfile

Potential fields:

| Field | Purpose |
|---|---|
| Operating System | Platform detection |
| CPU Model | Processor identification |
| CPU Architecture | x64, ARM64, etc. |
| CPU Cores | Available processing cores |
| RAM | Total and available memory |
| GPU | Detected graphics hardware |
| Storage | Available disk space |
| Runtime Support | Available inference backends |

## 15.2 Hardware-Aware Execution

The application should select execution backends according to verified compatibility.

Potential decisions:

- CPU inference.
- Supported GPU inference.
- Model quantization.
- Thread allocation.
- Memory limits.
- Optional backend availability.

Do not assume that the presence of a GPU guarantees support for a particular inference provider.

## 15.3 Resource Management

Resource management should account for:

- Operating-system memory usage.
- Application memory usage.
- Model memory requirements.
- Concurrent engine processes.
- Available disk space.

The application should not reserve memory based only on total installed RAM.

---

# 16. Testing and Validation

Testing is necessary for reliable development.

## 16.1 Unit Testing

Test individual components independently.

Examples:

- FEN parsing.
- Feature extraction.
- Evaluation functions.
- Score conversion.
- Configuration parsing.
- Hardware detection.
- UCI response parsing.

## 16.2 Integration Testing

Test interactions between subsystems.

Examples:

- Application to engine manager.
- Engine manager to UCI process.
- PCP Bridge to evaluation module.
- Python interface to native runtime.
- Dataset pipeline to teacher engine.

## 16.3 Regression Testing

Every important bug fix should include a regression test where practical.

For chess evaluation, maintain a fixed collection of test positions.

Check:

- Correct position parsing.
- Stable score perspective.
- Expected output format.
- No unexpected crashes.
- No unintended evaluation changes.

## 16.4 Running Tests

Run the test suite with:

```powershell
python -m pytest
```

For more detailed output:

```powershell
python -m pytest -v
```

For a particular test file:

```powershell
python -m pytest tests/test_example.py -v
```

Replace the example path with an actual test file in the repository.

## 16.5 Test Categories

| Category | Objective |
|---|---|
| Unit | Validate isolated functions |
| Integration | Validate subsystem communication |
| Regression | Prevent previously fixed bugs |
| Performance | Measure runtime and memory |
| Compatibility | Validate supported platforms |
| Data Quality | Validate datasets and labels |

---

# 17. Debugging and Performance Analysis

## 17.1 Debugging Principles

When a problem occurs:

1. Reproduce the issue.
2. Identify the affected subsystem.
3. Capture the error and relevant logs.
4. Isolate the failing component.
5. Determine the root cause.
6. Apply a focused fix.
7. Add a regression test.
8. Verify that unrelated functionality still works.

## 17.2 Logging

Logs should include:

- Timestamp.
- Severity.
- Subsystem.
- Operation.
- Error details.
- Relevant configuration.

Suggested levels:

| Level | Usage |
|---|---|
| DEBUG | Detailed diagnostic information |
| INFO | Normal application events |
| WARNING | Recoverable unexpected conditions |
| ERROR | Failed operations |
| CRITICAL | Severe failures affecting application operation |

## 17.3 Profiling

Available development tools have included:

- pytest.
- VizTracer.
- SnakeViz.

Use profiling to identify real bottlenecks instead of optimizing based on assumptions.

Measure:

- Startup latency.
- Position evaluation latency.
- Search throughput.
- Memory consumption.
- Dataset processing speed.
- Native interface overhead.

---

# 18. Coding Standards

## 18.1 General Rules

- Use meaningful identifiers.
- Keep functions focused.
- Avoid unnecessary abstraction.
- Add type hints where practical.
- Document public interfaces.
- Validate external input.
- Handle errors explicitly.
- Avoid hard-coded absolute paths.
- Keep configuration separate from implementation.

## 18.2 Naming

Suggested conventions:

| Element | Convention |
|---|---|
| Variables | `snake_case` |
| Functions | `snake_case` |
| Classes | `PascalCase` |
| Constants | `UPPER_SNAKE_CASE` |
| Modules | `snake_case.py` |
| Private members | `_leading_underscore` |

## 18.3 Documentation

Document:

- Public classes.
- Public functions.
- Complex algorithms.
- External interfaces.
- Configuration options.
- Experimental features.
- Important architectural decisions.

Comments should explain why something is done when the code itself cannot make the reason clear.

---

# 19. Contribution Workflow

Contributors should follow a predictable development process.

## 19.1 Before Contributing

1. Read the main README.
2. Review the relevant Wiki pages.
3. Inspect the existing implementation.
4. Check open issues.
5. Identify the affected subsystem.
6. Understand the current interface contracts.

## 19.2 Development Process

```text
Understand the Issue
        |
Inspect Existing Code
        |
Plan the Change
        |
Implement the Change
        |
Run Tests
        |
Review the Diff
        |
Update Documentation
        |
Submit Pull Request
```

## 19.3 Pull Request Expectations

A pull request should explain:

- What changed.
- Why it changed.
- Which subsystem is affected.
- Whether new dependencies are required.
- Which tests were executed.
- Whether documentation was updated.
- Whether behavior or compatibility changed.

## 19.4 Scope Control

Prefer small, reviewable pull requests.

Avoid combining unrelated changes such as:

- GUI redesign.
- Evaluation algorithm changes.
- Dependency upgrades.
- Dataset format changes.

Separate changes make testing and code review easier.

---

# 20. Build and Release Engineering

PyChess has a planned Windows installer workflow using Inno Setup.

## 20.1 Installer Direction

The planned installer configuration includes:

| Setting | Planned Value |
|---|---|
| Installer Technology | Inno Setup |
| Application ID | `pychess.raj0793` |
| Output Filename | `PyChess-Setup.exe` |
| Icon | `.pychess\PyChess.ico` |
| Version Label | `overture` |

These are project configuration decisions and should be verified against the current installer script.

## 20.2 Installer Requirements

The installer should consider:

- Application files.
- Required runtimes.
- Configuration directories.
- User data.
- Model files.
- Engine executables.
- PATH integration.
- Uninstallation behavior.

## 20.3 User Data Protection

Uninstallation should clearly distinguish application files from user-generated data.

Users should be informed before personal game data, configuration, or datasets are removed.

## 20.4 Release Validation

Before publishing a release:

- Run automated tests.
- Verify the installer.
- Test installation on a clean environment.
- Verify application startup.
- Verify engine communication.
- Check dependency availability.
- Validate uninstallation.
- Review release notes.

---

# 21. Security and Reliability

Security and reliability are important for a desktop application that may execute external engines and load model files.

## 21.1 External Engine Execution

- Validate executable paths.
- Avoid unsafe shell command construction.
- Handle process termination.
- Apply reasonable timeouts.
- Keep engine output isolated.
- Avoid executing untrusted downloaded binaries.

## 21.2 Model Loading

- Validate model metadata.
- Check expected tensor shapes.
- Handle corrupted files.
- Avoid trusting unknown model sources.
- Keep model loading errors recoverable.

## 21.3 Filesystem Operations

- Avoid hard-coded user-specific paths.
- Validate file locations.
- Protect user data.
- Handle permission errors.
- Avoid silently overwriting existing files.

## 21.4 Failure Isolation

A failure in an experimental research component should not unnecessarily crash the entire application.

Where practical, isolate optional components and provide clear error reporting.

---

# 22. Development Roadmap

The following roadmap describes development directions, not guaranteed release commitments.

## Phase 1 — Core Infrastructure

- Establish stable application architecture.
- Improve subsystem separation.
- Standardize configuration.
- Improve diagnostics.
- Expand automated testing.

## Phase 2 — Chess Engine Integration

- Strengthen engine management.
- Improve UCI integration.
- Validate reference-engine communication.
- Build reproducible engine tests.

## Phase 3 — Jarvis Evaluation

- Refine position representation.
- Improve feature extraction.
- Develop evaluation validation.
- Compare experimental models with reference evaluations.

## Phase 4 — PCP Research

- Implement and validate the PCP pipeline.
- Improve dataset generation.
- Establish evaluation benchmarks.
- Investigate phase-aware evaluation.

## Phase 5 — Native Runtime

- Profile Python bottlenecks.
- Introduce C++ components where justified.
- Define stable interfaces.
- Evaluate Rust integration where useful.

## Phase 6 — Cross-Platform Reliability

- Validate Windows support.
- Develop Linux compatibility.
- Investigate macOS compatibility.
- Verify external engine availability and permissions.

---

# Final Developer Notes

PyChess should be developed as a modular chess application with a clear boundary between application infrastructure, chess-engine execution, and experimental AI research.

The most important engineering priorities are:

1. Correctness before optimization.
2. Reproducible experiments.
3. Explicit subsystem interfaces.
4. Reliable engine communication.
5. Measured performance improvements.
6. Verified third-party licensing.
7. Clear documentation of implemented versus planned functionality.

**Development principle: Build small, keep the architecture clear, measure performance, and validate every important change.**