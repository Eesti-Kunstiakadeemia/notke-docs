# Info ("i") nupp + popover (2026-09-07, täiendatud 2026-09-29)

Taaskasutatav i-nupp ja popover IIIF-vaaturi navigatsioonis, TAGASI-nupust
vasakul (desktop). Popover kuvab aktiivse kujutise **pealkirja** ja rea
**"Autor: <nimi>, <kuupäev>"** — üks plokk kujutise kohta (IIIF Choice puhul
üks plokk kihi kohta). Sama komponent on mõeldud hiljem taaskasutamiseks
fotode metaandmete eraldi paneelil (issue #28).

**Nupp on nähtav niipea kui kujutisel on ÜLDSE midagi näidata — pealkiri VÕI
autor VÕI kuupäev** (issue #56, jätk #41-le). Kui autorit/kuupäeva pole, aga
pealkiri on, kuvab popover ainult pealkirja, ilma "Autor:"/"Kuupäev:"
reata. Nupp on peidus ainult siis, kui tõeliselt EI OLE midagi näidata (pole
pealkirja fallback-ahelas ega autorit/kuupäeva) — vt "Lahtine küsimus" allpool.

Issue: #41,
#56 (title-only
fallback).
Testid: **tests/info-popover.spec.ts** +
manifesti-ehitamise osa
**tests/iiif-manifest-thumbnails.spec.ts**.

---

## 1. Kust metaandmed tulevad

Metaandmed elavad **IIIF-manifestis**, painting **`body`** (Image / Model)
tasandil — sama koht kui `requiredStatement`. Manifesti ehitab
`src/utils/directusPageManifest.mjs`.

| IIIF väli | Allikas (Directus) | Märkus |
|---|---|---|
| `body.label` | Tavapilt: `directus_files.title`. **IIIF Choice kiht: AINULT** `manifest_items.translations` `file1`/`file2` (issue #54) — tõlke puudumisel pole `label`-it üldse, `directus_files.title` **ei ole** Choice kihil fallback | tavapildi pealkiri (ja Choice-liuguri kiibi tekst); **Choice-kihi popoveri pealkiri EI kasuta seda** — vt `body.title` allpool |
| `body.title` | **Ainult Choice kiht.** `buildImageBody()`-lt päritud title-põhine `label` (`directus_files.title`), salvestatud enne kui `buildImageCanvas()` selle liuguri-sildiga üle kirjutab/kustutab | popoveri ploki pealkiri Choice kihi puhul (issue #56 järelparandus) — kujutise oma nimi, mitte liuguri tõlgitud silt |
| `body.metadata[]` → *Autor* | `directus_files.creator` | `{ label: {et:["Autor"],en:["Creator"]}, value: {none:[...]} }` |
| `body.metadata[]` → *Kuupäev* | `directus_files.date` | **kujutise loomise kuupäev**; vaba-teksti string, läheb manifesti muutmata (lubab "u. 1930") |
| `canvas.requiredStatement` + `body.requiredStatement` | `directus_files.creator` | atributsioon/õigused, mida vaatur *peab* näitama — **muutmata jäetud**; popoveris ei kuvata |

`directus_files` peal on `creator`, `date`, `title` — `creator`/`title` on
igal pool, `date` on **custom väli, mida iga Directus pole veel sünkinud**.
`getDirectusPageFields()` pärib faili alamvälju `file.*` / `file2.*`
**metamärgiga** (mitte nimekirjana): kui nimetada väli, mida mõni Directus ei
tunne, 403-b Directus **kogu lehepäringu** → iga manifest 404. Metamärk
degradeerub — puuduv väli lihtsalt puudub vastusest. (Sama `fetchFilesById`-s:
`/files?fields=*`.) `creator` ega `date` **ei ole tõlgitav** → `value` on
keeleneutraalne (`{ none: [...] }`), lokaliseeritud on ainult label.

### `buildFileMetadata(file)`

Uus puhas helper. Võtab **ühe** Directuse faili, tagastab `metadata` massiivi
(`Autor`, `Kuupäev`; tühjad väljad vahele; kõik tühi → `undefined`). Elab
resource'i (`body`) peal, mitte canvas'e küljes — nii kannab IIIF Choice canvas
iga kihi autori/kuupäeva **selle kihi enda kujutisega** (`body.items[i].metadata`),
lihtsate labelitega (`Autor` / `Kuupäev`); kihi-eristus tehakse alles popoveri
kuvamisel. `buildImageBody` lisab ka `body.label` faili `title`-st — Choice
kihtidel kustutab `buildImageCanvas()` selle jälle, kui tõlget pole (vt
allpool "Tõlgitav kihi-silt"); tavapildil jääb see alles.

`canvas.metadata` **ei seata** (ega tõuse manifesti-tasandile — manifesti
`metadata` = lehe ikonograafia/uurimismeetodid).

### Choice-liuguri silt

`body.label` lisamine tähendab, et `IIIFImageFromManifest.tsx` choice-liugur
kuvab kihi-silte. `.iiif-choice-label` sai `max-width` + `text-overflow:
ellipsis` (`global.scss`) — pikk silt muidu
lükkab liuguri zoom-nuppude peale (algselt `directus_files.title`
regressioonina avastatud ja parandatud; issue #54 järel testitakse seda
tõlgitud sildiga, vt allpool).

**Tõlgitav kihi-silt (issue #54):** `directus_files.title` on faili enda
üldnimi (jagatud, kus iganes seda faili kasutatakse), pole tõlgitav ja on
tihti failinimest tuletatud ning liiga pikk. `manifest_items` sai
per-Choice-paar tõlkeväljad `file1`/`file2` (`languages_code` kaupa)
täpselt selle sildi jaoks. IIIF standard toetab `Choice.items[]` liikme
`label`-it natiivselt (mistahes content-resource tohib kanda `label`-it —
vt [Cookbook 0033](https://iiif.io/api/cookbook/recipe/0033-choice/)), nii
et custom väli polnud vajalik. `buildImageCanvas()` loeb tõlke
`getLocalizedFieldMap(item, "file1"|"file2")`-ga.

**Tõlke puudumisel pole `label`-it üldse — mitte `file.title`-fallback.**
Kaaluti esialgu title-fallback'i (nagu tavapildil), aga reaalsel testimisel
osutus see kasutuks (näitas nt "Notke Uv a 1 8 Bit Lv Pyr.jpg" slideril).
`buildImageCanvas()` kustutab seetõttu `buildImageBody()`-lt päritud
title-põhise `label`-i Choice kihilt (`delete body.label`), kui tõlget
pole — see puudutab **ainult Choice kihte**, tavapildi `body.label` jääb
`directus_files.title`-põhiseks (ülal).

**Issue #56 järelparandus — popoveri pealkiri lahutatud liuguri sildist:**
info-popoveri `blockFor()` (vt allpool) luges algul sama `body.label`-it,
mistõttu Choice-kihi popoveri pealkiri kadus koos liuguri-sildiga (tõlke
puudumisel langes tagavaraks ordinal "1. kiht", ehkki kujutisel oli oma
`directus_files.title` täitsa olemas). Parandus: `buildImageCanvas()`
salvestab title-põhise `label`-i enne ülekirjutamist väljale `body.title`
(ainult Choice kihil). `blockFor()` eelistab `title`-t `label`-ile — Choice
kihi popoveri pealkiri on nüüd alati kujutise oma nimi, sõltumata sellest,
kas liuguri jaoks tõlget on. Liuguri enda käitumine (`.iiif-choice-label`,
`IIIFImageFromManifest.tsx`) on muutmata — see loeb endiselt otse
`body.label`-it, ilma ordinal-fallback'ita.

`CanvasView` (`IIIFImageFromManifest.tsx`) pidi ka `locale`-t nõudma
`getLocalizedString(choiceItems[i].label, locale)`-le — varem kutsuti seda
ilma `locale`-ta, mis oli varjul niikaua kui ainus sildiallikas oli
keeleneutraalne `{ none: [...] }` (`directus_files.title`); pärast
tõlgitud (`et`/`en`) siltide kasutuselevõttu näitas `/en/...` ikka `et`
silti, kuni `CanvasViewProps` sai `locale?: string` propi ja vanem-komponent
selle edasi andis.

## 2. Komponent

### `src/components/InfoPopover.astro`

Üldine. Props: `blocks?: {heading, lines}[]` (serveris renderdatav, nt tulevane
fotopaneel), `manifestUrl?` (→ sisu tuletatakse kliendipoolel aktiivsest
canvas'est), `placement?` (`"left"` \| `"right"`, vaikimisi `"left"`), `class?`,
`triggerLabel?`, `locale?`.

Renderdusreeglid:

- `blocks` antud → renderdatakse kohe serveris;
- `manifestUrl` antud → konteiner algab `hidden`, klient täidab sisu ja näitab
  nuppu **niipea kui aktiivsel kujutisel on üldse mingi info — pealkiri VÕI
  autor/kuupäev** (issue #56; varem nõudis see kitsamalt autorit/kuupäeva);
  uueneb `iiifcanvaschange` / `iiifmanifestchange` peale (debounce 60 ms,
  avatud popoverit ei peideta enne sulgemist);
- kumbki puudub → komponent ei renderda midagi.

### `src/components/infoPopover.ts`

Kliendiloogika (`InfoPopover.astro` `<script>` impordib `initInfoPopovers()`):
avamine/sulgemine (oma `open` state), `aria-expanded`, Esc + väline klõps
sulgeb, `manifestUrl` puhul manifesti fetch (`getManifest` cache) +
`deriveCanvasInfo`. Sisu renderdatakse `textContent`-iga — HTML `value`-des ei
interpreteerita; renderdust uuendatakse ainult siis, kui sisu tegelikult muutus
(sündmused tulevad puhangutena). **Väline-klõps sulgemine reageerib ainult
`event.isTrusted` klõpsudele** — IIIF-vaaturid (OpenSeadragon / Clover)
dispatchivad laadimise ajal sünteetilisi klõpse, mis muidu sulgeksid just
avatud popoveri.

### `src/utils/iiifInfoFields.ts`

Ainus koht, mis seob manifesti popoveri kujuga:

- `mapIIIFMetadata(metadata, locale)` — IIIF `metadata` → lamedad `{label,value}`
  stringid, tühjad read maha;
- `formatDetailLine(fields)` — `[{Autor:"X"},{Kuupäev:"2025"}]` →
  `"Autor: X, 2025"` (esimese välja label prefiksiks, väärtused komaga);
- `deriveCanvasInfo(manifest, canvasIndex, locale)` → `{ blocks }`:
  loeb painting `body`. **Üks plokk kujutise kohta** = `{ heading, lines }`;
  heading = `body.title` (ainult Choice kihil, issue #56 järelparandus) →
  `body.label` (kujutise pealkiri tavapildil; Choice-liuguri silt, kui
  `title`-t pole) → fallback canvas'e/manifesti label või `"1. kiht"` /
  `"2. kiht"`. Choice → üks plokk kihi kohta.
  **`blockFor()` (issue #56):** ploki loomiseks piisab, kui `heading` VÕI
  autor/kuupäeva-rida on olemas — kui autorit/kuupäeva pole, on `lines: []`
  (popover näitab siis ainult pealkirja). Ainult siis, kui MÕLEMAD on tühjad
  (pole ka pealkirja fallback-ahelas), plokki ei looda ja `blockFor()` tagastab
  `null`. Choice-kihtidel on lisaks ordinal-fallback (`"1. kiht"` jne) —
  praktikas jõuab see harva käiku, kuna `title` (kujutise oma nimi, vt üleval)
  on peaaegu alati olemas; see on viimane tagavara vaid siis, kui kihil pole
  ei oma title'it ega liuguri-silti ega metaandmeid.
- `hasInfoContent(content)` — kas näidata nuppu (`blocks.length > 0`).

`requiredStatement` popoveris ei kuvata (praegu alati = `Autor`, kuna mõlemad
`file.creator`-ist; vaatur näitab seda oma UI-s).

## 3. i-nupp vaaturi navis

`src/components/IIIIF.astro` — `<InfoPopover>`
on TAGASI-lingiga **samas `<li>`-s** (`.iiif-nav-back`): i-nupp on abinupp,
mitte navigatsiooni-link, seega eraldi `<li>` ei sobiks. `.iiif-nav-back` on
desktopil `flex-direction: row` → i-nupp istub TAGASI-st vasakul. Vertikaalse
vahe (`margin: 10px/16px`) viisin `<a>`-lt `<li>`-le, muidu `<a>` asümmeetrilised
marginaalid nihutasid TAGASI paar px i-nupust kõrgemale (`align-items: center`
tsentreerib marginaalikasti). Popoveri **ülemine parem
nurk ühtib i-nupu omaga** (`.info-popover--left .info-popover-panel { top: 0;
right: 0 }`) ja paneel kasvab alla + vasakule. **i-nupp jääb nähtavaks** paneeli
peale (`.info-popover-trigger { z-index: 7 }`) ja muutub avatuna **punaseks**
(`.info-popover.is-open` state); sisu on nihutatud allapoole
(`.info-popover-panel-inner { padding-top: 32px }`), et tekst nupu alt välja
jääks. Klõps nupul lülitab lahti/kinni; ka Esc ja väline klõps sulgevad.
(`--right` → `left: 0`, kasvab paremale.)

**Ainult desktop:** mobiili media-päringus `.iiif-nav-info { display: none }`.

### "i" nupu stiil

Glüüf `.info-popover-glyph`: **Libre Baskerville `italic` `400` `20px`**,
self-hosted (`public/fonts/libre-baskerville/LibreBaskerville-Italic.ttf` +
`@font-face`, sama muster nagu Inter).

`.info-popover-trigger` (32px pill, `border-radius: 8px`):

| Olek | Ääris | Taust | Glüüf |
|---|---|---|---|
| rest | must 1px | valge | must |
| hover | valge 1px | must | punane |
| avatud (`.info-popover.is-open`) | — (läbipaistev) | läbipaistev → sulandub paneeliga | punane |

`background` vajab `!important` — `aleph-r3f` vendored Tailwind preflight
süstib `[type=button]{background-color:transparent}` peale meie stiili (sama
fix nagu `.iiif-nav-toggle`).

### Popoveri stiil

`.info-popover-panel`: **must taust, valge 1px ääris**, laius **215px**
(`box-sizing: border-box`), `padding: 8px`, `border-radius: 8px`, `opacity: 1`.
Tekst: **Suisse Intl 12px**, `line-height: 1`, `letter-spacing: 0` —
**pealkiri `font-weight: 400`** (Regular), **autorrida `font-weight: 300`**
(Light). Plokkide vahe 12px. (Suisse Intl pole hetkel self-hostitud —
fallback Inter, mis 300 lõiget ei paku; `font-weight` on siiski õige, kui font
kunagi laetakse.)

## 4. Testimine

- **Fikstuur (brauserita):** `deriveCanvasInfo()` / `formatDetailLine()` /
  `mapIIIFMetadata()` + `buildPageManifest()` `buildFileMetadata` osa — autor/kuupäev
  Image/Model **body**-sse, `body.label` faili `title`-st, `value` keeleneutraalne,
  Choice iga kiht eraldi, `requiredStatement` muutmata, 3D body.
- **Päris brauseri E2E** (`tests/info-popover.spec.ts`, `page.route()` stubib
  manifesti; kogu fail `serial` — nagu `mobile-view.spec.ts` — et mitte
  Directust üle koormata): i-nupp puudub kui **tõeliselt midagi** pole (pole
  pealkirja fallback-ahelas ega metaandmeid); ilmub kui on **kas pealkiri VÕI
  autor/kuupäev** (issue #56) — pealkirja-only puhul popover näitab ainult
  pealkirja, ilma "Autor:"-reata; TAGASI-st vasakul; popover must/valge/215px/
  12px; klõps avab vasakule; sisu = pealkiri + "Autor: …" rida (HTML ei
  interpreteerita); Choice = plokk kihi kohta; Esc + väline klõps sulgeb; "i"
  font; **mobiilis peidus** (see nupp elab `.iiif-nav`-i desktop-only
  nurgakastis — Osa 2 külgriba-nupp on teistsugune, vt allpool "5. Testimine").
- **Regressioon:** `mobile-view.spec.ts` — pikk choice-kihi silt ei kata
  zoom-nuppe.

**Dev-serveri kaksiknavigeerimine:** Astro *dev*-server teeb iga lehe
laadimisel ~400ms pärast teise navigeerimise (dev-kliendi taasühendus). See
laadis avatud popoveri testi keskel uuesti. Päris-brauseri testid ootavad nüüd
`page.goto(url, { waitUntil: "networkidle" })` (helper `gotoSettled`), et see
enne interaktsiooni läbi saaks; `playwright.config.ts` `retries: 1` on
lisakaitse. Prod on staatiline HTML — seal seda ei ole.
`astro.config.mjs` `server.watch.ignored` lisati `test-results/**` +
`project.inlang/cache/**`, et Playwright'i / paraglide'i failikirjutused
`npm test` ajal ei käivitaks HMR-reloade.

`npm test` (vt [testing.md](testing.md); mock-Directus, `.env.local` pole vaja).

---

## Litsents, kopeeri viide ja sügavlink (issue #68)

Kujutise i-popoveris on nüüd kolm lisa: rida **Litsents: <nimi>**, nupp
**Kopeeri viide** (et) / **Copy citation** (en) ja sügavlink `/<slug>#<file-uuid>`,
mis avab selle kujutise canvase.

### Litsents manifestis ja popoveris

- `buildFileMetadata(file)` lisab iga
  Image- ja Model-body `metadata`-sse kirje
  `{ label: { et: ["Litsents"], en: ["License"] }, value: { none: [license] } }`.
  Kui `directus_files.license` on tühi, on väärtuseks projekti vaikimisi
  **`CC BY 4.0`** (`DEFAULT_LICENSE` failis
  `src/utils/citationDefaults.mjs`) — popoveris
  on litsentsirida alati olemas.
- Näide (`PV-V1-T1-U-NIR`, Choice-kihi 1 body, väljavõte):

  ```json
  "metadata": [
    { "label": { "et": ["Litsents"], "en": ["License"] },
      "value": { "none": ["CC BY 4.0"] } }
  ]
  ```

- `iiifInfoFields.ts` `blockFor()` eraldab
  litsentsikirje Autor/Kuupäev-reast: Autor-rida jääb muutmata (`Autor: <nimi>, <kuupäev>`),
  litsents on **oma rida** (`Litsents: CC BY 4.0`, `License: …` inglise keeles).

### Faili UUID — kuidas ja miks

- Image-body saab omaduse **`"notke:fileId": "<uuid>"`** (konstant `NOTKE_FILE_ID`),
  kui `file.id` on UUID. Valik: body-omadus, mitte uus IIIF-väli ega eraldi
  endpoint — vaaturid (Clover, Mirador) ignoreerivad tundmatuid omadusi, ükski
  olemasolev väljund ei muutu, ja popover saab UUID-i otse body'st (`blockFor()`).
  Choice-canvasel kannab iga kiht oma UUID-i.
- Varuvariant (`findCanvasIndexByFileId()`): kui `notke:fileId` puudub, otsitakse
  UUID-i image service `id`-st (`<imageServer>/<uuid>.<ext>`).
- Lehe tasemel `"notke:citationAuthor"` (ainult kui `pages.citation_author` on
  olemas — **väli pole veel loodud** ja seda ei päringuta, seega praegu ei ilmu).

### Kopeeri viide

- Nupp asub iga kujutise ploki all (Choice-canvasel: kihi kohta). Klõps loob viite
  **sel hetkel** (kuupäev = kopeerimise aeg) ja kopeerib selle:
  `navigator.clipboard.writeText`; kui see pole saadaval või ebaõnnestub,
  `document.execCommand('copy')` ajutise textarea kaudu. Nupu tekst muutub
  **"Kopeeritud" / "Copied"** 2 sekundiks. Ei viska kunagi erandit.
- Nupu sildid on Paraglide-sõnumid `copy_citation` / `citation_copied`
  (`m.xxx({}, { locale })`). Viide ise on alati inglise keeles.
- Viite süntaks (`src/utils/citation.ts` `buildCitation()`):

  ```
  <autor> (<aasta>) <slug>: <kujutise pealkiri>. Web page available at <lehe-url>#<uuid> under a <litsents> licence [Accessed: <D MMM YYYY HH:MM>]
  ```

  - **autor** — lehe `citation_author`, vaikimisi `Notke`;
  - **aasta** — jooksev aasta (Europe/Tallinn);
  - **kujutise pealkiri** — kujutise enda pealkiri (`body.title` / `body.label`,
    Choice-kihil `title`), tühja puhul slug;
  - **lehe-url** — `<origin>/<slug>` (et) või `<origin>/en/<slug>` (en), origin = `window.location.origin`;
  - **litsents** — salvestatud väärtus, nii nagu on (`CC BY 4.0` → "under a CC BY 4.0 licence");
  - **[Accessed: …]** — kopeerimise hetk, `29 Sep 2026 14:32` (inglise kuu lühend,
    24 h, Europe/Tallinn).

  Näide (live-fikstuur `PV-V1-T1-U-NIR`, kopeeritud 5. oktoobril 2026 kell 17:50):

  ```
  Notke (2026) PV-V1-T1-U-NIR: Notke Nir A1 Pyr. Web page available at https://<origin>/PV-V1-T1-U-NIR#9c24d5f8-2890-421f-a6dc-bb7dfa274c72 under a CC BY 4.0 licence [Accessed: 5 Oct 2026 17:50]
  ```

- **Külgriba (HTML-pildid)**: `injectImageCredits()`
  lisab `<figcaption>`-ile `data-notke-file-id`, `data-notke-license` (ja
  `data-notke-author`, kui lehel on autor). `IIIFSidebarAnnotations.tsx` kasutab neid
  popoveri litsentsirea ja sama nupu jaoks. Nupp ilmub ainult piltidele, millel on
  juba pealkiri või autor/kuupäev (see ligipääsureegel on muutmata).

### Sügavlink `#<file-uuid>`

- `IIIFImageFromManifest.tsx` loeb
  URL-i fragmenti (`fileIdFromHash()`), leiab selle faili canvase
  (`findCanvasIndexByFileId()`) ja aktiveerib selle. Käivitub laadimisel (kui manifest
  on kätte saadud) ja `hashchange`-il. Vastet ei ole → canvas jääb nii nagu oli.
- Choice-canvasel avatakse canvas; liugur jääb vaikimisi kihile.

### Testid (issue #68)

- `tests/citation.spec.ts` — viite täpne string, autori/pealkirja/litsentsi vaikeväärtused, kellaaeg ja aastavahetus, et/en URL.
- `tests/iiif-manifest-thumbnails.spec.ts` — litsentsikirje (salvestatud väärtus, tühi → `CC BY 4.0`), `notke:fileId`, `notke:citationAuthor`.
- `tests/info-popover.spec.ts` — `Litsents:` on eraldi rida, Autor-rida ei muutu; citation-andmed; `findCanvasIndexByFileId()` / `fileIdFromHash()`.
- `tests/info-popover-html-images.spec.ts` — figcaption'i data-atribuudid, `fetchFilesById()` tagastab litsentsi.
- `tests/citation-copy.spec.ts` — päris brauseri E2E: nupp et/en, kopeerimine lõikelauale, "Kopeeritud" ja tagasi, sügavlink.

# Osa 2: i-nupp ka HTML-sisu piltidele (Uurimismeetodid / Ikonograafia)

Issue: #41 "Osa 2".
Testid: **tests/info-popover-html-images.spec.ts**
(fikstuur + päris brauseri E2E).

Vasak külgriba (`IIIFSidebarAnnotations.tsx`)
renderdab `research` / `iconography` välja rikastekstina
(`dangerouslySetInnerHTML`, `.iiif-annotation-html`). See tekst tuleb manifesti
`metadata`-st. Nüüd saavad ka **selle HTML-i sees olevad pildid** i-nupu
pealkirja/autori/kuupäevaga — aga info elab **HTML-i sees**, sest suvaline
IIIF-vaatur (nt Mirador) lihtsalt renderdab selle stringi.

**Issue #56:** mähkimiseks piisab, kui failil on **pealkiri VÕI
autor/kuupäev** — varem nõudis see kitsamalt autorit/kuupäeva, jättes
pelgalt pealkirjaga failid mähkimata. Kui autorit/kuupäeva pole, jääb
`<figcaption>`-i ainult `notke-img-title` span (ilma `notke-img-byline`
span'ita ja ilma vahele jääva `<br>`-ita). `<img>` jääb muutmata ainult siis,
kui failil pole ka pealkirja — vt "Lahtine küsimus" ülal.

## 1. Vorming manifesti HTML-is: `<figure>` + `<figcaption>`

Iga `<img src="…/assets/<uuid>…">`, mille Directuse failil on `creator` ja/või
`date`, mähitakse manifesti-ehitajas:

```html
<figure class="notke-figure">
  <img src="https://db.uuringud.notke.eu/assets/<uuid>.jpg?width=720" alt="…">
  <figcaption class="notke-img-credit" style="font-size:.8em;opacity:.65"><span class="notke-img-title">Ikmt R4 D</span><br><span class="notke-img-byline">Autor: Andres Uueni, 2025</span></figcaption>
</figure>
```

- `<figcaption>` sees: **`<span class="notke-img-title">`** (`directus_files.title`,
  kui olemas) + `<br>` + **`<span class="notke-img-byline">`** (krediidirida).
  **Kumbki span võib puududa (issue #56):** title puudub → ainult byline-span
  (nagu enne); byline puudub (pole creator'it/date'i) → ainult title-span,
  **ilma `<br>`-ita** (mitte tühja byline-span'iga). Mõlemad puudu → `<img>`
  jääb muutmata, vt allpool.
- **Mirador / suvaline vaatur:** `<figcaption>` renderdub väikese kaherealise
  (või title-only puhul üherealise) tekstina pildi all — inline `style`
  annab "väiksem kui muu tekst" ilma meie CSS-ita.
- **Notke veeb:** JS peidab `figcaption.notke-img-credit` (CSS
  `.iiif-annotation-html .notke-img-credit { display: none }`) ja paneb pildi
  nurka i-nupu popoveri, `notke-img-title` → popoveri **pealkiri**
  (`.info-popover-block-heading`), `notke-img-byline` → **rida**
  (`.info-popover-block-line`); byline-span puudumisel jääb rida lihtsalt
  lisamata (mitte tühjana).
- Failil ilma **title'ita JA** `creator`/`date`-ta → lihtne `<img>` jäetakse
  **baidihaaval puutumata** (`<figure>`-t ei teki) — see on ainus jääk
  vanast "creator/date puudumisel puutumata" reeglist (lahtine küsimus,
  otsustatud: jääb peidetuks).
- Rea sõnastus = **sama loogika mis `formatDetailLine()`** osa 1-s: creator+date →
  `"Autor: <creator>, <date>"`; ainult date → `"Kuupäev: <date>"`; ainult
  creator → `"Autor: <creator>"`; kumbki puudu → tühi rida (kui pealkiri on
  olemas, mähitakse ikkagi, ainult ilma byline-rea ta). `locale` (`et`/`en`)
  valib ainult label-sõna (`Autor`/`Creator`, `Kuupäev`/`Date`); väärtus pole
  tõlgitav.

## 2. Kes toodab: manifesti-ehitaja (automaatselt)

`src/utils/directusPageManifest.mjs`:

- **`injectImageCredits(html, filesById, locale = "et")`** — uus **puhas**
  named export. `filesById`: `Map<uuid, { creator?, date?, title? }>`, võtmeks
  `…/assets/<uuid>…` UUID (36-märgiline `[0-9a-f-]` segment kohe `/assets/`
  järel). Idempotentne: juba `<figure class="notke-figure">` sees oleva `<img>`
  jätab rahule; pildita HTML / mitte-`/assets/` src / tühi `filesById` →
  tagastab muutmata. Sõnastuse loogika (`formatCreditLine`) on dubleeritud
  minimaalselt `.mjs`-i (`iiifInfoFields.ts` on `.ts`, `.mjs` ei saa importida)
  — üks tõe allikas jääb `buildFileMetadata()` + selle helper.
- **`buildManifestMetadata(pageData, parentPageData, filesById)`** — 3. parameeter
  lisatud; jooksutab `injectImageCredits` iga `research`/`iconography` per-locale
  HTML-stringi peale (`injectCreditsIntoFieldMap`), andes selle kirje locale-võtme.
- **`buildPageManifest({ …, filesById })`** — võtab `filesById` vastu, annab
  `buildManifestMetadata`-le edasi. Puudub/tühi → kõik nagu enne, HTML puutumata
  (regressioonitestid katavad).
- **`extractAssetUuidsFromHtml(html)`** / **`getHtmlImageAssetUuids(pageData,
  parentPageData)`** — korjavad `<img>`-idest asset-UUID-d (de-dup, lowercase).
- **`fetchFilesById({ uuids, directusUrl, directusToken })`** — üks batch-päring
  `GET <directusUrl>/files?filter[id][_in]=<uuid,…>&fields=*` (metamärk, mitte
  nimekiri — `date` on custom väli, mida iga Directus ei tunne, ja selle
  nimetamine 403-b terve päringu ja kaotaks ka `creator`-i; Bearer-token nagu
  mujal). Ei viska kunagi — ebaõnnestumisel logib ja tagastab tühja Map-i
  (manifest ehitatakse ikka, lihtsalt ilma krediidita).

**Kutsujad teevad fetchi:**
`src/pages/api/directus-manifest-dynamic/[id].ts`
ja `scripts/generate-directus-manifests.mjs`
— kumbki `getHtmlImageAssetUuids(pageData, parentPageData)` → `fetchFilesById(...)`
→ `buildPageManifest({ …, filesById })`. Tühja UUID-loendi korral päringut ei tehta.

## 3. Veebi pool: külgriba post-protsessor

`IIIFSidebarAnnotations.tsx` —
uus `useEffect` (sõltub renderdatud `iconography`/`research` tekstist + aktiivsest
tabist + kokkuklapitud olekust + locale-st):

1. skännib `.iiif-sidebar-tabpanel:not([hidden]) figure.notke-figure`
   (ainult **nähtava** tab-paneeli pildid);
2. igaühe jaoks (üks kord, `figure.dataset.notkeInfoInjected` guard):
   loeb `figcaption` `.notke-img-title` (→ pealkiri) ja `.notke-img-byline`
   (→ rida; fallback kogu figcaption `textContent`, aga **ainult kui pealkirja
   spani pole** — issue #56: title-only figcaption'i puhul ei tohi title'i
   teksti korduvalt rea väärtuseks lugeda), süstib `<figure>`-sse i-nupu
   popoveri **sama DOM/klassidega kui `InfoPopover.astro`**
   (`.info-popover.info-popover--left[data-info-popover]` > `.info-popover-trigger`
   + `.info-popover-panel` > `.info-popover-panel-inner` > `.info-popover-block`
   > `.info-popover-block-heading`? + `.info-popover-block-line`?), tekst
   `textContent`-iga (mitte `innerHTML` — HTML ei interpreteerita).
   **Süstitakse niipea kui pealkiri VÕI rida on olemas** (issue #56; varem
   nõudis see kitsamalt rida) — kumbki `<p>` element luuakse ainult siis, kui
   selle sisu on olemas (mitte tühjana).
3. kutsub **`refreshInfoPopovers()`** (`infoPopover.ts`) —
   uus eksport, mis jooksutab `run()` (`[data-info-popover]` skänn +
   `wirePopover`) uuesti; `dataset.infoPopoverReady` per-element guard hoiab
   topelt-sidumise ära. `initInfoPopovers()` `initialised`-guard jääb alles.
4. **Tab-vahetus:** peidetud (`[hidden]`) paneeli `figure`-de popoverid
   eemaldatakse ja guard nullitakse — nii kannab korraga ainult aktiivne paneel
   nuppu, topelt-nuppe tab-vahetusel ei teki.

`infoPopover.ts` oskab juba `manifestUrl`-ita režiimi (staatiline sisu: ainult
ava/sulge/Esc/väline-klõps) — popover "lihtsalt töötab", kui DOM on paigas.

## 4. CSS (`global.scss`)

```scss
.notke-figure { position: relative; margin: 0; }
.notke-figure .info-popover { position: absolute; top: 8px; right: 8px; }
.iiif-annotation-html .notke-img-credit { display: none; } // Mirador-fallback peidus
```

**Issue #56 — üksik-pealkirja kontroll:** `.info-popover-block { gap: 4px }`
kehtib ainult olemasolevate laste vahel; kuna `renderContent()`
(`infoPopover.ts`) ja `buildFigureInfoPopover()`
(`IIIFSidebarAnnotations.tsx`) loovad `.info-popover-block-line` `<p>`-i
ainult siis, kui reasisu on olemas (mitte tühjana), ei teki üksik-pealkirja
plokil tühja rida ega liigset `gap`-i — CSS-i muutust ei olnud vaja.

## 5. Testimine

- **Fikstuur (brauserita):** `injectImageCredits` — `<figure>`-mähkimine,
  creator/date/mõlemad/kumbki, mitu pilti, tundmatu UUID, idempotentsus,
  pildita/mitte-`/assets/` HTML, `locale = "en"`; `buildPageManifest()` niidistab
  `filesById` → `metadata` "Uurimismeetodid"/"Ikonograafia" `value` sisaldab
  `<figure class="notke-figure">`-i; per-locale label; tühjade väljade korral pole
  `<figure>`-t. **Issue #56:** ainult pealkirjaga fail (ilma creator/date'ita) →
  mähitakse ikkagi, ainult title-span, ilma byline-span'ita ja ilma `<br>`-ita;
  regressioonitest fikseerib, et fail ilma title'i, creator'i ega date'ita jääb
  endiselt puutumata (lahtise küsimuse otsus).
- **Päris brauseri E2E, desktop 1280×800** (`page.route()` stubib manifesti,
  kogu blokk `serial`): i-nupp figure-pildi nurgas, `figcaption` peidus; klõps
  avab popoveri pealkirja + "Autor: …" reaga; Esc + väline klõps sulgeb; HTML
  krediidiväärtuses renderdub tekstina; figure-ta `<img>` → i-nuppu ei teki;
  tab-vahetus (Ikonograafia ↔ Uurimismeetodid) hoiab nupud korras, topelt-nuppe
  ei teki. **Issue #56:** ainult pealkirjaga figure → i-nupp ilmub ikkagi,
  popover näitab ainult pealkirja, ilma reata ja ilma liigse tühja ruumita.
- **Päris brauseri E2E, mobiil 375×812** — **erinevalt Osa 1 navi-nupust**
  (mis on desktop-only, `.iiif-nav`-i nurgakastis), **see nupp mobiilis EI
  peitu** — külgriba täisekraan-drawer elab mujal (vt `docs/mobile-view.md`),
  seega pole põhjust seda peita. Nupp on nähtav/vajutatav täisekraan-drawer'is
  (`.sidebar-close` avab drawer'i, sama muster mis `mobile-view.spec.ts`-is);
  popover (215px lai) ei ulatu 375px vaateaknast välja; Esc sulgeb.
