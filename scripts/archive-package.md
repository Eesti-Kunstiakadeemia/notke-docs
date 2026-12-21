# Arhiivipakett (Preservica)

`build-archive-package.mjs` koostab **isemajandava paketi**, mida saab Preservicasse arhiveerida ja mida saab hiljem vaadata ilma Notke serverite, pildiserveri või paigaldamiseta. Vt. Praegu prototüüp: 2D pildid (ka Choice/kihid), 3D mudelid koos mõõtepunktidega ja lehtede sisukord töötavad; Preservicasse saatmine on tegemata.

## Kasutamine

**Režiim 1 – kohalikud pildid:**

```bash
node scripts/build-archive-package.mjs \
  --out ./out/notke-arhiiv \
  --title "Notke arhiivipakett" \
  --image kujutis1.jpg --image kujutis2.tif \
  --with-pyramid --zip
```

**Näide: terve haru koos 3D-ga** (`--tree` võtab lehe ja kõik alamlehed):

```bash
node scripts/build-archive-package.mjs \
  --out ./out/notke-arhiiv --title "Notke arhiivipakett" \
  --from https://uuringud.notke.eu --include-drafts --tree PV-V1 --tree PV-V3-KK-F1 --zip
```

**Dev või prod (2026-12-10):** sisu allikas on lüliti `--from`. `https://dev.uuringud.notke.eu` ja `https://uuringud.notke.eu` kasutavad praegu **sama Directust** (`db.uuringud.notke.eu`); erinevus on, et dev-sait renderdab ka draft-lehti. GitHubi töövoos `Archive package` on käivitamisel valikud `source` (dev/prod), `trees` (komadega slugid, vaikimisi PV-V1,PV-V2,PV-V3 = kõik) ja `include_drafts`. Tavaline käivitus on Directuse lehelt "Publitseerimine"; kohalikult nt `--from https://dev.uuringud.notke.eu --tree PV-V1 --tree PV-V2 --tree PV-V3 --include-drafts --zip`.

**Avaldamise filter (2026-12-09):** paketti lähevad vaikimisi **ainult lehed staatusega `published`**. Lehe alamlehed tulevad kaasa ainult siis, kui ka nende ülemleht on published (draft-ülemleht jätab kogu haru välja). Väljajäetud lehed prinditakse hoiatusena. Näidetes olev `--include-drafts` on ainult katsetamiseks. Status-väli on Directuses ainult lehtedel (2026-12-16: 164 published, 22 draft).

**Režiim 2 – olemasolevad Notke lehed** (manifest + originaalid Directusest, ilma tokenita, kuna nii manifestid kui `/assets/` on avalikud):

```bash
node scripts/build-archive-package.mjs \
  --out ./out/notke-uuringud-dev \
  --title "Notke uuringud (dev)" \
  --from https://dev.uuringud.notke.eu \
  --page PV-V1 --page PV-V1-T1-F --page PV-V1-T2-F \
  --page PV-V1-T1-U-NIR --page PV-V1-T2-U-NIR \
  --zip
```

Esimene `--page` on paketi avaleht. Iga leht võetakse saidi enda `/api/directus-manifest-dynamic/<slug>` lõpp-punktist, seega pakett sisaldab täpselt seda, mida sait näitab.

| Lipp | Tähendus |
|---|---|
| `--out` | Väljundkaust (kustutatakse ja luuakse uuesti) |
| `--title` | Kollektsiooni ja README pealkiri |
| `--image` | (režiim 1) Originaalfail, korratav. JPEG/PNG/WebP kuvatakse otse, TIFF saab JPEG-i veebikoopia |
| `--with-pyramid` | (režiim 1) Lisab `pyramid-tiff/` kausta (nagu Notke IIIF-server neid teeb) |
| `--from` | (režiim 2) Saidi aadress |
| `--page` | (režiim 2) Lehe slug, korratav |
| `--tree` | (režiim 2) Leht koos kõigi alamlehtedega, korratav. Sisuta vahelehed jäävad sisukorda pealkirjaks |
| `--directus` | (režiim 2) Directuse aadress; vaikimisi `db.<saidi domeen ilma dev. eesliiteta>`, nt `https://db.uuringud.notke.eu` |
| `--zip` | Pakib tulemuse ZIP-iks (vajab `zip` käsku) |

