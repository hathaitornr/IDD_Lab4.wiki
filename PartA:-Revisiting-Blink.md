## 1. Blinking LEDs with Arduino

<img src="https://github.com/hathaitornr/IDD_Lab4/blob/master/pics/Blinking_LED2.jpg" width="300" height="225"><img src="https://github.com/hathaitornr/IDD_Lab4/blob/master/pics/Blinking_LED.jpg" width="300" height="225">

**Code**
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
Then we would need to change ```LED_BUILTIN``` to ```ledPin``` so it uses ```ledPin``` as an output

#### b. What line(s) of code do you need to change to change the rate of blinking?
We need to change time inside ``` delay(time);``` to change the rate of blinking.

#### c. What circuit element would you want to add to protect the board and external LED?
Resistor

## 2. Digitally toggle LEDs on and off using the Arduino

<img src="https://github.com/hathaitornr/IDD_Lab4/blob/master/pics/Toggle_LED.jpg" width="300" height="225">

Click for [VIDEO](https://drive.google.com/file/d/1pkqXyc76iWXLGg6Cp2WvoNasjYs48WfI/view?usp=sharing)

**Code**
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

<img src="https://github.com/hathaitornr/IDD_Lab4/blob/master/pics/Fading_LED.jpg" width="300" height="225">

Click for [VIDEO](https://drive.google.com/file/d/1Q4IFuYSnMvRgbhn4IcO6-IXZPnPb1Qqp/view?usp=sharing)

**Code**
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
Change the ```fadeValue += 1``` to a non-linear function (exponential)
