# CLAUDE.md for NDLA-eksport

Proof of concept som lagar ein samla PDF av alle artiklar i eit NDLA-fag ut frå ei sitemap-fil. Sjå README.md for detaljar.

## Formål og avgrensingar

- Mål: prøve ut ein samla, UU-tagga PDF av alle artiklar i eit NDLA-fag, med QR-kodar i staden for interaktivt innhald
- Proof of concept med lokal køyring. Ikkje eit produksjonsverktøy, og ingenting blir publisert automatisk
- Berre artiklar på `/e/` og `/r/` er med, ikkje fagsider (`/f/`)
- Skal berre lese frå ndla.no. Ingen innlogging og ingen skriving til NDLA-system. Eksterne kall er berre ndla.no (oEmbed og `article-iframe`) og miniatyrbilete og poster frå YouTube og Brightcove

## Køyring

- Oppsett (Python 3.10+, sidan koden brukar `X | None`): `python -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt && playwright install chromium`
- `python lag-pdf.py [sitemap-fil]` køyrer `eksport.py` og deretter `fiks-qr.py` på den nye eksportmappa. Med sitemap-fil som argument blir ho send vidare i `NDLA_SITEMAP`. Utan argument finn `eksport.py` `sitemap-f-*.txt` i mappa og spør om stadfesting, eller viser meny når det er fleire
- `python eksport.py` åleine gir PDF utan QR-etterbehandling
- `python fiks-qr.py [mappe]` set inn QR-kodar i ein eksisterande eksport utan å køyre alt på nytt. Flagg: `--rens`, `--debug` (listar lenker i dei 20 første sidene), `--regen-cover`, `--regen-toc` og `--regen-all` (lagar framside og/eller innhaldsliste på nytt og slår saman PDF-en). Utan mappe-argument tek `fiks-qr.py` den siste eksportmappa. `--regen-cover` tek valfritt ei fag-URL, som berre blir brukt når `toc.json` manglar
- Sitemap-filer hentar me frå https://ndla.no/sitemap.xml (ei tekstfil per fag, oppdatert om lag ein gong i veka)

## Struktur

- `eksport.py`: les sitemap, rendrar kvar artikkel (`/e/` og `/r/`, ikkje `/f/`) med Playwright til PDF, lagar framside og samlar alt. Lenker får `mtm_source=pdf-eksport&mtm_medium=<filnamn>.pdf`
- `fiks-qr.py`: PyMuPDF. Erstattar H5P, YouTube, Brightcove og andre iframes med QR-kodar (segno, lokalt) som peikar til artikkelen på ndla.no
- `lag-pdf.py`: wrapper som køyrer dei to over
- `build_cover_html`, `build_toc_html` og `_font_face_css` finst i både `eksport.py` og `fiks-qr.py` (for `--regen-*`). Endrar du framside eller innhaldsliste, rett begge stader
- `fonts/`: Source Serif 4 og Source Sans 3, lasta lokalt via `@font-face`. Manglar mappa, fell eksporten stille attende til systemfontar
- Utdata: `<fag>-yy-mm-dd/` med samla PDF, `toc.json` (titlar og fag-URL, som `--regen-*` i `fiks-qr.py` les) og `sider/` (`0000_cover.pdf`, `0000_toc.pdf` og ei PDF per artikkel, `0000.pdf`, `0001.pdf` og så vidare). Alt dette, og `sitemap-*.txt`, er i .gitignore

## Fallgruver

- `requirements.txt` brukar `>=` utan lockfil, så versjonar kan flytte seg mellom installasjonar
- Ingen testar eller lint i repoet. Test ei endring med éin eksport av eit lite fag og sjå resultatet i PDF-en
- `fiks-qr.py --rens` fjernar doble QR-kodar etter at skriptet vart køyrt to gonger
- Mappenamnet har berre dato, så ein ny eksport same dag av same fag skriv over den gamle. Då finn ikkje `lag-pdf.py` ei ny mappe og tek i staden den alfabetisk siste eksportmappa, som kan vere eit anna fag. Slett eller flytt den gamle mappa først
- Artikkel-URL kan ligge på ei anna side enn embed-boksen, derfor skannar `fiks-qr.py` i to omgangar
- PDF-en brukar `tagged=True` for UU. Valider med PAC etter endringar i rendering
- Eksporten er avhengig av ndla.no (oEmbed og `article-iframe`). Endringar i NDLA si markup kan bryte rendering
- `*.pdf` er i .gitignore, også `POC-fageksport-readme.pdf`

## Reglar

- Bruk git med små, tydelege commits, og aldri push direkte til `master`. Bruk eiga grein og PR
- Trygg .gitignore, ingen hemmelegheiter eller tokens i repoet
- Sikkerheit: sjå gjennom `git diff --cached` etter nøklar, tokens og passord før kvar commit. Ikkje lim hemmelegheiter inn i commit-meldingar, PR-ar eller issues. Repoet har ingen nøklar og skal halde det slik
- Ikkje set inn innhald frå ekstern kjelde (URL-ar frå sitemap og `src` på iframes) med `innerHTML`, `eval` eller `document.write` utan escaping. Dette gjeld `EMBED_JS` (`box.innerHTML` med `src`, `poster` og lenke frå sida), footer-bolken i `render_to_pdf` (URL-en går inn i ein JS-streng via f-streng, og berre `'` blir byta ut, så `"`, `<`, `\` og linjeskift gir feil eller injeksjon) og `build_toc_html` og `build_cover_html` (titlar, beskriving og bilete-URL frå oEmbed og OG-metadata set rett inn i HTML, i begge filene). Bruk ekte escaping om du rører dei
- Sitemap-fila er ein tillitsgrense: `eksport.py` filtrerer berre med `"/e/"` eller `"/r/"` som delstreng og set URL-en uendra inn i `https://ndla.no/oembed?url=...` utan `quote`. Bruk berre sitemap-filer frå https://ndla.no/sitemap.xml. Ved endring: godta berre URL-ar som startar med `https://ndla.no/` og URL-kod parameteren
- Repoet er offentleg. Secret scanning og push protection er av i GitHub, G bør skru dei på (Settings, Code security).
- Oppdater README.md når noko endrar seg
- Bruk /ndla-brand for UI. Fargar i eksporten: Kunnskap `#2A1C5E`, Motivasjon `#C8A4F7`, lenker `#004785`
- Skriv nynorsk, utan tankestrek, bruk «me» og «K.I.»
- Gjer berre det som er bede om, kvar endra linje skal følgje av oppgåva
