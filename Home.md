# Part A: Revisiting Blink

## 1. Blinking LEDs with Arduino


```int ledPin = 9;    // LED connected to digital pin 9
// the setup function runs once when you press reset or power the board

void setup() {
  // initialize digital pin ledPin as an output.
  pinMode(ledPin, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(ledPin, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);                       // wait for a second
  digitalWrite(ledPin, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);                       // wait for a second
}
```
#### a. What line(s) of code do you need to change to make the LED blink (like, at all)?
First, we need to add ```int ledPin = 9; ``` to let the program know that LED is connected to digital pin 9.
Then we would need to change LED_BUILTIN to ledPin so it uses ledPin as an output

#### b. What line(s) of code do you need to change to change the rate of blinking?
We need to change time inside ``` delay(time);``` to change the rate of blinking.

#### c. What circuit element would you want to add to protect the board and external LED?
Resistor

## 2. Digitally toggle LEDs on and off using the Arduino
```// constants won't change. They're used here to set pin numbers:
const int buttonPin = 2;     // the number of the pushbutton pin
const int ledPin =  9;      // the number of the LED pin

// variables will change:
int buttonState = 0;         // variable for reading the pushbutton status

void setup() {
  // initialize the LED pin as an output:
  pinMode(ledPin, OUTPUT);
  // initialize the pushbutton pin as an input:
  pinMode(buttonPin, INPUT);
}

void loop() {
  // read the state of the pushbutton value:
  buttonState = digitalRead(buttonPin);

  // check if the pushbutton is pressed. If it is, the buttonState is HIGH:
  if (buttonState == HIGH) {
    // turn LED on:
    digitalWrite(ledPin, HIGH);
  } else {
    // turn LED off:
    digitalWrite(ledPin, LOW);
  }
}
```
#### a. Which lines do you need to modify to correspond with your button and LED pins?
The number of the pushbutton pin: ```const int buttonPin = 2; ```  
The number of the LED pin: ``` const int ledPin =  9; ```
     
#### b. Modify the code or the circuit so that the LED lights only while the button is depressed. Include your code in your lab write-up.
See above.

 
## 3. Fading LEDs on and off using Arduino
```
int ledPin = 9;    // LED connected to digital pin 9

void setup() {
  // nothing happens in setup
}

void loop() {
  // fade in from min to max in increments of 1 points:
  for (int fadeValue = 0 ; fadeValue <= 255; fadeValue += 1) {
    // sets the value (range from 0 to 255):
    analogWrite(ledPin, fadeValue);
    // wait for 10 milliseconds to see the dimming effect
    delay(10);
  }

  // fade out from max to min in increments of 1 points:
  for (int fadeValue = 255 ; fadeValue >= 0; fadeValue -= 1) {
    // sets the value (range from 0 to 255):
    analogWrite(ledPin, fadeValue);
    // wait for 10 milliseconds to see the dimming effect
    delay(10);
  }
}
```
#### a) Which line(s) of code do you need to modify to correspond with your LED pin?
```int ledPin = 9;    ```
#### b) How would you change the rate of fading?
```
  for (int fadeValue = 0 ; fadeValue <= 255; fadeValue += 1) {
    // sets the value (range from 0 to 255):
    analogWrite(ledPin, fadeValue);
    // wait for 10 milliseconds to see the dimming effect
    delay(10);
  }
```
Delay time, delay(milliseconds), will change the rate of fading. Also, ```fadeValue += [Num]``` and ```fadeValue -= [Num]``` will change the incrementation of the value.

#### c) (Extra) Since the human eye doesn't see increases in brightness linearly and the diode brightness is also nonlinear with voltage, how could you change the code to make the light appear to fade linearly?
Change the ```fadeValue += 1``` to a non-linear function

# Part B. Advanced Inputs
## 1. Potentiometer

#### a. Post a copy of your new code in your lab write-up.
```
int sensorPin = A0;    // select the input pin for the potentiometer
int ledPin = 9;      // select the pin for the LED
int sensorValue = 0;  // variable to store the value coming from the sensor

void setup() {
  // declare the ledPin as an OUTPUT:
  pinMode(ledPin, OUTPUT);
}

void loop() {
  // read the value from the sensor:
  sensorValue = analogRead(sensorPin);
  // turn the ledPin on
  analogWrite(ledPin, sensorValue / 4);
}
```

## 2. Force Sensitive Sensor

