# Scrum Meetings

This page summarizes the main Scrum meetings we held during our three sprints for the Assistive Smart Cane project. For each meeting, we followed a simple stand-up format:

- What we finished last time
- What we planned to do next
- Any blockers or problems

***

## Sprint 1 – Hardware Foundation and Basic Logic

**Dates:** Week 5–Week 7  
**Sprint goal:** Build the cane hardware foundation, including ultrasonic detection, vibration feedback, buzzer alerts, and LEDs for hazard levels.

### Scrum Meeting 1

**Summer**
- **Did:** Set up the Arduino project, connected the HC-SR04 sensor, and confirmed distance readings in the Serial Monitor.
- **Today:** Work on smoothing the sensor output so the values don’t spike.
- **Blockers:** Occasional random spikes in readings.

**Adam**
- **Did:** Researched accessible color palettes for different hazard levels.
- **Today:** Create the first draft of the hazard color system.
- **Blockers:** None.

**Fae**
- **Did:** Set up the GitHub repository and initial README structure.
- **Today:** Add FR/NFR items to GitHub Issues as our product backlog.
- **Blockers:** None.

---

### Scrum Meeting 2

**Summer**
- **Did:** Connected the vibration motor and buzzer to three distance-based hazard zones.
- **Today:** Wire power, medium hazard, and critical LEDs to the same zone logic.
- **Blockers:** Need to finalize LED placement on the cane so wires are not in the way.

**Moe**
- **Did:** Helped document user needs and key app features (detect hazards, give haptic and audio feedback).
- **Today:** Sketch early dashboard layout ideas for the mobile app.
- **Blockers:** Needs clarity on the data format that the cane will eventually send.

**Nathan**
- **Did:** Read about different Bluetooth options we could use later in the project.
- **Today:** Take notes on what the app would need from the Bluetooth side (device name, ID, data format).
- **Blockers:** None yet; hardware for Bluetooth is not connected at this stage.

---

### Scrum Meeting 3

**Summer**
- **Did:** Completed the first full Arduino logic (ultrasonic detection, thresholds, vibration, buzzer, LEDs).
- **Today:** Clean up the code and prepare it for later integration with a Bluetooth module.
- **Blockers:** Need to keep the code organized so adding Bluetooth later doesn’t break existing behavior.

**Adam**
- **Did:** Finalized the color choices for safe, warning, and danger states.
- **Today:** Export the color palette and basic styles so they can be used in the mobile app components.
- **Blockers:** None.

**Fae**
- **Did:** Started planning the Scan/Connect screen for the app.
- **Today:** Build a simple Scan screen using mock device data so we can test the flow before real Bluetooth is ready.
- **Blockers:** Waiting on decisions about which Bluetooth module we will use.

---

## Sprint 2 – App MVP and Bluetooth Integration

**Dates:** Week 8–Week 10  
**Sprint goal:** Build the main mobile app screens (login, dashboard, scan) and start integrating Bluetooth communication with the cane.

### Scrum Meeting 1

**Fae**
- **Did:** Set up navigation between screens (login, dashboard, scan).
- **Today:** Implement the Scan screen UI with a list of mock Bluetooth devices and a scan button.
- **Blockers:** None yet, still using mock devices.

**Moe**
- **Did:** Listed the fields needed for account creation (name, email, phone, password, emergency contact).
- **Today:** Implement the signup form with basic validation, including password confirmation.
- **Blockers:** None.

**Summer**
- **Did:** Tried wiring and configuring a cheap yellow Bluetooth display/module as the first option for wireless communication.
- **Today:** Troubleshoot why the cheap module is not pairing reliably or showing up consistently in scans.
- **Blockers:** The “cheap yellow display” module behaves inconsistently, documentation is unclear, and it drops connections often.

---

### Scrum Meeting 2

**Summer**
- **Did:** Spent time debugging the cheap Bluetooth module and concluded it is not reliable enough for the project.
- **Today:** Research alternative modules and start switching over to the HC-05 Bluetooth module instead.
- **Blockers:** Need to rewire the circuit and update the Arduino sketch to talk to HC-05 instead of the original module.

