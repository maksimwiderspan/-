# ARDUINO PASSWORD
## НАЗНАЧЕНИЕ
Это кодовый замок, который :
1. показывает количество введёных символов не показывая их.
2. считывает с клавиатуры только цифр, без букв.
3. может очистить все ведёные символы.
4. может проверить пароль и в случае если он правильный открыть замок.
5. выводит в реальном времени состояние замка(открыт или закрыт)
## ВСЕ ИСПОЛЬЗУЕМЫЕ МОДУЛИ
1.сервопривод
2.LCD экран 16X2(I2c)
3.клавиатура 4 X 4
4.большая макетная плата
5.ардуион нано
6. провода
## КОД ПРОЕКТА
```C++
#include <Keypad.h>
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <Servo.h>
const byte ROWS = 4;
const byte COLS = 4;
char keys[ROWS][COLS] = {
  {'1','2','3','A'},
  {'4','5','6','B'},
  {'7','8','9','C'},
  {'*','0','#','D'}
};
byte rowPins[ROWS] = {12, 11, 10, 9};
byte colPins[COLS] = {8, 7, 6, 5};

Keypad keypad = Keypad(
  makeKeymap(keys),
  rowPins,
  colPins,
  ROWS,
  COLS
);

// --- LCD ---
LiquidCrystal_I2C lcd(0x27, 16, 2);

// --- Servo ---
Servo lockServo;

const int servoPin = 3;

const int angleLocked = 90;
const int angleUnlocked = 0;
// --- PIR ---
const int pirPin = 13;
// --- Buzzer ---
const int buzzerPin = 2;
// --- Code ---
String masterCode = "1234";
String inputCode = "";
int dlin = masterCode.length();
String codenum = "";
int codeIndex = 0;
bool isLocked = true;
bool alarmActive = false;
unsigned long lastMotionTime = 0;
const long alarmSoundDuration = 2000;
const long alarmResetDelay = 5000;


int motion = digitalRead(pirPin);


void alarm(){
  alarmActive = true;
  lcd.setCursor(0,1);
  lcd.print("ALRM MOTION");
  lastMotionTime = millis();
  tone(buzzerPin, 1500, alarmSoundDuration);
}

void lock(){
  lcd.init();
  lockServo.write(angleLocked); 
  pinMode(buzzerPin, OUTPUT);
  noTone(buzzerPin);
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("Enter Code:"); 
  lcd.setCursor(0, 1);
  lcd.print("LOCKED");  
  isLocked = true;
  alarmActive = false;
}

void unlock(){
  lcd.init();
  lockServo.write(angleUnlocked); 
  pinMode(buzzerPin, OUTPUT);
  noTone(buzzerPin);
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("Enter Code:"); 
  lcd.setCursor(0, 1);
  lcd.print("UNLOCKED");  
  isLocked = false;
  alarmActive = false;
}

void checkCode(){
  if (inputCode == masterCode){
    //lcd.clear();
    //lcd.setCursor(0, 0);
    //lcd.print("CORRECT");  
    //lockServo.write(angleUnlocked);
    unlock();
  }
  else {
    //lcd.clear();
    //lcd.setCursor(0, 0);
    //lcd.print("Wrong code"); 
    //tone(buzzerPin, 500, 200);
  }
  lock();
  inputCode = "";
  codeIndex = 0;
  codenum = "";

}

void setup() {
  lockServo.attach(servoPin);
  lock();
  lcd.init();
  lcd.backlight();
  pinMode(pirPin, INPUT);
  pinMode(buzzerPin, OUTPUT);
  lcd.setCursor(0,1); 
  lcd.print("LOCKED");
  lcd.setCursor(1,0); 
  lcd.print("Enter code:");

}

void loop() {
  if (isLocked && motion == HIGH && !alarmActive) {
    alarm();
}
if (lastMotionTime > alarmResetDelay){
  alarmActive = false;
  noTone(buzzerPin);
}
  


  char key = keypad.getKey();
  if (codeIndex < dlin) {
    if (key == '0' or key == '1' or key == '2' or key == '3' or key == '4' or key == '5' or key == '6' or key == '7' or key == '8' or key == '9') {
      inputCode = inputCode + key;
      codeIndex = codeIndex + 1;
      lcd.clear();
      lcd.setCursor(0, 0);
      lcd.print("Enter code:");
      lcd.setCursor(11, 0);
      codenum = codenum + "*";
      lcd.print(codenum); 
      lcd.setCursor(0,1); 
      lcd.print("LOCKED");
  }} else if (key ==  '#'){
      checkCode();
  }else if (key == '*'){
      inputCode = "";
      codeIndex = 0;
      codenum = "";
      lcd.clear();
      lcd.setCursor(0, 0);
      lcd.print("Enter code:");
      lcd.setCursor(11, 0);
      lcd.print(codenum);}
      lcd.setCursor(0,1); 
      lcd.print("LOCKED");
  delay(50) ;   
}
```
#ПИНЫ ПОДКЛЮЧЕНИЯ


| **Клавиатура** |**Ардуино** |
| -------------- | ---------- |
| R1 | D12 |
| R2 | D11 |
| R3 | D10 |
| R4 | D9 |
| C1 | D8 |
| C2 | D7 |
| C3 | D6 |
| C4 | D5 |
| **LCD экран** |**Ардуино** |
| GND | GND |
| VCC | 5V |
| SDA | A4 |
| SCL | A5 |
| **Серво привод** |**Ардуино** |
| GND | GND |
| V+ | 5V |
| PMW | D3 |




