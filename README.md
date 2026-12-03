# Bezetting abdomenradiologie (Amsterdam UMC)

Een MT-overzicht en twee dashboards over de FTE-bezetting van stafleden en fellows in de groep Abdomen,
op basis van het Medspace-rooster (week 1 2023 t/m week 44 2026).

- **[MT-overzicht](index.html)**: in één scherm hoe de sectie ervoor staat: kerncijfers, signalen en trend.
- **[Bezetting abdomenradiologie](bezetting.html)**: interactief overzicht van FTE per taak per periode.
- **[Analyse verslag – retrospectief](analyse.html)**: analyse van de tijd voor abdomen verslag 2023–2026, met vergelijking van jaren of zelfgekozen periodes, spoeddekking en afwezigheid.
- **[Analyse verslag – prospectief](vooruitblik.html)**: geplande verslagcapaciteit nov–dec 2026 t.o.v. eerdere jaren en sep–okt 2026 (planning, stand 8 november 2026).
- **[Productie per FTE](productie.html)**: onderzoeken per modaliteit (abdomenradioloog of -fellow als auteur) afgezet tegen ingezette FTE, klinische FTE (zonder academische tijd, organisatie en Bonaire), contract-FTE, verslag-FTE en echo-FTE, met een rekensom en uitsplitsing die laat zien of een verandering door de productie of door de FTE komt; ongewogen en gewogen met NVvR-normtijden 2026, plus een subanalyse van de CT- en MR-herbeoordelingen per ingezette FTE en het werk tegenover de norm (normuren plus herbeoordelingen gedeeld door de klinische uren zonder MDO, standaard 40 uur per FTE-week, instelbaar). Opent in normuren. Jan 2024 – okt 2026.
- **[Verbanden](verbanden.html)**: scrollverhaal over welke verbanden tussen productie (werktijd volgens NVvR-normtijden) en FTE standhouden: per maand en jaar-op-jaar, de beste noemer, de rekensom, verandering per persoon met onzekerheid, het moment van de daling (met permutatietoets), per soort onderzoek en alle verbanden op een rij. Daaronder alle conclusies, begrippen en de statistiek. Rekent in de browser uit dezelfde CSV's.
- **[Het verhaal](verhaal.html)**: scrollverhaal in gewone taal voor het MT: productie, van aanstelling naar klinische tijd, samenstelling van het rooster, productie tegen klinische tijd, de rekensom t.o.v. vorig en eerste jaar in werktijd (NVvR-normtijden, hoofdmaat) en in aantal onderzoeken, met MDO en fellows als bandbreedte, onderzoeken, per persoon per soort onderzoek, rustige maanden, herbeoordelingen en wat we niet weten.
- **[Tijdsbesteding fellow](fellow.html)**: hoe de tijd van de abdomenfellow (0,8-aanstelling, start nov 2025) verdeeld is over abdomenwerk, wetenschap, diensten en afwezigheid; nov 2025 – okt 2026 gerealiseerd, nov–dec 2026 planning.

Online via GitHub Pages: https://jwk-md-rad.github.io/AbdAUMC/

## Wachtwoord

De inhoud van de pagina's en de data staan **versleuteld** in deze repo (AES-256-GCM,
sleutel afgeleid van het wachtwoord met PBKDF2-SHA256, 600.000 rondes). Zonder
wachtwoord zijn de cijfers, teksten en de CSV niet leesbaar, ook niet in de broncode
op GitHub. Na het inloggen ontsleutelt de browser alles lokaal.

- Het wachtwoord geldt per tabblad; met *Onthouden op dit apparaat* blijft het bewaard.
  *Uitloggen* (bovenaan de pagina) wist het weer.
- De beveiliging is zo sterk als het wachtwoord: kies een lange zin, niet een kort woord.
- Wachtwoord wijzigen = opnieuw bouwen (zie hieronder) met het nieuwe wachtwoord.
  Wie het oude wachtwoord kent, kan oude versies uit de git-geschiedenis nog openen.

### Tweede wachtwoord (Tijdsbesteding fellow)

`fellow.html` en de fellowdata hebben een **eigen wachtwoord**. Ze zijn versleuteld met een aparte
sleutel; de bronnen staan in `src-fellow.enc` (niet in `src.enc`). Met het algemene wachtwoord zijn
ze niet te openen.

```sh
# bouwen: beide wachtwoorden meegeven (anders vraagt het script erom)
SITE_PASSWORD='…' SITE_PASSWORD_FELLOW='…' node tools/build.mjs
# bronnen terugzetten, inclusief de fellowbestanden
SITE_PASSWORD='…' SITE_PASSWORD_FELLOW='…' node tools/build.mjs --unpack
```

