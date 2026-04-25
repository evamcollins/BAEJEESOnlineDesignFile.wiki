# Disco Ball in a Box Design File  

**Group Members:** Eva Collins, Logan Dick, Bailey DiOrio, Lindsay Hall  
**Date Submitted:** April 24th, 2026  

---

## Summary  

The objective of this project was to design and construct a sound-activated disco ball system that integrates sensing, control, and mechanical output. The system detects ambient sound using a microphone sensor and responds by activating multiple subsystems simultaneously. When a defined sound threshold is exceeded, two motors deploy light arms, a third motor rotates the disco ball, and LED lights illuminate the system. When sound levels drop below the threshold, the system resets after a short delay.

The final system successfully demonstrates coordinated control of multiple actuators using a single sensor input. Testing confirmed that the system reliably activates under high sound conditions and returns to its original state when sound decreases. This project highlights the integration of electrical, mechanical, and control systems in a responsive design.

---

## Design Description  

### Problem Definition  

The problem addressed in this project is the lack of an automatic disco ball system that responds dynamically to sound and can be easily transported from party to party. The system must detect sound levels, activate mechanical motion and lighting, and return to its original configuration when sound decreases. The design must be reliable, safe, compact, and cost-effective.

### Design Constraints and Known Information  

The system was developed under several constraints.  
* Cost required the use of affordable and readily available components.  
* Time constraints required the majority of the system to be completed after Spring Break in approximately 5 weeks.   
* Size constraints required the system to be compact and portable for demonstration.  
* Reliability required the sound sensor to activate only under intended conditions without excessive false triggering.  

### System Overview  

The system consists of three primary subsystems:

1. **Sound Detection Subsystem**  
A microphone-based sound sensor continuously measures ambient noise levels and outputs a signal to the controller.  

2. **Control Subsystem**  
An Arduino microcontroller processes the sensor signal and compares it to a predefined threshold. If the threshold is exceeded, the system activates all output components simultaneously. A reset condition is included so the system returns to its default state when sound is no longer sufficient.  

3. **Output Subsystem**  
The output subsystem consists of three motors and an LED lighting system.  
* Two motors with bobbin and thread control the motion of light arms, which are wooden rods with the LEDs attached.  
* One motor rotates the disco ball at a constant speed.  
* LEDs turn on simultaneously to illuminate the disco ball.  

---

### Mechanical Design and Assembly  

The light arms are constructed using wooden rods hinged to the top of the wooden enclosure and attached to a spool mechanism driven by motors with thread and a bobbin. When activated, the spool unwinds and lowers the arms into position. The disco ball is mounted to a separate motor that provides continuous rotation.  

All components are housed within a wooden enclosure. Holes were drilled through the top of the box to allow the disco ball, light arms, and wiring to extend outward. The enclosure provides structural support.  

<img alt="image" src="https://github.com/user-attachments/assets/ecdd3b1e-9e34-466b-a6bc-915c5a43b348" />

*Engineering Drawings and Design*

---

### Electrical Design  


<img alt="DiscoBallSchematic_v1-schematic" src="https://github.com/user-attachments/assets/27183777-1b87-458a-a1e7-b2341591eeb7" />

*Circuit Schematic*


**Component List with Model Numbers:**  

* Arduino: SparkFun RedBoard Qwiic - DEV-15123  
* Sound Sensor: SparkFun Digital Sound Detector - SEN-14262  
* Motors (x3): TT DC Gear Motors (yellow plastic gearmotors, 3–6V DC, ~200 RPM, dual shaft, included in kit - no individual SKU)  
* LEDs (x2): 10-mm, 4 pin, RGB LEDs - COM-00105  
* Power Supply: 5V DC Wall Adapter (USB power supply) connected to Arduino via USB cable; Arduino provides regulated 5V output to control circuitry  
* Transistor - TIP31C
* Motor Driver: SparkFun TB6612FNG Motor Driver — ROB-14451  
* Resistors - 2.2Ω / 220Ω (x3) / 1kΩ
* Breadboard - Solderless breadboard  
* Jumper Wires - Male-to-male jumper wire set  
* USB Cable - Micro-B USB cable for power and programming  
* 1 SparkFun RedBoard - DEV-13975

---

### Control Logic (Code)   

<img width="682" height="842" alt="FullDiscoCodeSC1" src="https://github.com/user-attachments/assets/dec0f1e7-17ed-45c8-8569-eaf8a1066d98" />


<img width="682" height="870" alt="FullDiscoCodeSC2" src="https://github.com/user-attachments/assets/b5872450-173c-400e-81a8-43367f21bc94" />


<img width="682" height="765" alt="FullDiscoCodeSC3" src="https://github.com/user-attachments/assets/b79d2e32-655b-4ff5-93ed-fb67065363ae" />


<img width="682" height="810" alt="FullDiscoCodeSC4" src="https://github.com/user-attachments/assets/98bad6da-bfb4-4759-a9e1-c2e32304e2e5" />


<img width="682" height="412" alt="FullDiscoCodeSC5" src="https://github.com/user-attachments/assets/eca71302-48cf-4c84-ae80-311146c61ee7" />