Vajalik: Node 20+, ImageMagick (`magick`), esmakordselt internet (Mirador tõmmatakse npm-ist ja jäetakse vahemällu). Need vajab **ainult pakendi koostaja**, mitte pakendi vaataja.

## Mis paketis on

```
notke-arhiiv/
  README.md            # ET + EN juhend lõppkasutajale (ka algajale Windowsi kasutajale)
  index.html           # sisukord: lehed puuna (pages.parent_id)
  view.html            # 2D lehed (Mirador)
  view3d.html          # 3D lehed
  viewer3d/            # ainult 3D korral: vaataja build + valgustuskaart
  start-windows.bat    # Windows: käivitab serve.ps1 (PowerShell, midagi pole vaja paigaldada)
  serve.ps1            # lihtne staatiline server Windowsile
  serve.sh             # Mac/Linux: python3 / python / php / npx, avab brauseri
  collection.json      # IIIF Collection kõigist lehtedest
  manifests/           # üks IIIF Presentation 3.0 manifest lehe kohta, {{BASE}} kohatäitega
  assets/              # manifestides viidatud logod (režiim 2)
  thumbnails/          # pisipildid (genereeritakse kohapeal)
  inventory.json       # iga faili päritolu (Directus id, allikas), suurus, SHA-256, kasutuskohad
  checksums.sha256     # sha256sum -c formaat
  originals/           # säilituskoopiad, täpselt nagu Directusesse üles laaditud
  access/              # TIFF-ide JPEG-koopiad (brauser ei näita TIFF-i)
  pyramid-tiff/        # valikuline, Notke IIIF-serveri pyramid-TIFFid (tuletised)
  viewer/              # Mirador 4.2.4 (UMD, Apache-2.0) + manifests.js
```

## Otsused

- **Video** (ja heli) kopeeritakse muutmata `originals/` kausta ning manifest viitab sellele; PDF-is on ainult faili nimi. Test: `tests/archive-package.spec.ts` (live-saidi osa).
- **Originaalid arhiivi, pyramid-TIFF valikuline.** Pyramid-TIFF on IIIF-serveri tuletis (vt `sync-to-s3.mjs` warmup) ja taastatav; brauser ei näita seda ilma IIIF-serverita.
- **JPEG/PNG/WebP-i ei dubleerita**: manifest viitab otse `originals/`. Muu formaat (TIFF, HEIC) saab `access/` JPEG-koopia. Formaat tuvastatakse faili sisu, mitte laiendi järgi (Directuses on HEIC-pilte `.jpg` nimega). HEIC vajab GitHubi töövoos paketti `libheif-plugin-libde265`; testid: `tests/archive-package.spec.ts`.
- **`{{BASE}}` kohatäide**: IIIF nõuab manifestis absoluutseid URI-sid, kuid pakett ei tea, kus seda hostitakse. `view.html` / `view3d.html` asendab kohatäite kausta päris aadressiga (`file://…` või `http://localhost:…`). Kui paketti hostitakse mujal, asenda `{{BASE}}` käsitsi `manifests/*.json` ja `collection.json` failides.
- **`viewer/manifests.js`** on `manifests/*.json` koopia, mille `view.html` annab Miradorile otse (`Mirador.receiveManifest`), sest brauser ei luba `file://` alt manifesti `fetch()`-ida. See on tuletatud fail; `manifests/*.json` on allikas.
- **`file://` töötab** (kontrollitud Chromiumis), kuid Safaris/Firefoxis pole kontrollitud; sellepärast on olemas ka serverid. 3D vajab serverit (GLB laadimine).

