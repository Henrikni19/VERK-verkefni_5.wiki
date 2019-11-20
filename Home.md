# Spurningar
5.1
* a = þá slökknar ekki á ljósinu því að arduino inputið er tengt beint í 5V.
* b = svo að hringrásin væri fullkomin.
* c = 
```c int buttonState = 0;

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
* a = ADC breytir analog input i tölu, talan á milli 0 og 1024.
* b = það myndi ekki virka því að digital skynjari tekur bara við já eða nei, á meðan analog gefur tölu á milli einhverju renge-i.

5.3
* a = talan segir frá hversu hratt forritið les upplýsingar, ef maður breytir því, þá breytist les hraðinn.

5.4
* a = map breytir range-inu á tölu.