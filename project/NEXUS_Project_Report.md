# PROJECT REPORT

**ON**

# “NEXUS: Autonomous Local-First AI Software Engineer”

| Submitted To: | Submitted By: |
| :--- | :--- |
| **Ms. Anita Narwal** | **Anuj Dubey** (23011004031) |
| Department of Computer Science & Engineering | **Dhruv** (23011004052) |

**DEPARTMENT OF COMPUTER SCIENCE AND ENGINEERING**  
**ARAVALI COLLEGE OF ENGINEERING AND MANAGEMENT**  
**FARIDABAD – 121002**  
**Dec-2026**

---

## CERTIFICATE

This is to certify that the project report entitled **“NEXUS: Autonomous Local-First AI Software Engineer”** submitted by **Anuj Dubey (Roll No.: 23011004031)** and **Dhruv (Roll No.: 23011004052)** in partial fulfillment of the requirements for the award of the degree of **Bachelor of Technology in Computer Science and Engineering** at **Aravali College of Engineering and Management, Faridabad – 121002**, is an authentic record of work carried out under my guidance and supervision during the academic session **2026–2027**.

To the best of my knowledge, the work presented in this report has not been submitted elsewhere for the award of any other degree or diploma.

| | |
| :--- | :--- |
| **Ms. Anita Narwal** | **Dr. Ashif Ali** |
| Project Guide / Supervisor | Head of Department (CSE) |
| Department of Computer Science & Engineering | Department of Computer Science & Engineering |
| Aravali College of Engineering and Management | Aravali College of Engineering and Management |

---

## ACKNOWLEDGEMENT

We express our sincere and heartfelt gratitude to **Ms. Anita Narwal**, Project Guide, Department of Computer Science and Engineering, Aravali College of Engineering and Management, Faridabad, for her invaluable guidance, continuous encouragement, technical insights, and constructive suggestions throughout the conceptualization, design, and implementation of **NEXUS**. Her timely feedback helped us resolve architectural challenges and maintain high engineering standards.

We are deeply thankful to **Dr. Ashif Ali**, Head of the Department (CSE), Aravali College of Engineering and Management, for providing an encouraging academic environment, computing infrastructure, and continuous motivation that made this project possible.

We also extend our gratitude to all faculty members of the Department of Computer Science and Engineering for their academic support and mentoring throughout our B.Tech program. Finally, we sincerely thank our parents, family members, and peers for their constant moral support, patience, and encouragement during the development and documentation of this project.

**Anuj Dubey** (23011004031)  
**Dhruv** (23011004052)  
B.Tech (Computer Science & Engineering)

---

## ABSTRACT

Modern software engineering demands coordinated execution across multiple cognitive and operational stages: requirement analysis, codebase comprehension, architectural planning, code authoring, automated testing, root-cause debugging, security auditing, and peer code review. While cloud-based artificial intelligence coding assistants and inline IDE copilots accelerate isolated tasks such as autocomplete or single-file generation, they suffer from critical limitations: cloud dependency, proprietary source-code leakage, lack of deterministic multi-step execution, absence of sandboxed verification, and limited auditability.

This project presents **NEXUS (Autonomous Local-First AI Software Engineer)**, a privacy-preserving, local-first engineering platform engineered as a **Tauri v2** desktop application (built with **Next.js 15**, **React 19**, **TypeScript**, and **Tailwind CSS**) backed by an asynchronous **Python 3.12 + FastAPI** orchestration engine. Rather than streaming proprietary codebases to external cloud endpoints, NEXUS executes inference locally via **Ollama** (supporting `qwen2.5-coder:14b`, `llama3.3`, and `deepseek` families) and indexes source repositories locally using an **AST-aware structure chunker**, **SQLite FTS5 (BM25 lexical search)**, and **FastEmbed / ChromaDB (dense vector search)** fused through **Reciprocal Rank Fusion (RRF)**.

At the core of NEXUS is a deterministic **6-agent Directed Acyclic Graph (DAG) pipeline** comprising specialized **Planner**, **Developer**, **Tester**, **Debugger**, **Security**, and **Reviewer** agents. Every agent operates under strict **Role-Based Access Control (RBAC)** via a centralized `ToolRegistry`, workspace path-traversal confinement (`validate_workspace_path`), and a **Human-in-the-Loop (HITL) Approval Engine** for high-risk or critical operations. Code execution and automated testing are isolated inside non-root, network-disabled **Docker** containers (`debian:bookworm-slim`, `--network none`). All state transitions, tool calls, and agent thoughts are persisted in **SQLite 3.45 (WAL mode)** and streamed in real time over **WebSockets** and **Server-Sent Events (SSE)** to the desktop UI.

**Keywords:** Local-First AI, Autonomous Software Engineering, Multi-Agent DAG, FastAPI, Tauri v2, Next.js 15, Ollama, Hybrid RAG, Reciprocal Rank Fusion, SQLite FTS5, Docker Sandbox, Human-in-the-Loop Security.

---

## TABLE OF CONTENTS

1. **Introduction**
   - 1.1 Overview of NEXUS
   - 1.2 Problem Statement
   - 1.3 Objectives of the Proposed System
   - 1.4 Scope of the Proposed System
   - 1.5 Feasibility Study (Technical, Economic, Operational)
2. **Literature Review**
   - 2.1 Evolution of AI-Assisted Software Engineering
   - 2.2 Comparative Analysis of Existing Systems
   - 2.3 Hybrid Code Retrieval and Structural Chunking
3. **System Analysis**
   - 3.1 Analysis of Existing System & Limitations
   - 3.2 Proposed System & Advantages
   - 3.3 User Interface & Screen Analysis
   - 3.4 Hardware Requirements
   - 3.5 Software Requirements
   - 3.6 Communication Interface
