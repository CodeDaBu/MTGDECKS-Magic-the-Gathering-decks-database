# ManaVault: dokumentacija spletne strani

**Člani skupine:** Davor Orehovec, Ian Pratnemer, Erik Ščernjavič Zadravec

**Datum:** 14. december 2026

## Kazalo

1. [Opis spletne strani](#1-opis-spletne-strani)
2. [Tehnični del](#2-tehnični-del)
   - [Struktura projekta](#21-struktura-projekta)
   - [Opis strani in njihove povezave](#22-opis-strani-in-njihove-povezave)
   - [Uporabljene tehnologije in orodja](#23-uporabljene-tehnologije-in-orodja)
   - [Prenos projekta in odpiranje strani](#24-prenos-projekta-in-odpiranje-strani)
3. [Navodila za uporabo](#3-navodila-za-uporabo)

---

## 1. Opis spletne strani

ManaVault je spletna stran za ljubitelje zbirateljske kartične igre *Magic: The Gathering* (MTG). Na njej predstavljamo in prodajamo lastne, vnaprej sestavljene in preizkušene decke (komplete kart), ob tem pa gradimo skupnost igralcev na forumu. Trenutna različica je posvečena predvsem deckom v slogu *Mono Red Aggro*, torej hitrim agresivnim rdečim deckom za različne formate (Standard, Modern, Commander in Pauper).

Stran je statični prototip, izdelan v HTML in CSS. Prikazuje videz in potek uporabe končne rešitve, podatki na njej (decki, cene, teme na forumu, košarica) pa so vnaprej vpisani in se ne shranjujejo.

Spletna stran ima sedem podstrani:

- **Decki** (domača stran): katalog deckov s filtri in razvrščanjem.
- **Podrobnosti decka**: opis izbranega decka, cena, mana curve, seznam kart, strategija in komentarji.
- **Košarica**: izbrani decki, podatki za dostavo, način plačila in povzetek naročila.
- **Forum**: seznam tem, razvrščenih po kategorijah.
- **Tema na forumu**: prikaz posamezne (pripete) teme z objavo.
- **Prijava**: obrazec za prijavo v uporabniški račun.
- **O nas**: vizija, zgodovina in ponudba ManaVaulta ter kontakt.

---

## 2. Tehnični del

### 2.1 Struktura projekta

```
MTGDECKS-Magic-the-Gathering-decks-database/
├── README.md
├── FUNKCIONALNOSTI.md
├── AI-Prompt.md
├── pregled obstoječih rešitev.tex
├── pregled obstoječih rešitev.pdf
├── zicni-modeli/
│   ├── 00-navigacija.png
│   ├── 01-seznam-deckov.png
│   ├── 02-podrobnosti-decka.png
│   ├── 03-kosarica.png
│   ├── 04-forum.png
│   └── 05-prijava.png
├── spletna-stran/
│   ├── index.html
│   ├── deck.html
│   ├── kosarica.html
│   ├── forum.html
│   ├── tema.html
│   ├── prijava.html
│   ├── o-nas.html
│   └── style.css
└── dokumentacija/
    ├── dokumentacija.tex
    ├── dokumentacija.pdf
    ├── DOKUMENTACIJA.md
    └── slike/        (posnetki zaslona vseh strani)
```

| Mapa ali datoteka | Namen |
|:--|:--|
| `README.md` | Predstavitev projekta ManaVault: kaj ponujamo, vizija in zgodovina. |
| `FUNKCIONALNOSTI.md` | Seznam načrtovanih funkcionalnosti (F01–F19) z opisi in prioritetami. |
| `AI-Prompt.md` | Navodilo, uporabljeno pri delu z orodjem umetne inteligence. |
| `pregled obstoječih rešitev.tex`, `.pdf` | Poročilo o pregledu sorodnih rešitev (Cardmarket, Card Kingdom, TCGplayer) v LaTeXu in prevedeni PDF. |
| `zicni-modeli/` | Žični modeli (*wireframes*) glavnih strani, iz katerih je nastala spletna stran. |
| `spletna-stran/` | Izvorna koda spletne strani: sedem HTML strani in skupna datoteka s slogi. |
| `spletna-stran/style.css` | Vsi slogi strani: barve, pisave, postavitev (CSS Grid, Flexbox), gumbi, kartice, obrazci in izbirni gumbi brez JavaScripta. |
| `dokumentacija/` | Dokumentacija v LaTeXu in Markdownu, prevedeni PDF in posnetki zaslona. |

### 2.2 Opis strani in njihove povezave

Vse strani imajo enako zgradbo: **glavo** z logotipom, glavnim menijem (*Decki*, *Forum*, *O nas*), iskalnim poljem ter gumboma *Prijava* in *Košarica*, nato **osrednjo vsebino** strani in **nogo** s povezavami *O nas*, *Kontakt*, *Forum* in *Moj račun*. V glavnem meniju je trenutni razdelek označen z zlato barvo (razred `active`). Vse strani uporabljajo isto datoteko `style.css`, zato je videz enoten.

| Datoteka | Vsebina | Povezave na |
|:--|:--|:--|
| `index.html` | Uvodni pas, filtri (format, barve, najvišja cena), razvrščanje in mreža šestih deckov z oštevilčenjem strani. | `deck.html` (gumb *Podrobnosti*) |
| `deck.html` | Slike kart, oznake, ocena, cena, količina, mana curve, barve, seznam kart, strategija in komentarji. | `kosarica.html`, `prijava.html`, `index.html` (drobtinice) |
| `kosarica.html` | Izdelki v košarici, podatki za dostavo, način plačila, koda za popust in povzetek naročila. | `index.html` (*Nadaljuj z nakupovanjem*) |
| `forum.html` | Kategorije, iskanje po forumu in seznam tem; prva tema je pripeta. | `tema.html`, `prijava.html` (*Nova tema*) |
| `tema.html` | Pripeta tema z naslovom, oznakami in objavo uporabnika. | `forum.html` (drobtinice, *Nazaj na forum*) |
| `prijava.html` | Obrazec za prijavo (e-pošta, geslo, *Zapomni si me*), prijava z Googlom in povezava na registracijo. | `forum.html` (po oddaji obrazca) |
| `o-nas.html` | Vizija, zgodovina, ponudba in kontakt (sidro `#kontakt`). | `index.html` (*Oglej si decke*) |

Povezave v glavi in nogi so na vseh straneh enake, zato v stolpcu *Povezave na* niso ponovljene.

Povezave v vsebini strani prikazuje spodnji diagram. Na strani *Decki*, *Forum*, *O nas*, *Prijava* in *Košarica* lahko obiskovalec poleg tega pride z vsake strani prek glave in noge.

```mermaid
flowchart LR
    index[index.html] -- Podrobnosti --> deck[deck.html]
    deck -- Dodaj v košarico --> kosarica[kosarica.html]
    deck -- Seznam želja / Objavi --> prijava[prijava.html]
    kosarica -- Nadaljuj z nakupovanjem --> index
    forum[forum.html] -- pripeta tema --> tema[tema.html]
    tema -- Nazaj na forum --> forum
    forum -- Nova tema --> prijava
    prijava -- oddaja obrazca --> forum
    onas[o-nas.html] -- Oglej si decke --> index
```

### 2.3 Uporabljene tehnologije in orodja

- **HTML5**: zgradba vseh strani s semantičnimi elementi (`header`, `nav`, `main`, `section`, `article`, `aside`, `footer`) in jezikovno oznako `lang="sl"`.
- **CSS3**: ena skupna datoteka `style.css`. Uporabljene so spremenljivke CSS (barvna paleta s temnim ozadjem in zlatimi poudarki), postavitve *CSS Grid* in *Flexbox*, prehodi in animacije ob prehodu z miško ter selektor `:has()`, s katerim se izbrani filtri in način plačila obarvajo brez JavaScripta. Mana curve in krožni graf barv sta narisana samo s CSS.
- **Google Fonts**: pisavi *Cinzel* (naslovi in logotip) in *Inter* (besedilo).
- **Scryfall API**: slike kart se nalagajo neposredno s strežnika `api.scryfall.com` glede na ime karte, zato jih ni treba hraniti v repozitoriju. Če slika ni na voljo, se namesto nje prikaže barvni nadomestni motiv.
- **Git in GitHub**: upravljanje različic in skupno delo v repozitoriju.
- **Markdown**: opisi projekta, funkcionalnosti in ta dokumentacija.
- **LaTeX**: poročilo o pregledu obstoječih rešitev in dokumentacija v PDF.
- **Urejevalnik kode in spletni brskalnik**: za pisanje in sprotno preverjanje strani.

Stran ne uporablja JavaScripta, ogrodij ali strežniškega dela, zato je ni treba nameščati ali prevajati.

### 2.4 Prenos projekta in odpiranje strani

**1. Prenos repozitorija.** Projekt lahko prenesemo na dva načina:

- z Gitom (če je nameščen), kjer `<uporabnik>` zamenjamo z imenom lastnika repozitorija:

  ```bash
  git clone https://github.com/<uporabnik>/MTGDECKS-Magic-the-Gathering-decks-database.git
  ```

- brez Gita: na strani repozitorija na GitHubu kliknemo **Code → Download ZIP** in arhiv razširimo.

**2. Odpiranje strani.** V mapi `spletna-stran` dvakrat kliknemo datoteko `index.html`. Stran se odpre v privzetem brskalniku in z nje se lahko premikamo na vse ostale strani.

**3. (Neobvezno) Lokalni strežnik.** Stran lahko odpremo tudi prek lokalnega strežnika, na primer s Pythonom:

```bash
cd MTGDECKS-Magic-the-Gathering-decks-database/spletna-stran
python -m http.server 8000
```

Nato v brskalniku odpremo naslov <http://localhost:8000>.

> **Opomba:** za pravilen prikaz pisav in slik kart potrebujemo internetno povezavo, saj se nalagajo z Google Fonts in Scryfalla. Brez povezave stran deluje, le da se prikažejo nadomestne pisave in barvni motivi namesto slik kart. Priporočamo sodoben brskalnik (Chrome, Firefox, Edge ali Safari), ki podpira selektor `:has()`.

---

## 3. Navodila za uporabo

### 3.1 Premikanje po strani

Obiskovalec se po strani premika predvsem z **glavo**, ki je na vrhu vsake strani in ostane vidna tudi med drsenjem. S klikom na logotip *ManaVault* ali na *Decki* se vrne na domačo stran, s klikom na *Forum* ali *O nas* pa odpre ustrezen razdelek. Gumb *Prijava* odpre obrazec za prijavo, gumb *Košarica* pa košarico; številka na gumbu kaže število izdelkov v njej. Na dnu vsake strani je **noga** z dodatnimi povezavami. Na strani decka in teme na forumu so nad naslovom tudi **drobtinice** (npr. *Decki › Standard › Mono Red Aggro*), s katerimi se vrnemo na nadrejeno stran.

### 3.2 Domača stran: katalog deckov

Domača stran (slika 1) se začne z uvodnim pasom in gumbom *Razišči decke*, ki stran pomakne do kataloga. Na levi strani so **filtri**: obiskovalec lahko izbere enega ali več formatov (Standard, Modern, Commander, Pauper), barve mane (W, U, B, R, G) in z drsnikom določi najvišjo ceno, nato pa klikne *Uporabi filtre*. Izbrani filtri se obarvajo zlato. Desno zgoraj lahko decke razvrsti po datumu, ceni ali oceni.

Vsak deck je prikazan na kartici s sliko značilne karte, formatom, oceno, barvo in ceno. S klikom na *Podrobnosti* se odpre stran decka. Pod mrežo so gumbi za oštevilčenje strani.

![Domača stran s katalogom deckov in filtri](slike/index.png)

*Slika 1: Domača stran s katalogom deckov in filtri (`index.html`).*

### 3.3 Podrobnosti decka

Na strani decka (slika 2) obiskovalec vidi veliko sliko značilne karte in tri manjše slike drugih kart iz decka, format, slog igre, barvo, oceno, kratek opis, ceno in stanje zaloge. Pod ceno lahko:

- vpiše **količino** in klikne *Dodaj v košarico*, s čimer se odpre košarica;
- klikne *Seznam želja*, ki ga preusmeri na prijavo, saj je seznam želja na voljo le prijavljenim uporabnikom;
- klikne *Decklist*, ki ga pomakne do seznama kart.

V okvirju pod gumbi sta prikazani **mana curve** (razporeditev kart po ceni mane) in **razmerje barv**. Spodaj sta seznam kart decka s številom kopij in tipom karte ter opis strategije. Na dnu so **komentarji** drugih igralcev; za objavo komentarja mora biti obiskovalec prijavljen, zato ga gumb *Objavi* preusmeri na prijavo.

![Stran s podrobnostmi decka](slike/deck.png)

*Slika 2: Stran s podrobnostmi decka (`deck.html`).*

### 3.4 Košarica in oddaja naročila

V košarici (slika 3) so našteti izbrani decki. Pri vsakem lahko obiskovalec spremeni količino ali ga s klikom na *Odstrani* odstrani. Gumb *Nadaljuj z nakupovanjem* ga vrne v katalog.

Pod izdelki vpiše **podatke za dostavo** (ime, priimek, naslov, poštno številko in kraj, e-pošto in telefon) in izbere **način plačila**: kartica, PayPal ali plačilo po povzetju. Na desni je **povzetek naročila** z vmesno vsoto, dostavo, popustom in skupnim zneskom. Obiskovalec lahko vpiše kodo za popust in klikne *Uporabi*, naročilo pa odda z gumbom *Oddaj naročilo*. Dostava je pri naročilih nad 50 € brezplačna.

![Košarica s podatki za dostavo in povzetkom naročila](slike/kosarica.png)

*Slika 3: Košarica s podatki za dostavo in povzetkom naročila (`kosarica.html`).*

### 3.5 Forum

Forum (slika 4) ima na levi seznam **kategorij** (Vse teme, Decki, Pomoč, Skupnost, Novice) s številom tem v vsaki. Na desni sta iskalno polje za iskanje po forumu in seznam tem. Pri vsaki temi so prikazani naslov, avtor, čas objave, kategorija ter število odgovorov in ogledov. Prva tema je **pripeta** in je vedno na vrhu; s klikom nanjo se odpre stran teme. Z gumbom *Nova tema* obiskovalec začne nov pogovor; ker za to potrebuje račun, ga gumb preusmeri na prijavo.

![Seznam tem na forumu](slike/forum.png)

*Slika 4: Seznam tem na forumu (`forum.html`).*

### 3.6 Tema na forumu

Stran teme (slika 5) prikazuje naslov teme, oznaki *Pripeto* in kategorijo, število odgovorov in ogledov ter objavo z imenom avtorja in časom objave. V tej temi je objavljena izmišljena zgodba o dveh igralcih Mono Red Aggro deckov na turnirju. Obiskovalec se na seznam tem vrne z gumbom *Nazaj na forum* na dnu strani ali s povezavo *Forum* v drobtinicah.

![Pripeta tema na forumu](slike/tema.png)

*Slika 5: Pripeta tema na forumu (`tema.html`); prikazan je zgornji del strani.*

### 3.7 Prijava

Na strani za prijavo (slika 6) obiskovalec vpiše e-poštni naslov in geslo, po želji označi *Zapomni si me* in klikne *Prijava*. Na voljo sta še prijava z Google računom in povezava *Pozabljeno geslo?*. Kdor še nima računa, klikne *Registracija*. Po prijavi lahko uporabnik spremlja naročila, shranjuje decke na seznam želja in sodeluje na forumu.

![Stran za prijavo](slike/prijava.png)

*Slika 6: Stran za prijavo (`prijava.html`).*

### 3.8 O nas

Stran *O nas* (slika 7) predstavi ManaVault: vizijo, zgodovino in ponudbo (naši decki, nakup deckov, forum in blog). Na dnu je razdelek *Kontakt*, do katerega obiskovalec pride tudi neposredno s povezavo *Kontakt* v nogi. Gumb *Oglej si decke* ga vodi v katalog.

![Stran O nas](slike/o-nas.png)

*Slika 7: Stran O nas (`o-nas.html`).*

### 3.9 Omejitve prototipa

Ker je stran statični prototip brez JavaScripta in strežniškega dela, nekatere funkcije za zdaj le prikazujejo predviden videz:

- iskanje, filtri, razvrščanje in oštevilčenje strani ne spremenijo prikazanih deckov;
- vsi decki v katalogu vodijo na isto stran s podrobnostmi (*Mono Red Aggro*);
- vsebina košarice in zneski so vnaprej vpisani, dodajanje in odstranjevanje izdelkov se ne shrani;
- prijava, registracija, oddaja naročila in objava komentarjev ne pošiljajo podatkov, ampak obiskovalca le preusmerijo na naslednjo stran.

Te funkcije so načrtovane za naslednje različice in so opisane v datoteki [`FUNKCIONALNOSTI.md`](../FUNKCIONALNOSTI.md).
