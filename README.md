# adventsaksjonen-nettside.github.io

Nettsiden til Adventsaksjonen: [www.adventsaksjonen.no](https://www.adventsaksjonen.no)

## Hvor ligger filene?

```
files/                          Filer til nedlasting (materiale.html)
├── felles/                     Gjenbrukes hvert år
│   ├── praktiske-dokumenter/   Regnskapsark, standplass, retningslinjer …
│   └── katekesemateriell/      Julequiz, kryssord …
├── 2026/                       Kun for aksjonen 2026
│   ├── kampanjemateriale/      Flyer, plakat, ID-kort …
│   └── katekesemateriell/      Presentasjoner, oppskrifter, infoskriv …
└── 2027/                       Samme inndeling, klar til bruk

images/
├── favicon/                    Nettleserikoner (ikke flytt)
├── felles/                     Gjenbrukes hvert år
│   ├── logoer/                 Adventsaksjonen, NUK, Innsamlingskontrollen
│   ├── utvalget/               Portretter til om-oss.html
│   └── aktiviteter/            Generelle bilder
├── 2023/ 2024/ 2025/           Bilder fra tidligere aksjoner (tidligere-aksjoner.html)
├── 2026/
│   ├── prosjektet/             Bilder til prosjektet.html
│   ├── organisasjonen/         Logoer/bilder til organisasjonen.html
│   └── aksjonen/               «Glimt fra årets aksjon» på index.html
└── 2027/                       Samme inndeling, klar til bruk
```

## Ny aksjon

1. Legg nye filer i `files/<år>/` og nye bilder i `images/<år>/`.
2. Oppdater lenkene i HTML-filene, f.eks. fra `files/2026/kampanjemateriale/…`
   til `files/2027/kampanjemateriale/…`. Lenken må være helt lik filnavnet,
   også store og små bokstaver.
   Bruk enkle filnavn: små bokstaver, tall og bindestrek, uten mellomrom og
   æ, ø, å (f.eks. `tenn-lys-for-pakistan.pdf`).
3. La lenker til `felles/` stå. De gjelder hvert år.
4. Søk etter det gamle årstallet i HTML-filene for å finne tekst og lenker som gjenstår.
5. Lag mapper for året etter. Git lagrer ikke tomme mapper, så de tomme
   mappene inneholder en `.gitkeep`-fil. Den kan slettes når mappen har innhold.
6. Legg den gamle aksjonen øverst i `tidligere-aksjoner.html`, og bytt ut bildene
   under «Glimt fra årets aksjon» på `index.html`. Gjør bildene mindre først
   (ca. 1200 piksler brede), så siden laster raskt.
