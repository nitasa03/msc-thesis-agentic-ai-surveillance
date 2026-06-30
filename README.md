# Agentic AI for Autonomous Incident Reporting in Surveillance Systems

This repository contains the implementation prototype for my MSc thesis on an **agentic AI framework for autonomous incident reporting in surveillance systems**.

The project demonstrates how surveillance anomaly-event evidence can be transformed into:

- structured event intervals
- object-enriched event context
- memory-aware interpretation
- prioritized incident reports
- human-readable LLM-enhanced summaries

---

## Thesis Aim

The aim of this project is to design and evaluate a scoped prototype of an **agentic AI pipeline** that extends anomaly-event evidence into more meaningful and operationally useful incident reports for surveillance monitoring.

Instead of stopping at anomaly detection alone, the framework aims to:

- abstract abnormal frame-level evidence into event intervals
- enrich events with object-level visual context
- interpret events using reasoning and prioritisation
- store and retrieve contextual memory
- update memory through feedback
- generate structured and human-readable incident reports

---

## What Makes This Project Agentic AI

This implementation is not based on a single predictive model alone.  
It follows a connected, staged, goal oriented workflow:

1. **Event abstraction** from anomaly evidence  
2. **Perception enrichment** using object detection  
3. **Reasoning and prioritisation** using structured rules  
4. **Contextual memory retrieval** for historical comparison  
5. **Structured incident reporting**  
6. **Feedback from reporting back into memory**  
7. **LLM-based final narrative reporting**

The framework is therefore agentic in the sense that it does not only detect abnormality, but also organizes, interprets, contextualizes, reports, and updates its own memory for future use.

---

## Implemented Pipeline

The current prototype follows these stages:

### 1. Input preparation
Selected ShanghaiTech frame-sequence data is used as surveillance input.

### 2. Event abstraction
Frame-level anomaly masks are converted into structured event intervals.

### 3. Perception enrichment
YOLO object detection is applied to representative event frames to add semantic scene context.

### 4. Reasoning and prioritisation
Rule-based logic assigns event type and severity.

### 5. Structured incident reporting
Each interpreted event is converted into a structured incident record with recommended action.

### 6. Contextual memory
Prior incidents are stored and retrieved for comparison with current events.

### 7. Feedback loop
Final report outputs are written back into memory to support adaptive future interpretation.

### 8. LLM reporting layer
GPT-4o mini is used to generate concise human-readable incident summaries from structured memory-aware incident records.

### 9. Evaluation
Baseline anomaly-event outputs are compared with final memory-aware and LLM-enhanced reporting outputs.

---

## Dataset

This prototype uses a **selected subset** of the ShanghaiTech Campus Dataset in **frame-sequence format**.

The implementation uses:

- selected surveillance frame folders
- corresponding frame-level anomaly masks
- representative event frames for object detection

The dataset is used in a scoped experimental form for feasibility and prototype evaluation.

---

## Models and Methods Used

### Object Detection
- **YOLO (Ultralytics)** for visual object detection on event key frames

### LLM Reporting
- **GPT-4o mini** for final narrative incident summary generation

### Reasoning
- transparent **rule-based reasoning and prioritisation**

### Memory
- lightweight **CSV-based contextual memory** for prototype historical comparison and feedback updates

---

## Main Outputs

The project generates the following categories of outputs:

### Baseline and preprocessing outputs
- selected input metadata
- frame-summary files
- baseline abnormal event intervals

### Perception outputs
- YOLO detection results
- event-level object summaries

### Interpretation and reporting outputs
- interpreted events
- structured incident reports
- recommended actions
- memory-aware report tables

### Memory outputs
- contextual memory store
- updated memory after reporting feedback
- memory snapshot files

### LLM outputs
- GPT-4o mini incident summaries
- rule-based vs LLM summary comparisons

### Evaluation outputs
- baseline vs final comparison tables
- event type, severity, and action summaries
- memory match summaries
- representative case examples
- final evaluation overview

---

## Repository Structure

```text
Thesis_Project/
│
├── data/
│   ├── raw/
│   │   └── selected 6 frame-sequence folders
│   └── metadata/
│       ├── selected_videos.csv
│       ├── video_summary.csv
│       ├── baseline_events.csv
│       ├── baseline_events.json
│       ├── detections.csv
│       ├── event_object_summary.csv
│       ├── merged_events.csv
│       ├── interpreted_events.csv
│       ├── incident_reports.csv
│       ├── incident_reports.json
│       ├── event_memory.csv
│       ├── memory_enriched_events.csv
│       ├── memory_reasoned_events.csv
│       ├── event_memory_updated.csv
│       ├── event_memory_snapshot.csv
│       ├── baseline_vs_final_comparison.csv
│       ├── event_type_summary.csv
│       ├── severity_summary.csv
│       ├── action_summary.csv
│       ├── memory_match_summary.csv
│       ├── repetition_summary.csv
│       ├── case_examples.csv
│       ├── llm_input_records.csv
│       ├── llm_prompt_template.txt
│       ├── incident_reports_llm.csv
│       ├── incident_reports_llm.json
│       ├── summary_comparison.csv
│       ├── final_evaluation_overview.csv
│       └── final_case_examples.csv
│
├── notebooks/
│   ├── 01_dataset_exploration.ipynb
│   ├── 02_baseline_event_table.ipynb
│   └── Thesis_Project_Colab.ipynb
│
├── outputs/
│   └── frames/
│       └── sample_frames/
│
├── results/
│   └── charts / screenshots / selected visuals
│
├── README.md
├── requirements.txt
├── .gitignore
└── .env.example


## How to Run

The early stages of dataset preparation and exploration were carried out locally in VS Code.  
The main implementation pipeline was executed in Google Colab, including YOLO inference, memory-aware reporting, GPT-4o mini reporting, and final evaluation output generation.

## Setup Requirements

- Place selected frame-sequence folders under `data/raw/`
- Place metadata and generated outputs under `data/metadata/`
- Install dependencies from `requirements.txt`
- Provide an OpenAI API key through environment variables for the LLM reporting step

## LLM Usage

GPT-4o mini is used only in the final reporting layer to generate concise human-readable incident summaries from structured memory-aware report records.

## Scope of the Implementation

This repository contains a scoped prototype implementation of the proposed framework. The implementation is limited to a selected dataset subset, frame-sequence input, rule-based reasoning, lightweight CSV-based memory, and prototype-scale evaluation.

## Key Contribution

The main contribution of this work is not the development of a new anomaly detector from scratch. Instead, it shows how baseline anomaly-event evidence can be extended through event abstraction, perception enrichment, reasoning, contextual memory, feedback, structured reporting, and LLM-enhanced narrative reporting to produce more interpretable and operationally useful surveillance outputs.

## Future Improvements

Possible future extensions include larger-scale dataset coverage, a trainable anomaly-detection backbone, richer memory retrieval methods, real-time multi-camera support, interactive natural-language querying over stored incident memory, expanded evaluation on additional datasets, and deployment-oriented optimization.

## Acknowledgement

This repository was prepared as part of an MSc thesis implementation and documentation workflow.

## Author

Nibedita Satapathy  
MSc Thesis Project  
Liverpool John Moores University
