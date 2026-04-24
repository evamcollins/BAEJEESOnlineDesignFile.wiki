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

The problem addressed in this project is the lack of an automatic disco ball system that responds dynamically to sound. The system must detect sound levels, activate mechanical motion and lighting, and return to its original configuration when sound decreases. The design must be reliable, safe, compact, and cost-effective.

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
* Two motors with bobbin and fishing line control the motion of light arms, which are wooden rods with the LEDs attached.  
* One motor rotates the disco ball at a constant speed.  
* LEDs turn on simultaneously to illuminate the disco ball.  

---

### Mechanical Design and Assembly  

The light arms are constructed using wooden rods hinged to the top of the wooden enclosure and attached to a spool mechanism driven by motors with fishing line and a bobbin. When activated, the spool unwinds and lowers the arms into position. The disco ball is mounted to a separate motor that provides continuous rotation.  

All components are housed within a wooden enclosure. Holes were drilled through the top of the box to allow the disco ball, light arms, and wiring to extend outward. The enclosure provides structural support.  

*INSERT ENGINEERING DRAWINGS HERE (fully labeled drawings with dimensions of light arms, spool mechanism, enclosure, and motor placement)*  

---

### Electrical Design  

*INSERT CIRCUIT SCHEMATIC HERE (complete labeled wiring diagram including Arduino, sound sensor, motors, LEDs, and power connections)*  

**Component List with Model Numbers:**  
* Arduino: [INSERT MODEL]  
* Sound Sensor: [INSERT MODEL]  
* Motors (x3): [INSERT MODEL + VOLTAGE + RPM]  
* LEDs: [INSERT TYPE/MODEL]  
* Power Supply: [INSERT MODEL/VOLTAGE]  
* Transistors/Drivers: [INSERT MODEL]  
* Other Components: [RESISTORS, WIRES, ETC.]  

---

### Control Logic (Code)  

*INSERT FINAL CODE HERE (complete Arduino program controlling sensor input, motor activation, LED output, and reset condition)*  
/*
  3 DC motors + RGB LEDs controlled by a sound sensor
*/

#define SOUND_SENSOR_PIN 4

#define MOTOR2_PIN 7

#define RED_PIN   3
#define GREEN_PIN 5
#define BLUE_PIN  6

const int AIN1 = 13;
const int AIN2 = 12;
const int PWMA = 11;

const int PWMB = 10;
const int BIN2 = 9;
const int BIN1 = 8;

int motor1Speed = 50;
int motor2Speed = 200;
int motor3Speed = 50;

unsigned long colorChangeDelay = 251;

// State control
bool armsDown = false;
bool lowering = false;
bool raising = false;
bool systemActive = false;
bool waitingToReset = false;
bool cooldown = false;   // NEW

unsigned long actionStartTime = 0;
unsigned long soundStopTime = 0;

int lastSoundState;
int currentSoundState;

void setup() {
  Serial.begin(9600);

  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  pinMode(SOUND_SENSOR_PIN, INPUT);
  pinMode(MOTOR2_PIN, OUTPUT);

  pinMode(RED_PIN, OUTPUT);
  pinMode(GREEN_PIN, OUTPUT);
  pinMode(BLUE_PIN, OUTPUT);

  setColor(0, 0, 0);

  rightMotor(0);
  leftMotor(0);
  analogWrite(MOTOR2_PIN, 0);

  currentSoundState = digitalRead(SOUND_SENSOR_PIN);

  randomSeed(analogRead(A1));
}