4. **System Design**
   - 4.1 System Architecture
   - 4.2 Multi-Agent Pipeline & Task State Machine
   - 4.3 System Modules
   - 4.4 Data Flow Diagrams (Level 0 & Level 1 DFD)
   - 4.5 Hybrid RAG Retrieval & Zero-Trust Security Flow
   - 4.6 Database Schema & Entity-Relationship Design
5. **System Implementation**
   - 5.1 Project Monorepo & Directory Structure
   - 5.2 Backend Implementation (FastAPI, DAG Engine, RRF, Security)
   - 5.3 Frontend & Desktop Shell Implementation (Tauri v2 + Next.js 15)
   - 5.4 Docker Sandbox Implementation
   - 5.5 Sample Source Code
6. **System UI/UX & Results**
   - 6.1 Desktop Application Interface Showcase
   - 6.2 Verification & Test Suite Architecture
   - 6.3 Technology Trade-Off Analysis
7. **Risk Assessment and Mitigation**
   - 7.1 Identified Project & Operational Risks
   - 7.2 Risk Assessment Summary Matrix
8. **Conclusion and Future Scope**
   - 8.1 Summary of the System
   - 8.2 Limitations of the Current System
   - 8.3 Conclusion
   - 8.4 Future Scope
9. **References**

---

## 1. INTRODUCTION

### 1.1 Overview of NEXUS

Software development is an iterative, multi-disciplinary lifecycle involving requirement decomposition, codebase exploration, design planning, implementation, automated testing, debugging, security verification, and code review. While artificial intelligence has transformed developer workflows through code completion and conversational assistants, existing tools largely operate as fragmented, cloud-dependent utilities rather than cohesive engineering systems.

**NEXUS** is an autonomous, **local-first AI Software Engineer** designed to operate as an integrated digital teammate directly on a developer's workstation. Unlike stateless browser chatbots or cloud-hosted coding agents that transmit intellectual property to third-party servers, NEXUS runs local Large Language Models (LLMs) through **Ollama**, performs repository-wide hybrid retrieval locally, isolates code execution inside **Docker** containers, and enforces mandatory human approval before executing high-risk actions.

### 1.2 Problem Statement

Current AI-powered software development tools exhibit several systemic gaps:

1. **Privacy & Intellectual Property Exposure:** Most commercial AI assistants send proprietary source files, environment configurations, and architectural context to external cloud APIs, creating compliance and IP risks.
2. **Fragmented Single-Turn Assistance:** Autocomplete copilots assist with line-by-line typing but cannot autonomously plan multi-file changes, run test suites, diagnose failures, or perform security checks.
3. **Lack of Execution Isolation:** Allowing generative AI tools to run shell commands directly on a developer host risks destructive filesystem modifications, credential exfiltration, or dependency poisoning.
4. **Opaque Reasoning & Poor Auditability:** Many autonomous cloud agents operate as black boxes without immutable tool-execution logs, deterministic state machines, or structured approval checkpoints.
5. **Recurring Subscription Costs & Internet Dependency:** Cloud agents incur ongoing token fees and fail completely in air-gapped or offline environments.

NEXUS addresses these limitations by unifying local LLM inference, hybrid AST-aware retrieval, a 6-agent DAG pipeline, Docker sandboxing, and real-time observability inside a lightweight desktop application.

### 1.3 Objectives of the Proposed System

The primary objectives of NEXUS are:

1. **Local-First Autonomous Execution:** Enable planning, code generation, testing, debugging, security scanning, and reviewing completely on localhost without mandatory cloud connectivity.
2. **Six-Stage Multi-Agent DAG Pipeline:** Orchestrate specialized **Planner**, **Developer**, **Tester**, **Debugger**, **Security**, and **Reviewer** agents across a deterministic state machine (`CREATED` → `COMPLETED`).
3. **Hybrid Codebase Knowledge Retrieval:** Combine lexical **SQLite FTS5 (BM25)** search with semantic **FastEmbed / ChromaDB** vector search using **Reciprocal Rank Fusion (RRF, k = 60)** and secret redaction.
4. **Zero-Trust Security & Sandboxing:** Enforce workspace path-traversal confinement, role-based tool access (`AGENT_TOOL_PERMISSIONS`), human-in-the-loop approvals for `HIGH`/`CRITICAL` actions, and network-isolated Docker containers (`--network none`).
5. **Real-Time Observability & Auditability:** Persist every task step, tool execution, and security event in **SQLite (WAL mode)** while streaming live `EventEnvelope` updates over WebSockets and SSE.
6. **Lightweight Cross-Platform Desktop UI:** Deliver a responsive, dark-themed engineering interface using **Tauri v2 (Rust)** and **Next.js 15 / React 19** with minimal idle memory overhead.

### 1.4 Scope of the Proposed System

- **In-Scope (Current Implementation):**
  - Local project registration and language/framework auto-detection.
  - Incremental SHA-256 repository indexing and structure-aware code chunking.
  - Hybrid FTS5 + Vector retrieval with RRF ranking and token-budgeted context assembly.
  - End-to-end 6-agent orchestration with bounded debug retry cycles (maximum 3 retries).
  - Workspace-jailed file, search, Git, and command tools with RBAC enforcement.
  - Human approval persistence and resolution workflows (`approve`, `reject`, `modify`).
  - Tauri v2 + Next.js 15 desktop shell featuring 27 modular screens and real-time trace views.
- **Planned V1 Extensions:**
  - Android mobile companion (React Native / Expo) for remote notifications and approvals.
  - PostgreSQL 16 + `pgvector` backend scaling and plugin capability marketplace.

### 1.5 Feasibility Study

#### 1.5.1 Technical Feasibility
NEXUS is constructed entirely upon mature, open-source, cross-platform technologies: **Python 3.12**, **FastAPI**, **SQLAlchemy 2.0 (Async)**, **SQLite 3.45**, **Ollama**, **Docker Engine**, **Rust / Tauri v2**, **Next.js 15**, **React 19**, and **TypeScript**. Because Tauri leverages the host OS webview (WebView2 on Windows) instead of bundling Chromium, it consumes significantly less RAM than Electron, leaving system memory available for local LLM weights and Docker containers.