```
int sensorPin = A0;    // select the input pin for the potentiometer
int ledPin = 9;      // select the pin for the LED
int sensorValue = analogRead(sensorPin);  // variable to store the value coming from the sensor
int vIn = 5; // input voltage
int resistance = 22000;

void setup() {
  // declare the ledPin as an OUTPUT:
  pinMode(ledPin, OUTPUT);
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
}

void loop() {
  float vOut = sensorValue * (vIn / 1023.0); // output voltage
  float resistorValue = ((vIn / vOut) * resistance) - resistance; // resistance values from the force sensor

  // turn the ledPin on
  analogWrite(ledPin, sensorValue / 4);  

  if(sensorValue != 0) {
    Serial.println(resistorValue);
  }
}
```

#### a. What resistance values do you see from your force sensor? 
When the Vin = 5V and you apply a large amount of force to get the highest sensor value of 1023, you get a Vout = (sensorValue * 5.0 / 1023) = 5.0V, which will give a minimum resistance value of 0. When you apply no force, which is a sensor value of 0, Vout = 0, you will get infinite resistance (means open circuit -> no current will flow -> no light)

#### b. What kind of relationship does the resistance have as a function of the force applied? (e.g., linear?) 
logarithmic

#### c. Can you change the LED fading code values so that you get the full range of output voltages from using your FSR?

```
int sensorPin = A0;    // select the input pin for the potentiometer
int ledPin = 9;      // select the pin for the LED
int sensorValue = 0;  // variable to store the value coming from the sensor

void setup() {
  // declare the ledPin as an OUTPUT:
  pinMode(ledPin, OUTPUT);
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
}

void loop() {
  // read the value from the sensor:
  sensorValue = analogRead(sensorPin);
  // turn the ledPin on
  if(sensorValue >= 1008) {
    analogWrite(ledPin, 255);
  }
  else {
    analogWrite(ledPin, sensorValue / 4);
  }
  
  if(sensorValue != 0) {
    Serial.println(sensorValue);
  }
}
```

# Part C. Writing to the LCD

```
// include the library code:
#include <LiquidCrystal.h>

// initialize the library by associating any needed LCD interface pin
// with the arduino pin number it is connected to
const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

void setup() {
  // set up the LCD's number of columns and rows:
  lcd.begin(16, 2);
  // Print a message to the LCD.
  lcd.print("Mew!");
}

// display the number of seconds since reset
void loop() {
  // set the cursor to column 0, line 1
  // (note: line 1 is the second row, since counting begins with 0):
  lcd.setCursor(0, 1);
  // print the number of seconds since reset:
  lcd.print(millis() / 1000);
}
```
#### a. What voltage level do you need to power your display? 
5V

#### b. What voltage level do you need to power the display backlight?
3.3V

#### b. What was one mistake you made when wiring up the display? How did you fix it?
I mistakenly connected everything backward. I had to redo all the circuits again.

#### c. What line of code do you need to change to make it flash your name instead of "Hello World"?
```lcd.print("Mew!");```

#### d. Include a copy of your Lowly Multimeter code in your lab write-up.

```
// include the library code:
#include <LiquidCrystal.h>

// initialize the library by associating any needed LCD interface pin
// with the arduino pin number it is connected to
const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

//Fading with Potentiometer
int sensorPin = A0;    // select the input pin for the potentiometer
int ledPin = 9;      // select the pin for the LED
int sensorValue = 0;  // variable to store the value coming from the sensor

void setup() {
  // declare the ledPin as an OUTPUT:
  pinMode(ledPin, OUTPUT);
  // set up the LCD's number of columns and rows:
  lcd.begin(16, 2);
  // Print a message to the LCD.
  lcd.print("Analog value is:");
}

void loop() {
  // read the value from the sensor:
  sensorValue = analogRead(sensorPin);
  // turn the ledPin on
  analogWrite(ledPin, sensorValue / 4);
  lcd.setCursor(0, 1);
  lcd.print(analogRead(A0));
}
```

#### e. Include a copy of your FSR thumb wrestling code in your lab write-up.

```
// include the library code:
#include <LiquidCrystal.h>

// initialize the library by associating any needed LCD interface pin
// with the arduino pin number it is connected to
const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

//Fading with Potentiometer
int sensorPin1 = A0;    // select the input pin for the first potentiometer
int sensorPin2 = A1;    // select the input pin for the second potentiometer

void setup() {
  // set up the LCD's number of columns and rows:
  lcd.begin(16, 2);
}

void loop() {
  // Displays score for player1.
  lcd.setCursor(0, 0);
  lcd.print("Player1: ");
  lcd.setCursor(9, 0);
  lcd.print(analogRead(A0));
  // Displays score for player2.
  lcd.setCursor(0, 1);
  lcd.print("Player2: ");
  lcd.setCursor(9, 1);
  lcd.print(analogRead(A1));
```

## Part D. Timer 

#### a. hihi
hello

#### b. hi
@_@