- **Režiim 2 puhastab manifesti elavatest sõltuvustest**: eemaldatakse `service` (IIIF Image API), kaug-`thumbnail`id (asendatakse kohapeal tehtud pisipildiga), ja `partOf` viited lehtedele, mida paketis pole. Pildid asendatakse kohalike failidega (TIFF → `access/` JPEG).
- **Lehtedevahelised lingid**: annotatsiooni `appLink` (nt esilehe tiivad → `PV-V1-T1-U-NIR`) muudetakse annotatsiooni tekstis lingiks `view.html?page=<slug>` või `view3d.html?page=<slug>`. Kui sihtlehte paketis pole, jääb ainult tekst "(not in this package)".
- **Choice (NIR/UV)** kuvab Mirador "Layers" paneelina: kihte saab sisse/välja lülitada ja läbipaistvust muuta.
- **Directuse originaal on tõde**: lehtede TIFF-id (nt `Notke-NIR-A1-pyr.tif`) on Directusesse juba pyramid-kujul üles laaditud; neid arhiveeritakse nii, nagu need on.

## Sisukord ja 3D

- `index.html` näitab lehti sama hierarhiaga nagu saidil; `collection.json` on sama puu pesastatud IIIF Collectionina.
- 2D ja 3D vaates on ülariba: sisukord, leivarada, eelmine / järgmine leht.
- 3D vaataja ehitatakse paketi koostamisel saidi `src/components/AlephIIIF.tsx` komponendist ja `vendor/aleph-r3f-dist`-ist (`scripts/archive-package/viewer3d/`). Vajab repo `node_modules`-i. Valgustuskaart tõmmatakse koostamisel ja pannakse paketti.
- Mudelid (GLB) lähevad `originals/` kausta. 3D töötab ainult kohaliku serveriga, mitte `file://` alt.
- Draco-pakitud ja mitte-GLB mudeleid ei toetata (skript katkestab veaga).
- `--tree` / `--page` ei vaata lehe staatust: mustandid lähevad samuti paketti.

## PDF-kataloog

```bash
node scripts/build-archive-pdf.mjs --package ./out/notke-arhiiv   # → ./out/notke-arhiiv.pdf
```

Igal lehel on päises Notke logo (vektor; `public/notke-logo.svg`, vajadusel `public/wp-frame/logo.svg`) ja tekst "Bernt Notke teoste uuringud" punaselt, nagu notke.eu-l. Font on Suisse Intl (repos); notke.eu pealkirjafont AkzidGroProLigExt on litsentseeritud ja seda ei kasutata. Päis on tabeli `thead`, mis kordub brauseri trükis igal lehel. Vaatamiseks tavakasutajale: üks fail, ei vaja vaatajat ega serverit. Järjekord on sama mis sisukorra puus; 2D piltidel on annotatsioonid nummerdatult, 3D lehtedel neli vaadet (eest, küljelt, tagant, teiselt küljelt). Pildid on vähendatud (pikem külg kuni 1600 px), originaalfaili nimi on iga pildi juures.

**Nõue 3D lehtedele (2026-12-09):** igast 3D stseenist piisab neljast vaatest (eest, tagant, mõlemalt küljelt) ja need mahuvad **ühele lehele**. Skript teeb neli vaadet 2×2 ruudustikuna ühele lehele ja sellel lehel **muud teksti ei ole** (ainult vaadete nimed). Mudeli failinimi ja annotatsioonide nimekiri tulevad järgmisele lehele. Kui vaade on tühi (mõned mudelid, nt skaneeritud näofragment, on avatud kestad, millel on ainult esikülje pind), jääb see koht tühjaks, märketa.

**Korduvad ja tühjad tekstid (2026-12-21):** kui lehe tekstiplokk (ikonograafia, uurimismeetodid) on juba varem PDF-is trükitud või on tühi, jäetakse kogu plokk koos pealkirjaga ära (viiteid „vt eespool“ ei tehta). Test: `tests/archive-pdf-metadata.spec.ts`.

**Pealkirjad (2026-12-21):** lehtede pealkirjade suurus järgib sisukorra taset (20 / 17 / 15 / 13 pt), neist allpool on ploki pealkiri „Ikonograafia“ (11,5 pt) ning tekstisisesed pealkirjad (10,5 pt). Pealkiri ei jää lehe lõppu, vaid läheb koos järgneva sisuga uuele lehele. Plokil „Uurimismeetodid“ oma pealkirja ei ole (meetodi nimi on juba lehe pealkirjas) ja lehe pealkirja kohal ei näidata asukoharada (nt „Vaade 3 › Neitsi Maarja“). Test: `tests/archive-package.spec.ts`, `tests/archive-pdf-metadata.spec.ts`.