#### 1.5.2 Economic Feasibility
Every core dependency—Python, FastAPI, SQLite, Ollama, Docker Community Edition, Tauri, and Next.js—is permissively licensed and free to use. Running quantized open-weights models such as `qwen2.5-coder:14b` or `qwen2.5-coder:7b` locally eliminates recurring per-token API subscription expenses, making NEXUS highly cost-effective for students, solo developers, and engineering teams.

#### 1.5.3 Operational Feasibility
NEXUS provides an intuitive, keyboard-first desktop UI (`Ctrl+K` command palette, `Ctrl+F` global search) with structured approval dialogs (`AiConfirmationModal`, `PermissionModal`) and clear execution traces (`Screen12NexusTrace`). Developers retain full authority over every risky tool invocation and Git operation, ensuring safe adoption in real workflows.

---

## 2. LITERATURE REVIEW

### 2.1 Evolution of AI-Assisted Software Engineering

AI tooling in software engineering has evolved across three distinct waves:
1. **Conversational Chatbots (e.g., ChatGPT, Claude Web):** Useful for isolated snippets and explanations, but disconnected from local filesystems, Git repositories, and test runners.
2. **Inline IDE Copilots (e.g., GitHub Copilot, Cursor):** Integrated directly into editors for low-latency autocomplete and chat-based edits, yet predominantly cloud-hosted and lacking isolated container verification loops.
3. **Cloud Autonomous Agents (e.g., Devin, SWE-Agent):** Capable of multi-step issue resolution, but execute remotely on vendor infrastructure with opaque billing and privacy constraints.

### 2.2 Comparative Analysis of Existing Systems

| Feature / Criterion | Chatbots (ChatGPT / Claude) | IDE Copilots (Copilot / Cursor) | Cloud Agents (Devin / SWE-Agent) | Local Runners (Ollama CLI / LM Studio) | **NEXUS (Proposed)** |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Execution Environment** | Cloud browser | Cloud API + local editor | Cloud VM | Local CLI / GUI | **Local-first Workstation** |
| **Code Privacy** | Uploads snippets to cloud | Uploads context to cloud | Uploads full repo to cloud | 100% Local | **100% Local by default** |
| **Multi-Agent Pipeline** | Single conversational turn | Single-agent edit loop | Cloud orchestrator | None (model runner only) | **6-Agent Async DAG** |
| **Code Execution Sandbox** | None / limited cloud Python | Host terminal | Remote cloud sandbox | None | **Rootless Docker (`--network none`)** |
| **Human-in-the-Loop Gate** | Manual copy-paste | Editor accept/reject | Limited checkpoints | Manual CLI | **Risk-tiered Approval Engine** |
| **Codebase Retrieval** | Manual upload | Proprietary index | Remote index | None | **Hybrid FTS5 + Vector RRF** |
| **Cost Model** | Monthly subscription | Monthly seat license | High usage-based cost | Free (open weights) | **Free & Open Source (MIT)** |

*Table 2.1: Comparative Analysis of Existing AI Coding Platforms vs. NEXUS*

### 2.3 Hybrid Code Retrieval and Structural Chunking

Pure semantic vector search frequently misses exact identifier names, error codes, or API routes, whereas pure keyword search fails on conceptual queries. Following **Cormack, Clarke, and Buettcher (2009)** on **Reciprocal Rank Fusion (RRF)**, combining sparse lexical ranking (BM25 via SQLite FTS5) and dense semantic embeddings (`BGE-Small-EN-v1.5` via FastEmbed/ChromaDB) with smoothing constant $k = 60$ substantially improves retrieval recall and precision across heterogeneous codebases. Structure-aware chunking further preserves function, class, and module boundaries instead of splitting code arbitrarily mid-statement.

---

## 3. SYSTEM ANALYSIS

### 3.1 Analysis of Existing System & Limitations

Traditional AI-assisted workflows force developers to act as manual orchestrators: copying code into a browser prompt, pasting generated code back into an IDE, running `pytest` or `tsc` manually, pasting stack traces back to the LLM, and manually auditing changes for secrets or regressions. This manual loop is slow, error-prone, and lacks unified audit trails.

### 3.2 Proposed System & Advantages

NEXUS automates this full engineering cycle locally through a structured, observable pipeline:
- **End-to-End Task Automation:** Converts a single natural-language goal into a verified, reviewed implementation plan, code patch, test run, security audit, and final summary.
- **Role Separation & Least Privilege:** Each agent only accesses tools permitted by `AGENT_TOOL_PERMISSIONS`.
- **Immutable Auditability:** Every state change, step, and tool call is logged with prefixed IDs (`prj_`, `tsk_`, `stp_`, `tex_`, `apr_`, `aud_`).
- **Deterministic Streaming:** Live WebSocket and SSE streams keep the desktop UI synchronized without polling overhead.

### 3.3 User Interface & Screen Analysis

The NEXUS desktop frontend (`apps/desktop`) implements **27 dedicated React/TypeScript screen components** (`Screen01Home.tsx` through `Screen34CompactResponsive.tsx`) plus interactive modal gates:
- **Core Command & Pipeline Views:** Home Command Center (`Screen01Home`), Natural Language Command (`Screen02Command`), Tasks (`Screen06Tasks`), Task Detail (`Screen07TaskDetail`).
- **Observability & Audit Views:** Live Activity (`Screen11LiveActivity`), Deterministic Execution Trace (`Screen12NexusTrace`), Insights (`Screen19Insights`), Notifications (`Screen20Notifications`).
- **Knowledge & File Management:** Files (`Screen13Files`), File Search (`Screen14FileSearch`), Durable Memory (`Screen17Memory`), Memory Detail (`Screen18MemoryDetail`).
- **Automation & System Control:** Modules (`Screen04Modules`), Automations (`Screen08Automations`), Builder (`Screen09AutomationBuilder`), System Control (`Screen16SystemControl`), Settings (`Screen21Settings`), Integrations (`Screen22Integrations`).
- **Governance Modals & Shortcuts:** `PermissionModal`, `AiConfirmationModal`, `CommandPaletteModal` (`Ctrl+K`), `GlobalSearchModal` (`Ctrl+F`), and `DesktopOverlayWidget`.

