# Rabljeni avtomobili

## Namen projekta
Spletna aplikacija za analizo trga rabljenih avtomobilov, ki bo uporabnikom pomagala pri nakupu avtomobila.

## Funkcionalnosti
* **Statistična analiza** Uporabnik izbere vse znamke, ali posamezno in nato eno od treh analiz:
  - zaloga
  - prodani avtomobili
  - razmerje goriv
* **Napovedovanje cene** Uporabnik vnese lastnosti vozila, program pa napove ceno
* **N podcenjenih vozil** Uporabnik spet izbere znamko, cenovni razpon in število željenih zadetkov (N). Program vrne vozila, ki še niso prodana glede na merilo podcenjenosti.
* *Merilo podcenjenosti*: (napovedana cena - oglaševana cena)

## Opis podatkovne baze
Vir so podatki o rabljenih avtomobilih avtohiše Špan (datoteke tipa JSON)

### Predvideni entitetni tipi in povezave
* **Znamka** (`1 : N` z **Model**) – znamke avtomobilov.
* **Model** (`1 : N` z **Avtomobil**) – modeli posamezne znamke.
* **Gorivo** (`1 : N` z **Avtomobil**) – vrste goriva.
* **Menjalnik** (`1 : N` z **Avtomobil**) – vrste menjalnikov.
* **Avtomobil** – podatki o posameznem oglasu (ID, naziv, povezava do oglasa, letnik, prevoženi kilometri, oglaševana cena, cena ob financiranju, prostornina motorja, moč motorja v kW ter status prodaje).