**Nõue Choice'ile (2026-12-09):** kui IIIF manifestis on `Choice` (nt infrapuna / ultraviolett, vaatajas liugurina ühelt pildilt teisele), kasutatakse PDF-is ainult **esimest** pilti. Skript teeb nii (`canvasHtml`). Teised kihid jäävad paketti (`originals/`).

Piirangud: pole PDF/A; video ja interaktiivne 3D puuduvad; 3D vaated eeldavad, et mudel on algasendis eestvaates (nimed "eest / küljelt / tagant" tulenevad sellest).

## Genereerimine serveris (proovitöövoog)

`.github/workflows/archive-package.yml` ehitab paketi GitHub Actionsis (kõigi avaldatud lehtedega u 2 tundi) ja annab artefaktina `notke-arhiiv-saadetis` (PDF + pakett ZIP-ina, säilib 7 päeva). Preservicasse midagi ei saadeta. Töövoog käivitub ainult käsitsi (`workflow_dispatch`): Directuse nupust või GitHubi Actions-vaatest. Vaikimisi `source=prod` ja `include_drafts=false`, st paketti lähevad ainult `published` lehed.

Preservicasse viiakse **ZIP ja PDF**. Preservica pakib ZIP-i automaatselt lahti; ZIP-i sees olev ZIP jääb ZIP-iks (proovitud 2026-12-08).

## Preservicasse viimine (käsitsi, veel läbi proovimata)

1. Ehita pakett lipuga `--zip`.
2. Ava pakett kohapeal (`index.html`) ja kontrolli kontrollsummad: `shasum -a 256 -c checksums.sha256`.
3. Laadi ZIP Preservica testkausta.
4. Laadi see Preservicast uuesti alla, paki lahti ja kontrolli samm 2 uuesti.

Lahtine: kas ingestida üks ZIP (struktuur püsib, aga üksikfailid pole Preservicas eraldi nähtavad) või lahtipakitud kaust (nt OPEX-paketina; tuleb kontrollida, kas struktuur ja suhtelised teed säilivad).

## Vaataja valik (otsustamata)

| Variant | Plussid | Miinused |
|---|---|---|
| Standardvaataja: Mirador (2D) + Aleph (3D) **(näidispaketis kasutusel)** | Mirador töötab juba; avatud standardid; vähe oma hooldatavat koodi | Pole Notke kujundust; 3D ja 3D-annotatsioonid tuleb eraldi lisada ja siduda |
| Notke veebirakendus staatilise vaatajana | Sama välimus ja käitumine mis saidil, 2D ja 3D koos | Eraldi build, mis peab töötama ilma serveri ja Directuseta; iga saidi muudatus võib seda mõjutada |

Soovitus: standardvaatajad. Arhiivis on peamine, et originaalid ja IIIF manifestid on loetavad ka teiste tööriistadega; vaataja on abivahend. Notke enda vaataja tasub teha siis, kui tellija nõuab, et arhiivist avanev vaade oleks saidiga samane. Suurused on mõõdetud kommentaaris.

## Piirangud / veel tegemata

- `checksums.sha256` katab kujutised ja logod, mitte manifeste, vaatajat ega README-d.

- `serve.ps1` / `start-windows.bat` **ei ole päris Windowsis testitud**, ainult kirjutatud PowerShell 5 API-de järgi. Testi enne kasutuselevõttu.
- Kogu saiti ühe lipuga ei võeta: nimeta ülemlehed `--tree` abil. Preservica ingest on hilisem samm.
- Tiled (IIIF Level 0) veel pole; suured pildid laetakse tervikuna, mis on aeglane.

## Testid

`tests/archive-package.spec.ts` (Playwright): (1) ehitab paketi kahest väikesest pildist, kontrollib failistruktuuri, manifesti ja kontrollsummasid ning avab paketi päris brauseris nii `file://` alt kui `serve.sh` kaudu; (2) valikuline saidi-režiimi test, mis vajab võrku.

```bash
npx playwright test tests/archive-package.spec.ts
# lisaks live-saidi test:
ARCHIVE_TEST_SITE=https://dev.uuringud.notke.eu npx playwright test tests/archive-package.spec.ts
```
