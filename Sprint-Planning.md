# Sprint Planning

This page describes the sprint planning process for all three sprints in the Assistive Smart Cane project.

---

## Team Members and Roles

- **Summer** – Hardware lead, Arduino firmware, Bluetooth integration  
- **Fae** – App integration, UI functionality, Bluetooth communication  
- **Adam** – UI styling, accessibility, Jest testing  
- **Moe** – Firebase authentication, user profile and emergency info flows  
- **Nathan** – GPS/location services, emergency SMS prototype

These roles evolved slightly as the semester progressed, but this reflects the general division of work.

---

## Sprint 1 – Hardware Foundation  
**Weeks:** 5–7  
**Sprint Goal:** Build the core cane hardware: ultrasonic detection, hazard zones, vibration/buzzer feedback, and LEDs.

### Selected Backlog Items
- FR1–FR6: Detect obstacles and provide vibration/buzzer/LED feedback  
- Establish hazard zone thresholds  
- Create initial project structure (repo, documentation)  
- Prepare for later Bluetooth integration

### Planned Tasks
- Summer: Build the ultrasonic detection system and hazard logic  
- Summer: Wire vibration motor, buzzer, and LEDs  
- Adam: Research and define hazard color palette  
- Fae: Set up the project repo and document FR/NFR in GitHub  
- Moe: Begin outlining what data the app will eventually need  
- Nathan: Early research on Bluetooth options

---

## Sprint 2 – App MVP + Bluetooth Integration  
**Weeks:** 8–10  
**Sprint Goal:** Build the core mobile app screens and integrate Bluetooth communication.

This sprint involved the **hardest challenges**, especially around Bluetooth hardware. We initially attempted to use a “cheap yellow display” Bluetooth module, which introduced many blockers. Much of this sprint involved investigating, troubleshooting, and ultimately replacing that module with a reliable HC-05.

### Selected Backlog Items
- FR10: Connect cane to app via Bluetooth  
- FR8–FR9: Start implementing emergency contact and SMS logic  
- App screens: Login, Signup, Dashboard, Scan  
- Firebase authentication setup  
- Basic Jest configuration for testing

### Planned Tasks
- Summer: Troubleshoot the cheap Bluetooth module; eventually replace it with HC-05  
- Summer: Rewire circuit + update Arduino sketch for HC-05  
- Fae: Build Scan page, connection states, and Bluetooth logic in the app  
- Moe: Implement Firebase authentication (signup + login)  
- Adam: Begin setting up Jest for lightweight tests  
- Nathan: Implement GPS retrieval and connect it to emergency flow

---

## Sprint 3 – Final Integration + Emergency System  
**Weeks:** 11–Submission  
**Sprint Goal:** Finish app–hardware integration, stabilize Bluetooth, complete emergency flow, and polish the UI for the final demo.

### Selected Backlog Items
- Complete Bluetooth messaging between Arduino and app  
- Finalize emergency SMS with GPS  
- Connect UI controls to real hardware responses  
- Add tests, accessibility improvements, and cleanup  
- Prepare final demo + documentation

### Planned Tasks
- Summer: Finalize Arduino firmware and Bluetooth output format  
- Fae: Connect UI elements (buttons/sliders) to Bluetooth commands  
- Moe: Finalize Firebase-backed auth + validation  
- Adam: Improve UI styling and complete Jest tests  
- Nathan: Polish GPS integration with emergency messages