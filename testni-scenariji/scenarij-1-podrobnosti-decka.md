# Testni scenarij 1: Ogled podrobnosti decka in dodajanje v košarico

| Polje | Vrednost |
|:------|:---------|
| **ID testa** | TS-01 |
| **Avtor** | Davor Orehovec (@CodeDaBu) |
| **Funkcionalnost** | Katalog deckov, podrobnosti decka |
| **Datum** | 21. 12. 2026 |

## Namen

Preverjamo, ali lahko uporabnik na začetni strani najde deck, odpre njegovo stran s podrobnostmi, vidi ceno, značilno karto in seznam kart (decklist) ter deck doda v košarico.

## Predpogoji

- Računalnik z internetno povezavo in sodobnim brskalnikom (Chrome, Firefox ali Edge).
- Spletna stran je objavljena na naslovu: <https://codedabu.github.io/MTGDECKS-Magic-the-Gathering-decks-database/>
- Testni podatki niso potrebni.

## Koraki

1. Odpri brskalnik in v naslovno vrstico vpiši `https://codedabu.github.io/MTGDECKS-Magic-the-Gathering-decks-database/`, nato pritisni Enter.
2. Počakaj, da se stran naloži. Na vrhu mora pisati **»Mono Red Aggro decki, pripravljeni za igro«**.
3. Klikni zlati gumb **»Razišči decke →«**.
4. V razdelku **»Naši Mono Red Aggro decki«** poišči prvo kartico z naslovom **»Mono Red Aggro«**.
5. Preveri, da je na kartici napis **»Značilna karta: Monastery Swiftspear«** in cena **€ 49,90**.
6. Na tej kartici klikni gumb **»Podrobnosti →«**.
7. Na novi strani preveri naslov, ceno in napis o zalogi.
8. Pomakni se navzdol do razdelka **»Decklist (60)«** in preveri, da so v tabeli karte Monastery Swiftspear, Lightning Bolt in Mountain.
9. Pomakni se nazaj na vrh in klikni zlati gumb **»Dodaj v košarico«**.

## Pričakovani rezultat

| Korak | Pričakovano |
|:-----:|:------------|
| 2 | Odpre se začetna stran ManaVault s temnim ozadjem in zlatimi gumbi. |
| 3 | Stran se pomakne do seznama deckov. |
| 6 | Odpre se stran **»Mono Red Aggro – ManaVault«**. |
| 7 | Naslov je **»Mono Red Aggro«**, cena **€ 49,90**, ob ceni piše **»Na zalogi · dostava 2–3 dni«**. Levo je velika slika karte z napisom **»Značilna karta · Monastery Swiftspear«**. |
| 8 | Tabela ima stolpce **Št., Karta, Tip**. Mountain ima tip **Land**, Lightning Bolt pa **Instant**. |
| 9 | Odpre se stran **»Košarica«**, v kateri je med izdelki **Mono Red Aggro** po ceni **€ 49,90**. |

**Test je uspešen**, če se vsi koraki izvedejo brez napak in so prikazani podatki enaki kot v tabeli.
