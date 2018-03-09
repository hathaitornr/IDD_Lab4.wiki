## Christmas Timer 🎄 🎁 
### A loop countdown timer that will flash LEDs and play a short Christmas melody when the time is up.

<img src="https://github.com/hathaitornr/IDD_Lab4/blob/master/pics/Timer.jpg" width="300" height="225"> 

Click for [VIDEO](https://drive.google.com/file/d/1ot2_CQJq7YsGDe8c_kefHeiudbyzMqj7/view?usp=sharing)
🎅 ☃️ 
#### Code

```

// include the library code:
#include <LiquidCrystal.h>
#include "pitches.h"

// notes in the melody:
int melody[] = {
  NOTE_D3, NOTE_B3, NOTE_A3, NOTE_G3, NOTE_D3,
  NOTE_D3, NOTE_D3, NOTE_D3, NOTE_B3, NOTE_A3, NOTE_G3, NOTE_E3, 0,
  NOTE_E3, NOTE_C4, NOTE_B3, NOTE_A3, NOTE_FS3, 0,
  NOTE_D4, NOTE_D4, NOTE_C4, NOTE_A3, NOTE_B3
};
// note durations: 4 = quarter note, 8 = eighth note, etc.:
int noteDurations[] = {
  4, 4, 4, 4, 2.5, 8, 8, 4, 4, 4, 4, 2.5, 2, 4, 4, 4, 4, 2.5, 2, 4, 4, 4, 4, 1
};

// initialize the library by associating any needed LCD interface pin
// with the arduino pin number it is connected to
const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

// LEDs
int ledPin1 = A0;    // LED1
int ledPin2 = A1;    // LED2
int ledPin3 = A4;    // LED3
int ledPin4 = A5;    // LED4

int timer = 10; // initialize timer in seconds

void setup() {
  // set up the LCD's number of columns and rows:
  lcd.begin(16, 2);
  Serial.begin(9600);
  
  pinMode(ledPin1, OUTPUT);
  pinMode(ledPin2, OUTPUT);
  pinMode(ledPin3, OUTPUT);
  pinMode(ledPin4, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  // timer countdown
  for (int i=timer; i >= 0; i--){
     delay(1000);
     if (i <= 9){
      lcd.clear();
      lcd.setCursor(0, 0);
      lcd.print("Counting Down :D");
      lcd.setCursor(0, 1);
      lcd.print(i);
     }
     else{
      lcd.setCursor(0, 0);
      lcd.print("Counting Down :D");
      lcd.setCursor(0, 1);
      lcd.print(i);
     }
      // flashing LEDS when timer ends
      if (i == 0){
        for (int i=0; i<24; i++){
          digitalWrite(ledPin1, HIGH);
          delay(10);
          digitalWrite(ledPin1, LOW);
          digitalWrite(ledPin3, HIGH);
          delay(10);
          digitalWrite(ledPin3, LOW);
          digitalWrite(ledPin2, HIGH);
          delay(10);
          digitalWrite(ledPin2, LOW);
          digitalWrite(ledPin4, HIGH);
          delay(10);
          digitalWrite(ledPin4, LOW);
          Serial.print("Timer " + String(i));
          
          // to calculate the note duration, take one second divided by the note type.
          //e.g. quarter note = 1000 / 4, eighth note = 1000/8, etc.
          int noteDuration = 1000 / noteDurations[i];
          tone(8, melody[i], noteDuration);
      
          // to distinguish the notes, set a minimum time between them.
          // the note's duration + 30% seems to work well:
          int pauseBetweenNotes = noteDuration * 1.30;
          delay(pauseBetweenNotes);
          // stop the tone playing:
          noTone(8);
          
        }
        
      }  
   }
}

```

#### a. How would you change the code to make the song play twice as fast?
We would have to change
```
int noteDurations[] = {
  4, 8, 8, 4, 4, 4, 4, 4
};
```
to
```
int noteDurations[] = {
  8, 16, 16, 8, 8, 8, 8, 8
};
```
#### b. What song is playing?
John Williams's Star Wars Theme Song 👾 😄 👽 

[Our Video](https://drive.google.com/file/d/1bfqoPtMA3vcBTQe702uS2bi1pnDRoHub/view?usp=sharing)

[YouTube - Original](https://youtu.be/EjMNNpIksaI)