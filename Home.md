# Welcome to the MTEC2280 wiki!    

   **Sample Project 1:**
_Digital Input/Output using Buttons and LEDs_
![](file://localhost/Users/v314student/Downloads/IMAG3133.jpg)
code:
    `// constants won't change. They're used here to set pin numbers:`
    `const int buttonBlack = 2;     // the number of the pushbutton pin`
    `const int buttonWhite = 4;`
    `const int ledSilver =  8;      // the number of the LED pin`
    `const int ledGold =  11;`
    `// variables will change:`
    `int BbuttonState = 0;         // variable for reading the pushbutton status`
    `int WbuttonState = 0;`
    `void setup() {`
      `// initialize the LED pin as an output:`
     `pinMode(ledSilver, OUTPUT);`
     `pinMode(ledGold, OUTPUT);      `
      `// initialize the pushbutton pin as an input:`
     `pinMode(buttonBlack, INPUT);`
     `pinMode(buttonWhite, INPUT);     `
    `}`
    `void loop(){`
      `// read the state of the pushbutton value:`
     `BbuttonState = digitalRead(buttonBlack);`
     `WbuttonState = digitalRead(buttonWhite);`
      `// check if the pushbutton is pressed.`
      `// if it is, the buttonState is HIGH:  `
    `//Black button and Gold Led`
      `if (BbuttonState == HIGH) {     `
        `// turn LED on:    `
      `digitalWrite(ledGold, HIGH);  `
      `} `
      `else {`
        `// turn LED off:`
      `digitalWrite(ledGold, LOW); `
      `}`
    `//White button and Silver Led`
      `if (WbuttonState == HIGH) {     `
        `// turn LED on:    `
       `digitalWrite(ledSilver, HIGH);  `
      `} `
      `else {`
        `// turn LED off:`
       `digitalWrite(ledSilver, LOW); `
      `}`
      `//LED Strobing Effect`
      `if (BbuttonState == HIGH && WbuttonState == HIGH) {`
        `digitalWrite(ledGold, HIGH);`
        `digitalWrite(ledSilver, LOW);`
          `delay (800);`
        `digitalWrite(ledGold, LOW);`
        `digitalWrite(ledSilver, HIGH);`
          `delay (650);`
        `digitalWrite(ledGold, HIGH);`
        `digitalWrite(ledSilver, LOW);`
          `delay (500);`
        `digitalWrite(ledGold, LOW);`
        `digitalWrite(ledSilver, HIGH);`
          `delay (350);`
        `digitalWrite(ledGold, HIGH);`
        `digitalWrite(ledSilver, LOW);`
          `delay (200);`
        `digitalWrite(ledGold, LOW);`
        `digitalWrite(ledSilver, HIGH);`
          `delay (100);`
        `digitalWrite(ledGold, HIGH);`
        `digitalWrite(ledSilver, LOW);`
          `delay (50);`
        `digitalWrite(ledGold, LOW);`
        `digitalWrite(ledSilver, HIGH);`
          `delay (50);`
        `digitalWrite(ledGold, HIGH);`
        `digitalWrite(ledSilver, LOW);`
          `delay (50);`
        `digitalWrite(ledGold, LOW);`
        `digitalWrite(ledSilver, HIGH);`
          `delay (50);`
        `digitalWrite(ledGold, HIGH);`
        `digitalWrite(ledSilver, LOW);`
          `delay (100);`
        `digitalWrite(ledGold, LOW);`
        `digitalWrite(ledSilver, HIGH);`
          `delay (200);`
        `digitalWrite(ledGold, HIGH);`
        `digitalWrite(ledSilver, LOW);`
          `delay (350);`
        `digitalWrite(ledGold, LOW);`
        `digitalWrite(ledSilver, HIGH);`
          `delay (500);`
        `digitalWrite(ledGold, HIGH);`
        `digitalWrite(ledSilver, LOW);`
          `delay (650);`
        `digitalWrite(ledGold, LOW);`
        `digitalWrite(ledSilver, HIGH);`
          `delay (800);`
      `}`
    `}`