# Seznam funkcionalnosti – ManaVault

## Uvod

ManaVault je spletna platforma za ljubitelje igre *Magic: The Gathering*. Ta dokument vsebuje seznam načrtovanih funkcionalnosti, razdeljenih po vsebinskih sklopih. Vsaka funkcionalnost ima unikatno oznako, kratko ime, opis in prioriteto.

## Prioritete

| Prioriteta | Pomen |
|:-----------|:------|
| **Visoka** | Nujna za delovanje prve različice rešitve. |
| **Srednja** | Pomembna, vendar rešitev začasno deluje tudi brez nje. |
| **Nizka** | Dodatna funkcionalnost, ki jo lahko dodamo pozneje. |

## 1. Baza podatkov in katalog

| ID | Ime | Opis | Prioriteta |
|:---|:----|:-----|:-----------|
| F01 | Povezava z API-ji | Uporabnik lahko pregleduje ažurne podatke o kartah, ki jih sistem pridobi iz obstoječih baz (npr. *Scryfall API*, *Pokémon TCG API*, *YGOPRODeck*). Ročni vnos kart ni potreben. | Visoka |
| F02 | Pametni iskalnik | Uporabnik lahko išče karte po imenu (tudi z zatipki), besedilu na karti, vrsti, ceni mane, barvi, ediciji in redkosti. | Visoka |
| F03 | Prikaz vseh različic | Uporabnik lahko na enem mestu vidi vse izdaje iste karte (navadna, *Foil*, *Etched Foil*, *Borderless*, *Showcase*, promocijska) in hitro preklaplja med njimi. | Srednja |
| F04 | Podpora za jezike | Uporabnik lahko ob vsaki ponudbi z oznako ali zastavico prepozna jezik karte (npr. angleščina, nemščina, japonščina). | Nizka |

## 2. Trgovina in tržnica

| ID | Ime | Opis | Prioriteta |
|:---|:----|:-----|:-----------|
| F05 | ManaVault Direct | Kupec lahko kupuje neposredno iz lastne zaloge trgovine. Vse prejme v enem paketu z garancijo kakovosti. | Visoka |
| F06 | ManaVault Marketplace | Zunanji prodajalec (trgovina ali posameznik) lahko odpre svoj profil in prodaja karte prek platforme proti proviziji. | Srednja |
| F07 | Odkup kart (*Buylist*) | Igralec lahko izbere karte, ki jih želi prodati trgovini za gotovino ali dobropis (*Store Credit*). | Srednja |

## 3. Orodja za nakupovanje

| ID | Ime | Opis | Prioriteta |
|:---|:----|:-----|:-----------|
| F08 | Množični vnos (*Decklist*) | Uporabnik lahko prilepi celoten seznam kart (npr. iz orodij Moxfield ali Archidekt). Sistem poišče razpoložljive karte in ponudi najcenejše različice. | Srednja |
| F09 | Optimizator košarice | Uporabnik lahko pri nakupu pri več prodajalcih izračuna najcenejšo kombinacijo kart in poštnine za celoten seznam želja. | Nizka |
| F10 | Standardizirano stanje kart | Uporabnik lahko s slikovnim vodičem preveri stopnjo ohranjenosti karte (*Near Mint, Excellent, Good, Light Played, Played, Poor*). S tem se zmanjša število reklamacij. | Visoka |

## 4. Cene in analitika

| ID | Ime | Opis | Prioriteta |
|:---|:----|:-----|:-----------|
| F11 | Avtomatska sinhronizacija cen | Uporabnik lahko vidi sproti posodobljene cene, usklajene z evropskimi (Cardmarket) in ameriškimi (TCGplayer) cenovnimi trendi. | Srednja |
| F12 | Grafi gibanja cen | Uporabnik si lahko na strani posamezne karte ogleda zgodovino njene cene. | Nizka |
| F13 | Obvestila o zalogi in cenah | Uporabnik se lahko prijavi na obvestilo, ko je karta spet na zalogi ali ko njena cena pade pod izbrani znesek. | Nizka |

## 5. Upravljanje zaloge

| ID | Ime | Opis | Prioriteta |
|:---|:----|:-----|:-----------|
| F14 | Hitro dodajanje zaloge | Prodajalec ali administrator lahko po posameznih edicijah hitro vnese količino in stanje kart brez osveževanja strani. | Visoka |
| F15 | Uvoz in izvoz CSV | Prodajalec lahko zalogo uvozi ali izvozi v obliki CSV, tudi iz aplikacij za skeniranje kart (npr. *ManaBox*, *Delver Lens*). | Srednja |
| F16 | Dinamično prilagajanje cen | Prodajalec lahko vklopi samodejno prilagajanje svojih cen glede na trenutne tržne ponudbe. | Nizka |

## 6. Logistika, varnost in plačila

| ID | Ime | Opis | Prioriteta |
|:---|:----|:-----|:-----------|
| F17 | Pametni izračun poštnine | Kupec lahko pred nakupom vidi strošek pošiljanja, izračunan glede na težo oziroma število kart in vrednost naročila. Za dražja naročila se uporabi sledena pošiljka. | Visoka |
| F18 | ManaVault Wallet | Uporabnik lahko dobroimetje iz prodaje ali odkupa kart hrani v denarnici in z njim kupuje brez dodatnih bančnih provizij. | Srednja |
| F19 | Escrow zaščita | Kupec lahko pri dražjem naročilu zunanjega prodajalca potrdi prejem pošiljke v opisanem stanju. Do potrditve sistem plačilo zadrži. | Srednja |
