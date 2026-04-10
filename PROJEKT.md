# Mit FOF – Vejledning til undervisere

> Projektfil til at tracke status, instruktioner og todos for HTML-guiden.

**Sidst opdateret:** April 2026

---

## 📋 Projektbeskrivelse

Selvstændig HTML-vejledning til undervisere på **mit.fof.dk** (FOF's digitale platform). Filen `vejledning.html` er self-contained (ingen eksterne afhængigheder) og kan åbnes direkte i en browser eller eksporteres til PDF via print-knappen.

**Sprog:** Dansk  
**Målgruppe:** Undervisere der skal bruge Mit FOF  
**Fil:** `vejledning.html` (~112.400+ tegn, selvstændig HTML)

---

## 🏗️ Arkitektur & Features

| Feature | Status | Beskrivelse |
|---------|--------|-------------|
| Søgefelt | ✅ | Live-søg med highlight + gul søgebanner på tværs af alle sektioner |
| Indholdsfortegnelse (TOC) | ✅ | Sidebar med collapsible grupper (▶ toggle, max-height animation) |
| Sektionsnavigation | ✅ | `body.sec-nav`: én sektion ad gangen. Hjemskærm med hero + kortgrid |
| Hjemskærm | ✅ | Hero (navy→teal gradient) + `.home-card`-grid med numre og beskrivelser |
| Auto-nummerering | ✅ | CSS counters – sektioner + trin auto-nummereres |
| Annoterede screenshots | ✅ | Pins (numrerede cirkler), highlights (bokse), legend (forklaring) |
| Lightbox | ✅ | Klik på billede → forstørret med overlays bevaret |
| Print/PDF | ✅ | Forsideblad (`.print-cover`), running header/footer, A4-layout |
| Mobile sidebar | ✅ | Hamburger-knap (#nav-toggle), drawer, backdrop, Escape lukker |
| Scroll-to-top FAB | ✅ | `#scroll-top` – vises ved scroll > 400px |
| Farvetema | ✅ | FOF's egentlige blå/navy-palette (fra screenshots) |
| Branding config | ✅ | CSS custom properties i `:root` |

---

## 📑 Sektioner – Status

### Sektion 1: Log ind på Mit FOF ✅ FÆRDIG
- **ID:** `#login`
- **Tag:** Konto & adgang
- **Trin:** 3 (login-side, bekræftelse, e-mail)
- **Billeder:** `Screenshot 2026-04-09 at 20.00.14.png`, `image.png`, `image copy.png`

### Sektion 2: Navigation (Forsiden) ✅ FÆRDIG
- **ID:** `#forside`
- **Tag:** Navigation
- **Trin:** 1 (dashboard-overblik med annoteret screenshot)
- **Billeder:** `teams_screen.png` (5 pins + legend)

### Sektion 3: Holdrum – dine hold ✅ FÆRDIG
- **ID:** `#holdrum`
- **Tag:** Hold
- **Trin:** 9
- **Billeder:** `holdrum_info.png`, `holdrum_filer.png`, `holdrum_attach_file.png`, `holdrum_moedegange.png`, `holdrum_deltagere.png`, `Holdrum_notifikationer.png`, `holdrum_send_email.png`, `holdrum_send_sms.png`, `holdrum_send_text_in_holdrum.png`

### Sektion 4: Deltagere ✅ FÆRDIG
- **ID:** `#deltagere`
- **Tag:** Brugere
- **Trin:** 2 (Deltageroversigt, Deltagerdetaljer)
- **Billeder:** `deltagere_liste.png`, `deltagere_example.png`
- **Ikoner:** øje (detaljer), blyant (rediger), fingeraftryk (impersonér)

### Sektion 5: Filer ✅ FÆRDIG
- **ID:** `#filer`
- **Tag:** Materialer
- **Trin:** 7 (Filer-oversigt, Upload ny fil, Kategorier, Opret kategori, Sektioner, Opret sektion, Ny sektion via upload)
- **Billeder:** `filer_filer.png`, `filer_upload_ny_fil.png`, `filer_kategorier.png`, `filer_kategori_opret_ny_kategori.png`, `filer_sektioner.png`, `filer_sektioner_opret_ny_sektion.png`, `filer_filer_opret_ny_sektion_via_fil_upload.png`
- **Særlige noter:**
  - **Sektion = påkrævet** for at en fil vises i holdrummet (`.warning`-boks tilføjet) ✅
  - **Kategori = valgfri** — kun underviserens eget organisationsværktøj, har ingen effekt på deltagernes visning ⚠️ FEJL I GUIDE — se åbne issues nedenfor
  - Layout-typer forklaret: Standard, Kompakt, Galleri, Karrusel
  - Tip om globalt filarkiv (filer kan genbruges på tværs af holdrum)

### Typiske arbejdsgange ✅ FÆRDIG (5 rejser)
- **ID:** `#brugerrejser` (vist som "Typiske arbejdsgange" i UI)
- **Rejser:**
  1. `#rejse-del-fil` — Del en fil til deltagere
  2. `#rejse-genbrug` — Genbrug filer på tværs af holdrum
  3. `#rejse-klargør-materialer` — Klargør materialer inden første mødegang
  4. `#rejse-opdater-dokument` — Opdater et dokument (ny version)
  5. `#rejse-onboarding` — Førstegangsbrug: kom i gang som underviser

### FAQ ✅ FÆRDIG
- **ID:** `#faq`
- **Spørgsmål:** 6
  1. Kan alle modtage SMS-notifikationer?
  2. Hvad er afsenderadressen på e-mails fra Mit FOF?
  3. Kan jeg dele den samme fil med flere holdrum?
  4. Jeg kan ikke finde en deltager under et specifikt hold
  5. Hvordan ser jeg, hvor mange der er tilmeldt et hold?
  6. Er der en grænse for, hvor store filer jeg må uploade?

---

## 🖼️ Billeder – Oversigt

| Fil | Brugt i | Status |
|-----|---------|--------|
| `Screenshot 2026-04-09 at 20.00.14.png` | Sektion 1 | ✅ |
| `image.png` | Sektion 1 | ✅ |
| `image copy.png` | Sektion 1 | ✅ |
| `teams_screen.png` | Sektion 2 | ✅ Annoteret (5 pins) |
| `holdrum_info.png` | Sektion 3 | ✅ |
| `holdrum_filer.png` | Sektion 3 | ✅ |
| `holdrum_attach_file.png` | Sektion 3 | ✅ |
| `holdrum_moedegange.png` | Sektion 3 | ✅ |
| `holdrum_deltagere.png` | Sektion 3 | ✅ |
| `Holdrum_notifikationer.png` | Sektion 3 | ✅ |
| `holdrum_send_email.png` | Sektion 3 | ✅ |
| `holdrum_send_sms.png` | Sektion 3 | ✅ |
| `holdrum_send_text_in_holdrum.png` | Sektion 3 | ✅ |
| `deltagere_liste.png` | Sektion 4 | ✅ |
| `deltagere_example.png` | Sektion 4 | ✅ |
| `filer_filer.png` | Sektion 5 | ✅ |
| `filer_upload_ny_fil.png` | Sektion 5 | ✅ |
| `filer_kategorier.png` | Sektion 5 | ✅ |
| `filer_kategori_opret_ny_kategori.png` | Sektion 5 | ✅ |
| `filer_sektioner.png` | Sektion 5 | ✅ |
| `filer_sektioner_opret_ny_sektion.png` | Sektion 5 | ✅ |
| `filer_filer_opret_ny_sektion_via_fil_upload.png` | Sektion 5 | ✅ |
| `landing_mit_fof.png` (3,9 MB) | — | ❌ Ikke brugt – evt. komprimer og brug som intro-billede |
| `mit.fof.dk_nova_resources_class-rooms_1162 (1).png` | — | ❌ Ikke brugt |

---

## ✅ Løste issues

### ✅ INDHOLDSFEJL: Kategori vs. Sektion — LØST (april 2026)
Guiden indeholder en faktuel fejl: den antyder at **kategori er påkrævet** ved filopload. Det er forkert.

**Korrekt logik:**
- **Sektion = påkrævet** → filen vises under den sektion i holdrummet (synlig for deltagere)
- **Kategori = valgfri** → underviserens eget organisationsværktøj, ingen effekt på deltagernes visning

**Steder der skal rettes (alle i `vejledning.html`):**
1. `#filer-upload` — selve upload-trinnet: tjek om kategori fremgår som påkrævet
2. `#holdrum-attach-file` — "Vedhæft fil til holdrum"-trin: samme problem
3. `#rejse-del-fil` trin 5 — "udfyld titel, beskrivelse, kategori og sektion" → markér kategori som valgfri
4. `#rejse-klargør-materialer` trin 1 — "opret en kategori" som første trin → bør være valgfrit/sekundært
5. `#rejse-opdater-dokument` — note om kategori som om det er påkrævet info

**Hvad billedet viser (holdrum-layout med sektioner):**  
Brugeren har vist et screenshot af holdrummet med: sektionsnavn som overskrift, "Besked fra underviseren" og en fil "Undervisningsplan" i listevisning. Dette bekræfter at **sektion** er det der strukturerer indholdet i holdrummet.

### 🟡 Ubrugte billeder
- `landing_mit_fof.png` — 3,9 MB, ikke brugt. Evt. brug som hero-billede eller slet
- `mit.fof.dk_nova_resources_class-rooms_1162 (1).png` — ikke brugt

### 🟡 BACKLOG.md
Se [BACKLOG.md](BACKLOG.md) for øvrige kendte fejl og platformsbegrænsninger.

---

## ✅ Gennemførte opgaver (historik)

| Opgave | Session |
|--------|---------|
| Sektion 1–5, Brugerrejser (×2), FAQ | Tidlige sessioner |
| Collapsible TOC-grupper | Session 2 |
| Intro-kort "Kom godt i gang" | Session 2 |
| Print/PDF-overhaul (A4, header/footer) | Session 2 |
| Fjern compact mode / "Hurtig oversigt" | Session 2 |
| Phase 6: focus rings, hover, FAB, mobile drawer, print forsideblad | Session 3 |
| Sektionsnavigation (ét skærmbillede ad gangen) | Session 4 |
| Hjemskærm: hero + home-card grid | Session 4 |
| Farvetema: FOF's egentlige blå/navy-palette | Session 4 |
| 3 nye arbejdsgange (klargør materialer, opdater dokument, onboarding) | Session 4 |
| Nav-bug fix: sub-anker → parent sektion, group-header toggle | Session 4 |
| Omdøb "Brugerrejser" → "Typiske arbejdsgange" (7 steder) | Session 4 |

---

## 🔧 Tekniske noter

### CSS-variabler (`:root`)
```css
--fof-teal: #3a8a82;
--fof-teal-dark: #2c6e68;
--fof-salmon: #e8917e;
--fof-bg: #f0f4f9;          /* kølig blå-grå baggrund (fra FOF screenshots) */
--fof-white: #ffffff;
--fof-text: #1e2535;        /* navy/mørk tekst */
--fof-muted: #8893a8;       /* blå-grå dæmpet tekst */
--fof-border: #dde4f0;
--sidebar-w: 260px;
--header-h: 64px;
```

### Sektionsnavigation
- `body.sec-nav` → alle `.guide-section` er `display:none`
- `body.sec-nav .guide-section.sec-active` → vis aktiv sektion
- `body.at-home` → vis intro-hjemskærm
- `activateSection(id, openGroup=true)` → finder parent `.guide-section` hvis id er sub-anker, sætter `sec-active`, scroller til sub-element
- `goHome()` → fjerner `sec-active`, tilføjer `at-home`

### Annotation-system
```html
<div class="img-wrap">
  <img src="billede.png" class="screenshot" alt="...">
  <span class="img-pin" style="top:20%; left:50%">1</span>
  <div class="img-highlight" style="top:10%; left:40%; width:20%; height:15%"></div>
</div>
<ol class="img-legend">
  <li>Forklaring af pin 1</li>
</ol>
```

### Vigtig arbejdsregel
Særlige tegn i dansk HTML kan få `replace_string_in_file` til at fejle. **Brug altid Python-script** som workaround:
1. `create_file` → `/tmp/fof_xxx.py` med `open(...).read()` / `.replace()` / `.write()`
2. `run_in_terminal` → `python3 /tmp/fof_xxx.py`

### Tilføj ny sektion
1. `<section class="guide-section" id="ID" data-searchable>` i `<main>`
2. `<li><a href="#ID">Titel</a></li>` i TOC
3. Hjemskærm-kort i `.home-grid`
4. CSS counters nummererer automatisk
