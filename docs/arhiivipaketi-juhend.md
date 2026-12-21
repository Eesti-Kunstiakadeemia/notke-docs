# Arhiivipaketi koostamine ja Preservicasse saatmine (juhend Directuse kasutajale)

Arhiivipakett on uuringute avaldatud sisu hoiukoopia EKA Preservicas. See koosneb kahest failist:

- **PDF-kataloog** – loetav kataloog piltide, 3D vaadete ja tekstidega;
- **ZIP** – originaalfailid, 3D mudelid ja vaatajad, mida saab avada ilma saidita.

Paketti lähevad **ainult avaldatud** lehed (staatus *published*). Mustandid jäävad välja.

> **Tähelepanu:** Preservicasse saadetud failid on **avalikud**: need on EKA Digivaramus kõigile nähtavad ja allalaaditavad. Enne käivitamist veendu, et avaldatud lehtedel pole midagi, mis ei tohi olla avalik.

## 1. Kus see asub

Logi Directusesse ja ava vasakust menüüst **Publitseerimine**. Keri jaotiseni **Arhiivipakett**.

![Lehe Publitseerimine jaotis Arhiivipakett](img/arhiivipakett/1-leht.jpg)

## 2. Enne käivitamist

Vaata sama lehe allosas välja **Preservica staatus**:

- **saadetud** või tühi – võid käivitada;
- **töötleb** – eelmist saatmist pole veel kinnitatud. Võid siiski käivitada: kõigepealt kontrollitakse Preservicast, kas see on kohale jõudnud. Kui ei ole, siis uut saatmist ei tehta ja jooks märgitakse ebaõnnestunuks.

## 3. Käivitamine

Vajuta **Koosta arhiivipakett**. Avaneb kinnitusaken.

![Kinnitusaken valikutega](img/arhiivipakett/2-kinnitusaken.jpg)

Vali, mida koostada ja saata:

![Valikud: mõlemad, ainult PDF, ainult ZIP](img/arhiivipakett/3-valikud.jpg)

| Valik | Mis juhtub | Millal kasutada |
|---|---|---|
| **Mõlemad (PDF ja ZIP)** | Koostatakse ja saadetakse mõlemad. | Tavaline juhus, kui sisu on muutunud. |
| **Ainult PDF** | Uuendatakse ainult kataloogi. ZIP jääb Preservicas muutmata. | Parandasid tekste või pilte ja vaja on ainult uut kataloogi. |
| **Ainult ZIP** | Saadetakse ainult ZIP. PDF jääb muutmata. | On vaja ainult uut failide koopiat. Seda on tunduvalt kiirem koostada. |

Linnuke **Renderda kõik 3D vaated uuesti** jäta tavaliselt tühjaks. Muutunud 3D mudelite vaated tehakse niikuinii uuesti, muutumatute omad võetakse eelmisest korrast. Märgi linnuke ainult siis, kui PDF-i 3D pildid paistavad valed.

Lõpuks vajuta **Käivita**. **Loobu** sulgeb akna ja midagi ei käivitu.

Kui ilmub teade, et koostamist **ei käivitatud**, on eelmine koostamine veel töös. Oota, kuni see lõpeb.

## 4. Kui kaua see võtab

- **Koostamine ja üleslaadimine:** kuni umbes 2 tundi. Kauem võtab siis, kui palju 3D vaateid tuleb uuesti teha. Brauseri võid vahepeal sulgeda.
- **Preservica töötlemine:** minutitest mitme tunnini.

Koostamise lõppemisest või ebaõnnestumisest saad Directuses teate.

## 5. Tulemuse kontroll

Sama lehe allosas näed, mis seis on. Värskenda lehte, et näha uusimat seisu.

![Seis: saatmise aeg, lingid, ID-d ja staatus](img/arhiivipakett/4-seis.jpg)

| Väli | Tähendus |
|---|---|
| **Viimane pakett**, **Tulemus** | Millal pakett koostati ja kas see õnnestus (*valmis* / *ebaõnnestus*). |
| **Saadetud Preservicasse** | Viimase saatmise aeg. |
| **Preservica staatus** | *töötleb* – üles laaditud, Preservica alles töötleb; *saadetud* – kohal ja kontrollitud; *ei kinnitunud* – 12 tunni jooksul kinnitust ei tulnud. |
| **Ava PDF Preservicas**, **Ava ZIP Preservicas** | Lingid failidele EKA Digivaramus. |
| **Preservica kinnitas** | Millal fail kontrolliti ja õigeks tunnistati. |

Staatust kontrollitakse automaatselt umbes kord tunnis, kuid vahel võib kontroll hilineda mitu tundi. *töötleb* ei tähenda viga.

## 6. Mis Preservicas juhtub

- **PDF** asendatakse **samas kohas**: link jääb samaks ja Preservica hoiab vana versiooni alles.
- **ZIP** on asendamiseks liiga suur, seepärast tekib **igal saatmisel uus objekt**, mille pealkirjas on kuupäev. Vanad ZIP-id jäävad alles. Kui neid pole vaja, tuleb need Preservicas käsitsi kustutada (kustutamise peab kinnitama teine kasutaja).

## 7. Kui midagi läheb valesti

| Olukord | Mida teha |
|---|---|
| **Tulemus** on *ebaõnnestus* | Kui staatus oli käivitamise ajal *töötleb*, ei olnud eelmine saatmine veel Preservicas kohal: oota ja proovi hiljem uuesti. Muul juhul proovi kohe uuesti. Kordumisel saada tehnilisele toele **Ava töövoo logi** link. |
| Staatus on *töötleb* üle poole päeva või *ei kinnitunud* | Pöördu tehnilise toe poole. Ära saada mitu korda järjest. |
| Link ütleb *Search Error* | Fail pole veel avalikult nähtav või Digivaramu on ajutiselt maas. Proovi hiljem; kui kordub, pöördu tehnilise toe poole. |
