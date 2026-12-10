# Saját NAV-kompatibilis számlázó motor — kutatási jegyzet

> Ez a dokumentum a `nav-afa-monitor` repóban él ideiglenesen, amíg a számlázó
> motor önálló projektté nem válik (lásd az architektúra-döntést a dokumentum
> végén). Célja: minden eddig összegyűjtött, a kiállítás (manageInvoice)
> oldalhoz szükséges információ egy helyen, hogy ne kelljen újra utánanézni.
>
> Forrás minden adathoz: a NAV hivatalos "Online Szamla_interfesz
> specifikáció_HU_v3.0.pdf" (382 oldal, letöltve és átnézve 2026-12-10-én),
> és a `github.com/nav-gov-hu/Online-Invoice` publikus repó.

## 1. Hol van a hivatalos dokumentáció / segítség

- **GitHub repó (MIT licenc):** https://github.com/nav-gov-hu/Online-Invoice
  - `src/schemas/nav/gov/hu/OSA/` — a hivatalos XSD-k: `invoiceApi.xsd`,
    `invoiceBase.xsd`, `invoiceData.xsd`, `invoiceAnnulment.xsd`,
    `serviceMetrics.xsd` + `CHANGELOG_2.0.md` / `CHANGELOG_3.0.md`
  - `sample/` — API sample, Data sample, WADL minta fájlok
  - `docs/API docs/hu/` — dátumozott interfész-spec PDF-ek (2025.01 — 2026.02
    közötti frissítések látszanak, kb. 1-2 havonta jön új verzió)
  - Issue tracker (koncepcionális kérdésekre válaszolnak), Wiki (közösségi
    tudásbázis), CONTRIBUTING.md (PR-folyamat, névkonvenciók)
- **Közös típusok repó:** https://github.com/nav-gov-hu/Common (`common.xsd`)
- **Végpontok:**
  - Teszt frontend: `onlineszamla-test.nav.gov.hu`
  - Teszt API: `api-test.onlineszamla.nav.gov.hu`
  - Éles frontend: `onlineszamla.nav.gov.hu`
  - Éles API: `api.onlineszamla.nav.gov.hu`
- **Önellenőrző eszközök, amiket a NAV maga ajánl** (spec 7.1. fejezet):
  online SHA-512/SHA3-512/CRC32/AES-128-ECB kalkulátorok, XML
  jólformázottság-/sémaellenőrző (`xmlvalidation.com`), regex-ellenőrző.
