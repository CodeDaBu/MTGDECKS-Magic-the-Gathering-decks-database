# KLM ocena: Pregled košarice in izpolnjevanje podatkov za dostavo

| Polje | Vrednost |
|:------|:---------|
| **Testni scenarij** | [TS-02 – Pregled košarice in izpolnjevanje podatkov za dostavo](../testni-scenariji/scenarij-2-kosarica.md) |
| **Avtor** | Erik Ščernjavič Zadravec (@er1-k) |

## Predpostavke

- Brskalnik je že odprt, roka uporabnika je na začetku na tipkovnici.
- Naslov strani se odpre z bližnjico Ctrl + L (2 × K), nato se vpiše 71 znakov dolg URL in pritisne Enter.
- Velika začetnica (Shift) in znak @ (AltGr na slovenski tipkovnici) štejeta kot dodaten K.
- V vsako polje obrazca uporabnik klikne z miško, nato preide na tipkovnico in nazaj (H).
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
| 1 | Odpri naslov strani | M + 2K + 71K + K + R (0,15) | 22,22 |
| 2 | Klikni »Košarica« v glavi | H + M + P + 2B + R (0,14) | 3,19 |
| 3 | Preveri izdelka in ceni | M | 1,35 |
| 4 | Preveri povzetek naročila | M | 1,35 |
| 5a | Ime: »Testni« | M + P + 2B + H + 7K + H | 5,41 |
| 5b | Priimek: »Uporabnik« | M + P + 2B + H + 10K + H | 6,25 |
| 5c | Ulica: »Testna ulica 1« | M + P + 2B + H + 15K + H | 7,65 |
| 5d | Kraj: »2000 Maribor« | M + P + 2B + H + 13K + H | 7,09 |
| 5e | E-pošta: »test@primer.si« | M + P + 2B + H + 15K + H | 7,65 |
| 5f | Telefon: »040 000 000« | M + P + 2B + H + 11K | 6,13 |
| 6 | Izberi »PayPal« | H + M + P + 2B | 3,05 |
| 7 | Podrsaj na vrh in klikni »← Nadaljuj z nakupovanjem« | 6B + M + P + 2B + R (0,15) | 3,40 |
| | **Skupaj** | | **74,74** |

## Skupni predvideni čas

Izvedba scenarija traja približno **74,7 sekunde**.

## Komentar

**Največ časa vzame izpolnjevanje podatkov za dostavo** (korak 5): 40,2 s oziroma 54 % celotnega časa. Za vsako od šestih polj mora uporabnik premakniti miško, klikniti, prestaviti roko na tipkovnico in nazaj na miško. Na drugem mestu je vpis naslova strani (22,2 s).

**Predlog izboljšave:** poljem dodamo atribute `autocomplete` (npr. `given-name`, `family-name`, `street-address`, `email`, `tel`), da jih brskalnik izpolni samodejno, in uporabnika spodbudimo, da med polji skače s tipko Tab. Že samo s tipko Tab odpadejo pri petih poljih premik miške, klik in dva premika roke (5 × (P + 2B + 2H) = 10,5 s, namesto njih 5 × K = 1,4 s). Korak 5 bi se skrajšal za približno **9 sekund**, s samodejnim izpolnjevanjem pa še za veliko več.
