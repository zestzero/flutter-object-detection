This response provides the Architecture Decision Record (ADR) for the core technical choice and a detailed, parallel implementation plan that prepares the system for future multi-agent functionality.

---

## 1. Architecture Decision Record (ADR)

### ADR-001: Hybrid On-Device ML Architecture for Object Categorization

| Metadata | Details |
| :--- | :--- |
| **Title** | Hybrid On-Device ML Architecture |
| **Status** | Accepted |
| **Date** | 2026-07-23 |
| **Decision** | Implement a **Hybrid Architecture** combining a lightweight **Object Detection Model** (TFLite) and a **Distilled Classification Model** (Quantized). |
| **Context** | The core requirements are **real-time performance** (low latency) and **data privacy** (on-device processing) within a Flutter mobile application. A single, monolithic LLM is too resource-intensive. |
| **Options Considered** | 1. Full Gemma 4 deployment (Rejected: Too slow, too large). 2. Pure Cloud API Call (Rejected: Violates privacy/latency requirements). 3. Pure CNN Classification (Rejected: Cannot provide spatial localization/bounding boxes). |
| **Decision Rationale** | The Hybrid approach strategically offloads complexity. The fast, optimized Object Detector handles *localization* (where the object is), and the smaller Classifier handles *labeling* (what the object is). This maximizes speed on the device while maintaining high overall accuracy. |
| **Consequences (Pros)** | ✅ **Low Latency:** Enables near real-time feedback. ✅ **Privacy:** All sensitive image data remains on the device. ✅ **Efficiency:** Utilizes specialized, lightweight models rather than a massive general-purpose LLM. |
| **Consequences (Cons)** | ❌ **Increased Complexity:** Requires managing and integrating two separate ML models and their conversion pipelines. ❌ **Accuracy Trade-off:** Accuracy may be slightly lower than a single, massive, cloud-based model. |

---

## 2. Detailed Implementation Plan

This plan is divided into a **Sequential Path** (for MVP completion) and a **Parallel Path** (for future multi-agent scalability).

### A. Sequential Path (MVP Focus: Detection & Classification)

This path prioritizes getting the core functionality (FR-01 to FR-04) working quickly.

| Phase | Task | Deliverable | Tools/Focus | Duration Estimate |
| :--- | :--- | :--- | :--- | :--- |
| **1. Setup & Foundation** | Set up Flutter project structure and ML environment. | Working Flutter environment with TFLite setup. | Flutter, TFLite package | 1 Week |
| **2. Object Detector Integration** | Acquire/Convert a lightweight Object Detector (YOLO/SSD) into `.tflite`. | Function that takes an image and returns raw bounding box coordinates (x, y, width, height). | Python/TensorFlow $\rightarrow$ TFLite Conversion | 2 Weeks |
| **3. Classifier Integration** | Acquire/Train a small, quantized Classification Model. | Function that takes a cropped image patch and returns a category label (e.g., "Car", "Pedestrian"). | Quantization tools, TFLite | 2 Weeks |
| **4. Flutter Integration** | Write the core UI logic to orchestrate the process. | Fully functional app displaying bounding boxes and labels on a captured image. | Flutter UI, State Management | 2 Weeks |
| **5. Performance Tuning** | Profile the entire pipeline and optimize model loading. | Latency metrics confirming target (<500ms) is met. | Profiling tools, TFLite Delegates | 1 Week |

### B. Parallel Path (Future-Proofing: Multi-Agent Workflow)

This path runs alongside the Sequential Path, preparing the system to handle more complex, multi-step reasoning agents in the future.

| Agent Focus | Task | Goal for Parallel Execution | Dependencies |
| :--- | :--- | :--- | :--- |
| **Agent 1: Perception (Detection)** | **Core Function:** Detect all objects and provide bounding boxes. | **Status:** Complete (Sequential Path). This is the input for all other agents. | Phase 2 Completion |
| **Agent 2: Classification (Labeling)** | **Core Function:** Classify cropped regions. | **Status:** Complete (Sequential Path). Provides the initial *meaning* of the detected objects. | Phase 3 Completion |
| **Agent 3: Contextual Reasoning (New)** | **Core Function:** Analyze the relationship *between* detected objects and generate a high-level action or suggestion. (e.g., If "Car" is near "Pedestrian," suggest "Caution"). | **Goal:** Develop a lightweight reasoning module (potentially a small, fine-tuned LLM prompt engine) that receives the output of Agents 1 & 2. | Completion of Agents 1 & 2 |
| **Agent 4: Action Execution (Future)** | **Core Function:** Interface with external APIs or device features based on the reasoning from Agent 3 (e.g., "Call emergency services"). | **Goal:** Define the interface layer for external actions. | Completion of Agent 3 |

### Summary of Plan Flow

1.  **Execute the Sequential Path** until the MVP is stable and meets performance goals.
2.  **Simultaneously execute the Parallel Path** by isolating the logic for Agents 3 and 4. This ensures that when the core detection/classification works, you are immediately ready to plug in the more complex reasoning layer without needing to rebuild the foundation.