- **Helpdesk (spec 7.2. fejezet):** éles rendszer hibáira a nav.gov.hu
  kapcsolatfelvételi űrlapja ("Online számlával kapcsolatos informatikai
  hibák bejelentése"); **kizárólag a teszt-környezetre és a
  számlaadat-szolgáltatás interfészre vonatkozó fejlesztői technikai
  segítség** egy, az Online Számla rendszer saját felületén közzétett
  e-mail-címen (ez a felület JS-renderelt, a konkrét címet csak
  bejelentkezve/manuálisan tudjuk kiolvasni, amikor odáig érünk).

## 2. Regisztráció / hitelesítés — jó hír

A regisztráció lépései (spec, "Adózókra vonatkozó használati követelmények"):
1. Adózó regisztráció az Online Számla webfelületen
2. **Technikai felhasználó** létrehozása (csak elsődleges felhasználó teheti)
3. **Aláírókulcs + cserekulcs** generálása a technikai felhasználóhoz
4. Jogosultság beállítása, hogy a technikai felhasználó jogosult-e a
   beküldött adatok utólagos lekérdezésére

**Ez pontosan ugyanaz a hitelesítő adat (login, jelszó, aláírókulcs,
cserekulcs), amit a meglévő ügyfeleink már megadtak az olvasáshoz** — tehát
elvileg nincs szükség új regisztrációra tőlük. **Egyetlen nyitott kérdés:**
nem derül ki a spec-ből, hogy van-e külön, finomabb jogosultság-kapcsoló
kifejezetten a *beküldésre* (a 4. pont csak az utólagos *lekérdezésről*
beszél) — ezt a saját NAV Online Számla felületén kell majd manuálisan
ellenőrizni/bekapcsolni, mielőtt bármelyik ügyfélnek számlát próbálnánk
kiállítani.

**Fontos korlát:** a teszt- és éles környezet regisztrációja és kulcsai
teljesen különállóak — a teszten generált kulcsok sosem működnek élesben, és
fordítva.

## 3. A manageInvoice requestSignature pontos képlete (tesztvektorral!)

Ez a legfontosabb technikai darab — innen tudunk unit tesztet írni NAV-hívás
NÉLKÜL, a saját implementációnk ellenőrzésére.

**Képlet** (spec 1.5.1. fejezet):

```
partialAuth = requestId + maszkolt_timestamp(YYYYMMDDhhmmss, UTC) + aláírókulcs

minden egyes invoiceOperation / annulmentOperation elemhez (index 1..100):
  indexHash[i] = UPPER(SHA3-512( operation_literál + base64(invoiceData_vagy_invoiceAnnulment) ))

requestSignature = UPPER(SHA3-512( partialAuth + indexHash[1] + indexHash[2] + ... + indexHash[n] ))
```

A `cryptoType` attribútum kötelező a `requestSignature` tagen: `SHA3-512`.

**Hivatalos tesztvektor** (fiktív példa a specifikációból — ezzel kell a
saját implementációnkat ellenőrizni, mielőtt NAV-hoz nyúlunk):

```
requestId  = TSTKFT1222564
timestamp  = 2017-12-30T18:25:45.000Z   (maszkolva: 20171230182545)
aláírókulcs = ce-8f5e-215119fa7dd621DLMRHRLH2S

1. index: operation=CREATE, invoiceData(base64)=QWJjZDEyMzQ=
   -> hash alapja: "CREATEQWJjZDEyMzQ="
   -> indexHash[1] (UPPER) =
      4317798460962869BC67F07C48EA7E4A3AFA301513CEB87B8EB94ECF92BC220A89C
      480F87F0860E85E29A3B6C0463D4F29712C5AD48104A6486CE839DC2F24CB

2. index: operation=MODIFY, invoiceData(base64)=RGNiYTQzMjE=
   -> hash alapja: "MODIFYRGNiYTQzMjE="
   -> indexHash[2] (UPPER) =
      A881218238933F6FFB9E167445CB4DAA9749BCF484FDE48AB7649FD25E8B634A473
      6A65A7C4A8E2831119F739837E006566F97370415AAD55E268605206F2A6C

partialAuth = "TSTKFT122256420171230182545ce-8f5e-215119fa7dd621DLMRHRLH2S"

teljes string = partialAuth + indexHash[1] + indexHash[2]

requestSignature = UPPER(SHA3-512(teljes string)) =
  60BC80609EE3B8F42FE904200A49A1921A1DADA08D55319ACD40C59F626514B74EE
  A49011D372600A10DBCF8199D590DA9C2841D987308F2D83DAE17C2470C42
```

**Teendő:** ebből írjunk egy `nav-auth.test.ts`-t (vagy hasonlót), ami pontosan
ezt a bemenetet adja a leendő `computeInvoiceRequestSignature()`
függvénynek, és az eredményt a fenti, hivatalos kimenettel hasonlítja össze.

**Megjegyzés a meglévő kódunkhoz:** a `src/nav-auth.ts`-ben már ott van egy
előre megírt figyelmeztetés (2026-os korábbi munkamenetből), ami pontosan
jelzi, hogy ez a bonyolultabb aláírás még nincs implementálva — ez a fenti
képlet most már megvan hozzá.

## 4. A számla-XML kötelező tartalma — hivatalos adatszótár + kötelezőségi tábla

A spec III. melléklete ("Az Online Számla rendszer adatszótára") pontosan
megadja, mely mező **technikailag kötelező**, mely **Áfa törvény szerint
kötelező**, és mely **az adatszolgáltatásban kötelező** — ez a három oszlop
nem mindig esik egybe (pl. egy mező technikailag opcionális, de ha
releváns az adott számlára, akkor kötelező kitölteni).

### Mindig kötelező mezők (csomópont szerint)

**Felső szint (`InvoiceData`):**
- `invoiceNumber` — Áfa tv. 169.§ b) / 170.§ (1) b) — a számla/módosítás sorszáma
- `invoiceIssueDate` — Áfa tv. 169.§ a) / 170.§ (1) a) — kelte
- `completenessIndicator` — technikailag kötelező (jelöli, maga a számla-e az adatszolgáltatás)

**`invoiceHead` / `supplierInfo` (eladó):**
- `supplierTaxNumber`, `supplierName`, `supplierAddress` — mind kötelező
- `supplierBankAccountNumber` — NEM kötelező

