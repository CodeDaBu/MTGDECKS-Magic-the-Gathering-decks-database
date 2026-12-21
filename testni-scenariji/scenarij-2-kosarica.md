# Testni scenarij 2: Pregled košarice in izpolnjevanje podatkov za dostavo

| Polje | Vrednost |
|:------|:---------|
| **ID testa** | TS-02 |
| **Avtor** | Erik Ščernjavič Zadravec (@er1-k) |
| **Funkcionalnost** | Košarica, podatki za dostavo, način plačila |
| **Datum** | 21. 12. 2026 |

## Namen

Preverjamo, ali uporabnik v košarici vidi izbrane decke in pravilen skupni znesek, ali lahko izpolni podatke za dostavo in izbere način plačila ter ali se lahko vrne na nakupovanje.

## Predpogoji

- Računalnik z internetno povezavo in sodobnim brskalnikom (Chrome, Firefox ali Edge).
- Spletna stran je objavljena na naslovu: <https://codedabu.github.io/MTGDECKS-Magic-the-Gathering-decks-database/>
- Testni podatki za dostavo (izmišljeni):

| Polje | Vrednost |
|:------|:---------|
| Ime | Testni |
| Priimek | Uporabnik |
| Ulica in hišna št. | Testna ulica 1 |
| Poštna št. in kraj | 2000 Maribor |
| E-pošta | test@primer.si |
| Telefon | 040 000 000 |

## Koraki

1. Odpri brskalnik in v naslovno vrstico vpiši `https://codedabu.github.io/MTGDECKS-Magic-the-Gathering-decks-database/`, nato pritisni Enter.
2. V glavi strani (desno zgoraj) klikni zlati gumb **»Košarica«** s številko **2**.
3. Preveri izdelka v košarici in njuni ceni.
4. V desnem okvirju **»Povzetek naročila«** preveri vmesno vsoto, dostavo in skupni znesek.
5. Pomakni se do razdelka **»Podatki za dostavo«** in po vrsti izpolni vseh šest polj s testnimi podatki iz predpogojev. V vsako polje klikni z miško in vpiši vrednost.
6. V razdelku **»Način plačila«** klikni možnost **»PayPal«**.
7. Pomakni se nazaj na vrh in klikni gumb **»← Nadaljuj z nakupovanjem«**.

## Pričakovani rezultat

| Korak | Pričakovano |
|:-----:|:------------|
| 2 | Odpre se stran z naslovom **»Košarica«** in napisom **»2 izdelka«**. |
| 3 | V košarici sta **Mono Red Aggro** (€ 49,90) in **Mono Red Prowess** (€ 64,00). Pri obeh je polje za količino z vrednostjo **1** in povezava **»✕ Odstrani«**. |
| 4 | Vmesna vsota je **€ 113,90**, dostava **€ 0,00**, skupaj **€ 113,90**. |
| 5 | Vpisano besedilo je vidno v vseh šestih poljih. Polje, v katerem je kazalec, ima zlat rob. |
| 6 | Okvir **PayPal** dobi zlat rob in krepko pisavo, okvir **Kartica** pa ni več označen. |
| 7 | Odpre se začetna stran s seznamom deckov. |

**Test je uspešen**, če se vsi koraki izvedejo brez napak in so prikazani podatki enaki kot v tabeli.

> Opomba: stran je statična (samo HTML in CSS), zato gumb »Oddaj naročilo« naročila ne pošlje nikamor in ga v tem testu ne preverjamo.
