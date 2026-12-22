# Smart-bus-system
Automatic open and close door ,count the number of passengers by sensor
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

LiquidCrystal_I2C lcd(0x27, 16, 2);

#define IR_SENSOR 2

int count = 0;
int lastState = HIGH;

const int MAX_LIMIT = 40;

void setup()
{
  pinMode(IR_SENSOR, INPUT);

  lcd.init();
  lcd.backlight();

  lcd.setCursor(0, 0);
  lcd.print("Bus Monitoring");
  delay(2000);
  lcd.clear();
}

void loop()
{
  int currentState = digitalRead(IR_SENSOR);

  // Detect a person entering
  if (currentState == LOW && lastState == HIGH)
  {
    count++;
    delay(300);
  }

  lastState = currentState;

  lcd.clear();

  lcd.setCursor(0, 0);
  lcd.print("Passengers: ");
  lcd.print(count);

  lcd.setCursor(0, 1);

  if (count > MAX_LIMIT)
  {
    lcd.print("Overcrowded!");
  }
  else
  {
    lcd.print("Bus Normal");
  }

  delay(500);
}