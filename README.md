#include <ESP32Servo.h>

// =====================
// SERVO OBJECTS
// =====================

Servo baseServo;
Servo shoulderServo;
Servo elbowServo;
Servo gripperServo;

// =====================
// PINS
// =====================

#define EXG_PIN 33

#define BASE_SERVO_PIN 12
#define SHOULDER_SERVO_PIN 13
#define ELBOW_SERVO_PIN 14
#define GRIPPER_SERVO_PIN 15

// =====================
// VARIABLES
// =====================

int sensorValue = 0;
int filteredValue = 0;

int threshold = 1800;

bool gripClosed = false;

// Servo Positions
int openGrip = 20;
int closeGrip = 90;

// =====================
// SETUP
// =====================

void setup() {

  Serial.begin(115200);

  // Servo PWM setup
  baseServo.setPeriodHertz(50);
  shoulderServo.setPeriodHertz(50);
  elbowServo.setPeriodHertz(50);
  gripperServo.setPeriodHertz(50);

  // Attach servos
  baseServo.attach(BASE_SERVO_PIN, 500, 2400);
  shoulderServo.attach(SHOULDER_SERVO_PIN, 500, 2400);
  elbowServo.attach(ELBOW_SERVO_PIN, 500, 2400);
  gripperServo.attach(GRIPPER_SERVO_PIN, 500, 2400);

  // Initial positions
  baseServo.write(90);
  shoulderServo.write(90);
  elbowServo.write(90);
  gripperServo.write(openGrip);

  Serial.println("=================================");
  Serial.println("ESP32-CAM EEG/EMG ROBOTIC ARM");
  Serial.println("=================================");
}

// =====================
// LOOP
// =====================

void loop() {

  // Read EXG signal
  sensorValue = analogRead(EXG_PIN);

  // Smooth filter
  filteredValue = (filteredValue * 0.8) + (sensorValue * 0.2);

  Serial.print("Signal: ");
  Serial.println(filteredValue);

  // =====================
  // MUSCLE DETECTION
  // =====================

  if(filteredValue > threshold) {

    if(!gripClosed) {

      Serial.println("Muscle Flex Detected");

      // Close grip
      smoothMove(gripperServo, openGrip, closeGrip);

      // Move arm
      smoothMove(baseServo, 90, 120);
      smoothMove(shoulderServo, 90, 60);
      smoothMove(elbowServo, 90, 130);

      gripClosed = true;

      delay(1000);
    }

  } else {

    if(gripClosed) {

      Serial.println("Muscle Relaxed");

      // Open grip
      smoothMove(gripperServo, closeGrip, openGrip);

      // Return arm
      smoothMove(baseServo, 120, 90);
      smoothMove(shoulderServo, 60, 90);
      smoothMove(elbowServo, 130, 90);

      gripClosed = false;

      delay(1000);
    }
  }

  delay(20);
}

// =====================
// SMOOTH SERVO FUNCTION
// =====================

void smoothMove(Servo &servo, int startPos, int endPos) {

  if(startPos < endPos) {

    for(int pos = startPos; pos <= endPos; pos++) {

      servo.write(pos);
      delay(10);
    }

  } else {

    for(int pos = startPos; pos >= endPos; pos--) {

      servo.write(pos);
      delay(10);
    }
  }
}
