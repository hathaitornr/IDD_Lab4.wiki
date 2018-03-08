# **Part A: Revisiting Blink**

**## 1. Blinking LEDs with Arduino**


`int ledPin = 9;    // LED connected to digital pin 9`

`// the setup function runs once when you press reset or power the board`
`void setup() {`
  `// initialize digital pin ledPin as an output.`
  `pinMode(ledPin, OUTPUT);`
`}`

`// the loop function runs over and over again forever`
`void loop() {`
  `digitalWrite(ledPin, HIGH);   // turn the LED on (HIGH is the voltage level)`
  `delay(1000);                       // wait for a second`
  `digitalWrite(ledPin, LOW);    // turn the LED off by making the voltage LOW`
  `delay(1000);                       // wait for a second`
`}`

**a. What line(s) of code do you need to change to make the LED blink (like, at all)?**
First, we need to add int ledPin = 9; to let the program know that LED is connected to digital pin 9.
Then we would need to change LED_BUILTIN to ledPin so it uses ledPin as an output

**b. What line(s) of code do you need to change to change the rate of blinking?**
We need to change time inside delay(time); to change the rate of blinking.

**c. What circuit element would you want to add to protect the board and external LED?**
Resistor