### 3.4 Hardware Requirements

| Component | Minimum Requirement (Lightweight 7B Models) | Recommended Requirement (14B–32B Models) |
| :--- | :--- | :--- |
| **Processor (CPU)** | Quad-core x64 (Intel i5 / AMD Ryzen 5) | 8-core+ x64 (Intel i7 / AMD Ryzen 7 or higher) |
| **System Memory (RAM)** | 16 GB RAM | 32 GB+ DDR4/DDR5 RAM |
| **GPU / VRAM** | Integrated GPU (CPU inference fallback) | NVIDIA RTX 3060 / 4070+ (8–16 GB VRAM) |
| **Storage** | 25 GB free SSD space | 60 GB+ NVMe SSD (for local LLM weights & indexes) |
| **Display** | 1366 × 768 resolution | 1920 × 1080 or higher |

*Table 3.1: Hardware Requirements for Local Execution*

### 3.5 Software Requirements

| Layer | Specification |
| :--- | :--- |
| **Operating System** | Windows 10/11 (64-bit, WSL2 for Docker), Linux, or macOS |
| **Desktop Shell** | Tauri v2.x (Rust stable toolchain + WebView2 on Windows) |
| **Frontend Stack** | Node.js ≥ 22.x, pnpm ≥ 9.x, Next.js 16/15 (Static Export), React 19, TypeScript 5, Tailwind CSS 4 |
| **Backend Engine** | Python ≥ 3.12, FastAPI ≥ 0.115, Uvicorn, SQLAlchemy ≥ 2.0.30, Pydantic v2, Structlog |
| **Local AI Runtime** | Ollama v0.4+ (`qwen2.5-coder:14b`, `qwen2.5-coder:7b`, `llama3.3`), FastEmbed |
| **Database** | SQLite 3.45+ (`aiosqlite` with WAL mode & FTS5) |
| **Container Sandbox** | Docker Engine v26+ (`debian:bookworm-slim` sandbox image) |

*Table 3.2: Software and Toolchain Requirements*

### 3.6 Communication Interface

NEXUS decouples its desktop frontend from the backend orchestration engine using a clean local HTTP/WebSocket boundary (`/api/v1`) and Tauri Rust IPC:

| Protocol / Group | Endpoint / Command | Method | Description |
| :--- | :--- | :--- | :--- |
| **Tauri IPC (Rust)** | `health_check`, `get_backend_url` | IPC | Verifies native shell status and resolves backend URL (`127.0.0.1:8000`) |
| **Health** | `/api/v1/health` | `GET` | Reports backend version, platform, and Ollama daemon connectivity |
| **Models** | `/api/v1/models`, `/api/v1/models/status` | `GET` | Lists installed Ollama models, quantization, and daemon status |
| **Projects** | `/api/v1/projects` | `GET`, `POST`, `PATCH`, `DELETE` | Registers local workspace paths and auto-detects language/framework |
| **Tasks** | `/api/v1/projects/{project_id}/tasks` | `GET`, `POST` | Creates engineering tasks, inspects `TaskDetailResponse`, runs/cancels DAG |
| **Knowledge** | `/api/v1/projects/{project_id}/knowledge/{index,search,stats}` | `POST`, `GET` | Triggers incremental SHA-256 indexing and hybrid RRF search |
| **Approvals** | `/api/v1/approvals`, `/api/v1/approvals/{id}/resolve` | `GET`, `POST` | Lists pending HITL gates and resolves (`approve`, `reject`, `modify`) |
| **Real-Time Stream** | `/api/v1/stream/ws/tasks/{task_id}`, `/events/tasks/{task_id}` | `WS`, `GET (SSE)` | Streams live `EventEnvelope` records with 25-second heartbeats |

*Table 3.3: Core Backend REST, WebSocket, SSE, and IPC Interfaces*

---

## 4. SYSTEM DESIGN

### 4.1 System Architecture

NEXUS follows a strict five-layer local-first architecture ensuring privilege separation between UI rendering, API routing, AI reasoning, retrieval indexing, and untrusted code execution:

1. **Client & UI Layer:** Tauri v2 desktop window wrapping static Next.js / React 19 views, CodeMirror 6 diff inspection, and xterm.js terminals, alongside planned Expo Android companion connectivity.
2. **API & Security Gateway:** FastAPI REST/WebSocket server (`127.0.0.1:8000`) enforcing CORS origin restrictions (`tauri://localhost`, `localhost:3000`), structured `NexusError` JSON responses, and `validate_workspace_path` boundary checks.
3. **Multi-Agent Orchestration Layer:** Custom asynchronous DAG orchestrator driving six specialized agents backed by the centralized `ToolRegistry` and `ApprovalService`.
4. **Local AI & Hybrid RAG Layer:** `OllamaAdapter` communicating with Ollama (`127.0.0.1:11434`) plus the `HybridRetriever` fusing SQLite FTS5 and ChromaDB/FastEmbed results.
5. **Persistence & Sandbox Layer:** Async SQLAlchemy + SQLite WAL database (`nexus.db`) and rootless Docker execution containers (`docker/Dockerfile.sandbox`).

![Figure 4.1: NEXUS Local-First System Architecture](assets/fig_system_architecture.jpg)

### 4.2 Multi-Agent Pipeline & Task State Machine

Every engineering task submitted to `OrchestrationEngine.run_task()` transitions through a strict state machine enforced by `VALID_TASK_TRANSITIONS`:

`CREATED → QUEUED → ANALYZING → PLANNING → [WAITING_APPROVAL] → EXECUTING → TESTING ↔ [DEBUGGING (≤ 3 retries)] → SECURITY_CHECK → REVIEWING → COMPLETED`

