# FlowPilot AI
### Your AI-powered personal productivity copilot

**Think Smarter. Work Faster. Live Better.**

FlowPilot AI is a smartphone-first productivity assistant concept designed to help people capture tasks, organize their day, and reduce repetitive work using natural voice and camera interactions, AI-assisted planning, and contextual reminders.

> **Project status:** Hackathon concept / proposed MVP. This repository documents the idea, intended user experience, and proposed technical direction. It does not claim that a production app or the integrations described below have already been implemented.

## The problem

Students, professionals, and small-business owners juggle tasks across notes, calendars, messages, screenshots, and documents. Important actions get buried, planning takes time, and repetitive coordination interrupts focused work.

## The solution

FlowPilot AI gives users one place to turn everyday inputs into clear next actions:

- **Capture naturally:** Add tasks and reminders using text or voice.
- **Understand visual information:** Use the phone camera to capture a notice, document, whiteboard, or handwritten note and extract actionable items.
- **Plan the day:** Organize tasks by deadline, priority, and estimated effort; suggest a practical schedule.
- **Stay on track:** Deliver contextual reminders and a concise daily summary.
- **Reduce repetitive work:** Suggest simple workflows and follow-up actions, with user confirmation before consequential actions.

## Who it helps

- **Students:** Convert assignment notices and study goals into a manageable plan.
- **Working professionals:** Track meetings, follow-ups, deadlines, and daily priorities.
- **Freelancers and entrepreneurs:** Organize client actions and recurring tasks.
- **Everyday users:** Keep personal errands and commitments from slipping through the cracks.

## Why a smartphone / iQOO device?

FlowPilot AI is designed around capabilities already present in a modern smartphone:

| Phone capability | Intended experience |
|---|---|
| Camera | Scan documents, notices, whiteboards, and handwritten notes to identify tasks and dates. |
| Microphone / voice input | Capture tasks hands-free using natural language. |
| On-device AI (where supported) | Handle suitable extraction or intent tasks locally for lower latency and improved privacy. |
| Notifications | Surface reminders and daily planning prompts at useful times. |
| Device context / sensors (optional, permission-based) | Improve reminder timing when appropriate, without requiring continuous tracking. |

Device-specific AI features would be integrated only where supported by the target iQOO model and its software/SDK. The MVP can use standard Android capabilities when proprietary integrations are unavailable.

## Proposed MVP

1. Create, edit, complete, and prioritize tasks.
2. Add tasks by typing or voice dictation.
3. Extract task titles and dates from a camera-captured image.
4. Generate a suggested daily plan from task priorities and deadlines.
5. Schedule local notifications and show a daily summary.

## Example user journey

1. A student photographs an assignment notice.
2. FlowPilot AI extracts the assignment, due date, and key action.
3. The user reviews and confirms the extracted task.
4. The assistant proposes a study slot based on the user's available time.
5. A reminder helps the student start before the deadline.

## Proposed technical direction

The final stack depends on the hackathon requirements and target device. A practical Android-first prototype could use:

- **App:** Kotlin with Jetpack Compose (or Flutter if cross-platform delivery is required).
- **Local storage:** Room for tasks and preferences.
- **Voice:** Android speech recognition / speech-to-text.
- **Image understanding:** OCR and structured extraction, using on-device processing where feasible.
- **AI orchestration:** A model layer that converts user input into structured task suggestions.
- **Reminders:** Android notification and scheduling APIs.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for a proposed component flow.

## Privacy and user control

- Ask permission before accessing camera, microphone, or notifications.
- Show extracted tasks and dates for user review before saving.
- Keep personal task data local by default where practical.
- Clearly disclose when a cloud AI service is used.
- Do not silently send messages, create calendar events, or perform other consequential actions.

## Roadmap

- [ ] Task capture and task list
- [ ] Voice-based task entry
- [ ] Camera-based text extraction and task confirmation
- [ ] AI-assisted daily scheduling
- [ ] Local reminders and daily summary
- [ ] Optional calendar integration
- [ ] Device-specific on-device AI optimizations, subject to model/SDK support

## Repository contents

- [README.md](README.md) — Project overview and hackathon pitch
- [docs/IDEA.md](docs/IDEA.md) — Problem, users, solution, and phone capabilities
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — Proposed MVP architecture and data flow

## One-line pitch

**FlowPilot AI turns everyday voice commands and camera captures into organized tasks, smarter schedules, and timely reminders—making your smartphone a practical productivity copilot.**

---

*Built as a hackathon project proposal. Features and technical integrations are proposed and should be validated during implementation.*
