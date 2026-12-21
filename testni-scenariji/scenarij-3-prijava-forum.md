# Testni scenarij 3: Prijava in ogled pripete teme na forumu

| Polje | Vrednost |
|:------|:---------|
| **ID testa** | TS-03 |
| **Avtor** | Ian Pratnemer (@IanPratnemer) |
| **Funkcionalnost** | Prijava uporabnika, forum |
| **Datum** | 21. 12. 2026 |

## Namen

Preverjamo, ali lahko uporabnik odpre obrazec za prijavo, vpiše podatke in se prijavi, nato pa na forumu odpre pripeto temo in se vrne na seznam tem.

## Predpogoji

- Računalnik z internetno povezavo in sodobnim brskalnikom (Chrome, Firefox ali Edge).
- Spletna stran je objavljena na naslovu: <https://codedabu.github.io/MTGDECKS-Magic-the-Gathering-decks-database/>
- Testni podatki za prijavo (izmišljeni, ni pravi račun):

| Polje | Vrednost |
|:------|:---------|
| E-pošta | test@primer.si |
| Geslo | Test1234 |

## Koraki

1. Odpri brskalnik in v naslovno vrstico vpiši `https://codedabu.github.io/MTGDECKS-Magic-the-Gathering-decks-database/`, nato pritisni Enter.
2. V glavi strani (desno zgoraj) klikni gumb **»Prijava«**.
3. Klikni v polje **»E-pošta«** in vpiši `test@primer.si`.
4. Klikni v polje **»Geslo«** in vpiši `Test1234`.
5. Obkljukaj **»Zapomni si me«**.
6. Klikni zlati gumb **»Prijava«** pod obrazcem.
7. Na strani foruma poišči prvo, pripeto temo (z ikono 📌) in jo klikni.
8. Na dnu strani teme klikni gumb **»← Nazaj na forum«**.

## Pričakovani rezultat

| Korak | Pričakovano |
|:-----:|:------------|
| 2 | Odpre se stran z napisom **»Dobrodošel nazaj!«** na levi in obrazcem **»Prijava«** na desni. |
| 3–4 | Vpisana e-pošta je vidna, geslo pa je skrito s pikami. |
| 5 | Kvadratek ob »Zapomni si me« je obkljukan. |
| 6 | Odpre se stran **»Forum«**. V navigaciji je zlato označen gumb **Forum**, levo je okvir **»Kategorije«** (Vse teme, Decki, Pomoč, Skupnost, Novice). |
| 7 | Pripeta tema ima zlat rob, pri njej pišeta število odgovorov in ogledov. Po kliku se odpre stran teme z naslovom pripete teme, oznako **»📌 Pripeto«** in objavo uporabnika **mtg_pesnica**. |
| 8 | Ponovno se odpre stran **»Forum«** s seznamom tem. |

**Test je uspešen**, če se vsi koraki izvedejo brez napak in se odprejo pravilne strani.

> Opomba: stran je statična (samo HTML in CSS), zato prijava podatkov ne preverja. Pri koraku 6 ne vpiši svojega pravega gesla.