<img width="682" height="777" alt="FullDiscoCodeSC6" src="https://github.com/user-attachments/assets/0b6b45bd-138e-4a34-8a52-e91d64e131e5" />

*Complete Final Code in Arduino IDE for Automated Disco Ball System*


---

### Design Development and Iteration  

Initial testing focused on individual subsystems before full integration.  
* The sound sensor was tested first to determine appropriate threshold values by adjusting its built-in potentiometer with a screwdriver.  
* The LED system was tested to confirm brightness and functionality.  
* Each of the three motors was tested independently to verify motion and reliability.  

After subsystem testing, all components were integrated into a single circuit. Following integration, a physical enclosure was constructed, and wiring was extended through the top of the box to connect external components.  

Final adjustments included:  
* Tuning the sound sensor threshold to reduce false triggering  
* Adding reset logic so the system turns off when sound decreases  

---

## Testing Description  

Testing was conducted in a structured sequence to ensure each component functioned correctly before full system integration.  

* Sound sensor tested under varying sound levels to determine the sensitivity needed
* LEDs tested for brightness and reflection effectiveness in a dark room when shone onto the disco ball in the box
* Motors tested individually for motion

After individual testing:  
* All components were integrated into one circuit  
* System tested using music and other controlled sound inputs (ex: snaps, claps)
* Reset behavior tested by lowering sound levels and observing motors
* Specific troubleshooting of the sound sensor required observing its behavior on an oscilloscope

**Test Equipment:**  
* JBL Go 3 Portable Speaker - JBLGO3TEALAM
* Tektronix Oscilloscope - TBS1052B

---

## Testing Results  

After troubleshooting and refinement, the final system was tested for performance.

The system successfully activated when sound levels exceeded the defined threshold.  
* Light arms lowered smoothly using the spool mechanism  
* Disco ball rotated continuously  
* LEDs illuminated simultaneously and reflected off the disco ball  

The system reset properly when sound levels dropped below the threshold.  
* Delay prevented rapid cycling  
* System returned to original position  

Calibration improved reliability, though slight sensitivity to background noise remained.  

Testing results were primarily qualitative rather than numerical. System performance was evaluated based on response to sound input, activation reliability, and reset behavior. Observations showed consistent activation above the threshold and proper system reset when sound decreased. Minor sensitivity to background noise was observed, but overall performance remained reliable. 


<img alt="FullSysteminMotion" src="https://github.com/user-attachments/assets/d455fabd-7f17-43a6-b72f-fc2801e9f9d4" />

*Full System Functioning*

---

## Test Results Discussion  

The system performs effectively when sound levels are clearly above background noise. The coordinated activation of motors and lighting demonstrates successful integration of subsystems. During development, the system initially struggled to maintain activation when continuous sound was present, often resetting even when music was still playing. This issue was traced to the sensitivity and threshold settings of the sound sensor. The threshold was adjusted using a built-in potentiometer, which required manual tuning and made it difficult to assign an exact value. Through trial and error, the threshold and delay were refined, which improved system stability and prevented unintended resets.  

The system can:  
* Detect sound and activate all subsystems simultaneously  
* Deploy light arms and rotate the disco ball reliably  
* Reset automatically when sound decreases  

The system cannot:  
* Fully filter out all background noise  
* Adjust motor speed dynamically  

The system works best in:  
* Environments with clear, loud sound input (music, clapping)  

Limitations include:  
* Sensitivity to ambient noise  
* Dependence on consistent motor performance  
* Reduced LED visibility in bright environments  

---

## Design Decision Discussion  

Key design decisions included:  

* Using three separate motors to isolate functions (two for light arms, one for rotation)  
* Selecting a spool-based mechanism for simplicity and reliability  
* Activating all outputs simultaneously to simplify control logic  
* Adding reset logic based on sound level to improve usability  

Additional considerations:  
* Cost influenced selection of affordable materials (wood enclosure, basic components)  
* Safety influenced enclosed design and secured wiring  
* Reliability required careful tuning of the sound sensor  

Testing subsystems before full integration allowed early identification of issues and improved final performance.  

---

### Sprint Retrospective  

What went well:  
* The team developed a clear plan and understanding of system functionality  
* Subsystems were tested individually before integration  
* Full system integration was completed successfully  
* Final system achieved all primary objectives  

What could have gone better:  
* Light arm mechanical design could have been finalized earlier  
* More full-system testing earlier would have improved efficiency  
* Missing a scrum slowed early progress  

What could be improved:  
* Improve mechanical precision of light arms  
* Refine sensor filtering  
* Improve overall system reliability  

---

### Design Objectives (Product Backlog)  

* System activates based on sound threshold  
* Disco ball rotates at a constant rate  
* Light arms deploy downward using motor-driven mechanism  
* LEDs illuminate the disco ball  
* System resets when sound levels decrease  

---

### Conclusion  

This project successfully demonstrates the design and implementation of a sound-activated disco ball system with coordinated mechanical and electrical outputs. The system meets its intended objectives and operates reliably within the defined constraints.  

The final design provides a strong foundation for future improvements, including enhanced sensor accuracy, improved mechanical control, and expanded lighting capabilities.  