**Fae**
- **Did:** Adjusted the Scan screen to better handle different connection states and timeouts.
- **Today:** Update the scan logic so we can eventually see the HC-05 once it is wired and configured.
- **Blockers:** Waiting on stable HC-05 setup from the hardware side.

**Moe**
- **Did:** Added emergency contact fields (name and phone) to the signup flow.
- **Today:** Store the emergency contact data so it can be used when an emergency event is triggered.
- **Blockers:** None.

---

### Scrum Meeting 3

**Summer**
- **Did:** Wired the HC-05 module to the Arduino and confirmed serial communication at a stable baud rate.
- **Today:** Make the cane broadcast distance and status data in a consistent text format over HC-05.
- **Blockers:** Need more testing to make sure there are no timing issues while sending continuous updates.

**Adam**
- **Did:** Updated UI spacing and applied the hazard color palette to the dashboard cards.
- **Today:** Make sure text and icons are legible and look consistent across different screens.
- **Blockers:** None.

**Nathan and Moe**
- **Did:** Built the first version of the emergency SMS logic that uses the phone’s messaging app.
- **Today:** Attach the current GPS location to the SMS body for the emergency contact and run a basic test.
- **Blockers:** Need to test on a real device because the emulator doesn’t always handle SMS and GPS the same way.

---

## Sprint 3 (Final) – Integration and Emergency System

**Dates:** Week 11–project submission  
**Sprint goal:** Finish the emergency flow, fully connect the cane and app via Bluetooth, and polish the UI for the final demo.

### Scrum Meeting 1

**Summer**
- **Did:** Synced the Arduino Bluetooth messages with the parsing logic in the app so that the dashboard updates correctly.
- **Today:** Make sure the emergency button behavior and cane state do not conflict (for example, freezing alerts when in an emergency).
- **Blockers:** None.

**Fae**
- **Did:** Connected several UI controls (buttons, toggles, sliders) to the Bluetooth service in the app.
- **Today:** Test that changing settings in the app sends commands back to the cane.
- **Blockers:** Needs a stable Bluetooth session for longer tests to confirm commands are received.

**Nathan**
- **Did:** Finished the basic GPS tracking helper for the app.
- **Today:** Integrate GPS data into the emergency message flow so the emergency contact receives the user’s location.
- **Blockers:** Sometimes GPS takes longer than expected to lock onto a position.

---

### Scrum Meeting 2

**Moe**
- **Did:** Completed account setup so users can enter personal info, an emergency contact, and a confirmed password.
- **Today:** Improve validation messages so errors are clear and fields highlight correctly.
- **Blockers:** None.

**Adam**
- **Did:** Final touch-ups to the dashboard and detection cards, making hazard states visually distinct.
- **Today:** Check basic accessibility, including color contrast and font size.
- **Blockers:** None.

**Summer and Fae**
- **Did:** Ran end-to-end tests with the physical cane connected to the app over HC-05 Bluetooth.
- **Today:** Fix occasional dropped connections and improve reconnection behavior in the app.
- **Blockers:** Bluetooth behaves differently in crowded environments, so testing location affects reliability.

---

### Scrum Meeting 3

**Summer**
- **Did:** Finalized the Arduino sketch and confirmed that obstacle detection, vibration, buzzer, LEDs, and HC-05 Bluetooth all work together.
- **Today:** Run through a full demo script to make sure everything is consistent for presentation.
- **Blockers:** None.

**Fae**
- **Did:** Cleaned up small UI issues and navigation flows so the demo feels smooth.
- **Today:** Double-check that all major paths (login, connect cane, walk, emergency) work without crashes.
- **Blockers:** None.

**Whole team**
- **Did:** Performed a full system run-through from login, cane connection, walking with the cane, to triggering an emergency.
- **Today:** Fix remaining small bugs, update documentation, and finalize slides and the report.
- **Blockers:** Time is the only constraint at this point; features are essentially complete.
