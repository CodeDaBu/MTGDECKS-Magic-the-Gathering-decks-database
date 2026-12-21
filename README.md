# ManaVault – spletna trgovina z Mono Red Aggro decki

**ManaVault** je spletna platforma za ljubitelje igre *Magic: The Gathering*. Na njej objavljamo in prodajamo lastne, preizkušene Mono Red Aggro decke, igralci pa se na forumu pogovarjajo o strategiji, sideboardu in turnirjih.

Spletna stran je statična (samo HTML in CSS, brez JavaScripta) in je objavljena na GitHub Pages:
**<https://codedabu.github.io/MTGDECKS-Magic-the-Gathering-decks-database/>**

## Namestitev in zagon

Stran ne potrebuje namestitve, strežnika ali gradnje.

**Možnost 1 – objavljena stran:** odpri zgornjo povezavo v brskalniku.

**Možnost 2 – lokalno:**

1. Kloniraj repozitorij:
   ```
   git clone https://github.com/CodeDaBu/MTGDECKS-Magic-the-Gathering-decks-database.git
   ```
   ali na GitHubu klikni **Code → Download ZIP** in arhiv razširi.
2. Odpri mapo `spletna-stran`.
3. Datoteko `index.html` odpri v brskalniku (Chrome, Firefox ali Edge), na primer z dvoklikom.

Za prikaz pisav in slik kart (s strežnika Scryfall) je potrebna internetna povezava.

**Objava:** ob vsakem pushu na vejo `main`, ki spremeni datoteke v `spletna-stran/`, workflow [`.github/workflows/pages.yml`](.github/workflows/pages.yml) stran samodejno objavi na GitHub Pages.

## Glavne funkcionalnosti

| Stran | Datoteka | Kaj lahko uporabnik naredi |
|:------|:---------|:---------------------------|
| Seznam deckov | `index.html` | Pregleda ponudbo šestih Mono Red Aggro deckov z značilno karto, ceno in oceno ter filtre po formatu, barvi in ceni. |
| Podrobnosti decka | `deck.html` | Vidi decklist, mana curve, strategijo in komentarje ter deck doda v košarico. |
| Košarica | `kosarica.html` | Pregleda izdelke in skupni znesek, vpiše podatke za dostavo in izbere način plačila. |
| Forum | `forum.html` | Pregleda kategorije in teme z avtorji, številom odgovorov in ogledov. |
| Tema na forumu | `tema.html` | Prebere pripeto temo in se vrne na forum. |
| Prijava | `prijava.html` | Vpiše e-pošto in geslo ter se »prijavi« (preusmeritev na forum). |
| O nas | `o-nas.html` | Prebere vizijo, zgodovino in kontakt. |

Vse strani imajo enako glavo z navigacijo in nogo ter skupno oblikovanje v [`spletna-stran/style.css`](spletna-stran/style.css). Celoten načrt funkcionalnosti je v [FUNKCIONALNOSTI.md](FUNKCIONALNOSTI.md).

## Znane pomanjkljivosti

- Stran je statična, zato ni prave prijave, košarice ali oddaje naročila. Gumbi »Oddaj naročilo«, »Objavi« in »Uporabi filtre« ne shranijo ničesar.
- Filtri na seznamu deckov se le obarvajo, seznama pa ne filtrirajo.
- Vsi gumbi »Podrobnosti →« vodijo na isto stran (Mono Red Aggro). Klikljiva je samo pripeta tema na forumu.
- Vsebina košarice je vedno enaka (2 izdelka, € 113,90), ne glede na to, kaj uporabnik izbere.
- Bloga še ni.
- Slike kart se nalagajo s strežnika Scryfall in se brez internetne povezave ne prikažejo.
- Žični modeli v mapi `zicni-modeli` prikazujejo starejšo različico z decki v različnih barvah.

## Dokumentacija in testiranje

- [Testni scenariji](testni-scenariji/) – koraki za ročno testiranje posameznih funkcionalnosti.
- [KLM ocene uporabnosti](klm/) – ocena časa izvedbe testnih scenarijev z metodo KLM.
- [Dokumentacija](dokumentacija/) – opis spletne strani s posnetki zaslona (LaTeX in PDF).
- [Pregled obstoječih rešitev](pregled%20obstoječih%20rešitev.tex) – primerjava s Cardmarket, Card Kingdom in TCGplayer.
- [Žični modeli](zicni-modeli/) – načrt zaslonov in navigacije.
- [Seznam funkcionalnosti](FUNKCIONALNOSTI.md)

## Člani skupine

| Član | GitHub | Vloga |
|:-----|:-------|:------|
| Davor Orehovec | [@CodeDaBu](https://github.com/CodeDaBu) | **vodja skupine** |
| Erik Ščernjavič Zadravec | [@er1-k](https://github.com/er1-k) | član |
| Ian Pratnemer | [@IanPratnemer](https://github.com/IanPratnemer) | član |

Spremembe na veji `main` mora pred združitvijo odobriti vodja skupine (glej [`.github/CODEOWNERS`](.github/CODEOWNERS)).

## O projektu

### Vizija
Želimo postati osrednje slovensko mesto za MTG igralce, kjer lahko vsak, od začetnika do turnirskega igralca, najde preizkušen deck, ki ustreza njegovemu stilu igre in proračunu. Vsi naši decki so brezplačno na ogled, nakup pa je preprost in hiter. S forumom želimo zgraditi skupnost, ki se uči in raste skupaj.

### Zgodovina
ManaVault so leta 2024 ustanovili trije študentje in strastni MTG igralci, ki so se naveličali iskanja kart po različnih trgovinah in forumih. Projekt se je začel kot preprosta tabela deckov za lokalni klub v Mariboru, nato pa se je razvil v spletno stran z lastno ponudbo deckov in forumom.
