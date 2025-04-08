# Uvod u prekide i njihov značaj u ovom labosu

U ovom laboratorijskom zadatku, prekidi (eng. *interrupts*) predstavljaju ključan mehanizam koji omogućuje mikrokontroleru ESP32 da reagira na vanjske i interne događaje odmah kad se dogode, bez potrebe za stalnim provjeravanjem ("pollanjem") stanja ulaza unutar glavne petlje programa.

## Prekidi od tipkala

Tipkala povezana na GPIO pinove (GPIO18, GPIO19 i GPIO21) generiraju vanjske prekide koji se koriste za detekciju korisničkih ulaza. Svakom pritisku tipkala pridružen je prekid koji postavlja odgovarajuću zastavicu (`btnHighPressed`, `btnMidPressed`, `btnLowPressed`). U glavnoj petlji (`loop()`), te se zastavice obrađuju redoslijedom prioriteta, čime se osigurava da najvažniji ulaz (visoki prioritet) bude obrađen prvi.

**Prednosti:**
- Reakcija na događaj u stvarnom vremenu
- Izbjegavanje kašnjenja i propusta događaja
- Efikasnije korištenje procesorskog vremena

## Tajmerski prekid (Ticker)

Tajmer se koristi za periodično generiranje prekida svakih 1 sekundu. Ovaj prekid inicira mjerenje udaljenosti pomoću ultrazvučnog senzora HC-SR04. Unutar ISR funkcije postavlja se zastavica (`timerFired`) koja u `loop()` funkciji pokreće:
- Slanje TRIG signala prema senzoru
- Očitavanje trajanja ECHO signala
- Prikaz izmjerene udaljenosti i upravljanje LED indikatorom

**Prednosti:**
- Precizna periodična aktivacija bez blokiranja koda
- Mogućnost vremenski određenih radnji bez korištenja `delay()` funkcije

## Usporedba s polling pristupom

Polling zahtijeva stalno ispitivanje stanja ulaza, što može uzrokovati:
- Veće opterećenje procesora
- Propuste kratkih signala
- Složenije upravljanje vremenom i redoslijedom događaja

Korištenjem prekida, sustav postaje responzivniji, robusniji i efikasniji. Na taj način ovaj labos demonstrira osnovne prednosti korištenja višestrukih prekida s prioritetima u ugradbenim sustavima.
