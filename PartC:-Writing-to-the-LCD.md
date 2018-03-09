### Display Hello World on LCD
<img src="https://github.com/hathaitornr/IDD_Lab4/blob/master/pics/Hello_World.JPG" width="300" height="225"> 

**Code** 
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
Change ```lcd.print("hello, world!");``` to ```lcd.print("Mew!");``` or ```lcd.print("Daren!");```

<img src="https://github.com/hathaitornr/IDD_Lab4/blob/master/pics/Hello_Name.JPG" width="300" height="225"> 

Click for [VIDEO](https://drive.google.com/file/d/1Gamuzwr5OrnyCHrBA2WICjz_MpKi4wM1/view?usp=sharing) 

### Lowly Multimeter
#### d. Include a copy of your Lowly Multimeter code in your lab write-up.

<img src="https://github.com/hathaitornr/IDD_Lab4/blob/master/pics/Lowly_Multimeter.jpg" width="300" height="225"> 

Click for [VIDEO](https://drive.google.com/file/d/1lwU8GTow860JEkHciKc3KdQBY8d6-i3e/view?usp=sharing) 

**Code**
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

### FSR Thumb Wrestling
#### e. Include a copy of your FSR thumb wrestling code in your lab write-up.

<img src="https://github.com/hathaitornr/IDD_Lab4/blob/master/pics/Thumb_Wrestling.jpg" width="300" height="225"> 

Click for [VIDEO](https://drive.google.com/file/d/1P3d4V-y7AAFqzmqx0BmOc0M2Ka9-cvf2/view?usp=sharing) 

**Code**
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
}
```



