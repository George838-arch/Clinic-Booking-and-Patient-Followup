# Clinic Booking & Patient Follow-up Automation System

<p align="center">
  <strong>A modular, n8n-based clinic automation project</strong><br/>
  Patient intake · Identity & registration · Doctor availability · Booking · Appointment changes · FAQ with RAG · Reminders · Error handling
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-n8n-orange?logo=n8n" alt="n8n"/>
  <img src="https://img.shields.io/badge/Automation-Workflow%20Orchestration-2F6FED" alt="Workflow automation"/>
  <img src="https://img.shields.io/badge/Integrations-WhatsApp%20%7C%20Google%20%7C%20Telegram-17A398" alt="Integrations"/>
  <img src="https://img.shields.io/badge/Scope-Modules%201--7-blueviolet" alt="Modules 1 to 7"/>
</p>

---

## Table of Contents

- [1. Project Overview](#1-project-overview)
- [2. The Problem We Address](#2-the-problem-we-address)
- [3. What the System Does](#3-what-the-system-does)
- [4. Architecture at a Glance](#4-architecture-at-a-glance)
- [5. Module-by-Module Guide](#5-module-by-module-guide)
- [6. Error Handling and Reliability](#6-error-handling-and-reliability)
- [7. Data and Integrations](#7-data-and-integrations)
- [8. Repository Structure](#8-repository-structure)
- [9. Setup and Import Guide](#9-setup-and-import-guide)
- [10. Configuration Checklist](#10-configuration-checklist)
- [11. How to Test the System](#11-how-to-test-the-system)
- [12. Troubleshooting](#12-troubleshooting)
- [13. Security and Safe Operation](#13-security-and-safe-operation)
- [14. Current Scope and Important Notes](#14-current-scope-and-important-notes)
- [15. Team](#15-team)

---

## 1. Project Overview

The **Clinic Booking & Patient Follow-up Automation System** is designed to organize common clinic operations through connected, purpose-specific n8n workflows.

The project uses **n8n as its automation and orchestration layer**. It connects patient communication channels with scheduling logic, Google Sheets records, Google Calendar events, AI-assisted request understanding, and reminder processing.

The main idea is simple:

> A patient sends a request. The system understands the request, validates the required information, sends it to the correct workflow, performs the required operation, and returns an appropriate result.

Instead of building one huge workflow that does everything, the project separates responsibilities into **Modules 1–7**. This makes the automation easier to understand, test, maintain, and extend.

### Project goals

- Organize patient requests through a central intake and routing workflow.
- Identify patients and register new patients when needed.
- Check doctor schedules and appointment availability.
- Create and manage appointment records.
- Support cancellation and rescheduling of existing appointments.
- Answer clinic questions using a document-based RAG workflow.
- Run a scheduled reminder workflow.
- Validate data and record errors instead of silently ignoring failures.

## 2. The Problem We Address

Clinics can face several operational problems when appointment handling depends on manual messages and disconnected tools.

| Challenge | Why it matters | Our automation approach |
|---|---|---|
| Manual request handling | Staff repeatedly read, classify, and forward requests. | Module 1 classifies and routes incoming requests. |
| Patient identification | A request must be connected to the correct patient record. | Module 2 validates patient details and checks existing records. |
| Scheduling conflicts | A requested time may already be occupied or outside working hours. | Module 3 checks schedules, exceptions, and existing appointments. |
| Booking coordination | A booking must be checked and represented in more than one system. | Module 4 validates the slot, creates the calendar event, and saves the appointment record. |
| Appointment changes | Cancellation and rescheduling require careful updates to existing records. | Module 5 handles both operations through dedicated paths. |
| Repeated clinic questions | Staff may answer the same policy and service questions many times. | Module 6 retrieves relevant information from clinic documents. |
| Follow-up reminders | Patients may need a reminder before an appointment. | Module 7 runs on a schedule and processes reminder data. |
| Operational failures | One integration can fail while another operation has already succeeded. | Validation and error logging help identify and investigate failures. |

## 3. What the System Does

At a high level, the project contains these capabilities:

1. **Receive and understand requests** from WhatsApp.
2. **Route each request** to the workflow responsible for that operation.
3. **Verify or register patients** using structured patient information.
4. **Check doctor availability** using working hours, exceptions, and existing appointments.
5. **Create bookings** after validation and final conflict checks.
6. **Cancel or reschedule existing appointments** through controlled workflows.
7. **Answer clinic FAQs** using a retrieval-augmented generation (RAG) flow.
8. **Process scheduled reminders** using the configured reminder channel.
9. **Track errors** in workflows that include explicit error-building and logging paths.

---

## 4. Architecture at a Glance

### 4.1 Main workflow architecture

The architecture is modular. Module 1 is the main patient-intake and intent-routing workflow. It delegates work to other workflows instead of implementing every business operation itself.

```mermaid
flowchart TD
    P[Patient] --> WA[WhatsApp]
    WA --> M1[Module 1<br/>Intake & Intent]

    M1 -->|Booking request| M2[Module 2<br/>Identity & Registration]
    M1 -->|Cancel / Reschedule| M5[Module 5<br/>Cancel & Reschedule]
    M1 -->|Clinic FAQ| M6[Module 6<br/>FAQ with RAG]
    M1 -->|Needs clarification| CL[Clarification response]

    M2 --> M3[Module 3<br/>Doctor Availability]
    M3 -->|Available slot| M4[Module 4<br/>Booking Engine]
    M3 -->|Reschedule availability| M5

    M4 --> GS[(Google Sheets)]
    M4 --> GC[(Google Calendar)]
    M5 --> GS
    M5 --> GC
    M6 --> VS[(In-memory Vector Store)]

    M7[Module 7<br/>Scheduled Reminder] --> GS
    M7 --> TG[Telegram node]

    M3 --> EH[Validation / error paths]
    M4 --> EH
    M5 --> EH
```

**How to read this diagram:** arrows show the main logical handoffs. A workflow may contain additional internal branches, validation nodes, notifications, and return paths.

### 4.2 Request lifecycle

```mermaid
sequenceDiagram
    participant Patient
    participant WhatsApp
    participant M1 as M1 - Orchestrator
    participant Module as Specialized Module
    participant Data as Sheets / Calendar

    Patient->>WhatsApp: Send a message
    WhatsApp->>M1: Incoming message
    M1->>M1: Normalize and classify intent
    M1->>M1: Validate routing information
    M1->>Module: Execute selected workflow
    Module->>Data: Read or update required data
    Data-->>Module: Operation result
    Module-->>M1: Structured result (where applicable)
    M1-->>WhatsApp: Route or prepare patient response
    WhatsApp-->>Patient: Response
```

### 4.3 Why modules are separated

- **Clear responsibility:** each module has a specific job.
- **Reusability:** availability logic can be called by booking and rescheduling.
- **Maintainability:** a change in one business process does not require rewriting the whole system.
- **Debugging:** execution history can be inspected at the workflow level.
- **Extensibility:** future features can be added without turning the orchestrator into one oversized workflow.

---

## 5. Module-by-Module Guide

This README documents the repository's current **Modules 1–7**. The descriptions below follow the workflow files currently stored in the `workflows/` directory.

### Module 1 — Intake and Intent

**File:** `workflows/Module_1_Intake_and_Intent.json`  
**Workflow name in n8n:** `M1 - Intake and Intent`

**Purpose:** This is the main entry point for incoming WhatsApp conversations. It receives a message, prepares the message data, uses an AI Agent with a Google Gemini Chat Model and a Structured Output Parser to identify the request, and routes the request.

**Main nodes in the current workflow:**

- WhatsApp Trigger
- Edit Fields
- AI Agent
- Google Gemini Chat Model
- Simple Memory
- Structured Output Parser
- Is FAQ?
- Route Intent
- Prepare Booking Request
- Prepare Cancellation Request
- Prepare Reschedule Request
- Prepare FAQ Request
- Prepare Human Support
- Prepare Clarification
- Send Clarification
- Execute Workflow calls to Modules 2, 5, and 6

**Simplified flow:**

```mermaid
flowchart TD
    A[WhatsApp Trigger] --> B[Normalize message]
    B --> C[AI Agent + Gemini]
    C --> D[Structured Output Parser]
    D --> E{Is FAQ?}
    E -->|Yes| F[Module 6 - FAQ RAG]
    E -->|No| G{Route intent}
    G -->|BOOK| H[Module 2 - Identity]
    G -->|CANCEL| I[Module 5 - Cancellation]
    G -->|RESCHEDULE| I
    G -->|Unclear| J[Clarification message]
    G -->|HUMAN_SUPPORT| K[Prepared support branch]
```

**Important:** The workflow's sticky note says that the human-support branch is prepared but does not yet have a next step. Do not assume that it is a complete staff-escalation process.

**In simple words:** Module 1 acts like a receptionist. It understands what the patient is asking for and directs the request to the correct place.

---

### Module 2 — Patient Identity and Registration

**File:** `workflows/Module_2_Patient_Identity_and_Registration.json`  
**Workflow name in n8n:** `M2 - Patient Identity and Registration`

**Purpose:** Collect patient details, validate the submitted information, search for an existing patient record, and create a new record when the patient is not already registered.

**Main nodes in the current workflow:**

- Start (Execute Workflow Trigger)
- Ask Patient Details (Form)
- Read Form Answers
- Validate Patient Data
- Is Data Valid?
- Get Patients
- Check Existing Patient
- Patient Match Status
- Generate Patient ID
- Create Patient Record
- Return New Patient
- Return Existing Patient
- Staff Review Required
- Send Patient Notice
- Prepare Availability Request
- Call M3 - Doctor Availability

**Simplified flow:**

```mermaid
flowchart TD
    A[Request from Module 1] --> B[Collect patient details]
    B --> C[Read form answers]
    C --> D[Validate patient data]
    D --> E{Valid?}
    E -->|No| F[Validation error response]
    E -->|Yes| G[Search patient records]
    G --> H{Patient match status}
    H -->|Existing| I[Return existing patient]
    H -->|New patient| J[Generate Patient ID]
    J --> K[Create patient record]
    H -->|Needs review| L[Staff review required]
    I --> M[Prepare availability request]
    K --> M
    M --> N[Module 3 - Availability]
```

**In simple words:** Before the system proceeds with a booking, it needs to know who the patient is. Module 2 checks whether the patient already exists or needs to be registered.

**Important:** Patient identity should come from the verified workflow result, not from an untrusted ID typed into a chat message.

---

### Module 3 — Doctor Availability

**File:** `workflows/Module_3_Doctor_Availability.json`  
**Workflow name in n8n:** `M3 - Doctor Availability`

**Purpose:** Calculate the available appointment slots for a doctor on a requested date.

**Main nodes in the current workflow:**

- Start (Execute Workflow Trigger)
- Validate Input
- Input Valid?
- Get Doctors
- Match Doctor
- Doctor Active?
- Get Working Hours
- Generate Slots
- Working Slots Found?
- Get Exceptions
- Remove Exceptions
- Slots After Exceptions?
- Get Appointments
- Filter Busy Slots
- Build Final Output
- Tag Sheets Error
- Tag Data Error
- Is Reschedule?
- Call Module 4 - Booking Engine
- Call Module 5 - Cancel and Reschedule

**Availability logic:**

```mermaid
flowchart TD
    A[Availability request] --> B[Validate input]
    B --> C[Find doctor]
    C --> D{Doctor active?}
    D -->|No| X[Return doctor error]
    D -->|Yes| E[Read working hours]
    E --> F[Generate possible slots]
    F --> G[Apply schedule exceptions]
    G --> H[Read existing appointments]
    H --> I[Remove busy slots]
    I --> J[Build availability result]
    J --> K{Request type}
    K -->|Booking| L[Module 4]
    K -->|Rescheduling| M[Return to Module 5]
```

**What is an exception?** An exception is a schedule rule that changes normal working availability—for example, a day off or a blocked period. The workflow removes slots that conflict with the configured exceptions.

**What is a busy slot?** A generated slot that overlaps an existing appointment and therefore cannot be offered as free.

**In simple words:** Module 3 builds the doctor's possible schedule, removes unavailable periods, and removes times already occupied by appointments.

---

### Module 4 — Booking Engine

**File:** `workflows/Module_4_Booking_Engine.json`  
**Workflow name in n8n:** `M4 - Booking Engine`

**Purpose:** Perform the booking operation after receiving the availability result from Module 3.

**Main nodes in the current workflow:**

- Start (Execute Workflow Trigger)
- Validate Input
- Input Valid?
- Get Doctor Bookings
- Check Conflicts
- Slot Free?
- Final Calendar Check
- Check Calendar
- Calendar Free?
- Create Calendar Event
- Build Record
- Save Appointment
- Confirm Patient (Gmail)
- Notify Doctor (Gmail)
- Build Error
- Log Error
- Compose Result
- Send WhatsApp Message
- Return Result

**Simplified flow:**

```mermaid
flowchart TD
    A[Availability result from M3] --> B[Validate booking input]
    B --> C[Check existing sheet bookings]
    C --> D{Slot free in Sheets?}
    D -->|No| X[Build failure result]
    D -->|Yes| E[Final Google Calendar check]
    E --> F{Calendar free?}
    F -->|No| X
    F -->|Yes| G[Create calendar event]
    G --> H[Build appointment record]
    H --> I[Save appointment in Sheets]
    I --> J[Send notifications]
    J --> K[Compose and return result]
    X --> L[Build and log error]
```

**Why are there two availability checks?**

Module 3 calculates candidate slots. Module 4 performs additional conflict checks before creating the booking. This is important because availability can change between the first check and the final booking attempt.

**In simple words:** Module 4 is the part that actually creates a booking. It checks again, creates the calendar event, saves the appointment record, and prepares the result.

**Reliability note:** The workflow contains explicit error-building and error-logging nodes. A failure during a multi-service operation must be investigated before treating the booking as fully completed.

---

### Module 5 — Cancel and Reschedule

**File:** `workflows/Module_5_Cancel_and_Reschedule.json`  
**Workflow name in n8n:** `M5 - Cancel and Reschedule`

**Purpose:** Manage two operations on an existing appointment:

- **5A — Cancellation**
- **5B — Rescheduling**

The workflow starts through an Execute Workflow Trigger and uses a Route Request switch to select the appropriate path. It also calls Module 3 during the rescheduling availability-check stage.

#### 5A — Cancellation

**Current workflow stages:**

1. Validate the cancellation input.
2. Retrieve the patient's appointments.
3. Select the requested appointment.
4. Check whether cancellation is allowed.
5. Retrieve doctor/calendar information.
6. Find and match the calendar event.
7. Delete the calendar event.
8. Update the appointment status in Google Sheets.
9. Prepare notifications and audit information.
10. Build and log errors when required.
11. Compose and return the result.

```mermaid
flowchart TD
    A[Cancellation request] --> B[Validate input]
    B --> C[Get patient appointments]
    C --> D[Select target appointment]
    D --> E{Can cancel?}
    E -->|No| X[Return controlled failure]
    E -->|Yes| F[Find matching calendar event]
    F --> G{Event found?}
    G -->|No| X
    G -->|Yes| H[Delete calendar event]
    H --> I[Update appointment status]
    I --> J[Prepare notifications and audit]
    J --> K[Return result]
    X --> L[Build and log error]
```

#### 5B — Rescheduling

**Current workflow stages:**

1. Prepare and validate the rescheduling request.
2. Find and verify the patient.
3. Retrieve the patient's appointments.
4. Resolve the existing appointment.
5. Check whether the appointment can be rescheduled.
6. Check the requested new slot against appointment records.
7. Perform a final Google Calendar availability check.
8. Find the old calendar event.
9. Update the calendar event.
10. Update the existing appointment row.
11. Prepare notifications and audit information.
12. Build and log errors when required.
13. Return the result.

The workflow includes a pre-rescheduling path that verifies identity, retrieves appointments, and resolves which appointment the patient intends to change.

```mermaid
flowchart TD
    A[Reschedule request] --> B[Verify patient]
    B --> C[Get patient's appointments]
    C --> D[Resolve existing appointment]
    D --> E{Appointment selected?}
    E -->|No| F[Ask patient to select / clarify]
    E -->|Yes| G[Collect new date and time]
    G --> H[Call Module 3]
    H --> I[Check new slot again]
    I --> J[Find old calendar event]
    J --> K[Update calendar event]
    K --> L[Update same appointment row]
    L --> M[Audit, notify, and return result]
```

**Important design idea:** Rescheduling is a change to an existing booking. The system should preserve the appointment's identity and update the same appointment record rather than silently creating a separate unrelated booking.

**Why can `proceed` be false?** During appointment selection, the workflow may intentionally pause. If a patient has multiple bookings, the system must wait for the patient to choose the correct one. A false `proceed` value at this stage means that the operation is not ready to continue; it does not automatically mean that an error occurred.

---

### Module 6 — Clinic FAQ with RAG

**File:** `workflows/Module_6_Clinic_FAQ_RAG.json`  
**Workflow name in n8n:** `M6 - Clinic FAQ RAG`

**Purpose:** Answer clinic questions using information extracted from clinic documents.

RAG stands for **Retrieval-Augmented Generation**. Instead of relying only on the language model's general knowledge, the workflow retrieves relevant document content and provides it to the AI Agent as context.

The current workflow has two logical parts.

#### A. Document ingestion

This path prepares clinic documents for retrieval:

1. Google Drive Trigger detects an uploaded file.
2. Download file retrieves the document.
3. Extract from File extracts its content.
4. The document loader prepares the text.
5. The text splitter divides content into smaller chunks.
6. Google Gemini Embeddings converts chunks into vector representations.
7. Vector Store Insert stores the vectors in the configured in-memory vector store.

#### B. Question answering

This path handles an FAQ request received from Module 1:

1. Start receives the FAQ request through Execute Workflow Trigger.
2. RAG Knowledge Assistant receives the question.
3. The vector store search retrieves relevant chunks.
4. Google Gemini Embeddings supports the query search.
5. The Gemini Chat Model generates an answer using retrieved context.
6. Simple Memory provides conversation context.
7. Send FAQ Answer sends the response through WhatsApp.

```mermaid
flowchart TD
    subgraph INGESTION[Document ingestion]
        A[Google Drive Trigger] --> B[Download file]
        B --> C[Extract text]
        C --> D[Split into chunks]
        D --> E[Create embeddings]
        E --> F[Vector Store Insert]
    end

    subgraph QA[FAQ question answering]
        Q[Question from Module 1] --> R[RAG Knowledge Assistant]
        R --> S[Vector Store Search]
        S --> T[Relevant document chunks]
        T --> U[Gemini generates answer]
        U --> V[WhatsApp FAQ response]
    end

    F -. indexed content .-> S
```

**Important implementation note:** The workflow currently uses an **in-memory vector store**. Do not assume that the indexed data is permanently persisted across restarts. For a production deployment, evaluate a persistent vector database and verify the retrieval and citation behavior.

**In simple words:** The workflow reads clinic documents, prepares them for search, retrieves relevant parts when a patient asks a question, and uses those parts to help generate an answer.

---

### Module 7 — Reminder Workflow

**File:** `workflows/Module_7_Reminder.json`  
**Workflow name in n8n:** `My workflow` (the current workflow name stored in the JSON)

**Purpose:** A scheduled workflow that reads data from Google Sheets, processes it through JavaScript nodes and filtering, sends a Telegram text message, and appends a row to a Google Sheet.

**Main nodes in the current workflow:**

- Schedule Trigger
- Get row(s) in sheet
- Code in JavaScript
- Code in JavaScript1
- Get row(s) in sheet1
- Filter
- Send a text message (Telegram)
- Append row in sheet
- Code in JavaScript2

```mermaid
flowchart TD
    A[Schedule Trigger] --> B[Read sheet rows]
    B --> C[Prepare reminder data]
    C --> D[Read supporting sheet data]
    D --> E[Filter eligible items]
    E --> F[Send Telegram text message]
    F --> G[Append log row]
    G --> H[Finish]
```

**In simple words:** This workflow starts automatically on its configured schedule, reads and processes spreadsheet data, sends a Telegram message for items that pass its filter, and records an output row.

**Channel note:** The current JSON contains a Telegram send node. Do not assume this workflow sends reminders through WhatsApp unless the workflow is changed and tested.

---

## 6. Error Handling and Reliability

Error handling is not just about catching an error message. In an appointment system, it is important to know **which operation failed, what already happened, and whether the data in different services still agrees**.

### 6.1 Error-handling mechanisms visible in the workflows

| Workflow | Existing error-related nodes / behavior |
|---|---|
| Module 3 | `Tag Sheets Error`, `Tag Data Error`, and validation branches. |
| Module 4 | `Build Error` and `Log Error`. |
| Module 5 cancellation | `5A Build Error` and `5A Log Error`. |
| Module 5 rescheduling | `5B Build Error` and `5B Log Error`. |
| Modules 1, 2, 6, and 7 | Contain validation, branching, or processing controls; a dedicated central error logger is not established by the current node inventory. |

### 6.2 Typical failure categories

- **Invalid input:** required values are missing or incorrectly formatted.
- **Identity failure:** the system cannot verify the patient.
- **Patient or doctor not found:** the referenced record does not exist.
- **Doctor unavailable:** the doctor is inactive or has no eligible slots.
- **Schedule conflict:** the selected time is already occupied.
- **Google Sheets failure:** a read or write operation fails.
- **Google Calendar failure:** an event cannot be found, created, updated, or deleted.
- **Notification failure:** the business operation may succeed while a message fails to send.
- **Partial completion:** one service is updated but another service is not.

### 6.3 Safe operation principles

1. Validate required data before performing an external action.
2. Verify patient identity and appointment ownership before changing a booking.
3. Recheck availability immediately before committing a booking or reschedule.
4. Keep the appointment identifier and calendar event identifier available for later updates.
5. Do not send a success message until the required business updates have been verified.
6. Log failures with enough context to investigate them, while avoiding unnecessary sensitive patient data.
7. Define a recovery procedure for partial completion instead of blindly repeating an operation.

### 6.4 Why partial failure matters

For example, imagine a rescheduling operation:

- Google Calendar successfully updates the event.
- Google Sheets fails while updating the appointment row.

The calendar and spreadsheet now disagree. The system must not tell the patient that everything completed successfully without checking the final state. The error should be recorded and the inconsistency should be resolved.

```mermaid
flowchart TD
    A[Start business operation] --> B[Validate input and ownership]
    B --> C[Perform external update]
    C --> D[Verify external result]
    D --> E{All required updates verified?}
    E -->|Yes| F[Return success]
    E -->|No| G[Build error context]
    G --> H[Log failure]
    H --> I[Investigate / recover]
    I --> J[Only then send accurate status]
```

**Note:** This diagram describes the reliability approach. It does not claim that every workflow currently implements a centralized retry or compensation mechanism.

---

## 7. Data and Integrations

### 7.1 Main integrations

| Service | Role |
|---|---|
| WhatsApp | Receives patient messages and sends patient-facing responses in the relevant workflows. |
| n8n | Executes workflows, routing, validation, transformations, and integrations. |
| Google Sheets | Stores and retrieves structured clinic data. |
| Google Calendar | Represents appointments as calendar events. |
| Google Drive | Provides source documents for the FAQ ingestion path. |
| Google Gemini | Supports intent understanding, embeddings, and RAG answer generation. |
| Telegram | Used by the current Module 7 send-message node. |
| Gmail | Used by the current booking and appointment-change notification nodes. |

### 7.2 Appointment data

The appointment-management workflows use fields such as:

| Field | Meaning |
|---|---|
| `Appointment_ID` | Identifier of the appointment. |
| `Patient_ID` | Identifier of the patient who owns the appointment. |
| `Doctor_ID` | Identifier of the assigned doctor. |
| `Date` | Appointment date. |
| `Start_Time` | Appointment start time. |
| `End_Time` | Appointment end time. |
| `Status` | Current appointment status. |
| `Created_At` | Creation timestamp. |
| `Cancellation_Reason` | Reason recorded for cancellation, when applicable. |
| `Calendar_Event_ID` | Identifier used to locate the linked calendar event. |

Always compare these names with the actual Google Sheets headers configured in your environment before importing or modifying workflows.

### 7.3 Timezone

The project has been designed around the Cairo timezone:

```text
Africa/Cairo
```

Use the same timezone consistently in scheduling calculations, date/time comparisons, reminders, and calendar operations. Verify the timezone settings of the n8n instance and connected Google Calendar.

---

## 8. Repository Structure

The current repository layout is:

```text
Clinic-Booking-and-Patient-Followup/
│
├── README.md
│
├── workflows/
│   ├── Module_1_Intake_and_Intent.json
│   ├── Module_2_Patient_Identity_and_Registration.json
│   ├── Module_3_Doctor_Availability.json
│   ├── Module_4_Booking_Engine.json
│   ├── Module_5_Cancel_and_Reschedule.json
│   ├── Module_6_Clinic_FAQ_RAG.json
│   └── Module_7_Reminder.json
│
├── documentation/
│   └── README.md
│
└── code/
    └── README.md
```

The JSON files inside `workflows/` are n8n workflow exports. The `documentation/` and `code/` folders currently contain their own README placeholders and can be expanded with supporting technical documentation and reusable code.

---

## 9. Setup and Import Guide

### 9.1 Prerequisites

Before importing the workflows, prepare:

- A working n8n instance.
- Access to the WhatsApp integration used by the workflows.
- A Google account with access to the required Sheets, Calendar, Drive, and Gmail services.
- A Google Gemini API key for the Gemini model and embedding nodes.
- A Telegram bot and chat configuration for Module 7.
- The required Google Sheets tabs and columns.
- The clinic's doctor, working-hours, exception, and appointment data.

The exact credentials and resource IDs must come from your own environment. They are not included in the repository.

### 9.2 Import the workflows

For each workflow:

1. Open your n8n instance.
2. Open the Workflows area.
3. Choose **Import from File** (the wording may differ slightly by n8n version).
4. Select the required JSON file from the `workflows/` directory.
5. Open the imported workflow.
6. Review its nodes and connections.
7. Assign your own credentials to the relevant integration nodes.
8. Verify spreadsheet documents, sheet tabs, calendar resources, and other configured IDs.
9. Save the workflow.
10. Test it with controlled sample data before enabling any production trigger.

Repeat these steps for Modules 1–7.

### 9.3 Recommended import order

Import in dependency order:

1. Module 3 — Doctor Availability
2. Module 4 — Booking Engine
3. Module 5 — Cancel and Reschedule
4. Module 2 — Patient Identity and Registration
5. Module 6 — Clinic FAQ RAG
6. Module 1 — Intake and Intent
7. Module 7 — Reminder

This order helps you inspect and configure the workflows that are called by other workflows before configuring the main entry point.

### 9.4 Configure Execute Workflow references

Several workflows call other workflows through **Execute Workflow** nodes. After importing, open each Execute Workflow node and verify that it points to the correct imported workflow in your n8n instance.

Pay particular attention to:

- Module 1 calling Modules 2, 5, and 6.
- Module 2 calling Module 3.
- Module 3 calling Module 4 or returning to Module 5 for rescheduling.
- Module 5 calling Module 3 during the rescheduling process.

Do not assume that workflow references in an exported JSON will resolve automatically in a different n8n instance.

---

## 10. Configuration Checklist

Use this checklist before testing.

### Credentials

- [ ] WhatsApp credentials are connected.
- [ ] Google Sheets credentials are connected.
- [ ] Google Calendar credentials are connected.
- [ ] Google Drive credentials are connected.
- [ ] Gmail credentials are connected where used.
- [ ] Google Gemini credentials are connected.
- [ ] Telegram credentials are connected for Module 7.

### Google resources

- [ ] The correct spreadsheet is selected.
- [ ] Every referenced sheet/tab exists.
- [ ] Column names match the workflow's expected fields.
- [ ] Doctor records are available.
- [ ] Working-hours data is available.
- [ ] Schedule exceptions are available.
- [ ] Appointment records are available.
- [ ] The correct calendar is selected.
- [ ] Calendar permissions allow the required operations.
- [ ] The Google Drive folder used for FAQ documents is correct.

### Workflow configuration

- [ ] Execute Workflow nodes point to the correct workflows.
- [ ] WhatsApp Trigger is configured for the intended account and webhook.
- [ ] The Gemini model and embedding nodes are configured.
- [ ] Module 6's in-memory vector-store behavior is understood.
- [ ] Module 7's schedule and Telegram destination are configured.
- [ ] The timezone is consistently set to `Africa/Cairo`.
- [ ] Test data is used before real patient data.
- [ ] No workflow is activated before its dependencies are verified.

---

## 11. How to Test the System

Test each module independently before testing the complete patient journey.

| Test | Expected behavior |
|---|---|
| Module 1: booking intent | The request is classified and routed to Module 2. |
| Module 1: cancellation intent | The request is routed to Module 5's cancellation path. |
| Module 1: rescheduling intent | The request is routed to Module 5's rescheduling path. |
| Module 1: FAQ intent | The request is routed to Module 6. |
| Module 1: unclear request | A clarification response is prepared/sent. |
| Module 2: valid existing patient | The existing patient record is returned. |
| Module 2: new patient | A patient ID is generated and a new record is created. |
| Module 2: invalid details | The validation error branch is used. |
| Module 3: active doctor | Availability is calculated from working hours, exceptions, and busy appointments. |
| Module 3: inactive or unknown doctor | The appropriate failure result is returned. |
| Module 4: free slot | Final checks are performed before event and record creation. |
| Module 4: occupied slot | The booking is not created as if the slot were free. |
| Module 5: one patient appointment | The intended appointment can be resolved. |
| Module 5: multiple patient appointments | The patient must select the correct appointment. |
| Module 5: cancellation | The calendar event and appointment record are updated and verified. |
| Module 5: rescheduling | The new slot is checked and the existing appointment is updated. |
| Module 6: relevant document question | Relevant document chunks are retrieved and used as context. |
| Module 6: unsupported question | The answer should not invent clinic policy that is absent from the retrieved material. |
| Module 7: scheduled run | Eligible data is processed and the configured Telegram node is exercised. |
| Error handling | Invalid inputs and failed integrations are visible in execution/error paths. |

### End-to-end booking test

```text
Patient sends a booking request
        ↓
Module 1 classifies the intent
        ↓
Module 2 verifies/registers the patient
        ↓
Module 3 checks doctor availability
        ↓
Module 4 performs final checks
        ↓
Google Calendar event is created
        ↓
Appointment row is saved
        ↓
Notifications and result are prepared
```

### End-to-end rescheduling test

```text
Patient requests a reschedule
        ↓
Module 1 routes the request to Module 5
        ↓
Module 5 verifies patient and existing appointment
        ↓
Patient selects the appointment (if needed)
        ↓
New date/time is collected
        ↓
Module 3 checks availability
        ↓
Confirmation and final validation
        ↓
Existing calendar event and appointment row are updated
        ↓
Result is verified and communicated
```

Use test patients, test doctors, and a test calendar whenever possible. Confirm the final state in both Sheets and Calendar.

---

## 12. Troubleshooting

| Symptom | What to inspect |
|---|---|
| WhatsApp trigger receives nothing | Trigger credentials, webhook configuration, subscribed events, and provider setup. |
| AI intent output is malformed | Gemini credentials, prompt, Structured Output Parser schema, and execution input. |
| Execute Workflow fails | Target workflow selection, workflow availability, and input mapping. |
| Patient is not found | Patient sheet selection, column headers, phone/identity normalization, and matching logic. |
| No available slots | Doctor status, working hours, exceptions, existing appointments, and timezone. |
| Slot appears free but booking fails | Module 4's final Sheets conflict check and Google Calendar check. |
| Calendar event is not found | Calendar selection, event ID, event search filters, and permissions. |
| Sheet update fails | Spreadsheet ID, tab selection, row matching, and exact column names. |
| FAQ answer has no useful context | Drive trigger, document extraction, chunking, embeddings, vector-store insertion, and retrieval. |
| FAQ knowledge disappears after restart | The current vector store is in-memory; check whether documents need to be ingested again. |
| Module 7 sends no Telegram message | Schedule trigger, filtering conditions, Telegram credentials, chat destination, and input data. |
| Patient receives an incorrect success message | Inspect the order of external updates, verification nodes, and error branches. |

**Debugging habit:** Open the failed n8n execution, find the first node that produced an unexpected output, inspect its input and output JSON, and then trace the data backward. Fix the earliest incorrect value rather than adding random nodes later in the workflow.

---

## 13. Security and Safe Operation

This repository contains workflow definitions, not a reason to publish credentials or patient information.

- Never commit API keys, access tokens, passwords, OAuth secrets, or private credential exports.
- Never commit real patient names, phone numbers, medical information, or production appointment records.
- Use n8n credentials rather than hardcoding secrets in Code or Set nodes.
- Restrict access to the n8n instance and connected Google resources.
- Use test data for demonstrations and screenshots.
- Share only the minimum patient information needed by a workflow.
- Verify patient identity and appointment ownership before cancellation or rescheduling.
- Review workflow execution data and retention settings because execution logs can contain personal information.
- Apply appropriate access controls to Google Sheets, Drive folders, and calendars.

---

## 14. Current Scope and Important Notes

### Included in this README

- Module 1 — Intake and Intent
- Module 2 — Patient Identity and Registration
- Module 3 — Doctor Availability
- Module 4 — Booking Engine
- Module 5 — Cancel and Reschedule
- Module 6 — Clinic FAQ RAG
- Module 7 — Reminder
- Error-handling and reliability paths present in the included workflows

### Explicitly excluded

Modules **8, 9, 11, and 12** are intentionally outside this README's scope, as requested. They are not documented as part of the Modules 1–7 project guide.

### Implementation status and accuracy

This README explains the workflow JSON files currently present in the repository. A node appearing in a workflow does not, by itself, prove that the workflow is fully configured, activated, or production-ready.

Before using the system with real patients:

- Configure and test all credentials and resource references.
- Verify every workflow handoff and input/output contract.
- Test both successful and failure paths.
- Confirm that Google Sheets and Google Calendar remain consistent.
- Review notification destinations and patient-facing message content.
- Confirm the behavior of any AI-generated classification or FAQ answer.

---

## 15. Team

| Team member |
|---|
| George Medhat |
| Bavly Milad |
| Ahmed Gamal |
| Emmy Samir |
| Rodaina Ahmed |
| Abdelrahman Moahmed |

---

<p align="center">
  <strong>Clinic Booking & Patient Follow-up Automation System</strong><br/>
  Built with n8n, integrations, and modular workflow design.
</p>