![Figure 4.2: NEXUS Multi-Agent DAG Pipeline & Task State Machine](assets/fig_agent_pipeline.jpg)

Each agent operates with a strictly scoped subset of tools defined in `AGENT_TOOL_PERMISSIONS`:

| Agent Role | Responsibility in DAG | Permitted Tools (`AGENT_TOOL_PERMISSIONS`) |
| :--- | :--- | :--- |
| **PlannerAgent** | Explores repository structure and creates step-by-step plan | `read_file`, `list_dir`, `grep_search`, `file_glob`, `git_status` |
| **DeveloperAgent** | Implements code changes, patches files, manages Git branches/commits | `read_file`, `write_file`, `patch_file`, `list_dir`, `grep_search`, `file_glob`, `git_status`, `git_diff`, `git_commit`, `git_create_branch` |
| **TesterAgent** | Generates/updates tests and executes test suites in sandbox | `read_file`, `write_file`, `list_dir`, `grep_search`, `file_glob`, `execute_command` |
| **DebuggerAgent** | Diagnoses failing test outputs and applies targeted patches (max 3 retries) | `read_file`, `patch_file`, `write_file`, `grep_search`, `file_glob`, `execute_command`, `git_diff` |
| **SecurityAgent** | Audits diffs and workspace for vulnerabilities and secret exposure | `read_file`, `grep_search`, `file_glob`, `git_diff` |
| **ReviewerAgent** | Performs final quality verification and produces completion summary | `read_file`, `git_diff`, `git_status`, `grep_search`, `file_glob` |

*Table 4.1: Multi-Agent Role Responsibilities and RBAC Tool Access Matrix*

### 4.3 System Modules

1. **Orchestration Module (`nexus.orchestration`):** `OrchestrationEngine`, `AgentContext`, and `TaskExecutionState` coordinate sequential transitions, step persistence (`TaskStep`), and bounded test-debug cycles.
2. **Agents Module (`nexus.agents`):** `BaseAgent` implements an autonomous ReAct loop (`Reason -> Act -> Observe`, `max_iterations = 10`), extracting JSON tool blocks, emitting `AGENT_THOUGHT` events, and calling `ToolRegistry`.
3. **Knowledge & RAG Module (`nexus.knowledge`):** `RepositoryIndexer` hashes files with SHA-256 for incremental scanning; `chunker.py` performs AST/header-aware chunking and `redact_secrets()`; `HybridRetriever` merges FTS5 BM25 and ChromaDB dense vector hits via RRF (`k = 60`).
4. **Tools & Security Module (`nexus.tools`, `nexus.core.security`):** Implements 11 built-in tools across file I/O, search, Git, and shell execution, guarded by `validate_workspace_path` and `ToolRiskLevel` (`HIGH` and `CRITICAL` require approval).
5. **Event Bus & Streaming Module (`nexus.core.event_bus`, `nexus.api.endpoints.stream`):** Async pub/sub queue dispatcher streaming `EventEnvelope` payloads to WebSocket and SSE clients.

### 4.4 Data Flow Diagrams (Level 0 & Level 1 DFD)

- **Level 0 Context Diagram:** Models NEXUS (`0.0`) interacting with the **Developer/User** (submitting goals/approvals, receiving diffs/traces), **Local Git Repository**, **Ollama Local LLM**, and **Docker Sandbox**.
- **Level 1 Process DFD:** Decomposes NEXUS into **1.0 Task & Policy Intake**, **2.0 Hybrid RAG Retrieval**, **3.0 Multi-Agent DAG Execution**, **4.0 Sandboxed Tool & Approval Gate**, and **5.0 Audit & Live Stream**, backed by data stores **D1 (SQLite WAL)** and **D2 (Knowledge Index)**.

![Figure 4.3: NEXUS Data Flow Diagram (Level 0 & Level 1)](assets/fig_dfd.jpg)

### 4.5 Hybrid RAG Retrieval & Zero-Trust Security Flow

The retrieval pipeline computes lexical and semantic scores concurrently and merges them using the standard Reciprocal Rank Fusion formula:

$$\text{RRF}(d) = \sum_{m \in \{\text{FTS5}, \text{Vector}\}} \frac{w_m}{k + \text{rank}_m(d)}, \quad k = 60$$

Simultaneously, every tool call passes through RBAC permission checking, risk-level classification, path-traversal confinement, and—for high-risk actions—human approval and Docker sandboxing.

![Figure 4.4: Hybrid RRF Retrieval Pipeline & Zero-Trust Tool Security Flow](assets/fig_rag_security.jpg)

### 4.6 Database Schema & Entity-Relationship Design

NEXUS uses **SQLite 3.45 in WAL mode** via `sqlite+aiosqlite` with prefixed string primary keys for deterministic traceability across logs and APIs:

| Table Name | ID Prefix | Primary Purpose | Key Columns & Foreign Keys |
| :--- | :--- | :--- | :--- |
| `projects` | `prj_` | Registered local codebases | `id`, `name`, `root_path` (unique), `language`, `framework`, `status` |
| `tasks` | `tsk_` | Engineering task lifecycle | `id`, `project_id` (FK), `goal`, `status`, `branch_name`, `model`, `debug_retries` |
| `task_steps` | `stp_` | Per-agent execution steps | `id`, `task_id` (FK), `agent_type`, `step_order`, `status`, `output`, `tokens_used` |
| `tool_executions` | `tex_` | Immutable tool call records | `id`, `step_id` (FK), `approval_id` (FK), `tool_name`, `risk_level`, `duration_ms` |
| `approvals` | `apr_` | Human-in-the-loop gate records | `id`, `task_id` (FK), `agent_type`, `tool_name`, `risk_level`, `status`, `resolution_reason` |
| `indexed_documents` | `doc_` | SHA-256 incremental file tracker | `id`, `project_id` (FK), `file_path`, `language`, `content_sha256`, `chunk_count` |
| `indexed_chunks` | `chk_` | Semantic/AST code chunks | `id`, `document_id` (FK), `project_id` (FK), `chunk_type`, `symbol_name`, `start_line`, `end_line` |
| `memory_items` | `mem_` | Human-approved durable project memory | `id`, `project_id` (FK), `title`, `category`, `status`, `source_agent`, `approved_by` |
| `audit_logs` | `aud_` | Immutable security & activity audit log | `id`, `category`, `action`, `actor`, `entity_id`, `risk_level`, `outcome` |

