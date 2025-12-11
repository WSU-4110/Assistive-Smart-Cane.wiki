# Product Backlog

This page shows the main user stories for the Assistive Smart Cane project.  
We started from the FR (functional requirements) and NFR (non-functional requirements) and rewrote them as user stories, then assigned priority and sprint.

Legend:

- **Priority:** H = High, M = Medium, L = Low
- **Sprint:** 1, 2, 3 = implemented during that sprint; Later = future/optional
- **Status:** Planned / In Progress / Done / Partial

---

## Obstacle Detection and Feedback (Hardware)

| ID  | User Story                                                                                                     | Related FR | Priority | Sprint | Status |
|-----|----------------------------------------------------------------------------------------------------------------|-----------:|:--------:|:------:|--------|
| US1 | As a cane user, I want the cane to detect obstacles in front of me so I can avoid collisions.                 | FR1        | H        | 1      | Done   |
| US2 | As a cane user, I want vibration feedback that changes with distance so I can feel how close hazards are.     | FR2        | H        | 1      | Done   |
| US3 | As a cane user, I want an audible buzzer warning for hazards so I have an additional alert channel.           | FR3        | H        | 1      | Done   |
| US4 | As a cane user, I want LEDs that show power and hazard levels so I have a quick visual indicator.             | FR4–FR6    | H        | 1      | Done   |

---

## Mobile App Monitoring and Status

| ID  | User Story                                                                                                    | Related FR | Priority | Sprint | Status   |
|-----|---------------------------------------------------------------------------------------------------------------|-----------:|:--------:|:------:|----------|
| US5 | As an app user, I want to see whether the cane is connected and active so I know it is safe to use.          | FR10, FR12 | H        | 2–3    | Done     |
| US6 | As an app user, I want the app to show obstacle alerts/status so I can monitor what the cane is detecting.   | FR11       | H        | 2–3    | Done     |
| US7 | As an app user, I want to see approximate battery status so I know when to charge the cane.                  | FR12, FR15 | M        | 2–3    | Done     |
| US8 | As an app user, I want to adjust vibration intensity and buzzer volume in the app.                           | FR13–FR14  | M        | 3      | Partial  |
| US9 | As an app user, I would like an obstacle history view that refreshes periodically so I can review past data. | FR11       | L        | 3/Later| Partial  |

---

## Connectivity and Communication

| ID   | User Story                                                                                                  | Related FR | Priority | Sprint | Status      |
|------|-------------------------------------------------------------------------------------------------------------|-----------:|:--------:|:------:|-------------|
| US10 | As a user, I want the cane to connect to my phone over Bluetooth so the app can receive sensor data.       | FR10       | H        | 2–3    | Done        |
| US11 | As a user, I want the app to recover gracefully if Bluetooth briefly disconnects.                           | FR10       | M        | 3      | In Progress |

---

## Authentication and User Profile

| ID   | User Story                                                                                                                   | Related FR | Priority | Sprint | Status |
|------|------------------------------------------------------------------------------------------------------------------------------|-----------:|:--------:|:------:|--------|
| US12 | As a user, I want to create an account with my name, email, password, and emergency contact so the system knows who I am.   | (Auth)     | H        | 2      | Done   |
| US13 | As a user, I want to log in securely and stay signed in so I don’t have to re-enter my data each time.                      | (Auth)     | H        | 2–3    | Done   |
| US14 | As a user, I want my emergency contact information (name, phone, etc.) to be saved and editable.                            | FR8–FR9    | H        | 2–3    | Done   |

---

## Emergency and Location

| ID   | User Story                                                                                                                           | Related FR | Priority | Sprint | Status |
|------|--------------------------------------------------------------------------------------------------------------------------------------|-----------:|:--------:|:------:|--------|
| US15 | As a user, I want an emergency button that requires confirmation so I don’t trigger emergency mode by accident.                      | FR7–FR8    | H        | 3      | Done   |
| US16 | As a user, I want the system to send a message to my emergency contact with my current location when emergency mode is confirmed.   | FR8–FR9    | H        | 3      | Done   |
| US17 | As a user, I want location permissions to be requested clearly with an explanation of why they are needed.                          | FR9        | M        | 2      | Done   |

---

## Design, Testing, and Process (Non-Functional)

| ID   | User Story                                                                                                              | Related NFR / Work | Priority | Sprint | Status  |
|------|-------------------------------------------------------------------------------------------------------------------------|--------------------|:--------:|:------:|--------|
| US18 | As a user, I want the cane to remain lightweight and comfortable even with electronics attached.                       | NFR1               | H        | 1–3    | Ongoing|
| US19 | As a user, I want hazard feedback (vibration/LED/buzzer) to react quickly so I can respond in time.                    | NFR2               | H        | 1–3    | Done   |
| US20 | As a user, I want detection to be reasonably accurate at typical walking speeds.                                       | NFR3               | H        | 1–3    | Done   |
| US21 | As a user, I want the handle/enclosure to be ergonomic and durable enough for everyday use.                            | NFR4–NFR5          | M        | 3/Later| Partial|
| US22 | As a developer, I want key detection/status logic refactored using a design pattern so the code is easier to maintain. | Design pattern     | M        | 2–3    | Done   |
| US23 | As a developer, I want Jest unit tests for core helper functions so I can catch regressions quickly.                   | Testing            | M        | 2–3    | Done   |
| US24 | As a developer, I want a CI pipeline (CircleCI) that runs tests on every push/PR so we see failures before merging.    | CI/Process         | M        | 3      | Done   |

---

## How the Backlog Evolved

- **After Sprint 1**  
  US1–US4 were completed; US18–US20 were partially satisfied through calibration and basic testing done by Summer and Fae.  
  Connectivity, app, emergency, and process stories remained in the backlog.

- **After Sprint 2**  
  US5–US7, US10, US12–US14, US17, US22, and US23 moved to “In Progress” or “Done”.  
  We updated US10 to explicitly use **HC-05** after Summer and Fae decided to replace the original Bluetooth module.  
  Lower-priority stories (US9, US21) were shifted to Sprint 3/Later.

- **After Sprint 3**  
  Most high-priority stories (US1–US7, US10–US17, US19–US20, US22–US24) were completed through collaborative work (e.g., Summer + Fae on Bluetooth, Moe + Nathan on GPS/SMS, Adam on UI/tests).  
  US8 (fine-grained alert control), US9 (full obstacle history view), and US21 (finished enclosure) remained partial or future work.

