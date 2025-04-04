# Prekidi i prioriteti

Projekt koristi sljedeće izvore prekida:

- **Tipkalo 1 (GPIO18)** – Visoki prioritet
- **Tipkalo 2 (GPIO19)** – Srednji prioritet
- **Tipkalo 3 (GPIO21)** – Niski prioritet
- **Timer prekid (svaka 1 sekunda)** – koristi `Ticker` biblioteku

## Obrada u `loop()`

Zastavice postavljene u ISR-u se provjeravaju u glavnoj petlji i obrađuju po prioritetima:
```cpp
if (btnHighPressed) { ... }
else if (btnMidPressed) { ... }
else if (btnLowPressed) { ... }
```
