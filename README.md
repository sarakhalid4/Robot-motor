 Line Following Robot

 📌 Project Description
A line-following robot that uses sensors to track a black line on a white surface. It relies on two DC gear motors connected to an L298N motor driver for movement control. This robot was chosen as a different type from those previously worked on during the training.

---

 🛠️ Components Used
- Two DC gear motors.
- L298N motor driver.
- Line sensor (IR sensor).
- Arduino Uno board.
- Jumper wires and a 7.4V or 9V battery.

---

 ⚙️ Reason for Choosing the Motor
The DC gear motors were selected because they:
- Provide enough torque to move the robot.
- Support speed control using PWM.
- Allow easy direction changes (right/left), essential for effective line following.
- Are affordable, widely available, and easy to integrate with Arduino.

---

 🔌 Wiring
- Motor A:
  - ENA → Arduino Pin 9
  - IN1 → Pin 8
  - IN2 → Pin 7
- Motor B:
  - ENB → Pin 3
  - IN3 → Pin 5
  - IN4 → Pin 4
- The line sensor should be connected to digital or analog pins depending on the sensor type.

---

  💻 Example Code
```cpp
int enA = 9, in1 = 8, in2 = 7;
int enB = 3, in3 = 5, in4 = 4;

void setup() {
  pinMode(enA, OUTPUT); pinMode(enB, OUTPUT);
  pinMode(in1, OUTPUT); pinMode(in2, OUTPUT);
  pinMode(in3, OUTPUT); pinMode(in4, OUTPUT);
}

void loop() {
  // Move forward
  digitalWrite(in1, HIGH); digitalWrite(in2, LOW);
  digitalWrite(in3, HIGH); digitalWrite(in4, LOW);
  analogWrite(enA, 200); analogWrite(enB, 200);
  delay(2000);

  // Turn right
  digitalWrite(in1, LOW); digitalWrite(in2, HIGH);
  digitalWrite(in3, HIGH); digitalWrite(in4, LOW);
  delay(1000);

  // Stop
  digitalWrite(in1, LOW); digitalWrite(in2, LOW);
  digitalWrite(in3, LOW); digitalWrite(in4, LOW);
  delay(2000);
}
