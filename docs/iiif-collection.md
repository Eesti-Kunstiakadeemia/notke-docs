# IIIF Collection endpoint (issue #47)

`GET /api/iiif-collection/{slug}` tagastab IIIF Presentation 3.0 **Collection**'i,
mis grupeerib lehe **otsesed alamlehed** (`pages.parent_id` hierarhia) sirvitavaks
nimekirjaks. Vastav manifesti endpoint on `/api/directus-manifest-dynamic/{slug}`.

Issue: #47.

## Kogumi valimine (automaatne)

Kogumid genereeritakse hierarhiast — käsitsi kureerimist ega uut Directus-
kollektsiooni pole. Lehe `S` kogum = `S`-i otsesed alamlehed:

| Alamleht | Tulemus |
|---|---|
| Sisuga (`getManifestItems(child).length > 0`) | `Manifest` stub |
| Sisuta, aga all on (rekursiivselt) sisuga lehti | `Collection` stub |
| Sisuta ja all pole sisu | jäetakse välja |

Kogumi enda sisu on alati `S`-i alamlehed, ka siis, kui `S`-il endal on sisu.

## Juurkollektsioon (`/api/iiif-collection`)

`GET /api/iiif-collection` (ilma slugita) tagastab saidi juurkollektsiooni. Selle
sisu on esilehe plaadid (`fetchDirectusFrontpageItems`, keel `et`), järjekorras nagu
esilehel. Kollektsiooni id on `<origin>/api/iiif-collection`, silt `{ "none": ["Notke"] }`.

Iga plaat teisendatakse ühe stubiks (`buildIIIFRootCollection`):

| Plaat | Tulemus |
|---|---|
| Alamlehtedel on sisu (hub) | `Collection` stub, id `<origin>/api/iiif-collection/<slug>` |
| Sisuga leht (leaf, alamlehti sisuga pole) | `Manifest` stub, id `<origin>/api/directus-manifest-dynamic/<slug>` |
| Sisuta ja all sisu pole, või slug pole lehtede hulgas | jäetakse välja |

Kui esilehel plaate pole, tagastatakse ikkagi valiidne kollektsioon `items: []` (200).
Juurdokument cache-itakse võtmega `__root__:collection` (30 s); `invalidateBySlug`
seda ei puhasta, seega pärast muudatust kustub see TTL-i möödudes.

## Stubi kuju

Items sisaldavad ainult `id`, `type`, `label` — klient (Mirador jt) dereferentsib
iga liikme ise:

```json
{
  "@context": "http://iiif.io/api/presentation/3/context.json",
  "id": "https://<host>/api/iiif-collection/PV-V1",
  "type": "Collection",
  "label": { "et": ["Vaade 1"] },
  "items": [
    { "id": "https://<host>/api/iiif-collection/PV-V1-T1", "type": "Collection", "label": { "et": ["Vaade 1 Tiib 1"] } }
  ]
}
```

- `Manifest` stubi id: `<origin>/api/directus-manifest-dynamic/<childSlug>`
- `Collection` stubi id: `<origin>/api/iiif-collection/<childSlug>` (rekursiivne)
- `<origin>` = `ORIGIN` env, muidu päringu origin (sama reegel mis manifesti endpoint).

## Label

- `et` / `en` lisatakse ainult siis, kui lehel on selle keele **päris tõlge**
  (`translations.languages_code` algab `et`/`en`, nimi pole tühi). Tühje massiive ei tule.
- Kui tõlget pole üldse, on silt `{ "none": ["<slug>"] }` (IIIF-i keeleta väärtus).

## Nähtavus

Sama mis saidi navigatsioonil: `fetchDirectusAllPages()` — prod näeb ainult
`published` lehti, live-SSR (`astro dev` või `LIVE_SSR=true`) ka drafte.
Tundmatu või prod'is nähtamatu slug → `404 {"error":"Page not found"}`.

## Tsüklid

`parent_id` tsükkel (nt leht on enda esivanema alamleht) ei jookse lõputult:
ahelas juba nähtud slug jäetakse vahele (sama idee nagu `resolveActualParent` `[slug].astro`-s).

## Failid

- `src/utils/iiifCollection.mjs` — puhas puu-ehitus (`buildIIIFCollection`, `buildChildrenIndex`, `buildIIIFLabel`), Directus-ligipääsuta.
- `src/pages/api/iiif-collection/index.ts` — juurkollektsiooni endpoint (`buildIIIFRootCollection`).
- `src/pages/api/iiif-collection/[slug].ts` — endpoint (CORS, 30 s cache avalikule päringule, live-SSR-is `no-store`).
- `tests/iiif-collection.spec.ts` — fikstuurtestid + live HTTP kontroll.

## Ülemkogu (`partOf`) ja Mirador

Iga kogu dokument sisaldab `partOf`-i, mis viitab kogule, kuhu ta kuulub:

| Kogu | `partOf` |
|---|---|
| Esilehe tile (nt `PV-V1`, ilma vanemata) | `…/api/iiif-collection` (juurkogu) |
| Alamleht (`parent_id` on olemas) | `…/api/iiif-collection/<vanema-slug>` |
| Muu (ei ole tile ega alamleht) | `partOf` puudub |

IIIF-standardis on see metaandmeväli. **Mirador seda praegu ei kuva ega kasuta**: kogu vaates näed ainult selle alamkogusid, mitte ülemkogu, ega ole üles liikumise nuppu. Kui vaatame kogu PV-V1 Mirador'is, näeb ta ainult "2 collections" (Tiib 1, Tiib 2). Ülespoole liikumist saaks lahendada ainult oma vaaturi või Mirador'i muutmisega; praegu seda ei tehta.

Testimine Mirador'is (kohalik dev-server):

- Juurkogu: `http://localhost:4321/mirador/index.html?iiif-content=http://localhost:4321/api/iiif-collection`
- Tipptaseme kogu: `http://localhost:4321/mirador/index.html?iiif-content=http://localhost:4321/api/iiif-collection/PV-V1`

Mirador laeb JS-i CDN-ist (`mirador@latest`), nii et vajab internetiühendust.

## Seos arhiivipaketiga (#53)

Arhiivipakett peab olema isemajandav ja vaadatav ilma Notke serveriteta. Kollektsioonide loogika kandub sinna sama koodiga: `buildIIIFCollection()` ja `buildIIIFRootCollection()` on puhtad funktsioonid, mis ei vaja Directust ega serverit, ainult lehtede loendit.

- Arhiivi genereerimine peaks kasutama neid funktsioone, mitte kirjutama uut kollektsiooni-loogikat.
- Id-d tuleb sealt kirjutada relatiivsete või kohatäitjaga (`{{BASE}}`), mitte `origin`-i põhiste absoluutsete URL-idena, kuna pakett liigub.
- `partOf` sama reegliga, nii et sama piirang kehtib: arhiivi vaataja peab ülemkogu leidma muul viisil, kui `partOf` ise seda ei võimalda.

## Teadaolevad piirangud

- Sisuga alamlehe alamlehti kogumis **ei** näidata (sisuga leht = `Manifest` stub, ilma pesastamiseta). Vt manifesti `partOf`/navigatsioon.
- Kogumi cache (30 s, võti `<slug>:collection`) kustub `/api/cache-invalidate` kaudu ainult selle slugi enda puhul (ja `invalidateAll` korral). Kui muutub **alamleht**, jõuab muudatus ülemise kogumini alles TTL-i (30 s) möödudes.
