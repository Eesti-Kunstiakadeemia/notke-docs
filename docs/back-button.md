# TAGASI-nupu loogika (issue #10)

IIIF-vaaturi navi "TAGASI" / "BACK" link (`#iiif-back-link`, src/components/IIIIF.astro).
Nupp on olemas ainult mitte-avalehe lehtedel (`appearance === "arrows"`).

## Kuhu link viib (prioriteedi järjekorras)

1. **`?prev=<slug>` URL-is** (kliendipoolne override) — `is:inline` skript `IIIIF.astro`-s
   kirjutab lingi `href`-i ümber `/<prev>`-iks (`/en/<prev>` inglise lehel). See on
   eraldi mehhanism SSR-i arvutatud lingist, et see töötaks ka staatilises buildis.
2. **Lehe parent** (`parentRoute`, Directuse `parent_id`) — SSR arvutab `buildNavHref(parentRoute.slug)`.
   Sisuta (content-less) vahelehed jäetakse vahele, kuni leitakse sisuga parent
   (`resolveActualParent()` `[slug].astro`-s, sama loogika `en/[slug].astro`-s, issue #63).
3. **Avaleht** — parendita lehel `withLocalePrefix("/", locale)`: `/` (et) või `/en/` (en).

Locale: `withLocalePrefix()` (src/utils/iiifAnnotations.ts)
lisab inglise lehel `/en`-prefiksi (issue #62); tekst tuleb `m.back({}, { locale })`-ist.

## Kuidas `?prev=` tekib

- Naaberlehtede lingid (`buildNavHref(slug, currentPrev || parentRoute?.slug)`) kannavad
  `prev`-i edasi, nii et külastades õdesid-vendi jääb TAGASI viitama algsele lehele.
- Annotatsiooni appLink (`buildAppLink(appLink, slug, locale)`) lisab `?prev=<praegune slug>`,
  seega teisele lehele hüpanud kasutaja saab TAGASI-ga algsele lehele.

## Esilehe vaated (issue #10 põhisoov)

Esilehe "vaated" (nt PV-V1, PV-V2, PV-V3) on eraldi lehed oma slug'iga, seega on vaade
URL-is juba olemas: `/PV-V3` on otselink konkreetsele vaatele. Vaatest edasi liikudes
(alamleht, annotatsiooni appLink, naaberleht) kannab link `?prev=PV-V3`, mistõttu TAGASI
toob kasutaja tagasi **samasse vaatesse**, mitte avalehele. Kuni ükski vahepealne link
`prev`-i ei kaota (naaberlinkidel säilitatakse see), jääb see kogu teekonna vältel samaks.

## Testid

- tests/iiif-nav-locale.spec.ts — TAGASI locale-prefiks, `?prev=` override, parendita fallback.
- tests/content-less-parent-walk.spec.ts — sisuta parendi läbikõndimine et/en.
- tests/elisabeth-fixture.spec.ts — tagasilingi andmeleping.
