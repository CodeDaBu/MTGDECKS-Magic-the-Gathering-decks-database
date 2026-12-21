# KLM ocena: Prijava in ogled pripete teme na forumu

| Polje | Vrednost |
|:------|:---------|
| **Testni scenarij** | [TS-03 – Prijava in ogled pripete teme na forumu](../testni-scenariji/scenarij-3-prijava-forum.md) |
| **Avtor** | Ian Pratnemer (@IanPratnemer) |

## Predpostavke

- Brskalnik je že odprt, roka uporabnika je na začetku na tipkovnici.
- Naslov strani se odpre z bližnjico Ctrl + L (2 × K), nato se vpiše 71 znakov dolg URL in pritisne Enter.
- Velika začetnica (Shift) in znak @ (AltGr na slovenski tipkovnici) štejeta kot dodaten K.
- En premik koleščka miške pri drsenju štejemo kot B (0,1 s). Stran teme je dolga, zato je do dna potrebnih približno 25 premikov.
- R je odzivni čas strani na GitHub Pages, izmerjen kot povprečje treh nalaganj HTML datoteke (orodje `curl`).

| Operator | Pomen | Čas |
|:--------:|:------|----:|
| K | pritisk tipke | 0,28 s |
| P | premik miške na cilj | 1,1 s |
| B | pritisk ali spust gumba miške (klik = 2B) | 0,1 s |
| H | premik roke med miško in tipkovnico | 0,4 s |
| M | miselna priprava | 1,35 s |
| R | odziv sistema | izmerjeno |

## Ocena po korakih

| Korak | Opis | Operatorji | Čas (s) |
|:-----:|:-----|:-----------|--------:|
| 1 | Odpri naslov strani | M + 2K + 71K + K + R (0,14) | 22,21 |
| 2 | Klikni »Prijava« v glavi | H + M + P + 2B + R (0,14) | 3,19 |
| 3 | Klikni polje »E-pošta« in vpiši »test@primer.si« | M + P + 2B + H + 15K | 7,25 |
| 4 | Klikni polje »Geslo« in vpiši »Test1234« | H + M + P + 2B + H + 9K | 5,97 |
| 5 | Obkljukaj »Zapomni si me« | H + M + P + 2B | 3,05 |
| 6 | Klikni gumb »Prijava« | M + P + 2B + R (0,09) | 2,74 |
| 7 | Klikni pripeto temo | M + P + 2B + R (0,22) | 2,87 |
| 8 | Podrsaj na dno in klikni »← Nazaj na forum« | 25B + M + P + 2B + R (0,09) | 5,24 |
| | **Skupaj** | | **52,52** |

## Skupni predvideni čas

Izvedba scenarija traja približno **52,5 sekunde**.

## Komentar

**Največ časa vzame vpis naslova strani** (korak 1, 22,2 s oziroma 42 %). Med koraki, ki potekajo na sami strani, je najdaljša prijava (koraki 3–6, skupaj 19 s), ker uporabnik večkrat preklaplja med miško in tipkovnico.

**Predlog izboljšave:** polju za e-pošto dodamo atribut `autofocus`, poljema pa `autocomplete="email"` in `autocomplete="current-password"`. Kazalec je tako že v polju za e-pošto, upravitelj gesel v brskalniku pa lahko oba podatka izpolni sam. Namesto vpisa obeh polj uporabnik samo izbere shranjeno prijavo (M + P + 2B = 2,65 s), zato bi se prijava (koraki 3–6) skrajšala s približno 19 s na približno **8 s**.
