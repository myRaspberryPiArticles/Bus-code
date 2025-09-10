#include <DFRobotDFPlayerMini.h>
#include <Adafruit_BusIO_Register.h>
#include <Adafruit_I2CDevice.h>
#include <Adafruit_I2CRegister.h>
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#include <Servo.h>


#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define OLED_RESET   -1


Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);


Servo littledoor;
Servo bigdoor;
int pos = 0;


bool ledOn = false;
bool fDoorOpen = false;
bool bDoorOpen = false;
bool nextstopsthing = false;
bool littledoornoise = false;
bool bigdoornoise = false;
int scrollX = SCREEN_WIDTH;
int lastServoPos = 180;
int lastBIGServoPos = 50;

int lastButton13State = HIGH;
int lastButton9State = HIGH;
int lastButton10State = HIGH;
int lastButton11State = HIGH;

// Buzzer and LED pins
const int BUZZER_PIN = 8;
const int LED_PIN = 7;
const int LED_PIN2 = 4;
const int SERVO_PIN = 5;
const int SERVOBIG_PIN = 3;

// Button pins
const int BUTTON_13 = 13;  // LED toggle
const int BUTTON_12 = 12;  // Buzzer
const int BUTTON_11 = 11;  // Servo control
const int BUTTON_9 = 9;    // Next stop
const int BUTTON_10 = 10;  // Servo control

// Fixed: Use C-style strings in PROGMEM to save RAM
const char stop0[] PROGMEM = "Higashiyama Sanjo";
const char stop1[] PROGMEM = "Chionin-mae";
const char stop2[] PROGMEM = "Gion";
const char stop3[] PROGMEM = "Shijo Keihan-mae";
const char stop4[] PROGMEM = "Shijo Kawaramachi";
const char stop6[] PROGMEM = "Shijo Karasuma";
const char stop7[] PROGMEM = "Shijo Nishinotoin";
const char stop8[] PROGMEM = "Shijo Horikawa";
const char stop9[] PROGMEM = "Horikawa Takoyakushi";
const char stop10[] PROGMEM = "Horikawa Sanjo";
const char stop11[] PROGMEM = "Horikawa Oike";
const char stop12[] PROGMEM = "Nijojo-mae";
const char stop13[] PROGMEM = "Horikawa Marutamachi";
const char stop14[] PROGMEM = "Horikawa Shimodachiuri";
const char stop15[] PROGMEM = "Horikawa Shimochojamachi";
const char stop16[] PROGMEM = "Horikawa Nakadachiuri";
const char stop17[] PROGMEM = "Ichijo Modoribashi";
const char stop18[] PROGMEM = "Horikawa Imadegawa";
const char stop19[] PROGMEM = "Horikawa Kamidachiuri";
const char stop21[] PROGMEM = "Tenjin Koen-mae";
const char stop22[] PROGMEM = "Horikawa Kuramaguchi";
const char stop23[] PROGMEM = "Kitaoji Horikawa";
const char stop24[] PROGMEM = "Daitokuji-mae";
const char stop25[] PROGMEM = "Kenkun Jinja-mae";
const char stop26[] PROGMEM = "Funaokayama";
const char stop27[] PROGMEM = "Senbon Kitaoji";
const char stop28[] PROGMEM = "Kinkakuji-michi";
const char stop29[] PROGMEM = "Waratenjin-mae";
const char stop30[] PROGMEM = "Sakuragicho";


// Pointer array to all stops
PGM_P const stopsItems[] PROGMEM = {
stop0, stop1, stop2, stop3, stop4, stop6, stop7, stop8, stop9,
stop10, stop11, stop12, stop13, stop14, stop15, stop16, stop17, stop18, stop19,
stop21, stop22, stop23, stop24, stop25, stop26, stop27, stop28, stop29, stop30
};


int stopsIndex = 0;
const int NUM_STOPS = sizeof(stopsItems) / sizeof(stopsItems[0]);


// Precomputed message buffer (no dynamic allocation)
char currentMessage[50];
int currentMessageWidth = 0;


DFRobotDFPlayerMini MP3player;


// Calculate text width without dynamic memory
int getTextWidth(const char* text, uint8_t textSize) {
const int charWidth = 6 * textSize;
return strlen(text) * charWidth;
}


