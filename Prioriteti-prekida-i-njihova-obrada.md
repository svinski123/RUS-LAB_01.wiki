# Prioriteti prekida i njihova obrada

Jedan od ključnih ciljeva laboratorijskog zadatka je demonstracija upravljanja višestrukim prekidima uz poštivanje njihovih prioriteta. ESP32 platforma ne podržava izravno postavljanje prioriteta za GPIO prekide putem `attachInterrupt()`, stoga se prioriteti implementiraju softverski.

## Softverska simulacija prioriteta

Za obradu različitih prekida koristi se jednostavan mehanizam s tri zastavice (`btnHighPressed`, `btnMidPressed`, `btnLowPressed`) koje ISR funkcije postavljaju, a zatim se provjeravaju u glavnoj petlji `loop()`. Redoslijed provjere određuje prioritet:

```cpp
void loop() {
  if (btnHighPressed) {
    // Visoki prioritet
    btnHighPressed = false;
    // obrada tipkala
  }
  else if (btnMidPressed) {
    // Srednji prioritet
    btnMidPressed = false;
    // obrada tipkala
  }
  else if (btnLowPressed) {
    // Niski prioritet
    btnLowPressed = false;
    // obrada tipkala
  }

  if (timerFired) {
    // Periodički zadatak
    timerFired = false;
    // mjerenje udaljenosti
  }
}
```

## Obrazloženje izbora pristupa

ESP32 dozvoljava višestruke ISR funkcije, no **prioritet prekida** se ne može izravno postaviti pomoću `attachInterrupt()`. Umjesto toga koristi se logika u `loop()` koja provjerava zastavice po unaprijed određenom redoslijedu.

**Prednosti ovog pristupa:**
- Jednostavna implementacija
- Laka kontrola prioriteta izmjenom redoslijeda uvjeta
- Pogodno za edukacijske i prototipske svrhe

**Ograničenja:**
- Nije pogodna za izuzetno brze ili vremenski kritične događaje
- Višestruki prekidi u vrlo kratkom intervalu mogu uzrokovati "gubitak" niskoprioritetnih događaja ako se ne obrade na vrijeme

## Logički analizator – potvrda redoslijeda prekida

U sustav je integriran i **logički analizator** (Wokwi komponenta) koji snima promjene stanja GPIO pinova povezanih s tipkalima i LED diodom. Analiza dobivenog `.vcd` zapisa pokazuje:
- Događaji visokog prioriteta se uvijek obrađuju prvi
- Niski prioriteti se ne obrađuju dok viši nisu riješeni
- Ne dolazi do preklapanja ili konfliktne obrade ISR-ova

Ovim pristupom potvrđena je funkcionalna hijerarhija prioriteta u sustavu i osigurano deterministično ponašanje prekidne logike.
