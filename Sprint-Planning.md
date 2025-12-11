# Sprint Planning

This page summarizes how we planned each sprint for the Assistive Smart Cane project.  
For every sprint we:

- Started from the product backlog (FR/NFR issues and user stories).
- Defined a clear sprint goal.
- Selected stories based on priority and team capacity.
- Broke each story into tasks small enough to finish within ~16 hours.
- Added tasks as GitHub issues with estimates and milestones.

## Team and Capacity

**Team members**

- Summer – Hardware lead, Arduino firmware, Bluetooth integration
- Fae – Mobile app integration, UI logic, Bluetooth communication
- Adam – UI styling, accessibility, Jest tests
- Moe – Firebase authentication, user profile & emergency contact data
- Nathan – GPS/location services, emergency SMS prototype

**Sprint capacity (approximate)**

We treated each sprint as **~80 team-hours** (5 people × ~16 hours).  
When a task looked larger than 16 hours, we split it into multiple smaller tasks.

---

## Sprint 1 – Hardware Foundation

**Weeks:** 5–7  
**Sprint goal:** Get the cane hardware working with ultrasonic detection, three hazard zones, vibration, buzzer, and LEDs, and set up the repo and initial backlog.

### Stories Selected

| Story ID | Story (short name)                               | Related FR/NFR | Priority |
|---------:|--------------------------------------------------|----------------|----------|
| S1-1     | Obstacle detection with ultrasonic sensor        | FR1            | High     |
| S1-2     | Vibration and buzzer feedback for hazard zones   | FR2–FR3        | High     |
| S1-3     | LEDs for power / medium / critical hazard        | FR4–FR6        | High     |
| S1-4     | Project repository, documentation, and backlog   | Process/NFR    | Medium   |

### Task Breakdown (Issues)

Each task below corresponds to a GitHub issue with an estimate and the *Sprint 1* milestone.

| Story ID | Task                                                                                   | Owner   | Est. (hrs) |
|---------:|----------------------------------------------------------------------------------------|---------|-----------:|
| S1-1     | Wire HC-SR04 sensor to Arduino and verify distance readings on Serial Monitor         | Summer | 6          |
| S1-1     | Calibrate distance thresholds for safe / warning / danger zones                        | Summer Fae | 6          |
| S1-2     | Connect vibration motor and buzzer and test basic on/off control                       | Summer  | 4          |
| S1-2     | Map hazard zones to vibration patterns and buzzer behavior                             | Summer  | 6          |
| S1-3     | Wire power, medium hazard, and critical hazard LEDs                                    | Summer  | 4          |
| S1-3     | Integrate LEDs into same zone logic as sensor/vibration                                | Summer  | 4          |
| S1-4     | Create GitHub repo, add `.gitignore`, base README, and folder structure                | Fae     | 3          |
| S1-4     | Enter FR/NFR items as GitHub issues (initial product backlog)                          | Fae     | 3          |
| S1-4     | Document user needs and main use scenario for the cane                                 | Fae, Moe     | 3          |
| S1-4     | Research Bluetooth options (cheap module vs HC-05) and note trade-offs                 | Fae, Nathan  | 3          |
| S1-4     | Explore hazard color palettes for app UI (safe / warning / danger)                     | Adam    | 3          |

---

## Sprint 2 – App MVP and Bluetooth Transition

**Weeks:** 8–10  
**Sprint goal:** Build the core mobile app (navigation, signup, login, dashboard, scan), set up Firebase auth, and begin Bluetooth integration.  
This sprint is where we hit the hardest hardware issues with the initial “cheap yellow” Bluetooth module and decided to switch to HC-05.

### Stories Selected

| Story ID | Story (short name)                                       | Related FR/NFR  | Priority |
|---------:|----------------------------------------------------------|-----------------|----------|
| S2-1     | Core mobile app screens and navigation                   | FR11–FR12       | High     |
| S2-2     | Signup/login with Firebase authentication                | Auth support    | High     |
| S2-3     | Initial Bluetooth integration (cheap module → HC-05)     | FR10            | High     |
| S2-4     | Emergency SMS prototype with GPS location                | FR8–FR9         | Medium   |
| S2-5     | Configure Jest and write first unit tests                | Testing (NFR)   | Medium   |
| S2-6     | Apply a design pattern to detection/status logic         | Design (NFR)    | Medium   |

### Task Breakdown (Issues)