*Table 4.2: SQLite Database Tables and Prefixed Identifier Schema*

![Figure 4.5: NEXUS SQLite (WAL Mode) Entity-Relationship Database Schema](assets/fig_er_schema.jpg)

---

## 5. SYSTEM IMPLEMENTATION

### 5.1 Project Monorepo & Directory Structure

NEXUS is organized as a `pnpm` + **Turborepo** monorepo separating desktop UI, backend Python services, shared TypeScript contracts, and sandbox Docker configuration:

```text
nexus/
├── apps/
│   └── desktop/                  # Tauri v2 (Rust) + Next.js 16 / React 19 UI (27 screens)
│       ├── src/app/              # App Router entry & global styling
│       ├── src/components/       # Modals (CommandPalette, Permission, AiConfirmation)
│       ├── src/screens/          # Screen01Home .. Screen34CompactResponsive
│       └── src-tauri/src/        # Rust Tauri IPC & window setup (lib.rs, main.rs)
├── services/
│   └── backend/                  # Python 3.12+ FastAPI Engine
│       ├── src/nexus/agents/     # BaseAgent + 6 specialized agents
│       ├── src/nexus/ai/         # ModelProvider ABC & OllamaAdapter
│       ├── src/nexus/api/        # REST v1 router & WebSocket/SSE stream endpoints
│       ├── src/nexus/core/       # EventBus, Security path sandbox, NexusError
│       ├── src/nexus/knowledge/  # Chunker, Indexer, FTS5, VectorStore, RRF Retriever
│       ├── src/nexus/models/     # SQLAlchemy 2.0 Async ORM models
│       ├── src/nexus/orchestration/ # DAG OrchestrationEngine & TaskExecutionState
│       └── tests/                # 11 pytest unit & integration test suites
├── packages/
│   ├── shared-types/             # Shared TypeScript DTO contracts
│   └── ui/                       # Shared React UI primitives
├── docker/
│   ├── Dockerfile.sandbox        # Non-root Debian Bookworm execution container
│   └── docker-compose.dev.yml    # Development stack orchestration
└── docs/                         # PRD, Design Doc, Tech Stack & Architecture specs
```

### 5.2 Backend Implementation

The Python backend (`services/backend/src/nexus`) initializes FastAPI via `create_app()` with a `lifespan` manager that calls `await init_db()`, mounts CORS middleware restricted to local desktop origins, attaches a global `NexusError` handler, and exposes all v1 endpoints under `/api/v1`.

During task execution, `OrchestrationEngine.run_task()` drives the six agents sequentially, recording each `TaskStep` in SQLite and broadcasting `EventEnvelope` notifications through `event_bus`. If the `TesterAgent` output reports `"FAILED"` or `"ERROR"`, the engine automatically enters a bounded `debugging` loop (`max_debug_retries = 3`) before advancing to `SecurityAgent` and `ReviewerAgent`.

### 5.3 Frontend & Desktop Shell Implementation

The desktop client (`apps/desktop`) combines a **Tauri v2** Rust shell (`src-tauri/src/lib.rs`) exposing IPC commands (`health_check`, `get_backend_url`) with a statically exported **Next.js + React 19 + Tailwind CSS 4** user interface (`src/app/page.tsx`). Global keyboard shortcuts (`Ctrl+K` for Command Palette, `Ctrl+F` for Global Search, `Esc` to dismiss modals) provide rapid navigation across all 27 screens.

### 5.4 Docker Sandbox Implementation

Untrusted builds and test suites execute inside `docker/Dockerfile.sandbox`, built on `debian:bookworm-slim` with `build-essential`, `python3`, `nodejs`, `npm`, and `git`. It creates a dedicated unprivileged `nexus` user (`uid:gid = 1000:1000`), sets `WORKDIR /workspace`, and enforces `--network none`, read-only root filesystem policies, and resource limits at runtime.

### 5.5 Sample Source Code

#### 5.5.1 `services/backend/src/nexus/main.py` — FastAPI Application Factory
```python
@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncIterator[None]:
    """Application startup and shutdown lifecycle."""
    logger.info("nexus.startup", version=settings.VERSION, host=settings.HOST, port=settings.PORT)
    await init_db()
    logger.info("nexus.database_initialized")
    yield
    logger.info("nexus.shutdown")

def create_app() -> FastAPI:
    app = FastAPI(
        title="NEXUS Backend Engine",
        description="Autonomous Local-First AI Software Engineer — Backend API",
        version=settings.VERSION,
        lifespan=lifespan,
    )
    app.add_middleware(
        CORSMiddleware,
        allow_origins=settings.CORS_ORIGINS,
        allow_credentials=True,
        allow_methods=["*"],
        allow_headers=["*"],
    )
    app.include_router(api_router, prefix="/api/v1")
    return app
```

#### 5.5.2 `services/backend/src/nexus/core/security.py` — Workspace Path Sandboxing
```python
def validate_workspace_path(target_path: str, workspace_root: str) -> Path:
    """Validate that a target path is within the workspace boundary."""
    root = Path(workspace_root).resolve()
    target = (root / target_path).resolve() if not Path(target_path).is_absolute() else Path(target_path).resolve()
    try:
        target.relative_to(root)
    except ValueError:
        raise PathTraversalError(
            f"Path '{target_path}' escapes workspace boundary",
            target=str(target),
            workspace=str(root),
        )
    return target
```

