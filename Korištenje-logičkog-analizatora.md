# Korištenje logičkog analizatora

U projektu je korišten logički analizator iz Wokwi biblioteke za bilježenje događaja vezanih uz prekide i reakcije sustava. Povezan je s ključnim GPIO pinovima radi praćenja stanja signala u stvarnom vremenu.

## Povezivanje

| Kanal | Funkcija         | ESP32 GPIO |
|--------|------------------|-------------|
| D0     | BTN1 (visoki)    | GPIO18      |
| D1     | BTN2 (srednji)   | GPIO19      |
| D2     | BTN3 (niski)     | GPIO21      |
| D3     | LED              | GPIO2       |
| D4     | HC-SR04 TRIG     | GPIO5       |
| D5     | HC-SR04 ECHO     | GPIO4       |

## Analiza događaja iz logičkog analizatora

Na temelju `.vcd` datoteke zabilježene tijekom rada sustava, izvedeni su sljedeći zaključci:

- **Prekidi tipkala**:
  - BTN1 (visokog prioriteta) generira najviše i najbrže promjene u odnosu na ostale tipke.
  - BTN2 i BTN3 bilježe se s nižom frekvencijom i u skladu s očekivanim redoslijedom softverske obrade prioriteta.
  - Svi događaji su serijski obrađeni bez istovremenih aktivacija.

- **LED dioda (GPIO2)**:
  - Aktivacija LED diode je sinkronizirana s mjerenjima udaljenosti. Uvijek se uključuje nakon što ECHO signal označi detekciju objekta unutar definiranog praga udaljenosti.
  - Vrijeme uključivanja i trajanja LED signala korelira s rezultatima mjerenja.

- **Ultrazvučni senzor (TRIG i ECHO)**:
  - TRIG pin generira periodički impuls svakih 1 sekundu.
  - ECHO pin bilježi različite trajnosti signala ovisno o simuliranoj udaljenosti objekta, potvrđujući da je mjerenje funkcionalno.

## Zaključak

- Hijerarhija prioriteta prekida je ispravno implementirana i dokazana analizom redoslijeda događaja.
- Sustav precizno reagira na ulazne signale bez konflikata.
- Logički analizator je uspješno korišten za verifikaciju funkcionalnosti u vremenskoj domeni.
