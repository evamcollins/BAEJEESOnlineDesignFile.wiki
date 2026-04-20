# Sound-Activated Disco Ball System Design File  

**Group Members:** Eva Collins, Logan Dick, Bailey DiOrio, Lindsay Hall  
**Date Submitted:** April 24th, 2026 

---

## Summary  

The objective of this project was to design and construct a sound-activated disco ball system that integrates sensing, control, and mechanical output. The system detects ambient sound using a microphone sensor and responds by activating multiple subsystems simultaneously. When a defined sound threshold is exceeded, two motors deploy light arms, a third motor rotates the disco ball, and LED lights illuminate the system. When sound levels drop below the threshold, the system resets after a short delay.

The final system successfully demonstrates coordinated control of multiple actuators using a single sensor input. Testing confirmed that the system reliably activates under high sound conditions and returns to its original state when sound decreases. This project highlights the integration of electrical, mechanical, and control systems in a responsive design.

---

## Design Description  

### Problem Definition

The problem addressed in this project is the lack of an automatic disco ball system that responds dynamically to sound. The system must detect sound levels, activate mechanical motion and lighting, and return to its original configuration when sound decreases. The design must be reliable, safe, compact, and cost-effective.

### Design Constraints and Known Information

The system was developed under several constraints. Cost required the use of affordable and readily available components. Time constraints required the majority of the system to be completed before Spring Break to allow for testing and refinement. Safety required minimizing hazards from exposed wiring, moving parts, and bright lighting. Size constraints required the system to be compact and portable for demonstration. Reliability required the sound sensor to activate only under intended conditions without excessive false triggering.

### System Overview

The system consists of three primary subsystems:

1. Sound Detection Subsystem
A microphone-based sound sensor continuously measures ambient noise levels and outputs a signal to the controller.
2. Control Subsystem
An Arduino microcontroller processes the sensor signal and compares it to a predefined threshold. If the threshold is exceeded, the system activates all output components simultaneously. A reset condition is included so the system returns to its default state when sound is no longer sufficient.
3. Output Subsystem
The output subsystem consists of three motors and an LED lighting system. Two motors control the motion of light arms, which are attached to wooden rods and a spool mechanism. When activated, these motors lower the light arms downward. A third motor rotates the disco ball at a constant speed. At the same time, LEDs turn on and illuminate the disco ball to create reflected light patterns.
Mechanical Design and Assembly

The light arms are constructed using wooden rods connected to a spool mechanism driven by motors. When activated, the spool unwinds and lowers the arms into position. The disco ball is mounted to a separate motor that provides continuous rotation.

All components are housed within a wooden enclosure. Holes were drilled through the top of the box to allow the disco ball, light arms, and wiring to extend outward. The enclosure provides structural support and improves safety by containing electrical components and wiring.

### Design Development and Iteration

Initial testing focused on individual subsystems before full integration. The sound sensor was tested first to determine appropriate threshold values. The LED system was then tested to confirm brightness and functionality. Each of the three motors was tested independently to verify motion and reliability.

After subsystem testing, all components were integrated into a single circuit. Following integration, a physical enclosure was constructed, and wiring was extended through the top of the box to connect external components.

Final adjustments included tuning the sound sensor threshold to reduce false triggering and modifying the control logic to ensure the system resets when sound levels drop below the required threshold.

---

## Testing Description  

Testing was conducted in a structured sequence to ensure each component functioned correctly before full system integration.

First, the sound sensor was tested independently by measuring its response to different sound levels. This allowed for calibration of the activation threshold.

Next, the LED system was tested to confirm proper operation and sufficient brightness for reflecting off the disco ball.

Each of the three motors was then tested individually. The two light arm motors were tested for controlled lowering and raising motion, while the disco ball motor was tested for continuous rotation.

After individual testing, all components were combined into a single circuit. Full system testing was conducted by introducing sound inputs such as music and observing system response. The delay and reset behavior were also tested by reducing sound levels and verifying that the system returned to its original state.

---

## Testing Results  

The system successfully activated when sound levels exceeded the defined threshold. Both light arms lowered smoothly using the spool mechanism, and the disco ball rotated continuously. The LED lights illuminated simultaneously, producing visible reflections.

The system reset properly when sound levels dropped below the threshold. The delay and reset logic prevented rapid cycling and ensured stable operation.

Calibration of the sound sensor improved reliability, though minor sensitivity to background noise remained. Overall, the integrated system functioned as intended.

---

## Test Results Discussion  

The system performs effectively when there is a clear distinction between background noise and triggering sound levels. The coordinated activation of motors and lighting demonstrates successful integration of multiple subsystems.

The reset functionality significantly improves performance by preventing continuous activation when sound is inconsistent. This makes the system more stable and predictable during operation.

Limitations include sensitivity to ambient noise, which may still cause occasional unintended activation. Additionally, the mechanical system depends on consistent motor performance, and any variation in motor speed can affect synchronization.

Despite these limitations, the system meets its design objectives and performs reliably in typical demonstration conditions.

---

## Design Decision Discussion  

Key design decisions were made to balance complexity, reliability, and constraints. The use of multiple motors allowed separation of functions, with dedicated motors for light arm movement and disco ball rotation. The spool-based mechanism for lowering the light arms was selected for simplicity and ease of implementation using available materials.

The system was designed to activate all outputs simultaneously when triggered, simplifying control logic and ensuring synchronized behavior. A reset condition based on sound level was added to improve usability and prevent continuous operation when sound decreases.

Component selection was influenced by cost and availability, leading to the use of common materials such as wood for structural elements. The enclosure design improved safety and organization of components.

Testing individual subsystems before integration was a critical decision that allowed issues to be identified early. Final adjustments, including threshold tuning and reset logic, were necessary to achieve reliable system performance.

Overall, the design reflects a balance between functionality, simplicity, and feasibility within the given constraints.

### Sprint Retrospective

What went well:
The team developed a clear plan and understanding of system functionality. Subsystems were tested individually, and integration was completed successfully. The final system achieved all primary objectives.

What could have gone better:
Mechanical design details, particularly for the light arms, could have been finalized earlier. Additional early testing with full components would have improved efficiency. Missing a scrum due to illness slowed initial progress.

What could be improved:
Future work would focus on refining mechanical precision, improving sensor filtering, and enhancing overall system reliability.

### Design Objectives (Product Backlog)
Disco ball rotates at a constant rate
Light arms deploy downward using motor-driven mechanism
LEDs illuminate the disco ball
System activates based on sound threshold
System resets when sound levels decrease

### Conclusion

This project successfully demonstrates the design and implementation of a sound-activated disco ball system with coordinated mechanical and electrical outputs. The system meets its intended objectives and operates reliably within the defined constraints.

The final design provides a strong foundation for future improvements, including enhanced sensor accuracy, improved mechanical control, and expanded lighting capabilities.