# ETIC-web — site static

Copie statică, publicabilă pe GitHub Pages, a site-ului **https://etic.tf** — comunitatea virtuală a
proiectului *E.T.I.C. – Educație Timpurie Incluzivă și de Calitate* (cod SMIS 2014+: 128215,
POCU 2014–2020, beneficiar Ministerul Educației; parteneri UAV Arad, Universitatea din Pitești, USV Suceava).

Site-ul original rulează pe WordPress + Divi. Aici, **toate cele 12 pagini** sunt într-un singur fișier
`index.html`, fără WordPress, fără jQuery și fără apeluri către etic.tf — doar fișiere găzduite în acest repo.

## Structură

```
index.html          site-ul complet: CSS-ul temei (încorporat), fonturile (încorporate base64),
                    cele 12 pagini și JavaScript-ul propriu (rutare, meniu, galerii, cărți PDF…)
uploads/            imaginile și cele două filme (structura originală an/lună din wp-content/uploads)
documente/          cele 15 PDF-uri din modulul „3D FlipBook” (ghiduri, prezentări, comunicat)
documente/coperti/  coperta fiecărui PDF (JPEG), afișată în grila de pe pagina Resurse
lib/                pdf.js 3.11 (Apache-2.0) — randarea PDF-urilor ca „răsfoitor” de carte
.nojekyll           dezactivează Jekyll pe GitHub Pages
```

## Paginile

Rutarea se face prin hash, ca să existe un singur fișier HTML:

| Pagina | Adresa |
|---|---|
| Prezentare (acasă) | `index.html` sau `index.html#prezentare` |
| Resurse | `#resurse` |
| Materiale educaționale | `#materiale-educationale` |
| Rezultate | `#rezultate` |
| CNSET | `#cnset` |
| Noutăți / Evenimente | `#evenimente` |
| Activități | `#activitati` |
| Media | `#media` |
| Grup țintă | `#grup-tinta` |
| Cunoaște echipa | `#cunoaste-echipa` |
| Obiective | `#obiective` |
| Contact | `#contact` |

## Funcționalități reimplementate (JavaScript propriu, fără biblioteci)

- **meniul DiviMenu** (butonul „MENIU”, butoanele rotunde cu pictograme, pagina activă marcată, versiunea de telefon)
- **galeriile-slider** (Reggio Emilia, focus-grupurile, CNSET): săgeți, puncte, derulare automată, gesturi
  pe telefon și **lightbox** la click (stilul Magnific Popup al temei)
- **acordeoanele** de pe pagina Activități
- **caruselele de sigle** din antet și subsol
- **cărțile PDF** (în locul plugin-ului comercial 3D FlipBook): grila de coperte de pe Resurse și comunicatul
  încorporat pe Evenimente se deschid într-un răsfoitor cu două pagini, animație de întoarcere a foii,
  miniaturi, zoom, ecran complet, descărcare; tastatura ← → Esc, gesturi pe telefon
- **filmul de prezentare** și **filmul de pe Materiale educaționale** (player nativ HTML5)
- **formularul de contact**: validează câmpurile și deschide mesajul în programul de e-mail al vizitatorului
  (`mailto:`). Adresa de destinație se setează în `index.html`, constanta `CONFIG.CONTACT_EMAIL`
  (este goală la început — fără server nu există altă cale de trimitere).
- **harta Google** (Contact) și **pagina de Facebook** (Evenimente) rămân încorporate ca iframe-uri externe.
- **butonul „sus”** al temei.

## Statisticile

1. **Contorul de vizualizări de pe fiecare pagină** („N vizualizări în total, M vizualizări astăzi” — plugin-ul
   *Page Views Count*). Valorile reale au fost citite din API-ul etic.tf la 30.12.2026 și sunt pornirea
   contorului (`CONFIG.VIEWS_BASE`, pe id-ul WordPress al paginii). Neavând server, pagina adună peste ele
   vizitele proprii ale fiecărui browser (localStorage) — un contor local, nu unul global.
2. **Statisticile de trafic (Umami, stats.etic.tf)** — același script și același `data-website-id` ca pe
   etic.tf, deci vizitele pe copia de pe GitHub Pages se adună în același panou Umami. Se dezactivează
   golind `CONFIG.STATS_SCRIPT` în `index.html`. Pentru rutarea prin hash, fiecare schimbare de pagină
   este trimisă ca vizualizare (`umami.track()`).

## Publicare pe GitHub Pages

Settings → Pages → *Deploy from a branch* → ramura `main`, folderul `/ (root)`.
Pagina va fi servită la `https://chiuta.github.io/ETIC-web/` (sau pe domeniul propriu, adăugând `CNAME`).

PDF-urile se randează cu pdf.js, deci site-ul trebuie servit prin HTTP(S); deschis direct ca fișier
(`file://`) totul funcționează în afară de răsfoitorul PDF (rămân legăturile de descărcare).

## Cum a fost construit

`index.html` este asamblat automat dintr-o oglindă a etic.tf: CSS-ul temei Divi (GPL) și al modulelor este
păstrat ca atare (cel specific fiecărei pagini este izolat cu `body.pg-<pagina>`), fonturile Open Sans /
ETmodules / Font Awesome sunt încorporate, imaginile sunt mutate în `uploads/`, iar JavaScript-ul este scris
de la zero. Textele, imaginile și documentele aparțin proiectului E.T.I.C. și partenerilor săi.
