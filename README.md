<div align="center">

# 🔍 SysLens AI

### *An AI-Assisted Windows System Telemetry & Storage Analysis Platform*

**Real-Time Hardware Monitoring • Deep Drive Scanning • Natural-Language System Diagnostics**

[![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/karthik933-pixel/SysLens)
[![Engine](https://img.shields.io/badge/Engine-Rust-DEA584?style=for-the-badge&logo=rust&logoColor=black)](https://www.rust-lang.org/)
[![Reasoning](https://img.shields.io/badge/AI%20Layer-Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Frontend](https://img.shields.io/badge/UI-TypeScript%20%7C%20HTML%20%7C%20CSS-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Institution](https://img.shields.io/badge/Amrita%20Vishwa%20Vidyapeetham-Team%208-A41034?style=for-the-badge)](#team-8)

*Turn raw Windows telemetry and disk metrics into plain-English answers and actionable fixes — all in one lightweight desktop dashboard.*

</div>

---

## 🎯 Why SysLens AI?

Diagnosing performance bottlenecks and storage bloat on Windows normally forces users to juggle **Task Manager**, **Resource Monitor**, and **File Explorer** — staring at raw counters with zero guidance on *why* things are slow or *what* to do next.

**SysLens AI** unifies **real-time hardware telemetry**, **multithreaded deep drive scanning**, and an **integrated LLM-powered AI assistant** into a single, responsive four-tab desktop utility. Instead of decoding cryptic metrics, users can inspect system health at a glance and query their machine in plain English.

---

## 🏗️ Three-Layer Architecture

SysLens AI separates high-frequency native sampling, contextual AI reasoning, and UI rendering into three cleanly decoupled layers:

```mermaid
flowchart LR
    subgraph L1["1. Native Telemetry & Scanner Engine (Rust)"]
        direction TB
        T["Low-Overhead Telemetry\n• Per-core CPU load\n• RAM & Pagefile usage\n• Per-process hard page faults\n• Disk I/O throughput & queue depth"]
        S["Parallel Drive Scanner\n• Multithreaded drive traversal\n• Mutex & RwLock shared state\n• Logical vs. physical size indexing"]
    end

    subgraph L2["2. AI Reasoning Layer (Python)"]
        direction TB
        CTX["Live Context Assembler\n• Real-time hardware metrics\n• Indexed file inventory"]
        LLM["Large Language Model\n• Natural-language Q&A\n• Root-cause & cleanup advice"]
        CTX --> LLM
    end

    subgraph L3["3. Interactive Dashboard (TypeScript / HTML / CSS)"]
        direction TB
        UI["4-Tab Responsive UI\n1. Storage & Disk I/O\n2. Memory & Paging\n3. Processes & CPU\n4. AI System Agent"]
    end

    L1 -->|"Live metrics & file index"| L2
    L1 -->|"Real-time streams"| L3
    L2 -->|"Diagnostics & recommendations"| L3
```

| Layer | Technology | Responsibility |
| :--- | :--- | :--- |
| **Native Engine** | **Rust** | Low-overhead sampling of CPU, memory, hard page faults, and disk I/O; parallel multithreaded drive scanning protected by `Mutex` and `RwLock` so the UI stays responsive during large scans. |
| **Reasoning Layer** | **Python + LLM** | Feeds live system telemetry and the indexed file inventory into a Large Language Model so the assistant has real-time context about what is running and stored on the machine. |
| **Frontend Dashboard** | **TypeScript, HTML, CSS** | Presents live diagnostics, interactive tables, alerts, and the conversational AI agent across a responsive four-tab interface. |

---

## ✨ Core Dashboard Modules

### 1. 💾 Storage & Disk I/O
- **Multi-Drive Capacity Overview:** Reports real-time capacity and utilization across all connected drives.
- **Top Space & Activity Ranking:** Surfaces the largest and most frequently accessed files on the system.
- **Cluster Slack Detection:** Compares **logical file size** against **physical size on disk** to expose wasted space caused by large numbers of small files.
- **I/O Telemetry:** Tracks disk throughput and queue depth to spot storage bottlenecks.

### 2. 🧠 Memory & Paging
- **RAM vs. Pagefile Contrast:** Visualizes physical memory consumption alongside Windows pagefile activity.
- **Automated Thrashing Detection:** Triggers a thrashing alert when **RAM utilization exceeds 90%**, **hard page faults spike**, and **CPU efficiency declines** simultaneously.
- **Offender Attribution:** Pinpoints the exact processes driving excessive paging so you can act immediately.

### 3. ⚙️ Processes & CPU
- **Per-Core CPU Utilization:** Monitors load across individual logical cores in real time.
- **Live Process Inspector:** Displays **PID**, **parent process**, **thread count**, and **execution state** for active tasks.
- **Noise Control:** Lets users lower the scheduling priority of noisy background tasks directly from the dashboard.

### 4. 🤖 AI System Agent
- **Plain-English File Discovery:** Locate files by name using natural-language queries against the live indexed inventory.
- **Smart Cleanup Recommendations:** Identifies high-impact cleanup targets among heavy folders and stale files.
- **Root-Cause Diagnostics:** Explains CPU spikes, memory pressure, and thrashing events in clear language, recommending which processes to close or deprioritize.

---

## ⚡ Engineering Highlights

- **Non-Blocking Parallel Scans:** Multithreaded Rust traversal with `Mutex` and `RwLock` synchronization keeps telemetry and UI interactions smooth even while scanning entire drives.
- **Context-Aware AI:** Rather than generic troubleshooting tips, the Python reasoning layer grounds LLM responses in **live machine state** (active processes, page fault spikes, and indexed file metadata).
- **Actionable Over Raw:** Designed to bridge the gap between low-level Windows internals and everyday usability.

---

## 📌 Project Status

> **Repository Initialized:** This repository currently holds the project specification and is being actively built out across its Rust telemetry engine, Python AI reasoning layer, and TypeScript dashboard.

```bash
git clone https://github.com/karthik933-pixel/SysLens.git
cd SysLens
```

---

## 👥 Team 8

Developed at **Amrita Vishwa Vidyapeetham** *(Deemed to be University under Section 3 of UGC Act, 1956)*:

| Name | Roll Number |
| :--- | :--- |
| **Archand S** | `CB.AI.U4QTS25007` |
| **Karthik MG** | `CB.AI.U4QTS25026` |
| **Krishiv S Iyer** | `CB.AI.U4QTS25028` |
| **Siddharth J** | `CB.AI.U4QTS25040` |

---

## 🏷️ Keywords

`System Monitoring` • `Disk Analysis` • `Memory Paging` • `Thrashing Detection` • `Process Management` • `Rust` • `Large Language Models` • `Natural-Language Interface` • `Windows.`
