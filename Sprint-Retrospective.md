# Sprint Retrospective

This page captures what we learned in each sprint of the Assistive Smart Cane project.  

---

## Sprint 1 – Hardware Foundation

**Focus:** Build cane hardware and basic detection/feedback logic.

### What Went Well

- Summer and Fae jointly calibrated the HC-SR04 ultrasonic sensor and hazard thresholds; readings became stable and reliable.
- Vibration motor, buzzer, and LEDs were successfully tied to three hazard zones, providing clear multimodal feedback.
- The GitHub repo, FR/NFR issues, and basic documentation were set up cleanly by Fae, with input from Moe and Nathan on user needs and Bluetooth options.
- Everyone had a shared understanding of the main user story: a visually impaired user detecting low-lying obstacles.

### What Didn’t Go Well

- Raw distance readings were noisy at first and needed smoothing and repeated tests.
- Wiring multiple components on the cane was messy and time-consuming.
- We underestimated the amount of time good cable management and debugging would take.

### Start / Stop / Continue

- **Start**
  - Start documenting hardware wiring with photos/diagrams alongside the code.
  - Start writing more comments and structuring the Arduino sketch into logical functions.

- **Stop**
  - Stop making multiple hardware changes at once without testing each step.

- **Continue**
  - Continue using small, frequent tests for new hardware pieces.
  - Continue using GitHub issues to track stories and tasks instead of ad-hoc to-do lists.

---

## Sprint 2 – App MVP and Bluetooth Transition

**Focus:** Build core mobile app screens, set up Firebase auth, begin Bluetooth integration, and add initial unit tests.

This sprint had the **most serious difficulties**, centered on Bluetooth hardware.

### What Went Well

- Fae implemented navigation, dashboard, and scan screens; the team had a working app shell early in the sprint.
- Moe set up Firebase Authentication and connected signup/login flows, so user accounts and emergency contacts could be stored securely.
- Nathan implemented GPS/location retrieval and the first emergency SMS prototype.
- Adam configured Jest and wrote initial unit tests for helper logic.
- Summer and Fae refactored detection/status logic using a design pattern, which later made integration easier.

### What Didn’t Go Well

- The initial “cheap yellow” Bluetooth module was very unreliable:
  - Inconsistent pairing and discovery.
  - Poor or unclear documentation.
  - Frequent connection drops and unpredictable behavior.
- Summer spent significant time debugging the cheap module before the team decided to replace it with HC-05; this caused schedule pressure.
- Because the hardware was unstable, full app–hardware integration was delayed.
- Some stories (like obstacle history and enclosure) had to be pushed to Sprint 3 or treated as optional.

### How We Adapted

- Summer and Fae documented the problems with the first module and jointly rewired the cane to use an HC-05 instead.
- While hardware was blocked, Fae drove the UI using mock/demo data so the Dashboard and Scan screens could be finished.
- Moe and Nathan focused on Firebase and GPS/SMS features that did not depend on stable Bluetooth.
- Adam continued adding Jest tests so future refactors would be safer.
- We updated the product backlog and future sprint plans so Bluetooth work was spread across Sprint 2 and Sprint 3 instead of being all at once.

### Start / Stop / Continue

- **Start**
  - Start testing new hardware modules as early as possible before building app behavior around them.
  - Start writing more detailed blocker notes in GitHub issues when hardware or APIs misbehave.

- **Stop**
  - Stop assuming hardware will just plug in and work on the first attempt.
  - Stop tying large chunks of app development to a specific piece of hardware when we can use mocks.

- **Continue**
  - Continue using Firebase and Jest as shared tools across the team.
  - Continue using regular stand-ups to surface blockers quickly, especially cross-team ones (hardware vs app).

---

## Sprint 3 – Final Integration, Emergency Flow, and CI

**Focus:** Finish HC-05 integration, emergency workflow, UI polish, and connect tests to CI.

### What Went Well

- Summer finalized the Arduino message format, and Summer & Fae together made the app correctly parse HC-05 Bluetooth messages and update the dashboard.
- Bluetooth reconnection logic improved as Summer and Fae iterated on connection handling.
- Fae connected the emergency UI to confirmation and trigger behavior, while Moe and Nathan combined Firebase emergency contacts with live GPS to send the final SMS.
- The full emergency flow (button → confirmation → SMS with GPS and emergency contact info) worked end-to-end.
- Adam refined UI spacing, colors, and accessibility, and expanded Jest tests; Summer added CircleCI configuration so tests ran on every push/PR.
- The final system met the key FRs and demonstrated well in the final presentation.

### What Didn’t Go Well

- Bluetooth reconnection still required extra tuning; it worked but wasn’t perfect in every environment.
- Because Sprint 2 ran into hardware problems, Sprint 3 had less slack and more pressure on integration tasks.

### Start / Stop / Continue

- **Start**
  - Start considering more automated checks on the hardware side (e.g., scripted test sketches) if the project continues.
  - Start documenting the Bluetooth message protocol formally (versioning, fields) for future teams.

- **Stop**
  - Stop leaving all CI and polishing tasks to the very end—early CI would have helped even more.

- **Continue**
  - Continue pairing on complex integration tasks (Summer + Fae, Moe + Nathan).
  - Continue using unit tests and CI for regression checking whenever new features are added.

---

## Overall Reflection

Across the three sprints:

- **Sprint 1** gave us a solid hardware base and a clear backlog, with Summer leading hardware and Fae assisting on calibration and repo setup.
- **Sprint 2** exposed the major risk (Bluetooth hardware) and forced us to adapt, with Summer and Fae jointly pivoting to HC-05 while Moe, Adam, and Nathan kept app, Firebase, tests, and GPS moving.
- **Sprint 3** showed that we could recover from earlier blockers, complete integration, and ship an end-to-end system with authentication, Bluetooth, GPS, emergency messaging, and a polished UI backed by Jest tests and CI.

The retrospectives helped us make concrete changes between sprints instead of just listing problems, which is why we were able to pull everything together by the final sprint.
