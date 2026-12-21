# KLM ocena: Ogled podrobnosti decka in dodajanje v košarico

| Polje | Vrednost |
|:------|:---------|
| **Testni scenarij** | [TS-01 – Ogled podrobnosti decka in dodajanje v košarico](../testni-scenariji/scenarij-1-podrobnosti-decka.md) |
| **Avtor** | Davor Orehovec (@CodeDaBu) |

## Predpostavke

- Brskalnik je že odprt, roka uporabnika je na začetku na tipkovnici.
- Naslov strani se odpre z bližnjico Ctrl + L (2 × K), nato se vpiše 71 znakov dolg URL in pritisne Enter.
- En premik koleščka miške pri drsenju štejemo kot B (0,1 s).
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
| 1 | Odpri naslov strani | M + 2K (Ctrl+L) + 71K (URL) + K (Enter) + R (0,15) | 22,22 |
| 2 | Preveri naslov na začetni strani | M | 1,35 |
| 3 | Klikni »Razišči decke →« | H + M + P + 2B | 3,05 |
| 4 | Poišči kartico »Mono Red Aggro« | M | 1,35 |
| 5 | Preveri značilno karto in ceno | M | 1,35 |
| 6 | Klikni »Podrobnosti →« | M + P + 2B + R (0,16) | 2,81 |
| 7 | Preveri naslov, ceno in zalogo | M | 1,35 |
| 8 | Podrsaj do »Decklist (60)« in preveri karte | 5B + M | 1,85 |
| 9 | Podrsaj nazaj in klikni »Dodaj v košarico« | 5B + M + P + 2B + R (0,14) | 3,29 |
| | **Skupaj** | | **38,62** |

## Skupni predvideni čas

Izvedba scenarija traja približno **38,6 sekunde**.

## Komentar

**Največ časa vzame korak 1**, vpis naslova strani (22,2 s oziroma 58 % celotnega časa). URL ima 71 znakov, zato samo tipkanje vzame skoraj 20 sekund. Sama uporaba strani (koraki 2–9) traja le približno 16 sekund.

**Predlog izboljšave:** stran objavimo na kratki lastni domeni, na primer `manavault.si` (12 znakov namesto 71). Korak 1 bi se skrajšal na približno 5,7 s, celoten scenarij pa na približno **22 sekund**, kar je 16,5 s manj.