void setup() {
Serial.begin(9600);
 delay(400);

MP3player.begin(Serial);
  delay(400);

MP3player.volume(30);

pinMode(BUTTON_13, INPUT_PULLUP);
pinMode(BUTTON_12, INPUT_PULLUP);
pinMode(BUTTON_11, INPUT_PULLUP);
pinMode(BUTTON_10, INPUT_PULLUP);
pinMode(BUTTON_9, INPUT_PULLUP);
pinMode(BUZZER_PIN, OUTPUT);
pinMode(LED_PIN, OUTPUT);
pinMode(LED_PIN2, OUTPUT);
pinMode(SERVOBIG_PIN, OUTPUT);
pinMode(SERVO_PIN, OUTPUT);
// Initial LED state
digitalWrite(LED_PIN, LOW);
digitalWrite(LED_PIN2, LOW);

// Attach servo
littledoor.attach(SERVO_PIN);
littledoor.write(180); // Start closed
lastServoPos = 180;

bigdoor.attach(SERVOBIG_PIN);
bigdoor.write(50); // Start closed
lastBIGServoPos = 50;
  
delay(500);
// Initialize display
// Serial.println("Display about to begin");
if (display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
 // Serial.println("Display begun");
} else {
 // Serial.println("Display beginmasen deshita");
}


// Initial splash screen
display.clearDisplay();
display.setTextColor(WHITE);
 display.setTextSize(1);
display.setCursor(0, 0);
display.println("Bus from:");
display.println("Sanjo Keihan");
display.println("to Sakuragicho");


// Serial.println("Mark 1");


display.setTextSize(3);
display.setCursor(92, 3);
display.println("12");
display.drawLine(88, 0, 88, 30, WHITE);


display.drawLine(0, 30, 128, 30, WHITE);
display.display();


// Serial.println("Sleepy time...");
delay(2000); // Show splash for 2 seconds
// Serial.println("Good morning");
 // Initialize first stop message
char stopName[30];
strcpy_P(stopName, (char*)pgm_read_word(&(stopsItems[stopsIndex])));
snprintf(currentMessage, sizeof(currentMessage), "The next stop is: %s", stopName);
currentMessageWidth = getTextWidth(currentMessage, 3);


delay(300);
// Serial.println("setup done");
}

void loop() {

int currentButton13State = digitalRead(BUTTON_13);
int currentButton12State = digitalRead(BUTTON_12);
int currentButton11State = digitalRead(BUTTON_11);
int currentButton9State = digitalRead(BUTTON_9);
int currentButton10State = digitalRead(BUTTON_10);

if (digitalRead(13) == LOW) {
  if (ledOn == true) {
    digitalWrite(LED_PIN, HIGH);
    digitalWrite(LED_PIN2, HIGH);
    (ledOn = false);
  } else {
    digitalWrite(LED_PIN, LOW);
    digitalWrite(LED_PIN2, LOW);
    (ledOn = true);
  }
  delay(100);
 }

if (digitalRead(12) == LOW) {
  tone(BUZZER_PIN, 292, 100);
 }

// ================== Little Door (Switch on pin 11) ==================
if (currentButton11State != lastButton11State) {   // only run on state change
  if (currentButton11State == LOW) {  // switch ON → open
    littledoor.write(130);
    MP3player.play(33);  // opening sound
  } else {                          // switch OFF → close
    littledoor.write(180);
    MP3player.play(32);  // closing sound
  }
  delay(100); // debounce
}
lastButton11State = currentButton11State;


// ================== Big Door (Switch on pin 10) ==================
if (currentButton10State != lastButton10State) {   // only run on state change
  if (currentButton10State == LOW) {  // switch ON → open
    bigdoor.write(150);
    MP3player.play(33);  // opening sound
  } else {                          // switch OFF → close
    bigdoor.write(50);
    MP3player.play(32);  // closing sound
  }
  delay(100); // debounce
}
lastButton10State = currentButton10State;


if (currentButton9State == LOW && lastButton9State == HIGH) {
  stopsIndex = (stopsIndex + 1) % NUM_STOPS;
  // Serial.println("Stoppy");
   // Update message with new stop
  char stopName[30];
  strcpy_P(stopName, (char*)pgm_read_word(&(stopsItems[stopsIndex])));
  snprintf(currentMessage, sizeof(currentMessage), "The next stop is: %s", stopName);
  currentMessageWidth = getTextWidth(currentMessage, 3);
  scrollX = SCREEN_WIDTH; // Reset scroll position
 
  MP3player.play(1);
  delay(1200);
  MP3player.play(stopsIndex + 2);
  delay(2000);
  MP3player.play(stopsIndex + 2);
  delay(2000);
  MP3player.play(30);
  delay(300);


  delay(50); // Debounce
}
lastButton9State = currentButton9State;


// Scrolling text: "The next stop is: [stop]"
display.fillRect(0, 32, SCREEN_WIDTH, 32, BLACK); // Clear scroll area
display.setCursor(scrollX, 40);
display.setTextSize(3);
display.print(currentMessage);


display.display();


scrollX -= 7; // Smooth scroll speed
if (scrollX < -currentMessageWidth) {
  scrollX = SCREEN_WIDTH;
}


delay(50); // Frame rate control
 }


