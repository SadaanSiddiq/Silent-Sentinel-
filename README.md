# Silent-Sentinel-
This project detects motion in the surroundings using a PIR sensor. When movement is detected, it activates a buzzer and displays a warning message on an LCD screen, providing a simple yet effective alert mechanism.
Code:
#include <Wire.h>

#include <LiquidCrystal_I2C.h>



LiquidCrystal_I2C LCD(0x27, 16, 2);

int sensorM = A0;
int buzz = 9;
int led = 8;

void setup()
{
  pinMode(buzz, OUTPUT);
  pinMode(sensorM, INPUT);
  pinMode(led,OUTPUT);
  
  LCD.begin();
  LCD.backlight();
  LCD.setCursor(0,0);
  LCD.print("Power ON");
  delay(1000);
}

void loop()
{
  delay(30);
  int motion = digitalRead(sensorM);
  LCD.clear();
   LCD.setCursor(0,0);
  if(motion ==1){
  digitalWrite(buzz, HIGH);
  digitalWrite(led, HIGH);
   LCD.print("Motion Detected");
    
  }else{
    digitalWrite(buzz, LOW);
    digitalWrite(led, LOW);
    LCD.print("Clear");
  }
}
Circuit Diagram:![Uploading image.png…]()
