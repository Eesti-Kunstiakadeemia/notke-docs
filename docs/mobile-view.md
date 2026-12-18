# Mobiilivaade (2026-09-04)

Kokkuvõte IIIF-vaaturi ja külgriba/drawer mobiiliparandustest. Testid:
**tests/mobile-view.spec.ts** (päris brauseri
Playwright e2e testid — vt "Testimine" allpool).

---

## 1. IIIF-vaaturi kontrollid (zoom, choice-slider)

### Duplikaat-ID-d zoom-nuppudel

Iga canvas'e `CanvasView` jääb DOM-i alles pärast külastamist (peidetud
`display:none`-ga, mitte unmount'itud — nii säilib OSD tile-cache canvas'te
vahel vahetades). Aga `openSeadragonConfig.zoomInButton`/`zoomOutButton`/jt
olid lihtsad string-ID-d, jagatud kõigi canvas'te vahel — iga mount'itud
canvas renderdas nupu literaalse `id="osd-zoom-in"`-iga. Brauseri
`getElementById` (mida OpenSeadragon kasutab klõpsu-kuulaja sidumiseks)
lahendab duplikaat-ID alati DOM-i **esimeseks** vasteks — nii et ainult
esimesena külastatud canvas'e nupud töötasidki kunagi.

**Fix:** `src/components/IIIFImageFromManifest.tsx`
— `canvasOpenSeadragonConfig` lisab igale ID-le `-${canvasIndex}` sufiksi.
CSS selektorid muudeti `#osd-zoom-in` → `[id^="osd-zoom-in"]`
(`src/styles/global.scss`).

### Choice-slider kattus zoom-nuppudega