#### 5.5.3 `services/backend/src/nexus/knowledge/retrieval.py` — Hybrid RRF Search
```python
RRF_K = 60

class HybridRetriever:
    """Hybrid retrieval engine combining lexical (FTS5) and semantic (ChromaDB) search."""

    async def search(
        self,
        session: AsyncSession,
        project_id: str,
        query: str,
        top_k: int = 25,
        lexical_weight: float = 1.0,
        vector_weight: float = 1.0,
    ) -> list[RetrievalResult]:
        lexical_hits = await self._search_lexical(session, project_id, query, top_k)
        vector_hits = await self._search_vector(project_id, query, top_k)
        if not lexical_hits and not vector_hits:
            return []
        fused = self._reciprocal_rank_fusion(lexical_hits, vector_hits, lexical_weight, vector_weight)
        return fused[:top_k]
```

#### 5.5.4 `services/backend/src/nexus/tools/registry.py` — RBAC Permission Enforcement
```python
class ToolRegistry:
    def validate_agent_permission(self, agent_type: str, tool_name: str) -> BaseTool:
        tool = self.get(tool_name)
        allowed = AGENT_TOOL_PERMISSIONS.get(agent_type.lower(), set())
        if tool_name not in allowed:
            raise PermissionDeniedError(
                f"Agent '{agent_type}' is not authorized to invoke tool '{tool_name}'",
                agent_type=agent_type,
                tool_name=tool_name,
            )
        return tool

    def requires_approval(self, tool: BaseTool) -> bool:
        return tool.risk_level in {ToolRiskLevel.HIGH, ToolRiskLevel.CRITICAL}
```

#### 5.5.5 `apps/desktop/src-tauri/src/lib.rs` — Tauri v2 Rust Shell IPC
```rust
#[tauri::command]
fn health_check() -> String {
    serde_json::json!({
        "status": "ok",
        "shell": "tauri",
        "version": env!("CARGO_PKG_VERSION")
    })
    .to_string()
}

#[tauri::command]
fn get_backend_url() -> String {
    "http://127.0.0.1:8000".to_string()
}
```

#### 5.5.6 `docker/Dockerfile.sandbox` — Isolated Execution Environment
```dockerfile
FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential python3 python3-pip python3-venv nodejs npm git curl ca-certificates \
    && rm -rf /var/lib/apt/lists/*
RUN groupadd -g 1000 nexus && useradd -u 1000 -g nexus -m -s /bin/bash nexus
RUN mkdir -p /workspace && chown nexus:nexus /workspace
USER nexus
WORKDIR /workspace
CMD ["/bin/bash"]
```

---

## 6. SYSTEM UI/UX & RESULTS

### 6.1 Desktop Application Interface Showcase

The NEXUS desktop workspace integrates a cyber-technical dark aesthetic (`#050B18` deep slate canvas, `#52E5FF` cyan accents, `#45E6B0` emerald status indicators), surfacing the 6-stage pipeline timeline, deterministic audit logs, and human-in-the-loop diff approval controls in one unified cockpit.

![Figure 6.1: NEXUS Desktop Application UI Showcase](assets/fig_ui_showcase.jpg)

### 6.2 Verification & Test Suite Architecture

The backend (`services/backend/tests/`) contains **11 dedicated pytest modules** covering every critical subsystem:

| Test Module | Subsystem Verified | Key Verification Scenarios |
| :--- | :--- | :--- |
| `test_health.py` | API & Ollama Health | `/api/v1/health` payload schema, Python/OS metadata, Ollama status check |
| `test_models.py` | Local LLM Inventory | `/api/v1/models` listing, model metadata & status endpoint |
| `test_projects.py` | Project CRUD | Workspace registration, path validation, auto-detection, delete cascade |
| `test_tasks.py` | Task State Machine | Task creation, detail retrieval, valid/invalid status transitions, cancellation |
| `test_agents.py` | Multi-Agent Pipeline | ReAct loop, JSON tool extraction, planner-to-reviewer execution |
| `test_ai_provider.py` | Ollama Adapter | Chat completion formatting, connection error handling, streaming chunks |
| `test_tools.py` | Tools & Security | File lifecycle (`read/write/patch/list`), `PathTraversalError`, RBAC denial |
| `test_approvals.py` | HITL Approval Engine | Pending approval creation, `approve`/`reject`/`modify` resolution |
| `test_knowledge.py` | Hybrid RAG Engine | Language detection, secret redaction, AST chunking, FTS5 + RRF search |
| `test_event_bus.py` | Async Event Bus | Topic routing, wildcard `"*"` handlers, subscriber queue delivery |
| `test_stream.py` | Real-Time Streaming | WebSocket and SSE task event stream formatting and heartbeats |

*Table 6.1: Backend Test Suites Implemented in `services/backend/tests/`*

### 6.3 Technology Trade-Off Analysis

| Selection Area | Chosen Technology | Alternative Evaluated | Key Engineering Advantage |
| :--- | :--- | :--- | :--- |
| **Desktop Shell** | Tauri v2 (Rust + WebView2) | Electron v30+ | ~12–20 MB binary & ~35–60 MB idle RAM vs. 180–350 MB in Electron, preserving RAM for Ollama |
| **Code Viewer** | CodeMirror 6 | Monaco Editor | ~350 KB modular bundle vs. ~8.5 MB monolithic bundle; native `@codemirror/merge` diffs |
| **Agent Engine** | Custom Async DAG | Heavy third-party wrappers | Zero framework lock-in, deterministic `VALID_TASK_TRANSITIONS`, clean SQLite audit logging |
| **Persistence** | SQLite 3.45 (WAL + FTS5) | External DB server (MVP) | Zero-configuration embedded persistence with concurrent read/write WAL performance |

*Table 6.2: Architectural Trade-Off Summary*

---

## 7. RISK ASSESSMENT AND MITIGATION

### 7.1 Identified Project & Operational Risks

