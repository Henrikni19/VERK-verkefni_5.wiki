# Spurningar
5.1
* a = þá slökknar ekki á ljósinu því að arduino inputið er tengt beint í 5V.
* b = svo að hringrásin væri fullkomin.
* c = ```c int buttonState = 0;

void setup()
{
  pinMode(2, INPUT);
  pinMode(13, OUTPUT);
}

void loop()
{
  // read the state of the pushbutton
  buttonState = digitalRead(2);
  // check if pushbutton is pressed. if it is, the
  // button state is HIGH
  if (buttonState == HIGH) {
    digitalWrite(13, LOW);
  } else {
    digitalWrite(13, HIGH);
  }
  delay(10); // Delay a little bit to improve simulation performance
}
```

5.2
* a =
* b =

5.3
*a =

5.4
*a =