`.iiif-choice-slider`'i parem serv oli fikseeritud protsent (`right: 30%`),
mis ei arvestanud zoom-nuppude tegelikku pikslilaiust ega nende endi
`right: 24px` nihet. Mõõdetakse nüüd runtime'is tegelik kontrollide laius
(`IIIFImageFromManifest.tsx`
`useEffect` + `ResizeObserver`/`MutationObserver`), skoop on canvas'e enda
`.iiif-choice-stack` (mitte jagatud `.iiif--img` juur — viimane oleks
vahel valinud vale, peidetud canvas'e kontrollid).

> **Järelmärkus (2026-09-07, issue #41):** i-nupu töö lisas Choice Image
> body'dele `label`-i (`directus_files.title`), mille choice-liugur hakkas
> kihi-siltidena kuvama (varem tühi). Pikad pealkirjad lükkasid liuguri
> uuesti zoom-nuppude peale. `.iiif-choice-label` sai `max-width` +
> `text-overflow: ellipsis`; kaetud testiga `mobile-view.spec.ts`
> ("a long choice-layer label … is truncated"). Vt
> [docs/info-popover.md](info-popover.md).

### Rõhtvaates jäid zoom-nupud ekraanist välja

`.clover-iiif-image-openseadragon`'il oli fikseeritud `min-height: 400px`
— lühemas (nt rõhtasendis mobiili) vaateaknas kui 400px lükkas see konteineri
tegelikust vaateaknast kõrgemaks, ja `bottom: 24px` positsioneeritud
zoom-nupud jäid nähtava ala alla. Fix: `min-height: min(400px, 100%)`.

### Kolmanda teegi CSS võidab meie nupu-stiile

`aleph-r3f` (3D vaaturi pakett) veab kaasa täieliku Tailwind preflight'i
(`vendor/aleph-r3f-dist/style.css`),
mis laetakse **iga** lehe peale (mitte ainult 3D lehtedele), hiljem kui
meie enda `global.scss`. Võrdse spetsiifilisuse korral võidab hilisem
reegel — see nullis meie zoom-nuppude tausta/piiri/`box-sizing`/SVG-värvi.
Fix: `!important` kriitilistele omadustele + `box-sizing: content-box`
kompensatsioon (deklareerime 38px, mitte 40px, kuna Clover'i nupp lisab
1px piiri mõlemale poole `content-box` peale). Vt kommentaare
`global.scss`'is `[id^="osd-zoom-in"]` reeglite juures.

---

## 2. Kaks täisekraan-drawer'it mobiilis

Mobiilis katab **kumbki** külgriba kogu ekraani avanedes:
- **Vasak** (`.sidebar`, `IIIFSidebarAnnotations.tsx`) — ikonograafia/
  uurimismeetodite tekst, avaneb `.sidebar-close` nupuga.
- **Parem** (`.iiif-nav.is-nav-open`, `IIIIF.astro`) — "Vali uurimismeetod"
  siblings-valik (nt röntgen vs foto), avaneb `#iiif-nav-toggle` nupuga.

### TAGASI ja teise poole avamisnupp peavad peituma

Kui kumbki drawer on lahti, kattis "TAGASI" link sisu ja teise poole
avamisnupp jäi üleliigseks. Fix `global.scss`'is:
```scss
.sidebar-layout:not(.sidebar-collapsed) .iiif-nav-back,
.iiif-nav.is-nav-open .iiif-nav-back { display: none !important; }

.sidebar-layout:not(.sidebar-collapsed) .iiif-nav-toggle { display: none !important; }
```

### Kahepoolne koordinatsioon (ühe avamine sulgeb teise)

Kumbki pool haldab **oma** olekut ise (vasak: React `isCollapsed` state;
parem: vanilla `classList.toggle("is-nav-open")`) — koordinatsioon käib
custom DOM event'idega (`iiif-sidebar-open` / `iiif-nav-open`), mitte otsese
teineteise state'i muutmisega:
- `IIIFSidebarAnnotations.tsx` dispatch'ib `iiif-sidebar-open`, kui avaneb
  (ainult mobiilis, `isMobileViewport()` guard), ja kuulab `iiif-nav-open`-i
  enda sulgemiseks.
- `IIIIF.astro`'i inline script dispatch'ib `iiif-nav-open`, kui avaneb,
  ja kuulab `iiif-sidebar-open`-i enda sulgemiseks.

### Pointer-events, mitte z-index

3D-vaaturi (WebGL/`aleph-r3f`) lehtedel blokeeris avatud parem drawer
klõpsud vasaku avamisnupu peal, isegi kui viimase `z-index` oli kõrgem
(501 vs 500). **See ei olnud z-index probleem** — kontrollitud otse
`document.elementFromPoint`-iga ja z-indexi tõstmine 99999-ni ei muutnud
midagi. Fix: `pointer-events: none` avatud drawer'i konteinerile, `auto`
tagasi ainult päris interaktiivsele sisule (toggle-nupp, `<ul>`, pealkiri).

### Regressioon: mobiili-stiil lekkis desktop'i

`.sidebar-title`'i `font-size`/`color` ja `.iiif-nav-title`'i vaikimisi
nähtavus kirjutati algul **baas-reeglile** (väljaspool `@media (max-width:
$bp-lg)`), mitte mobiili-scoped reeglile — mõlemad lekkisid seetõttu
desktop-vaatesse (pealkiri muutus 16px punaseks kõikjal; "Vali
uurimismeetod" pealkiri+ikoon ilmus desktop'i väiksesse `.iiif-nav`
hõljuvasse nurgakasti, kuhu see polnud kunagi mõeldud). Parandatud —
baasreeglid taastatud, mobiili-spetsiifilised väärtused liigutatud
`@media`-päringu sisse. **Regressioonitest olemas**, vt allpool.

---

## Testimine

**tests/mobile-view.spec.ts** — päris
brauseri Playwright e2e testid (`page.goto()`, päris klõpsud, renderdatud
CSS-i kontroll `getComputedStyle`/`toHaveCSS` kaudu). See on erand
`notke-app`'i muidu puhta fixture-põhise ühiktesti-mustrist (vt
[testing.md](testing.md)) — CSS/media-query scope,
kolmanda teegi specificity-sõjad ja drawer'ite klõpsu-koordinatsioon pole
verifitseeritavad ilma päris renderduseta.

| Testirühm | Mida kontrollib |
|---|---|
| `OSD zoom controls — unique ids per canvas` | Iga mount'itud canvas saab unikaalse zoom-nupu ID, ja zoom-in klõps mitte-esimesel canvas'el päriselt suumib (mitte vaikiv no-op). |
| `choice-slider positioning` | Slider ei kattu zoom-kontrollidega (gap ≥ 0). |
| `OSD button styling survives third-party CSS overrides` | Zoom-in nupp on 40×40px valge (mitte Clover'i vaikimisi 36px tume). |
| `mobile drawer coordination` | TAGASI ja teise poole avamisnupp peituvad õigesti; ühe drawer'i avamine sulgeb teise **päris (mitte forced) klõpsudega** — see püüaks kinni pointer-events bugi, kui see tagasi tuleks. |
| `mobile nav-link sizing` | Parema drawer'i lingid on sisu-laiused, ilma raamita (mitte täislaiused/bordered). |
| `drawer title styling — desktop vs mobile scoping` | Regressioonitest: desktop'il jääb `.sidebar-title` 24px/vaikevärviks ja `.iiif-nav-title` täiesti peidetuks; mobiilis on mõlemad 18px punased. |

**Eeldused käivitamiseks:** `playwright.config.ts` käivitab dev-serveri ise
(`webServer`), aga see vajab `.env.local`-is (või CI secrets'ina)
`DIRECTUS_URL`/`DIRECTUS_TOKEN`/`IMAGE_SERVER` — testid renderdavad päris
Directus-sisu (avaldatud lehed `/linnahall` ja `/3d-test`, tokenit ei
vaja). Fail käivitub failitasandil jadamisi
(`test.describe.configure({ mode: "serial" })`) — paralleelsed töölised
tekitasid live Directus'e vastu koormusest tulenevaid vahelduvaid 404-sid.

```bash
npx playwright test tests/mobile-view.spec.ts
```

---

## 4. Drawer'ite ikoonid ja punased aktsendid (issue #75)

Mobiilis (`@media (max-width: $bp-lg)`; desktop muutmata):

- **Avamisnupud:** suletud olekus punane ikoon — vasakul raamat
  (`public/icons/icon-research-methods-book.svg`),
  paremal kihid (`icon-choose-method-layers.svg`).
  Avatuna jääb sulgemisnool (sama pööramisloogika), aga nupp on punane, nool
  valge ja äärt pole (`.is-open` klass; paremal seab selle `IIIIF.astro` inline skript).
- **H2 pealkirjad:** 18px (varem 16px), ees sama ikoon (vasak: raamat,
  parem "VALI UURIMISMEETOD": kihid).
- **Vasak külgriba:** `.iiif-sidebar-tabs` ääred ja kerimisriba punased (varem mustad).

Testid: `mobile drawer icons and red accents` failis `tests/mobile-view.spec.ts`.

**Järeltäiendus (issue #75):** drawer'i pealkiri (vasak ja parem) on 64px kõrge
(24px ülaserv + 40px rida), nii et selle keskjoon kattub nupu (top 24, 40px)
keskjoonega; vahe pealkirja (h2) ja esimese punkti (ul) vahel täpselt 67px. Parema drawer'i
viimane punkt on "Avalehele" (`m.home`, `messages/*.json`; must paks tekst, punane
maja-ikoon, link `withLocalePrefix("/")`), nähtav ainult mobiili drawer'is.

## 5. Annotatsioonile klõpsamine avab mobiilis külgriba

Vaaturid (`IIIFImageFromManifest.tsx`, `AlephIIIF.tsx`) kutsuvad annotatsiooni
klõpsul `switchSidebarTab("methods", anchor)` (`iiifswitchtab` sündmus). Töölaual
on külgriba niikuinii nähtav, aga mobiilis on see vaikimisi kinni, nii et
klõps ei teinud midagi nähtavat. Nüüd `IIIFSidebarAnnotations.tsx` avab mobiilis
külgriba ja keerib pärast renderit (`pendingAnchor` + efekt) valitud
annotatsioonini Uurimismeetodid-tabis. Test: `mobile: clicking an annotation
opens it in the sidebar` (`tests/mobile-view.spec.ts`, fikstuur `/PV-V1-T1-U-NIR`).

**Täpsus (issue #76 järeltäiendus):** `scrollIntoView({block:"center"})` asendati
konteineri enda kerimisega, mis paneb annotatsiooni ülaserva ~12px skrolleri
ülaserva alla (ankur on nullkõrgusega `<div>`, keskele kerimine jättis sisu
pooleldi ekraanist välja). Lazy-pisipildid ankru kohal laadivad pärast kerimist ja
nihutasid sisu, seega joondust korratakse (`ResizeObserver`) kuni 1,5 s või
kuni kasutaja ise kerima hakkab.