1. **LLM Hallucination & Malformed Tool Calls:** Local models may emit invalid JSON blocks or non-existent file paths. *Mitigation:* Strict JSON extraction fallback in `BaseAgent`, bounded `max_iterations = 10`, and schema validation before tool dispatch.
2. **Unsafe Command Execution & Workspace Escape:** AI-generated code or commands could attempt to read/write outside the project directory or access network secrets. *Mitigation:* `validate_workspace_path()` canonical symlink resolution, `AGENT_TOOL_PERMISSIONS` RBAC, and rootless `--network none` Docker sandboxes.
3. **Secret Leakage into Vector/FTS Indexes:** Indexing `.env` or hardcoded API tokens could expose credentials inside prompts. *Mitigation:* Automated `redact_secrets()` sanitization inside `chunker.py` prior to FTS5 and vector indexing.
4. **Memory & VRAM Contention:** Running Ollama models alongside Docker containers and a browser shell can exhaust 16 GB systems. *Mitigation:* Lightweight Tauri v2 shell, configurable model selection (`7b` vs `14b`), and incremental SHA-256 indexing.
5. **Infinite Debug Retry Loops:** Repeated failing tests could cause unbounded token consumption. *Mitigation:* Hard cap `max_debug_retries = 3` in `TaskExecutionState` and `OrchestrationEngine`.

### 7.2 Risk Assessment Summary Matrix

| Risk Category | Potential Impact | Mitigation Strategy | Priority |
| :--- | :--- | :--- | :--- |
| **Code Execution Safety** | Host filesystem damage or unauthorized commands | Docker rootless `--network none` sandbox + HITL Approval | **Critical** |
| **Path Traversal** | Reading/writing sensitive files outside workspace | `validate_workspace_path()` canonical path check | **High** |
| **Secret Exposure** | API keys stored in RAG index or logs | Regex secret redaction (`[REDACTED]`) before chunking | **High** |
| **Resource Contention** | Out-of-memory crashes during local inference | Tauri v2 low-RAM footprint + 7B/14B model profiles | **Medium** |
| **Infinite Agent Loops** | Hung tasks or runaway compute | `max_iterations = 10` and `max_debug_retries = 3` caps | **Medium** |

*Table 7.1: Risk Assessment and Mitigation Summary*

---

## 8. CONCLUSION AND FUTURE SCOPE

### 8.1 Summary of the System

**NEXUS** demonstrates that autonomous, multi-step AI software engineering can operate privately and deterministically on a developer's local workstation. By combining a **Tauri v2 + Next.js 15** desktop interface with a **Python 3.12 / FastAPI** orchestration backend, **Ollama** local inference, **Hybrid FTS5 + Vector RRF retrieval**, **RBAC tool governance**, and **rootless Docker sandboxing**, NEXUS delivers full-lifecycle engineering assistance while keeping developers firmly in control.

### 8.2 Limitations of the Current System

1. Local inference throughput depends heavily on available GPU VRAM; CPU-only execution of 14B+ models incurs higher latency.
2. The Android mobile companion and PostgreSQL/`pgvector` scaling tier are architected for V1 rather than bundled in the current desktop MVP.
3. Multi-user team synchronization and enterprise SSO are outside the local single-developer MVP boundary.

### 8.3 Conclusion

Through **NEXUS**, theoretical concepts in multi-agent orchestration, information retrieval, systems security, and cross-platform desktop engineering have been unified into a cohesive, auditable software platform. The project validates that privacy-first local AI tools can rival cloud assistants in workflow breadth while providing superior transparency, security boundaries, and zero recurring inference cost.

### 8.4 Future Scope

1. **Android Companion Application (V1):** React Native / Expo client connected over encrypted LAN/Tailscale relay for remote push notifications and one-tap HITL approvals.
2. **PostgreSQL + `pgvector` Enterprise Tier:** Seamless migration path from SQLite WAL for large multi-million-LOC monorepos.
3. **Full Cross-Language Tree-Sitter Call Graphs:** Deeper AST dependency traversal across Python, TypeScript, Rust, and Go.
4. **Plugin & Capability Registry:** Sandboxed community extensions for custom linters, issue trackers, and CI/CD webhooks.
5. **Automated Benchmark Harness:** Integrated SWE-bench style evaluation suite inside `tests/` to measure patch pass-rates across local model quantizations.

---

## 9. REFERENCES

1. **Cormack, G. V., Clarke, C. L. A., & Buettcher, S.** (2009). *Reciprocal Rank Fusion Outperforms Condorcet and Individual Rank Learning Methods*. Proceedings of the 32nd International ACM SIGIR Conference.
2. **FastAPI Documentation** — High-performance Python async web framework. https://fastapi.tiangolo.com/
3. **Tauri v2 Documentation** — Build smaller, faster, and more secure desktop applications with Rust. https://v2.tauri.app/
4. **Next.js Documentation** — The React Framework for Static & Server Web Applications. https://nextjs.org/docs
5. **Ollama Documentation** — Run Llama 3.3, Qwen 2.5 Coder, and DeepSeek locally. https://ollama.com/
6. **SQLite Documentation** — Write-Ahead Logging (WAL) & FTS5 Full-Text Search Extension. https://www.sqlite.org/fts5.html
7. **SQLAlchemy 2.0 Documentation** — Python SQL Toolkit and Async Object Relational Mapper. https://docs.sqlalchemy.org/
8. **Docker Engine Security Documentation** — Rootless Containers, Namespaces, and Network Isolation. https://docs.docker.com/engine/security/
9. **CodeMirror 6 Documentation** — Extensible Code and Diff Editor for the Web. https://codemirror.net/docs/
10. **xterm.js Documentation** — Full-featured Terminal Emulator for Web Applications. https://xtermjs.org/
11. **Pydantic v2 & Pydantic Settings Documentation** — Data validation using Python type hints. https://docs.pydantic.dev/
12. **Tree-sitter Documentation** — Incremental Parsing System for Programming Tools. https://tree-sitter.github.io/
