# Mjerenje udaljenosti i upravljanje LED diodom

U sklopu laboratorijske vježbe koristi se ultrazvučni senzor **HC-SR04** za mjerenje udaljenosti. Prekid tajmera aktivira funkciju za pokretanje mjerenja svakih 1 sekundu. Na temelju izmjerene udaljenosti, sustav uključuje ili isključuje LED diodu.

## Princip rada HC-SR04

HC-SR04 koristi dvije glavne linije:
- **TRIG (trigger)** – pokreće ultrazvučni impuls
- **ECHO** – prima odraz impulsa i šalje trajanje signala

Vrijeme trajanja ECHO signala proporcionalno je udaljenosti objekta. Funkcija `pulseIn()` mjeri to trajanje u mikrosekundama.

## Kôd za mjerenje udaljenosti

```cpp
long duration;
float distance;

digitalWrite(TRIG_PIN, LOW);
delayMicroseconds(2);
digitalWrite(TRIG_PIN, HIGH);
delayMicroseconds(10);
digitalWrite(TRIG_PIN, LOW);

duration = pulseIn(ECHO_PIN, HIGH);
distance = duration * 0.034 / 2;
```

## Uvjet za uključivanje LED diode

Ako je udaljenost manja od 30 cm, LED se uključuje:

```cpp
if (distance < 30.0) {
  digitalWrite(LED_PIN, HIGH);
} else {
  digitalWrite(LED_PIN, LOW);
}
```

## Integracija s timerom

Mjerenje se aktivira unutar glavne petlje kada `timerFired` zastavica postane `true`. ISR funkcija ne izvodi izravno mjerenje kako bi se izbjeglo blokirajuće ponašanje u prekidnoj rutini.

## Sažetak

- Senzor HC-SR04 mjeri udaljenost svakih 1 sekundu
- LED se pali ako je prepreka bliža od 30 cm
- Obrađuje se unutar `loop()` funkcije radi očuvanja odziva na druge prekide
- Prekid tajmera pokreće događaj mjerenja bez korištenja `delay()` funkcije
