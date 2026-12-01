# Design – Mike’s opskrifter

Tema: **Himmel**. Lyst, luftigt og mildt, med en klar blå accent og bløde pastelfliser. Appen følger telefonens lyse eller mørke tilstand.
Layout: **Bento-forside → tre-panels køkkenbog**
- Forsiden (`#/`) har søgefelt øverst, "Senest åbnet" som vandret billedrække og fliser (Favoritter stor, én flise pr. kategori, Alle opskrifter, Rediger kategorier).
- Gennemse (`#/c/<kategori>`) og opskrift (`#/r/<id>`):
  - **≥ 1024 px:** tre paneler: kategorier | liste | opskrift.
  - **760–1023 px:** kategorier | liste. Opskriften åbner i fuld bredde.
  - **< 760 px:** ét panel ad gangen, med kategorier som vandrette chips over listen.
- Tilføj opskrift: lille rund knap med **kokkehue** nederst til højre, med et gult "+"-mærke. Kun på forside og gennemse.

## Farver
| Rolle | Lys | Mørk |
|---|---|---|
| Baggrund | #F4F8FD | #0E141C |
| Kort | #FFFFFF | #16202B |
| Tekst | #172433 | #E8EEF6 |
| Dæmpet tekst | #5D6E85 | #93A3B8 |
| Linjer | #DCE6F3 | #243243 |
| Accent (knapper, aktiv, trin-numre) | #2F6BC6 (hover #2559A8) | #7FA8EE |
| Accent blød (valgt række, favorit-flise) | #D6E5F8 | #1F3352 |
| Smørgul (plus-mærke, "hold skærm tændt") | #FFD76A | #E9C25A |
| Fejl | #C2364F | #FF8FA3 |

Pastel pr. kategori (baggrund / tekst). Kategori nr. *i* i listen får `pal-((i+1) % 8)`, så den samme kategori altid har samme farve:
`p0` blå #D6E5F8/#1D3A63 · `p1` smørgul #FFF1C9/#5A4506 · `p2` mint #E3F3EA/#1E4B33 · `p3` rosa #FDE7EC/#6B2236 ·
`p4` lavendel #ECE8F8/#3A2C6B · `p5` fersken #FFE9D6/#5E3210 · `p6` aqua #DFF1F1/#1C4A4A · `p7` salvie #E9F0DC/#33421A
(De mørke varianter står i `:root` under `prefers-color-scheme: dark`.)

## Skrift
- Overskrifter: **Instrument Serif** (400), fx appnavn, opskriftstitel, sektionstitler og trin-numre "01, 02 …"
- Brødtekst og knapper: **Geist** (400/500/600/700)

## Mål
Radius: kort og fliser 16–20 px, knapper 14 px, chips og piller 999 px.
Spacing-skala: 4 / 8 / 12 / 16 / 24 / 32.
Ikoner: emoji til kategorier, enkle linje-SVG'er i topbjælken og kokkehue-knappen.

## Opskriftsvisningen – fokus på selve opskriften
- Topbjælken på en opskrift har ‹ 🏠 til venstre og ☀️ (hold skærmen tændt, gul når den er slået til), ♡ (favorit, rød når den er slået til), ✏️ (rediger) og ⋯ til højre. ⋯ åbner Del/eksportér, Lav en kopi og Slet (rød, nederst).
- Under titlen står kun én stille linje: kategori · tid · portioner.
- Derefter billede, ingredienser, fremgangsmåde, noter og originalfotos.
- Tags, "Bruges i" og kilde står som en lille grå sektion nederst.
- Ingen knapper eller ekstra chips mellem titel og opskrift. Nye funktioner på en opskrift skal ind i ⋯-menuen, medmindre de bruges mens man laver mad.

## Signatur-greb
- Bento-fliser i pastel med emoji, navn og antal
- Store serif-trin-numre i accentblå (01, 02 …) med tynde streger imellem
- Lille rund kokkehue-knap med gult plus

## Regler
- Accentblå kun på det vigtigste: primærknap, aktiv/valgt, trin-numre, links. Ikke på flader.
- Ingen brune eller creme-toner i selve appen. Madbillederne leverer de varme farver.
- Lister bruger mikrokort (billede · titel · tid og kategori · ♥), ikke tabeller.
- Brødtekst mindst 4.5:1 i kontrast, og touch-flader mindst 44 px.
- Nye skærme skal virke på telefon (~375 px), tablet (stående og liggende) og computer.