| Story ID | Task                                                                                                         | Owner        | Est. (hrs) |
|---------:|--------------------------------------------------------------------------------------------------------------|--------------|-----------:|
| S2-1     | Set up React Navigation between login, signup, dashboard, and scan screens                                   | Fae          | 6          |
| S2-1     | Implement Dashboard layout with cards for cane status, detection, and alerts                                 | Fae          | 6          |
| S2-1     | Implement Scan screen UI with mock Bluetooth device list and scan button                                     | Fae          | 4          |
| S2-2     | Define signup fields (name, email, phone, emergency contact, password, address, etc.)                        | Moe          | 3          |
| S2-2     | Initialize Firebase in the app and create configuration module                                               | Moe          | 5          |
| S2-2     | Implement signup flow with Firebase Authentication and simple error handling                                 | Moe          | 6          |
| S2-2     | Implement login flow and basic auth context/provider                                                         | Moe          | 6          |
| S2-3     | Wire and test the “cheap yellow” Bluetooth module as first attempt                                           | Summer       | 6          |
| S2-3     | Debug pairing issues and document problems with the cheap module                                             | Summer       | 4          |
| S2-3     | Research and select HC-05 as replacement; rewire cane hardware                                               | Summer, Fae       | 6          |
| S2-3     | Update Arduino sketch to talk to HC-05 and broadcast distance/status data                                    | Summer       | 6          |
| S2-3     | Adjust Scan logic so it can later detect and connect to the HC-05                                           | Fae          | 4          |
| S2-4     | Request GPS permission and read current location on the phone                                                | Nathan       | 5          |
| S2-4     | Implement emergency SMS flow that opens the messaging app with prefilled text                                | Nathan       | 5          |
| S2-4     | Attach location coordinates to the emergency SMS for the emergency contact                                   | Nathan       | 4          |
| S2-5     | Configure Jest with `ts-jest` preset and basic React Native/TypeScript support                               | Adam         | 5          |
| S2-5     | Extract helper functions from `CaneDetectionCard` and add Jest unit tests for them                           | Adam         | 5          |
| S2-6     | Refactor cane detection/status logic to use a design pattern for clearer state handling and maintainability  | Fae, Summer       | 8          |

---

## Sprint 3 – Final Integration, Emergency Flow, and CI

**Weeks:** 11–Submission  
**Sprint goal:** Finish app–hardware integration with HC-05, complete emergency workflow, polish UI, and wire unit tests into continuous integration.

### Stories Selected

| Story ID | Story (short name)                                                    | Related FR/NFR | Priority |
|---------:|-----------------------------------------------------------------------|----------------|----------|
| S3-1     | Stable HC-05 Bluetooth data flow between cane and app                 | FR10           | High     |
| S3-2     | Full emergency flow: emergency button → confirmation → SMS with GPS   | FR8–FR9        | High     |
| S3-3     | App controls that adjust cane settings / feedback                     | FR2–FR6, FR11  | Medium   |
| S3-4     | UI polish, accessibility, and Jest test improvements                  | NFR (usability, testing) | Medium |
| S3-5     | CI pipeline (CircleCI) that runs tests on every push/PR               | NFR (process)  | Medium   |
| S3-6     | Optional: obstacle history view and hardware enclosure                | FR11, NFR4–NFR5| Low      |

### Task Breakdown (Issues)

| Story ID | Task                                                                                      | Owner        | Est. (hrs) |
|---------:|-------------------------------------------------------------------------------------------|--------------|-----------:|
| S3-1     | Finalize Arduino message format (distance, zone, battery, etc.) for HC-05                | Summer       | 5          |
| S3-1     | Parse Bluetooth messages in the app and connect them to Dashboard components             | Summer, Fae  | 8          |
| S3-1     | Improve reconnection logic when Bluetooth disconnects                                    | Summer, Fae  | 6          |
| S3-2     | Connect emergency button UI to confirmation screen and emergency trigger                 | Fae          | 5          |
| S3-2     | Combine emergency contact info from Firebase profile with current GPS coordinates         | Moe, Nathan  | 6          |
| S3-2     | Test emergency SMS flow end-to-end on a physical device                                  | Fae, Nathan       | 4          |
| S3-3     | Link app sliders/toggles (e.g., sensitivity) to commands sent to the cane via Bluetooth  | Fae, Summer  | 6          |
| S3-3     | Verify that LED/vibration behavior responds correctly to app changes                     | Summer       | 4          |
| S3-4     | Final UI spacing, color contrast, and readability pass                                   | Adam         | 5          |
| S3-4     | Add or refine Jest tests for helper logic and status management                          | Adam         | 5          |
| S3-4     | Clean up validation and error messages in signup/login screens                           | Moe          | 4          |
| S3-5     | Add CircleCI configuration (`.circleci/config.yml`) with root and server test jobs       | Summer       | 6          |
| S3-5     | Ensure Jest tests run in CI on every push and pull request                               | Adam         | 4          |
| S3-6     | Implement basic obstacle history view using stored detection events                      | Nathan, Moe  | 6          |
| S3-6     | Design and print a simple enclosure/cover for cane electronics                           | Fae          | 6          |

---

## Summary

Across all three sprints we:

- Started planning from the product backlog.
- Defined realistic sprint goals based on capacity.
- Broke stories into tasks small enough to estimate and track.
- Treated hardware risk (Bluetooth) and process work (unit tests, CI, design pattern refactor) as first-class stories, not afterthoughts.