## Structuur

| Pad | Inhoud |
| --- | --- |
| `index.html`, `bezetting.html`, `analyse.html`, `vooruitblik.html`, `productie.html`, `verbanden.html`, `verhaal.html`, `fellow.html` | Wachtwoordscherm; de inhoud staat versleuteld in `data/` |
| `data/*.enc.js` | Versleutelde pagina-inhoud en data (rooster 2023–okt 2026 en de planning nov–dec 2026) |
| `src.enc` | Versleutelde kopie van de leesbare bronnen (`src/`), zonder de fellowbestanden |
| `src-fellow.enc` | Fellowbronnen, versleuteld met het tweede wachtwoord |
| `assets/gate.js` | Ontsleutelt na het inloggen |
| `assets/dash.js` | Kleine data-laag die de CSV inleest en de grafieken tekent |
| `assets/theme.css` | Kleuren en opmaak (licht en donker) |
| `assets/d3.v7.9.0.min.js` | d3 v7.9.0 (ISC-licentie), voor de grafieken |
| `tools/build.mjs` | Bouwt en versleutelt de site (Node 18+, geen extra pakketten) |

## Bijwerken

De leesbare bronnen staan in `src/`, dat **niet** in git staat (zie `.gitignore`).

```sh
# 1. Bronnen terugzetten uit src.enc (vraagt om het wachtwoord)
node tools/build.mjs --unpack

# 2. Pas src/index.html, src/bezetting.html, src/analyse.html, src/vooruitblik.html, src/productie.html,
#    src/bezetting-abdomen-2023-2026.csv, src/productie-modaliteit-abd.csv, src/productie-herbeoordeling.csv,
#    src/vooruitblik-nov-dec-2026.csv (geplande weken; niet in de hoofd-CSV zetten),
#    src/fellow.html of src/fellow-tijdsbesteding.csv aan

# 3. Opnieuw versleutelen en de pagina's bouwen (vraagt om het wachtwoord)
node tools/build.mjs

# 4. Committen en pushen (src/ blijft buiten git)
```

Lokaal bekijken: start een webserver in de repo (bijv. `python3 -m http.server`)
en open http://localhost:8000.

## Werkwijze in het kort

Eén dagdeel (ochtend of middag op een werkdag) telt als 0,1 FTE; een dagdeel met twee taken telt half voor elk.
Avond-, nacht- en weekenddiensten staan apart, in dagdelen. Het rooster is planning, geen productie.
Zie de secties *Werkwijze* en *Kanttekeningen* op de pagina's.

## Productiedata vervangen

De pagina *Productie per FTE* rekent alles in de browser uit `src/productie-modaliteit-abd.csv` en
`src/productie-herbeoordeling.csv` (herbeoordelingen CT en MR, bovenop de productie);
er staan geen cijfers vast in de pagina. Nieuwe productiedata inladen:

1. Zet de nieuwe exports neer onder dezelfde namen.
2. Vorm: één rij per maand, eerste kolom de maand, daarna één kolom per modaliteit met aantallen.
   Maanden als `jan.-2024`, `mei-24`, `januari 2024`, `2024-01` of `01-2024`; scheidingsteken `;`, `,` of tab.
   Een kolom *Totaal* wordt genegeerd; een nieuwe modaliteit krijgt standaard 10 minuten normtijd.
3. Zijn de data voorlopig, zet dan `VOORLOPIG = true` bovenaan het script in `src/productie.html`
   en `PROD_VOORLOPIG = true` in `src/index.html`; dan staat er een melding op de pagina.
4. Bouwen met `node tools/build.mjs`, committen en pushen.

Alleen maanden met zowel productie als een volledig gerealiseerd rooster tellen mee; een duidelijk
onvolledige laatste maand (minder dan de helft van het mediane maandtotaal) valt automatisch af.
Onder *Data-controle* op de pagina staat wat er is ingelezen en weggelaten.

De NVvR-normtijden (minuten per modaliteit) staan bovenaan het script in `src/productie.html` (`NORM`)
en, voor de tegel op het overzicht, in `src/index.html` (`NORMMIN`). Lezers kunnen ze op de pagina
aanpassen; dat geldt alleen in hun eigen browser.

`fellow.html` is met een eigen wachtwoord versleuteld; de link *Productie per FTE* is direct in het
gebouwde `fellow.html` gezet. Voeg hem ook toe aan `src/fellow.html` bij de volgende fellowbuild.