**`invoiceHead` / `customerInfo` (vevő):**
- `customerVatStatus` — mindig kötelező, lehetséges értékek:
  - `DOMESTIC` — belföldi áfaalany
  - `OTHER` — egyéb (belföldi nem áfaalany, nem természetes személy,
    külföldi áfaalany és külföldi nem áfaalany, nem természetes személy)
  - `PRIVATE_PERSON` — nem áfaalany (belföldi vagy külföldi) természetes személy
- `customerTaxNumber` — csak ha releváns (DOMESTIC esetén igen; PRIVATE_PERSON
  esetén **NEM szerepelhet** adószám-adat — a NAV elutasítja, ha mégis van)
- `customerName`, `customerAddress` — ha releváns, kivéve magánszemély vevő

**`invoiceDetail`:**
- `invoiceCategory` (NORMAL / SIMPLIFIED / AGGREGATE), `invoiceDeliveryDate`
  (normál számlánál kötelező — Áfa tv. 169.§ g)), `currencyCode`,
  `invoiceAppearance` (PAPER / ELECTRONIC / EDI / UNKNOWN jellegű értékek)
  — mind kötelező az adatszolgáltatásban

**`invoiceLines` (tételsoronként):**
- `lineNumber` — **1-től induló, ismétlés és kihagyás nélküli sorszám**
  (ez a NAV-sémában explicit kimondott szabály — de csak a **tételsorokra**
  vonatkozik egy számlán belül, NEM magára a számla-sorszámra!)
- `lineExpressionIndicator`, `lineDescription`, és normál/gyűjtőszámla esetén
  `lineAmountsNormal` (vagy egyszerűsített számlánál `lineAmountsSimplefied`)
  — kötelezők

**`invoiceSummary`:**
- normál/gyűjtőszámla esetén `summaryNormal` → `summaryByVatRate` →
  `invoiceNetAmount`, `invoiceNetAmountHUF`, `invoiceVatAmount`,
  `invoiceVatAmountHUF` — mind kötelező
- `invoiceGrossAmount`, `invoiceGrossAmountHUF` — technikailag mindig kötelező

### ⚠️ Fontos, amit NEM a NAV-sémában találunk

A **számla-sorszám (invoiceNumber) folytonossági/kihagyásmentességi
kötelezettsége** (amiről a könyvelők/ügyvédek szoktak beszélni) **nem
szerepel explicit módon ebben a NAV-specifikációban** — a NAV sémája csak azt
írja elő, hogy a sorszám **egyedi** legyen (Áfa tv. 169.§ b) alapján), és a
gapless/sorfolytonos szabály, amit a spec explicit kimond, **csak a
tételsorokra (`lineNumber`) vonatkozik egy számlán belül**, nem magára a
számla-sorszámozásra a teljes vállalkozás szintjén. **Ez a kérdés
(kell-e a számlasorszámnak is folytonosnak/kihagyásmentesnek lennie, és ha
igen, melyik jogszabályból ered pontosan — Áfa tv. vagy Számviteli tv.)
továbbra is tisztázásra vár, könyvelő/ügyvéd bevonásával, mielőtt
numbering-logikát építünk.**

## 5. Helyesbítés / sztornó (módosító számla)

- A módosító/sztornó számlákhoz az `invoiceReference` csomópont tartozik:
  `originalInvoiceNumber` (az eredeti számla száma), `modifyWithoutMaster`
  (jelzi, ha az eredeti számláról még nem történt adatszolgáltatás — pl. régi,
  NAV-nak be nem jelentett számla javítása), `modificationIndex` (a módosítás
  saját sorszáma).
- **A módosító okirat saját sorszámát NEM az `invoiceReference` tartalmazza**
  — azt az `invoiceNumber` mező (a felső szinten).
- Minden alapszámlához csak **ugyanolyan vagy magasabb API-verziójú** módosító/
  sztornó-adatszolgáltatás küldhető be (pl. 2.0-s alapszámlához beküldhető egy
  3.0-s sztornó, fordítva nem).
- A `newCreatedLines` csomópont csak módosító/sztornó számláknál képződik.

## 6. Nyílt forráskódú referenciák (NEM függőségként, csak tanulmányozásra)

| Könyvtár | Licenc | Megjegyzés |
|---|---|---|
| `eshton/open-nav` | MIT | Legteljesebb TS csomag, de a `manageInvoice` beküldést még nem tesztelték élő NAV-sandbox ellen |
| `angro-kft/nav-connector` | GPL-3.0 | Érettebb "transport layer" (255 commit, npm csomag), de csak a HTTP-hívásokat kezeli, az XML-t magunknak kell összeállítani |
| `openszamla/openszamla` | AGPL-3.0 | Korai (0 csillag), csak tanulmányozásra |