void loop() {
  lastSoundState = currentSoundState;
  currentSoundState = digitalRead(SOUND_SENSOR_PIN);
  //Serial.println("Reading Sound Sensor");

  // ===================== START SYSTEM =====================
  if (!systemActive && !armsDown && !cooldown &&
      lastSoundState == HIGH && currentSoundState == LOW) {

    Serial.println("Sound detected → starting system");

    systemActive = true;
    lowering = true;
    raising = false;
    waitingToReset = false;

    actionStartTime = millis();

    analogWrite(MOTOR2_PIN, motor2Speed);
  }

  // ===================== LOWER ARMS =====================
  if (lowering) {
    rightMotor(motor1Speed);
    leftMotor(motor3Speed);

    if (millis() - actionStartTime >= 7000) {
      rightMotor(0);
      leftMotor(0);

      lowering = false;
      armsDown = true;

      Serial.println("Arms lowered");
    }
  }

  // ===================== RUNNING =====================
  if (systemActive && armsDown && !lowering && !raising) {

    analogWrite(MOTOR2_PIN, motor2Speed);

    int r = random(0, 256);
    int g = random(0, 256);
    int b = random(0, 256);
    setColor(r, g, b);

    delay(colorChangeDelay);

    // SOUND STOP DETECTED
    if (currentSoundState == HIGH && !waitingToReset) {
      Serial.println("Sound stopped → 5 sec delay");

      waitingToReset = true;
      soundStopTime = millis();
    }

    // CANCEL RESET IF SOUND RETURNS
    if (currentSoundState == LOW && waitingToReset) {
      waitingToReset = false;
      Serial.println("Sound returned → cancel reset");
    }

    // AFTER 5 SECONDS → RESET
    if (waitingToReset && millis() - soundStopTime >= 5000) {
      Serial.println("Delay complete → raising arms");

      raising = true;
      systemActive = false;
      waitingToReset = false;

      actionStartTime = millis();

      analogWrite(MOTOR2_PIN, 0); // STOP disco ball
    }
  }

  // ===================== RAISE ARMS =====================
  if (raising) {
    rightMotor(-motor1Speed);
    leftMotor(-motor3Speed);

    if (millis() - actionStartTime >= 7000) {
      rightMotor(0);
      leftMotor(0);

      raising = false;
      armsDown = false;
      cooldown = true;   // LOCK system

      setColor(255, 255, 255);

      Serial.println("System reset → waiting for silence");
    }
  }

  // ===================== COOLDOWN =====================
  if (cooldown) {
    // Wait until sound sensor is quiet again
    if (currentSoundState == HIGH) {
      cooldown = false;
      Serial.println("Ready for next trigger");
    }
  }
}

void setColor(int r, int g, int b)
{
  analogWrite(RED_PIN, r);
  analogWrite(GREEN_PIN, g);
  analogWrite(BLUE_PIN, b);
}

void rightMotor(int motorSpeed)
{
  if (motorSpeed > 0)
  {
    digitalWrite(AIN1, HIGH);
    digitalWrite(AIN2, LOW);
  }
  else if (motorSpeed < 0)
  {
    digitalWrite(AIN1, LOW);
    digitalWrite(AIN2, HIGH);
  }
  else
  {
    digitalWrite(AIN1, LOW);
    digitalWrite(AIN2, LOW);
  }
  analogWrite(PWMA, abs(motorSpeed));
}

void leftMotor(int motorSpeed)
{
  if (motorSpeed > 0)
  {
    digitalWrite(BIN1, HIGH);
    digitalWrite(BIN2, LOW);
  }
  else if (motorSpeed < 0)
  {
    digitalWrite(BIN1, LOW);
    digitalWrite(BIN2, HIGH);
  }
  else
  {
    digitalWrite(BIN1, LOW);
    digitalWrite(BIN2, LOW);
  }
  analogWrite(PWMB, abs(motorSpeed));
}

---

### Design Development and Iteration  

Initial testing focused on individual subsystems before full integration.  
* The sound sensor was tested first to determine appropriate threshold values.  
* The LED system was tested to confirm brightness and functionality.  
* Each of the three motors was tested independently to verify motion and reliability.  

After subsystem testing, all components were integrated into a single circuit. Following integration, a physical enclosure was constructed, and wiring was extended through the top of the box to connect external components.  

Final adjustments included:  
* Tuning the sound sensor threshold to reduce false triggering  
* Adding reset logic so the system turns off when sound decreases  

---

## Testing Description  

Testing was conducted in a structured sequence to ensure each component functioned correctly before full system integration.  

* Sound sensor tested under varying sound levels to determine threshold  
* LEDs tested for brightness and reflection effectiveness  
* Motors tested individually for motion (light arms and rotation)  

After individual testing:  
* All components were combined into one circuit  
* System tested using music and controlled sound input  
* Reset behavior tested by lowering sound levels  

**Test Equipment (with Model Numbers):**  
* Multimeter: [INSERT MODEL NUMBER]  
* Power Supply: [INSERT MODEL NUMBER]  
* Arduino: [INSERT MODEL NUMBER]  
* Sound Sensor: [INSERT MODEL NUMBER]  

---

## Testing Results  

The system successfully activated when sound levels exceeded the defined threshold.  
* Light arms lowered smoothly using the spool mechanism  
* Disco ball rotated continuously  
* LEDs illuminated simultaneously and reflected off the disco ball  

The system reset properly when sound levels dropped below the threshold.  
* Delay prevented rapid cycling  
* System returned to original position  

Calibration improved reliability, though slight sensitivity to background noise remained.  

*INSERT DATA TABLE HERE (sound threshold values, response time, reset delay measurements)*  

---

## Test Results Discussion  

The system performs effectively when sound levels are clearly above background noise. The coordinated activation of motors and lighting demonstrates successful integration of subsystems.  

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