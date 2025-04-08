# Opis prekidnih rutina (ISR)

U sustavu su implementirane četiri prekidne rutine (ISR – *Interrupt Service Routine*): tri za tipkala različitih prioriteta i jedna za vremenski prekid putem `Ticker` biblioteke. Svaka od njih odgovorna je za bilježenje događaja pomoću zastavica (*flags*), koje se potom obrađuju u glavnoj petlji programa.

## Prekidi od tipkala

Prekidi za sva tri tipkala definirani su pomoću `attachInterrupt()` funkcije. Svako tipkalo ima vlastitu ISR funkciju i pridruženu zastavicu:

| Tipkalo | GPIO Pin | ISR funkcija                   | Zastavica           | Prioritet (logički) |
|--------|-----------|--------------------------------|----------------------|----------------------|
| BTN1   | GPIO18    | `onHighPriorityInterrupt()`    | `btnHighPressed`     | Visok               |
| BTN2   | GPIO19    | `onMidPriorityInterrupt()`     | `btnMidPressed`      | Srednji             |
| BTN3   | GPIO21    | `onLowPriorityInterrupt()`     | `btnLowPressed`      | Nizak               |

ISR funkcije su označene direktivom `IRAM_ATTR`, što omogućuje njihovo izvođenje iz interne RAM memorije ESP32 mikrokontrolera za maksimalnu brzinu.

### Primjer ISR funkcije

```cpp
void IRAM_ATTR onHighPriorityInterrupt() {
  btnHighPressed = true;
}
```

> **Napomena:** ISR rutine moraju biti kratke i ne smiju sadržavati blokirajuće pozive (npr. `delay()`, `Serial.print()`), čime se osigurava stabilan rad sustava i neometano izvršavanje ostalih prekida.

## Prekid tajmera (Ticker)

Za generiranje periodičkog događaja svakih 1 sekundu koristi se `Ticker` biblioteka, koja omogućuje registraciju funkcije koja će se automatski pozivati bez korištenja `delay()` funkcije.

### Definicija i aktivacija

```cpp
Ticker timer;

void IRAM_ATTR onTimerTick() {
  timerFired = true;
}

void setup() {
  timer.attach(1.0, onTimerTick); // prekid svake 1 sekunde
}
```

U ovom slučaju, timer postavlja zastavicu `timerFired`, koja se kasnije obrađuje u glavnoj petlji (`loop()`), gdje se obavlja mjerenje udaljenosti putem HC-SR04 senzora.

## Glavna petlja (`loop()`) i softverska obrada prioriteta

Budući da ESP32 ne omogućuje hardversko postavljanje prioriteta GPIO prekida putem `attachInterrupt()`, prioritete definiramo **softverski** u `loop()` funkciji:

```cpp
void loop() {
  if (btnHighPressed) {
    // obrada visokog prioriteta
    btnHighPressed = false;
  }
  else if (btnMidPressed) {
    // obrada srednjeg prioriteta
    btnMidPressed = false;
  }
  else if (btnLowPressed) {
    // obrada niskog prioriteta
    btnLowPressed = false;
  }

  if (timerFired) {
    // pokreni mjerenje udaljenosti
    timerFired = false;
  }
}
```

Na ovaj način se osigurava da sustav reagira prvo na najvažnije događaje, a potom na ostale, čime se simulira sustav prekida s hijerarhijskim prioritetima.

---

Ovaj pristup omogućuje efikasno upravljanje višestrukim događajima i osigurava da sustav radi pouzdano čak i u situacijama kada se prekidi javljaju vrlo brzo jedan za drugim.