**Döntés:** a saját kódunkra (`nav-auth.ts`/`nav-client.ts`) építünk tovább,
nem adoptálunk külső függőséget — ezeket csak referenciaként nézzük meg, ha
elakadunk valamelyik részletnél.

## 7. Architektúra-döntés (2026-12-10)

- **Külön git-repó**, saját adatbázis-táblákkal (akár külön Supabase-projekt),
  saját háttér-folyamatokkal — nem a meglévő napi-cron mintára építve.
- A számlakiállítás **nem kötegelt (batch) feladat**, hanem **kérésre azonnal
  lefutó, állapotkövető, idempotens** folyamat kell legyen (beküldve → NAV-ra
  vár → elfogadva/elutasítva), mert a `manageInvoice` aszinkron (be kell
  küldeni, majd `queryTransactionStatus`-szal rá kell kérdezni).
- A NAV-aláírás/beküldés **sosem futhat böngészőben** — csak szerveroldalon
  (ahogy most is).
- Monitorozás/riasztás: Sentry (már elérhető eszköz).
- Csak a meglévő oldalaink **multi-page** (nem SPA) felépítése miatt eleve
  izolált — egy új `szamlazo.html` hibája nem tudja ledönteni a többi oldalt.
- **Csak akkor kötjük be véglegesen a Cégfókusz felületébe**, ha a külön
  projekt már átment a NAV sandbox-teszten (aláírás unit teszt → sandbox
  `manageInvoice`-hívás → `queryInvoiceData`-val visszaellenőrzés → párhuzamos
  pilot-teszt egy valós vállalkozáson).

## 7b. A teljes `ManageInvoiceRequest` boríték — két új felismerés

A NAV hivatalos API-mintájából (`sample/API sample/manageInvoice.xml`)
kiderült két dolog, ami a meglévő (olvasó oldali) `nav-afa-monitor`
kódunkból **nem volt ismert**:

1. A `software` blokk manageInvoice esetén **két extra mezőt** is
   tartalmaz a meglévő `buildCommonHeaderXml`-hez képest:
   `softwareDevCountryCode` (pl. "HU") és `softwareDevTaxNumber`.
2. Van egy **`exchangeToken` elem közvetlenül a kérés törzsében**
   (`</software>` után, `<invoiceOperations>` előtt) — ez a nem-manageInvoice
   lekérdezéseknél (queryInvoiceDigest, queryInvoiceData stb.) NEM jelenik
   meg így, csak manageInvoice/manageAnnulment esetén.

A teljes boríték felépítése (lényegretörően):

```
ManageInvoiceRequest
├── common:header (requestId, timestamp, requestVersion=3.0, headerVersion=1.0)
├── common:user (login, passwordHash SHA-512, taxNumber, requestSignature SHA3-512)
├── software (+ softwareDevCountryCode, softwareDevTaxNumber)
├── exchangeToken
└── invoiceOperations
    ├── compressedContent (true/false)
    └── invoiceOperation[] (index, operation CREATE/MODIFY/STORNO, invoiceData base64, [electronicInvoiceHash])
```

Ez (és a 3. mérföldkő idáig) a `cegfokusz-szamlazo` repóban implementálva
és tesztelve: `src/manage-invoice-request.ts`.

## 8. Nyitott kérdések / következő lépések

1. **Saját NAV-fiókodban ellenőrizni:** a meglévő technikai felhasználód
   jogosult-e beküldésre is, nem csak lekérdezésre (ezt csak te tudod
   megnézni/bekapcsolni).
2. **Számlasorszám-folytonosság jogi forrása** — könyvelő/ügyvéd
   megerősítése kellene, mert a NAV-spec ezt nem mondja ki explicit módon
   (lásd 4. pont).
3. **A fejlesztői teszt-helpdesk pontos e-mail-címe** — az Online Számla
   rendszer saját (JS-renderelt) felületén van, manuálisan kell megnézni,
   amikor odáig érünk.
4. **Első konkrét lépés:** a `computeInvoiceRequestSignature()` megírása és
   a fenti tesztvektorral ellenőrzése — ez NAV-hívás nélkül, kockázatmentesen
   elkezdhető.
