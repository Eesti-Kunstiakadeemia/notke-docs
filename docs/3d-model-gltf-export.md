# 3D-mudelite glTF eksport (2026-09-28)

Kokkuvõte, milliste `gltf-transform` seadetega Sketchfab'ist eksporditud
`scene.gltf` (+ `scene.bin` + `textures/`) mudeleid `.glb`-ks konverteerida,
et need töötaksid kõigis vaatureis, kus Notke neid näitab: Directuse
3D-annotatsiooni redaktor (Directus/extensions/directus-annotation-editor),
Mirador'i mudeli-vaatur ja Universal Viewer (UV). Mudelid ise elavad
`/Volumes/T7/3d/<mudeli-nimi>/scene.gltf`, väljund käib kausta kõrvale
`<mudeli-nimi>.glb`-na.

## Käsk

```bash
gltf-transform optimize scene.gltf ../<mudeli-nimi>.glb \
  --compress false \
  --texture-compress auto
```

**Mitte** kasutada tööriista enda vaikeväärtusi (pelgalt
`gltf-transform optimize scene.gltf out.glb`) — need lisavad kaks
laiendust, mis lõhuvad kolmandate osapoolte vaatureid (vt allpool).

## Miks mitte vaikeväärtused

`optimize` kasutab vaikimisi `--compress meshopt` ja
`--texture-compress webp`. Tulemus valideerub veatult ja näeb korralik
välja [gltf.report](https://gltf.report/)'is ning Directuse enda
redaktoris (kus `Annotation3DEditor.vue` teeb otsesõnu
`loader.setMeshoptDecoder(MeshoptDecoder)`), aga katki läheb mujal:

| Laiendus | Vaatur | Viga |
|---|---|---|
| `EXT_meshopt_compression` | UV (Universal Viewer) 3D moodul | `setMeshoptDecoder must be called before loading compressed files` — laadur tunneb laiendust, aga dekoodrit pole seadistatud |
| `EXT_meshopt_compression`, `EXT_texture_webp` | Mirador'i pakitud `model-viewer.js` | `THREE.GLTFLoader: Unknown extension "..."` — selle bundle'i three.js on liiga vana, ei tunne laiendusi üldse |

Kumbagi kolmanda osapoole vaaturit me ise parandada ei saa (võõras kood).
Ainus usaldusväärne lahendus on jätta need laiendused genereerimata.

`--compress false --texture-compress auto` annab tulemuseks
`extensionsUsed: KHR_materials_unlit` (universaalselt toetatud, ei vaja
dekoodrit) ja `extensionsRequired: none`.

## Suurus vs. ühilduvus

Testitud `hiob_f._28._b._notke_high_altar` peal (algne `scene.gltf`
33.26 MB):

| Seadistus | Suurus | Nõutavad laiendused |
|---|---|---|
| Vaikeväärtused (`--compress meshopt --texture-compress webp`) | 1.78 MB | `EXT_meshopt_compression`, `EXT_texture_webp`, `KHR_mesh_quantization` |
| Soovitatud (`--compress false --texture-compress auto`) | 6.55 MB | *(puuduvad)* |

Ülejäänud 10 mudeli peal jäid soovitatud seadistusega suurused
vahemikku 4.66–9.89 MB (algsed failid 30–68 MB) — endiselt suur võit
laadimisajas, ilma ühildumisriskita.

## Kui vaja veel väiksemat faili

Kui mõni konkreetne sihtkoht on kinnitatud (nt kindel three.js versioon,
kus dekoodrid on ise seadistatud — nagu Directuse redaktor), võib
konkreetselt selle jaoks eraldi `.glb` genereerida
`--compress draco`'ga (laialdasemalt toetatud kui meshopt, aga nõuab
samuti DRACOLoader'i seadistamist tarbija poolel) või tagasi
`--compress meshopt --texture-compress webp`'ga. Vaikimisi kõigi uute
mudelite jaoks kasuta siiski ülal toodud ühildumis-esmast käsku.

## Seotud

- Directus 3D annotation editor — ainus vaatur, kus meshopt on käsitsi seadistatud
- CSP `blob:` fix embedded tekstuuride jaoks: vt Directuse laienduse README/DEPLOYMENT ja `k8s/traefik-middleware.yaml` (`directus-csp-override`)
- Upstream issue teistele `directus-iiif` kasutajatele: [Archaeovision/directus-iiif#2](https://github.com/Archaeovision/directus-iiif/issues/2)

## OBJ (+ MTL + tekstuur) → GLB (2026-11-09)

Kui lähtematerjal on `.obj` (nt `Notke_web_set2_3D_obj2glb_H/`: 17 mudelit, 9–205 MB
OBJ-i, kõrval `.mtl` või `.obj.mtl` ja `.jpg` tekstuur), on kaks sammu:

```bash
obj2gltf -i mudel.obj -o mudel.raw.glb          # loeb MTL-i ja tekstuuri ise
gltf-transform optimize mudel.raw.glb mudel.glb --compress false --texture-compress auto
```

Teine samm on sama ühildumis-esmane seadistus nagu ülal (ilma meshopt/webp'ita).
Kogu kausta jaoks: `scripts/obj2glb-batch.sh <sisendkaust> [väljundkaust]`
(vaikimisi `<sisendkaust>/glb`, olemasolevaid `.glb` faile jätab vahele).

Nõuded: `npm i -g obj2gltf @gltf-transform/cli`. `.mtl` peab olema OBJ-iga samas
kaustas ja nimi peab vastama OBJ-i `mtllib` reale (`x.mtl` või `x.obj.mtl` — mõlemad
töötavad). Katsetatud `Notke_Maarja-center_pillow.obj` peal: 6.9 MB → 1.9 MB,
`extensionsUsed: none`.

### Lihtsustamine (OBJ mudelid on liiga rasked)

OBJ-d on fotogrammeetria toorvõrgud (kuni ~800 000 tippu); pärast `optimize`'i
oli suurim fail 41 MB, tekstuur sellest vaid ~1 MB. Seega tuleb **mesh'i** lihtsustada:

```bash
gltf-transform simplify in.glb out.glb --ratio 0.18 --error 0.01
```

`scripts/obj2glb-batch.sh` arvutab suhte ise nii, et fail jääb ~`TARGET_MB` (vaikimisi 7)
alla: `TARGET_MB=7 scripts/obj2glb-batch.sh <kaust>`. Tulemus 17 mudelil: 1,8–9,7 MB
(suurim `Notke-tbnkl-obj4marc2-6meshl`, suhe 0.18), laiendusi ikka pole.
Detaili kaotus on suurim just kõige tihedamatel võrkudel, vaata need vaaturis üle.

### Orientatsioon (OBJ on Z-üles, glTF Y-üles)

Fotogrammeetria OBJ-id on Z-üles; ilma pöörde parandamata avanevad vaaturis "pealtvaates" (pikali).
`scripts/glb-zup-to-yup.mjs` küpsetab tippudesse (POSITION + NORMAL) pöörde −90° ümber X-telje:
`(x, y, z) → (x, z, −y)`. `obj2glb-batch.sh` teeb seda viimase sammuna (`NO_ROTATE=1` lülitab välja).
Sketchfabi mudelid on juba õiges orientatsioonis, neile seda **ei** rakendata.
14 OBJ mudelile rakendati pööre; **pööramata** jäid `Notke_Maarja-center_pillow`, `Notke_Maarja_01_bc-K` ja `Notke_Maarja_figure_after_clean_face-only` (need olid juba õiges asendis). Esikülg (kummale poole figuur vaatab) tuleb
vaaturis üle vaadata, vajadusel lisa 180° pööre ümber Y.

### Materjal: unlit (2026-11-10) — ilma selleta on OBJ-mudelid vaaturis kahvatud

**Probleem.** `obj2gltf` teeb vaikimisi PBR-materjali. Fotogrammeetria tekstuuris on valgus juba sees
(*baked lighting*), seega valgustab vaatur seda peale veel. Notke 3D-vaatur (`AlephIIIF.tsx`, teek
`aleph-r3f`) kasutab vaikimisi hele HDRI keskkonda (`environmentMap: "apartment"`) ja
`ambientLightIntensity: 0` (`vendor/aleph-r3f-dist/index.es.js`). Tulemus: mudel on valge ja
madala kontrastiga, samal ajal kui MorphoSource'i UV (lihtne ambient + directional, ilma HDRI-ta) näitab
sama faili ilusti. Valge taust ega tekstuuri läbipaistvus pole põhjus (materjal on OPAQUE).
Sketchfabi mudelitel seda probleemi pole, sest nende materjal on `KHR_materials_unlit`.

**Lahendus.** Tee OBJ-mudelid samuti unlit: tekstuur kuvatakse nagu on, sõltumata vaaturi valgusest.
Tehakse konverteerimisel, vaaturit muutmata (aleph-i keskkonna muutmine mõjutaks ka teisi mudeleid):

```bash
obj2gltf -i mudel.obj -o mudel.raw.glb --unlit
# ... optimize / simplify / pööre nagu ülal ...
node scripts/glb-unlit-optional.mjs mudel.glb     # võtab laienduse extensionsRequired'ist välja
```

**Miks `glb-unlit-optional.mjs`.** `obj2gltf --unlit` märgib `KHR_materials_unlit` *nõutuks*
(`extensionsRequired`). Sketchfabi mudelitel on see ainult *kasutatud* (`extensionsUsed`), nõutud pole.
Nõutud tundmatu laiendus võib vanemas vaaturis (Mirador'i vana three.js) laadimise katki teha,
mittenõutud laiendus mitte, sel juhul kuvatakse lihtsalt PBR-ina. Skript teeb tulemuse Sketchfabi
mudelitega samaks: `extensionsUsed: KHR_materials_unlit`, `extensionsRequired: none`.

`scripts/obj2glb-batch.sh` teeb mõlemad sammud vaikimisi; `LIT=1` lülitab unlit'i välja.

**Kontrollitud.** `Notke_Maarja_01_bc-K` unlit-versioon (7,8 MB) aleph-vaaturis `/3d-test-2` peal on
"palju parem" kui PBR-versioon (kasutaja hinnang, 2026-11-10). Teisi vaatureid (UV, Mirador) pole selle
failiga eraldi testitud.

**Märkus.** Enne seda (2026-11-09) tehtud 16 OBJ-mudelit kaustas `/Volumes/T7/3d/Notke_web_set2_obj2glb/`
on **PBR** (mitte unlit) ja tuleb sama käsuga uuesti teha; `Notke_Maarja_01_bc-K_unlit-test.glb` on esimene unlit.

## Olemasolevad GLB-d (nt Metashape) → veebi-GLB (2026-11-13)

Kui lähtefail on juba `.glb` (tekstuur sees), jääb `obj2gltf` ära, ülejäänud töövoog on sama.
Skript `scripts/glb-batch.mjs` (ainult Node, töötab ka Windowsis):

```bash
node scripts/glb-batch.mjs <sisendkaust> [väljundkaust] [--target-mb 7] [--rotate] [--lit]
```

Sammud: `optimize --compress false --texture-compress auto` (pakib ka meshopt/Draco/WebP-sisendi lahti,
nii et väljund on ühilduv) → lihtsustus suuruse sihini (`--target-mb`, vaikimisi 7) → valikuline pööre
(`--rotate`, ainult Z-üles mudelitele; Metashape'i GLB-d on tavaliselt juba õiged, vaikimisi **ei** pöörata) →
**unlit** (`KHR_materials_unlit`, mittenõutud; `--lit` jätab PBR-i). Unlit on õige fotogrammeetria
tekstuurile, kus valgus on juba sees (vt "Materjal: unlit" ülal). Väljund vaikimisi `<sisendkaust>/glb-web`,
olemasolevaid faile jätab vahele.

Katsetatud OBJ-st tehtud PBR-GLB-dega (6,9 MB → 1,8 MB; 63 MB → 9,7 MB): `extensionsUsed:
KHR_materials_unlit`, `extensionsRequired: none`. Päris Metashape'i failidega pole veel proovitud.
Kasutab paketti `@gltf-transform/cli` (`npm i -g @gltf-transform/cli`). Skript leiab paketi ise (npm-i globaalne kaust, Node'i enda kaust,
`%APPDATA%\\npm`, projekti `node_modules`) ja käivitab CLI otse Node'iga, seega **PATH-is ei pea olema ei `npm` ega `gltf-transform`**
(toimib ka portatiivse/standalone Node'iga Windowsis).

### Kontroll enne Directusesse üleslaadimist (2026-12-15)

Põhjus: 2026-12-11 selgus, et 5 lehel kasutusel olevat mudelit (F14, F15, F17, F18, F21) polnud skriptist läbi lastud.
Need olid Metashape'i originaalid (PBR, 8192² tekstuur, 28–43 MB) ja vaaturis oli nägu valge. Directus ei märka seda,
nii et kontrolli käsitsi enne üleslaadimist:

```bash
node scripts/glb-batch.mjs --check <fail-või-kaust>     # --lit, kui PBR on teadlik valik
```

Ütleb iga faili kohta `OK` või `FAIL - põhjus` (väljumiskood 1, kui mõni FAIL). Reeglid:

| Kontroll | Miks |
|---|---|
| materjal on `KHR_materials_unlit` | PBR-i valgustab vaatur HDRI-ga (`apartment`) ja heledad kohad lähevad valgeks |
| `extensionsRequired` on tühi | nõutud tundmatu laiendus võib vana vaaturi katki teha |
| pole `EXT_meshopt_compression`, `EXT_texture_webp`, `KHR_draco_mesh_compression`, `KHR_texture_basisu` | Mirador'i pakitud three.js ei tunne neid |
| tekstuur ≤ 2048² | suuremat pole vaja ja see on aeglane (8192² = 14 MB JPEG) |
| fail ≤ 10 MB | kiire laadimine |

`glb-batch.mjs` käivitab sama kontrolli iga valmis faili peal ja trükib `WARNING`, kui midagi on valesti.
Directusesse lähevad ainult `OK` failid; originaale (Metashape'i GLB-d) Directusesse ei laadita.

**Kontrollitud (2026-12-11/15).** Unlit vs PBR sama faili peal (F16 Elisabeth, F18 Barbara) `/3d-test` lehel:
unlit on parem (kasutaja hinnang). Tekstuuri värvid optimeerimisel ei muutu (keskmine RGB 96,5/79,4/57,9 vs 96,5/79,5/57,9).
Test: `tests/glb-batch-check.spec.ts`.
