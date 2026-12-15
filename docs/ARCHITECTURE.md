# Proposed Architecture

This document describes a possible MVP architecture for FlowPilot AI. It is a design proposal, not a description of an already deployed system.

## High-level flow

```text
                ┌──────────────────────────┐
                │       Android App        │
                │ Task list / Plan / Inbox │
                └────────────┬─────────────┘
                             │
            ┌────────────────┼────────────────┐
            │                │                │
       Voice input      Camera capture    Manual text
            │                │                │
      Speech-to-text     OCR / extraction     │
            └────────────────┼────────────────┘
                             │
                    Intent & task parser
                             │
                    User review / confirm
                             │
                    Task & schedule engine
                             │
              ┌──────────────┴──────────────┐
              │                             │
         Local database              Reminder scheduler
              │                             │
         Daily plan UI                 Notifications
```

## Main components

### 1. Capture layer
Accepts typed text, speech-to-text output, or camera images. Camera and microphone access should be requested only when the user invokes the relevant feature.

### 2. Understanding layer
Converts input into structured suggestions such as:
- Task title
- Due date and time (if confidently detected)
- Priority suggestion
- Source of the extracted information

Ambiguous dates or low-confidence extraction should be shown to the user rather than silently saved.

### 3. Task and planning layer
Stores confirmed tasks and proposes a schedule using deadlines, priorities, estimated effort, and user availability. The user remains in control of the final plan.

### 4. Storage and notifications
A local database such as Room can store tasks and preferences. Android notification and scheduling APIs can trigger reminders.

### 5. AI execution options
Use on-device models for supported tasks when the target device provides suitable capabilities. A cloud model may be considered for more complex reasoning, with clear disclosure and appropriate data minimization. Device-specific iQOO integrations must be validated against the exact phone model, OS version, and available SDKs.

## Suggested MVP stack

| Layer | Candidate technology |
|---|---|
| Android UI | Kotlin + Jetpack Compose |
| Local persistence | Room |
| Voice capture | Android speech recognition |
| Image text extraction | ML Kit Text Recognition or another suitable OCR option |
| Scheduling | Kotlin domain logic |
| Notifications | Android notification / WorkManager APIs |
| AI | Pluggable on-device or cloud model adapter |

## Privacy principles
- Permission prompts at point of use.
- Review-before-save for extracted tasks.
- Local-first storage where feasible.
- No background microphone or camera capture.
- Explicit consent and disclosure for cloud processing.
- User confirmation before external or consequential actions.
