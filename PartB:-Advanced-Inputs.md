## 1. Potentiometer

<img src="https://github.com/hathaitornr/IDD_Lab4/blob/master/pics/Potentiometer.jpg" width="300" height="225"> 

Click for [VIDEO](https://drive.google.com/file/d/1GUJDwACIYC_M_Aci50mH1wJ2YNWj34WK/view?usp=sharing)

**Code** 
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

<img src="https://github.com/hathaitornr/IDD_Lab4/blob/master/pics/Force_Sensitive_Sensor.jpg" width="300" height="225"> 

Click for [VIDEO](https://drive.google.com/file/d/1buVcjIxKVds6TN8jefbg1Bv79Q8JmXw6/view?usp=sharing) 

**Code** 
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
The values given by the FSR range from 0 to 1023 (not pressing gives a value of 0 and pressing it as hard as possible gives a rough value of 1023). Then, these values must be mapped to the LED values, which range from 0 to 255. This can be done by dividing the sensor value by 4, i.e. ```sensorValue / 4```.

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