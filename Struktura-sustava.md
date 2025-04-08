# Struktura sustava

U ovom laboratorijskom zadatku korišten je mikrokontroler **ESP32** i simulacijska okolina **Wokwi** za razvoj i testiranje ugradbenog sustava temeljenog na prekidima. Sustav se sastoji od više hardverskih i softverskih komponenti koje zajedno omogućuju ispravno funkcioniranje prekida, mjerenje udaljenosti, reakciju na tipkala te vizualni prikaz putem LED diode.

## Hardverske komponente

| Komponenta           | Uloga                                                                 |
|----------------------|-----------------------------------------------------------------------|
| ESP32 DevKit v1      | Glavni mikrokontroler, upravlja svim komponentama i prekidima        |
| Tipkala (3x)         | Generiraju vanjske prekide za demonstraciju prioriteta               |
| Ultrazvučni senzor   | HC-SR04 za mjerenje udaljenosti                                       |
| LED dioda            | Vizualni indikator za udaljenost manju od 20 cm                       |
| Logički analizator   | Snima digitalne signale za analizu rada prekida                       |

### GPIO raspored

| Funkcija                    | ESP32 GPIO Pin |
|-----------------------------|----------------|
| Tipkalo visokog prioriteta  | GPIO18         |
| Tipkalo srednjeg prioriteta | GPIO19         |
| Tipkalo niskog prioriteta   | GPIO21         |
| LED dioda                   | GPIO2          |
| HC-SR04 TRIG                | GPIO5          |
| HC-SR04 ECHO                | GPIO4          |

## Softverske komponente

- **Interrupt Service Routines (ISR)** za sva tipkala
- **Ticker (tajmer)** za periodično okidanje svakih 1 sekundu
- **`loop()` funkcija** koja obrađuje sve događaje po prioritetima
- **Zastavice (flags)** koje povezuju ISR-ove i `loop()` funkciju
- **Doxygen komentari** u kodu za automatsku dokumentaciju

## Dijagram povezanosti

U Wokwi simulatoru sve komponente su povezane sljedećim redoslijedom:
- Tipkala na GPIO pinove sa zajedničkim GND
- LED između GPIO2 i GND
- HC-SR04 senzor s TRIG i ECHO pinovima
- Logički analizator povezan na sve relevantne GPIO pinove radi snimanja

## Napomena

Wokwi je korišten za simulaciju kako bi se izbjegle hardverske greške i omogućilo ponovljivo testiranje ISR ponašanja u kontroliranom okruženju. Logički analizator omogućuje uvid u vremenski slijed signala i validaciju ispravnosti implementacije.
