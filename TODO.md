# Hátralévő fejlesztési lista

## Javasolt sorrend

1. **Sürgős, határidős** — #2 (E-nyugta, 2026.09.01-i kötelezettség)
2. **Dizájn-alap** — #10 (redesign, mielőtt több felület épül rá — így nem kell duplán megcsinálni)
3. **Meglévő pilot-ügyfél mélyítése** — #1, #18, #5, #9, #8
4. **Új adatforrás-integrációk** — #3 (blokkolva mintafájlig), #4, #6
5. **Monetizáció / publikus indulás előkészítése** — #11, #12, #15
6. **Növekedési / halasztható** — #7, #14, #13, #17
7. **Legvégén** — #16 (jogi papírok, piacra lépéskor)

*(Megjegyzés: ha egy ötlet kapcsán menet közben új lehetőség merül fel, azt megjegyzésként a kapcsolódó pont alá fűzöm.)*

## Tételek

1. ✅ Házipénztár-egyeztetés — kész ("A" szint: teljes pénztárkönyv). Új
   `public/hazipenztar.html` oldal + `cash_movements`/`cash_counts` táblák.
   Automatikusan behúzza a pénztárgépes készpénzes eladást, a kiadásokat/
   bevételeket és az időszaki fizikai leltárt a felhasználó rögzíti kézzel
   (ezt a NAV nem látja). Minden leltár új kiindulópont, eltérés-számítással.
   **TEENDŐ nálad:** a migrációt (`supabase/migrations/20260812000000_hazipenztar.sql`)
   alkalmazni kell Supabase-ben (`supabase db push`, lásd README) — enélkül
   az oldal hibát dob.
2. ✅ E-nyugta felkészültség-jelző (2026.09.01-i kötelezettség) — kész (dashboard,
   a `cash_registers` tábla alapján személyre szabott zöld/sárga jelzés)
3. ✅ KOBAK-import — KÉSZ, ÉLESBEN MŰKÖDIK (2026.09.16, a korábbi
   2026.09.04-i "lezárva" megjegyzés TÉVES volt, ÁTÍRVA 2026.11.12-n miután
   a felhasználó jelezte, hogy nála ténylegesen működött). A KOBAK-portálról
   (kobakonline.nav.gov.hu) letölthető napi zárás-összesítő Excel-exportot
   az "Adatpótlás" oldalon fel lehet tölteni ("kobak_penztargep" típus) —
   a `src/process-upload.ts` ebből NAPI bontásban, ÁFA-kulcsonként (A/B/C/D/E
   betű) kiolvassa a bruttó forgalmat, és csak a hiányzó napokra tölti fel
   az `opg_receipt_items` táblába (a rendes NAV-szinkronnal azonos táblába).
   A felhasználónál ez ténylegesen lefutott: 5 hiányzó nap pótlása a
   2026.01.02–2026.07.31 közötti időszakból, 558 166 Ft bruttó forgalommal
   — tehát a NAV OPG-API 14 napos lekérdezési korlátja NEM jelent valódi
   adatvesztést, amíg a felhasználó maga letölti a KOBAK-exportot a
   korlát lejárta előtt, mert az onnan utólag is feltölthető.
3b. ✅ Számla-pótló (backfill) szkript — kész, első futás lefutott (2026.09.04):
    a napi szinkron csak 34 napra visszamenőleg kérdezi le a NAV Online
    Számla adatait, ezért egy cég csatlakozásakor a korábbi hónapok
    kimaradtak. `src/backfill-invoices.ts` + `.github/workflows/
    backfill-invoices.yml` (kézzel, GitHub Actions workflow_dispatch-csel
    indítható) tetszőleges dátumtól visszatölti a bejövő/kimenő számlákat,
    30 napos darabokban, lapozást kezelve. Első futás 2026.01.01-től:
    381 számla feldolgozva (1 hibás), 522 ÁFA-sor feltöltve.
    **TEENDŐ, ha skálázunk (lásd #12):** ma ezt még GitHub Actions
    workflow_dispatch-en keresztül hívja meg egy Edge Function — ez a
    felhasználó felől már gombnyomásra megy (lásd alább), de a mögötte lévő
    GITHUB_DISPATCH_TOKEN/Edge Function beállítás sok céggel skálázva
    átgondolandó.
    ✅ **UI kész (2026.09.04):** önálló "Adatpótlás" oldal a sidebar
    menüben (`public/adatpotlas.html`, Házipénztár és Beállítások között)
    — a felhasználó maga választ kezdő dátumot, egy gombbal indítja
    (`supabase/functions/trigger-backfill/`). Korábban a Beállítások oldal
    aljára volt eldugva, ahol senki nem kereste — a felhasználó jelezte,
    hogy ez nem felhasználóbarát, ezért került ki külön menüpontba.
4. ✅ Könyvelői egyeztetés-feltöltés — **teljesen kész, élesben tesztelve
   és működik (2026.09.16)**. Saját sidebar-menüpontja és oldala van
   (`public/konyveloi-egyeztetes.html`) — egy oldalon a magyarázat,
   feltöltés és eredmény, a dashboardon pedig egy jól látható
   "Könyvelői egyeztetés megnyitása" gomb mutat ide (korábban az
   Adatpótlás oldal aljára volt eldugva, és külön oldalon jelentek meg
   a részletek — a felhasználó kérésére önálló, végigvezetett oldal lett).
   Feltöltés után automatikusan elindul: `supabase/functions/
   trigger-process-upload/` → `.github/workflows/
   process-upload.yml` → `src/process-upload.ts`. A PDF-et pozíció (x/y
   koordináta) alapján olvassa ki (a nyers szövegkinyerés összekeverte az
   oszlopokat a QualitySoft Diamond "Részletes ÁFA kimutatás"
   riport-típusnál), kiolvassa a riport fejlécéből az időszakot is, és
   **csak az arra az időszakra eső** NAV-bejövő-számlákkal veti össze
   (korábban a teljes évet nézte egy negyedéves kimutatáshoz, ami
   irreálisan magas "hiányzó" számot adott — javítva).
   Az eredmény egy külön táblában (`reconciliation_findings`) és egy
   részletes, táblázatos oldalon jelenik meg
   (`public/egyeztetes-reszletek.html`: bizonylatszám, szállító, dátum,
   nettó/ÁFA/bruttó) — nem csak egy rövid szövegben. A **dashboardon** is
   megjelenik egy "Könyvelői egyeztetés" kártya, link a részletekre.
   A hibás (nem szám tartalmú) bizonylatszám-felismeréseket kiszűrjük.
   **Ismert korlát, tisztázva a felhasználóval:** PDF-ből 100%-osan
   hibátlan kiolvasás technikailag nem garantálható (néhány több sorba
   tördelt tétel kimaradhat a felismerésből — inkább kimarad, mint hogy
   hibásan párosuljon). Az Adatpótlás oldal magyarázata most már
   kifejezetten javasolja Excel/CSV kérését a könyvelőtől PDF helyett
   (ha van ilyen exportja), mert az kétértelműség nélkül, tökéletesen
   feldolgozható lenne — ha a felhasználó tud ilyet szerezni, érdemes
   megírni hozzá is a feldolgozást.
   Csak a "konyveloi_afa" típusú PDF-eket dolgozza fel — a "kobak_penztargep"
   típusúakat egyelőre csak tárolja (nincs minta-fájl hozzá).
   **Élesítés közben felmerült és javított hibák (mind megoldva):**
   - a `manual_data_uploads`/`reconciliation_findings` táblákhoz a
     `service_role`-nak nem volt jogosultsága (csak `authenticated`-nek
     adtuk meg korábban) — "permission denied" hibát adott, míg ki nem
     derült a debug-üzenettel
   - a `trigger-process-upload` Edge Function 12 napig érintetlenül állt,
     és valamiért nem volt elérhető (404) — törlés + újra-deploy oldotta meg
   - a `pdf-parse` npm csomag hibásan "debug módnak" hiszi magát ESM/tsx
     környezetben, és egy nálunk nem létező, saját teszt-PDF-et próbál
     megnyitni induláskor — ez minden feldolgozást elhasalt, amíg ki nem
     derült a GitHub Actions logból; a belső `pdf-parse/lib/pdf-parse.js`
     modult importálva elkerülhető
   - fájlnévben lévő zárójel/szóköz "Invalid key" Storage-hibát adott —
     a tárolási útvonalhoz most a fájlnevet biztonságos formára alakítjuk
4b. ✅ Dokumentum-megosztó portál a könyvelővel — KÉSZ (2026.11.12).
    `public/dokumentumok.html`: a vállalkozó tetszőleges mélységű mappákat
    hozhat létre (induláskor automatikusan kap "Számlák" és
    "Bankszámlakivonat" mappát, év/hónap albontással), tölthet fel és
    törölhet fájlokat (Supabase Storage, `company-documents` bucket). A
    hozzá rendelt könyvelő (`companies.referred_by_accountant_id`)
    ugyanezt a nézetet nyitja meg a saját dashboardjáról ("Dokumentumok
    megnyitása" link), csak OLVASÁSRA — RLS mind a táblákon, mind a
    storage.objects-en. Az oldal tetején automatikus összesítő is van a
    NAV-szinkronból már meglévő bejövő számlákról (ÁFA-kulcsonkénti és
    partnerenkénti bontás az aktuális hónapra).
    Eredeti terv (lásd alább) ÖTVÖZVE a felhasználói visszajelzéssel: NEM
    meghívásos/elfogadásos `company_accountant_links` tábla lett, hanem a
    már meglévő `accountants`/`referred_by_accountant_id` kapcsolat
    bővült — a Beállítások oldalon utólag is megadható/módosítható az
    ajánlói kód (`link_company_to_accountant` SQL függvény, megerősítő
    kérdéssel, a könyvelő nevét mutatva előtte).

    *(Eredeti terv, archívumként megtartva:)*
    TERV PONTOSÍTVA (2026.09.16): a vállalkozás fel tudna tölteni mindent,
    amit a könyvelő kér (bankszámla-kivonat, számlák, egyéb bizonylat), a
    könyvelő pedig egy helyről le tudná tölteni — mindketten látnák, mi van
    feltöltve és mi hiányzik. Felmértük a piaci megoldásokat (Kulcs-Soft
    Kulcs Connect, Cashbook, Accace online portál) — mindegyik ugyanazt a
    mintát követi: kategorizált feltöltés (kimenő/bejövő számla, bank-
    kivonat, szerződés, egyéb) + könyvelői oldali nézet, ahol látszik mi van
    meg és mi hiányzik + kétirányú megjegyzés-lehetőség.
    **Döntés a felhasználóval (2026.09.16):** a könyvelő saját, teljes
    értékű fiókkal férjen hozzá (nem egyszerű tokenes linkkel) — regisztrál,
    bejelentkezik, és csak a hozzá rendelt cégek adatait látja.
    **Vázlatos terv, amikor sorra kerül:**
    - `accountants` tábla + `company_accountant_links` (meghívásos/
      elfogadásos hozzárendelés, melyik könyvelő melyik céghez fér hozzá)
    - könyvelői bejelentkezés után külön nézet: csak a hozzárendelt cégek
      dokumentumtára, kategorizálva
    - vállalkozói oldalon feltöltés kategóriával + checklist, hogy mi
      hiányzik még a könyvelő kérése szerint
    - kétirányú megjegyzés-lehetőség
    - Storage + RLS a meglévő `manual_data_uploads`/Storage mintára építve,
      könyvelői szerepkörrel bővített jogosultsággal
    Egyelőre nem kezdtük el — a listán utána következő pontokkal (#6, #7,
    #8) haladunk tovább, ez akkor kerül elő, amikor a sorban ideérünk.
5. ✅ Anomália-jelzés — kész (dashboard). ÁFA-kulcsonként hasonlítja a beszerzést
   (bejövő számla) és az értékesítést (kimenő számla + pénztárgép) a kiválasztott
   időszakra; 2,5x-nél nagyobb arányú, min. 50 000 Ft-os eltérésnél jelez,
   mindkét irányban (hiányzó bejövő számla / hiányzó értékesítési tétel gyanúja)
6. ⏳ Iparűzési adó-becslő — FOLYAMATBAN (2026.11.20). Nettó árbevétel megvan
   automatikusan, a levonható tételeket (anyagköltség, ELÁBÉ, közvetített
   szolgáltatás, alvállalkozói díj) kézzel kell majd megadni/kategorizálni
   (szállító-memória + AI-javaslat kombinációja tervezve, AI csak új/
   ismeretlen partnereknél, becsült havi AI-költség: pár cent-1 dollár
   Claude Haiku 5.5-tel, token-alapú, nincs havidíj).
   **Megépítve:** `invoice_line_items` + `partner_category_defaults` táblák,
   `src/invoice-parsing.ts` közös modul (`extractLineItems`), a napi szinkron
   és a backfill-szkript is kinyeri és feltölti a NAV-számlák tételsor-szintű
   adatait (megnevezés, mennyiség, egységár).
   **✅ UI kész (2026.11.20):** `public/iparuzesi-ado.html` — évválasztó,
   nettó árbevétel + kategóriánkénti levonható-összeg + becsült adó
   kártyák, és a kategorizálásra váró (még kategória nélküli) bejövő
   tételek listája választható kategóriával. Mentéskor a választás a
   `partner_category_defaults`-ba is beírásra kerül, így a partner
   következő tételei automatikusan felveszik a kategóriát (a már
   kategorizált sorokat sosem írjuk át). Sidebar-menüpont minden
   vállalkozói oldalon.
   **Még hátra:** az AI-javaslat réteg új/ismeretlen partnerekhez
   (blokkolva: Anthropic API-kulcs kell tőled, Supabase Secrets-be).
   **Kapcsolódó, közben talált és javított hiba:** a házipénztár pénztárgépes
   fizetési-tétel kinyerése (`opg-parser.ts`) csak az első azonos típusú
   fizetési taget vette figyelembe nyugtánként — megosztott/részletekben
   fizetett nyugtáknál csonkult a készpénz/bankkártya összeg. Javítva
   (2026.11.20), a következő napi szinkronnal magától helyreáll.
7. Beépített AI-chat asszisztens (cég-specifikus adatra korlátozva + friss adózási hírek)
8. ✅ NAV-határidő-naptár — kész (2026.09.16). Önálló `public/hatarido-naptar.html`
   oldal + dashboard-kártya a legközelebbi 1-2 határidővel
   (`renderUpcomingDeadlinesHtml`). A szabálykészlet (`public/tax-deadlines.js`)
   mindhárom adózási formára (KATA, átalányadó, normál) és az alanyi
   ÁFA-mentességre is lefedi a jellemző határidőket, tudatosan úgy, hogy a
   jövőbeli előfizetők bármelyik formát választva helyes dátumokat kapjanak,
   nem csak a pilot-ügyfélre hangolva. Ehhez a Beállítások oldalon új mező:
   ÁFA-bevallás gyakorisága (havi/negyedéves/éves) — csak akkor jelenik meg,
   ha a cég nem alanyi mentes.
   **TEENDŐ nálad:** a migrációt (`supabase/migrations/
   20260916010000_vat_frequency.sql`) alkalmazni kell Supabase-ben.
   **Tudatos egyszerűsítés:** tájékoztató jellegű, a leggyakoribb
   határidőket mutatja (nincs pl. alkalmazotti bér utáni járulék, mert
   nincs alkalmazott-adat a rendszerben) — ez a naptáron is jelezve van.
   **BŐVÍTVE (2026.09.16), felhasználói visszajelzés alapján ("nincs benne
   a járulékfizetési határidő"):** kutatás a NAV hivatalos adónaptára és
   több forrás (accace.hu, adózóna.hu) alapján — pótoltuk az egyéni
   vállalkozói szocho és TB-járulék határidőket (2026.01.01-től negyedéves,
   nem havi), és bevezettük a hétvégére/munkaszüneti napra eső határidők
   automatikus áttolását a következő munkanapra, Meeus-algoritmussal
   számolt húsvét-függő ünnepekkel — ez minden jövőbeli évre magától
   helyes marad, kézi karbantartás nélkül. Ellenőrizve a 2026-os NAV
   tényleges áttolt dátumaival, pontos egyezés. Új mező a Beállítások
   oldalon: vállalkozási forma (egyéni vállalkozó / társas vállalkozás),
   csak "normál" adózásnál — migráció: `companies.entity_type`.
   **TEENDŐ nálad:** ezt a migrációt is (`supabase/migrations/
   20260916020000_entity_type.sql`) alkalmazni kell Supabase-ben.
   **Amit ez nem tud automatikusan követni:** ha maga a jogszabály
   változik (ahogy idén a szocho/TB-járulék gyakoriságával történt) — ezt
   időnként kézzel érdemes újra átnézni.
   **VÉGLEGESÍTVE (2026.09.16), valós NAV-adattal ellenőrizve:** a
   felhasználó letöltötte a saját NAV Ügyfélportál Adónaptárának .ics
   exportját ("Naptárbejegyzések letöltése" funkció) — ebből kiderült,
   hogy EV-knél/átalányadósoknál NEM vagy-vagy, hanem EGYSZERRE fut egy
   HAVI "08-as" bevallás (kifizetésekkel/juttatásokkal összefüggő adó,
   SZJA-levonás — ezt a 2026-os változás nem érintette) ÉS egy
   NEGYEDÉVES "Járulék bevallás" (szocho+TB-járulék — ez váltott
   negyedévesre). A generált dátumok pontosan egyeznek a valós .ics
   fájllal. Emiatt a korábban bevezetett havi/negyedéves választógomb
   (`jarulek_frequency`) feleslegessé vált (megtévesztő volt, mert nem
   választás kérdése) — eltávolítva, mindkét tétel mindig automatikusan
   megjelenik.
   **Felmerült és ELVETETT ötlet:** automatikus .ics-behúzás minden
   felhasználónál — kiderült, hogy az Adónaptárhoz nincs technikai
   felhasználós API (ellentétben az Online Számla/Pénztárgép API-val),
   csak személyes Ügyfélkapu mögött érhető el, tehát ez ugyanaz a
   biztonsági/jogi kockázat volna, mint a #18-nál már elutasított
   Ügyfélkapu-automatizálás. A felhasználó saját kezű .ics feltöltését is
   elvetettük explicit kérésére — a jövőbeli előfizetők nem fognak
   fájlokat le-/feltöltögetni. Marad az általános, szabály-alapú naptár,
   link a NAV saját Adónaptárára a teljesen pontos, személyre szabott
   adatért.
9. ✅ Export PDF/Excel — kész (PDF: dashboard "PDF-jelentés" gomb; Excel: Adataim
   oldal "Excel exportálása" gomb, a szűrt tételes adatokat exportálja .xlsx-be)
10. ✅ Profi, menüsoros/kártyás vizuális redesign — kész, élesítve mind a 6 oldalon
    (dashboard, adataim, beallitasok: teljes sidebar-váltás; login, register,
    reset-password: szín- és tipográfiai frissítés). Bankos irányba tolva:
    mélyebb intézményi kék, bankkártya-szerű cégazonosító, talpas számtipó.
11. ⏳ Fizetési/előfizetési rendszer — MAJDNEM KÉSZ (2026.11.12): a két
    Edge Function deployolva van, valódi Barion sandbox POSKey-jel egy
    teszttranzakció végig is futott (helyes összeggel/elfogadóhely-névvel
    jelent meg a Barion fizetőoldalán) — a Payment/Start hívás tehát
    bizonyítottan működik. **Már csak élesítéskor kell:** `BARION_ENV` átírása
    `prod`-ra, és egy éles (nem teszt) POSKey + Payee email beállítása a
    Supabase Edge Function Secrets-ben.
    **Döntések a felhasználóval:** Barion (magyar szolgáltató, olcsóbb mint
    a Stripe 2026.08-i magyar díjemelése után, van recurring API-ja);
    minden funkció mindenkinek elérhető, FORGALOM alapján árazunk, nem
    funkció-korlátozással; sáv = havi bizonylatszám (kimenő+bejövő számla
    darabra + pénztárgépes NAPOK száma, nem nyugtánként — a NAV API-t is
    naponta egyszer hívjuk egy pénztárgépre, ez tükrözi a tényleges
    terhelést); sávok: ≤100 = 7.999 Ft/hó, 101-250 = 9.999 Ft/hó, 250+ =
    11.999 Ft/hó; 30 napos ingyenes próbaidőszak mindenkinek, nincs
    sáv-választás regisztrációkor, a tényleges előző havi forgalom dönti
    el a sávot.
    **Megépítve:** `subscriptions` tábla + `compute_billing_usage()` SQL
    függvény, `public/elofizetes.html` (próbaidőszak/előfizetés állapota,
    havi forgalom, sávok, fizetés-indítás), `supabase/functions/
    barion-start-payment/` + `barion-callback/`, automatikus trial-sor
    létrehozás minden új regisztrációnál.
    **TEENDŐ nálad:**
    1. migráció alkalmazása (`supabase/migrations/
       20260916050000_subscriptions.sql`)
    2. Barion Business fiók regisztrálása (ha még nincs), teszt- majd éles
       POSKey beszerzése
    3. Supabase secrets beállítása: `BARION_POS_KEY`, `BARION_PAYEE_EMAIL`,
       `BARION_ENV` (test/prod), `APP_BASE_URL`
    4. a két Edge Function deployolása (a szokásos módon, "Verify JWT"
       kikapcsolva a `barion-start-payment`-nél a saját JWT-ellenőrzés
       miatt, és a `barion-callback`-nél is, mert azt a Barion hívja,
       nincs felhasználói JWT-je)
    5. **egy éles teszttranzakció Barion sandbox-ban**, mielőtt bárkinek
       élesítjük — a Payment/Start és GetPaymentState hívások mezőnevei
       kutatásból származnak (a docs.barion.com nem volt elérhető a
       fejlesztői környezetből), ellenőrzés/finomhangolás szükséges
12. ⏳ Skálázási előkészítés (ha a cégszám tucat/száz fölé nő) — RÉSZBEN KÉSZ
    (2026.09.16).
    **Elv (2026.09.04):** minden olyan funkció, amit most GitHub Actions
    manuális workflow_dispatch-csel indítunk (pl. a #3b számla-pótló
    backfill), csak addig maradhat így, amíg egyetlen (pilot) ügyfél van.
    Több ügyfélnél ezeknek egy gombnyomásra kell működniük a felhasználói
    felületen (Beállítások/dashboard), technikai/GitHub-beavatkozás nélkül —
    hasonlóan, ahogy a #19 "Adatok frissítése" gombot is Edge Function mögé
    tettük.
    **Átvilágítás eredménye (2026.09.16):** a napi szinkron, havi email,
    kétheti emlékeztető, felhasználó-indított gombok (Adatok frissítése,
    Adatpótlás, feltöltés-feldolgozás) mind már jól skálázódnak, cégenkénti
    kódmódosítás nélkül. Két valódi szűk keresztmetszetet találtunk:
    - ✅ **Regisztráció kézi jóváhagyása** — MEGOLDVA: a felhasználóval
      egyeztetve (tudatosan vállalt kockázat: nincs emberi ellenőrzés a
      NAV-adatokon) a `src/auto-approve-registrations.ts` +
      `.github/workflows/auto-approve-registrations.yml` (15 percenként fut)
      most már automatikusan aktiválja az új cégeket, nem kell nekem
      kézzel lefuttatnom a régi `review-registrations.ts`-t (ami megmaradt
      tartalék/hibakereső eszköznek).
    - ✅ **Backup git-repóba írása vég nélkül nőtt** — MEGOLDVA: 30 napos
      retenció bevezetve a `backup-database.yml`-ben (fájlnév-dátum
      alapján, mert git checkout után mtime nem használható). Felmerült
      alternatívaként a Supabase saját napi backup-ja (Pro csomag, kb.
      $25/hó ≈ 9.000-9.500 Ft) — ez még nyitott döntés, egyelőre a git-
      retenció fut, ingyenes.
    **Még hátra (ha tényleg sok cégre nő):** a `daily-opg-sync`/
    `daily-invoice-sync` egyetlen GitHub Actions jobban fut le minden
    cégre — sok tucat/száz cégnél érdemes lehet particionálni vagy
    valódi worker-queue rendszerre váltani.
13. WellData cégadat-automatizálás (most még nem éri meg a költsége: 15.990-37.990 Ft+ÁFA/hó)
14. ⏳ Könyvelőirodai partnerprogram — RÉSZBEN KÉSZ (2026.11.10), a #11
    fizetési rendszerrel együtt tervezve/építve.
    **Döntések a felhasználóval:** a könyvelő saját fiókkal regisztrál és
    lép be (nem a vállalkozói felületen keresztül); minden könyvelőnek van
    egyedi, automatikusan generált ajánlói kódja, amit a vállalkozás a
    regisztrációnál megadhat (opcionális); amíg az így beregisztrált cég
    előfizet, a könyvelő a havi előfizetési díj **25%-át** kapja
    jutalékként, minden hónapban újra.
    **Megépítve:** `accountants` tábla + `companies.referred_by_accountant_id`
    + `subscription_payments` (jutalék-elszámolási napló) — migráció:
    `supabase/migrations/20261110000000_accountant_referrals.sql`;
    `public/konyvelo-regisztracio.html` / `konyvelo-login.html` /
    `konyvelo-dashboard.html` — saját könyvelői felület: ajánlói kód
    (másolható), havi/összesített jutalék-kimutatás, ajánlott cégek
    listája előfizetési állapottal és legutóbbi feltöltésekkel (amint a
    vállalkozó feltölt valamit, azonnal látja a könyvelő is); a fő
    `register.html`-en új "Könyvelő ajánlója" mező.
    **TEENDŐ nálad:** a migrációt alkalmazni kell Supabase-ben.
    **Még hátra, ha igény lesz rá:** jutalék tényleges kifizetése (ma csak
    a dashboardon látszik a jutalék, nincs automatikus utalás a
    könyvelőnek); könyvelői partnerprogram homepage-es/marketinges
    bemutatása.
    **Frissítés (2026.11.12):** a vállalkozó utólag is megadhatja/
    módosíthatja az ajánlói kódot a Beállításoknál (nem csak regisztrációkor)
    — lásd #4b.
15. Homepage
16. Jogi papírok (adatkezelési tájékoztató, ÁSZF) — szándékosan a legvégére, amikor minden
    kész és piacra lépnétek
17. Piac-tágító ötletek: banki egyenleg/cash-flow összekötés, webshop-integráció
    (Shoprenter/UNAS), ingyenes kezdő szint, angol nyelvű verzió
    **Konkrét igény merült fel (2026.09.03):**
    - Meglévő adatok teljesebb kihasználása: szállító neve, fizetési mód
      (kp/kártya), beérkezés dátuma, érték, ÁFA% tételenként — ez részben
      már megvan (`invoice_vat_lines.partner_name`,
      `opg_receipt_payments.payment_type`), de átfogóbb megjelenítés kell.
    - Banki hozzáférés/integráció, hogy a kasszába beütött kártyás összeg
      egyeztethető legyen a tényleges banki kártya-jóváírással (van, hogy
      eltérés van a kettő között).
    - SZÉP-kártyás fizetések külön nyilvántartása — ez csak a bankszámla-
      kivonaton látszik, nincs benne sem a pénztárgép-, sem a
      számla-adatokban, tehát ugyanaz a banki integráció kellene hozzá.
    **Banki (PSD2) integráció kutatása — JÉGRE TÉVE (2026.12.10),** megépítés
    nélkül, a kutatás eredménye itt marad referenciának:
    - **Jogi oldal tisztázva** (MNB hivatalos PSD2 GYIK alapján, mnb.hu): nem
      kell saját AISP-engedély, ha egy már engedélyezett aggregátort
      (Salt Edge, Enable Banking) használunk, és az adatot a felhasználó által
      jóváhagyott harmadik félként kapjuk tőlük (az MNB GYIK-je kifejezetten
      az "pl. egy könyvelőnek" példát hozza erre) — ez nem helyettesíti az
      ügyvédi megerősítést élesítés előtt.
    - **Lefedettség:** Enable Banking dokumentációja megerősíti OTP/K&H/
      Raiffeisen/MBH/Oberbank lefedettségét; Salt Edge-nél a CIB Bank is
      megerősítve — a Billingo (versenytárs) pontosan ezt használja, CIB-et
      is elérve rajta keresztül.
    - **Mit adna ténylegesen:** csak a bankszámla-tranzakciótörténetet
      (PSD2 Account Information Service hatálya) — ezt automatizálná,
      folyamatosan, visszamenőleges 6 hónapos korlát nélkül.
    - **Mit NEM adna:** a kártyaelfogadói (POS/eCommerce) tételes elszámolást
      jutalékbontással — ez jogilag külön payment service kategória
      (merchant acquiring), amit egyetlen PSD2-aggregátor sem ad, mert nem
      a bankszámla-adat része (ezt a CIB saját dokumentációja is külön
      kezeli: "Analitika"/"Kereskedői kivonat" a Bankszámlakivonattól
      elkülönítve). Ez marad kézi export a CIB Business Online-ból.
    - **Döntés (2026.12.10):** mivel a nehezebb/értékesebb fele (kártyás
      egyeztetés) úgysem oldható meg vele, a könnyebb fele pedig ma is csak
      pár perces, néhány havonta elvégzendő kézi feladat, a befektetés/
      haszon arány most nem indokolja a megépítést. Ár sincs publikálva
      egyik aggregátornál sem (egyedi ajánlatkérés kellene). Újra elővehető,
      ha ez sok ügyfélnél valódi, visszatérő fájdalomponttá válik.
17b. ⏸️ NAV-kompatibilis számlázás beépítése (Billingo/Számlázz.hu API) —
    JÉGRE TÉVE (2026.11.20), kutatás megvan, ha később előkerül.
    **Kutatás eredménye:** saját NAV-kompatibilis számlázó motor építése
    jogilag megoldható (nincs akkreditációs díj 2014 óta), de a tényleges
    költség nem infrastruktúra, hanem a folyamatos karbantartás (NAV XSD-
    séma frissítések követése, felhasználó-nyilvántartás) — becsülve havi
    20-60 ezer Ft értékű fejlesztői idő, ha külső kapacitással tartanánk
    fenn. Harmadik féltől (Billingo/Számlázz.hu) API-integráció pragmatikusabb,
    DE az API-hozzáférés külön díjas kiegészítő mindkettőnél (Billingónál
    konkrétan +1999 Ft+ÁFA/hótól) az alapcsomag tetejére — vállalkozásonként
    kb. 4500-6000 Ft/hó, amit a saját 7999-11999 Ft/hó-s sávjainkba nem fér
    bele, ha mi fizetnénk. **Egyetlen életképes modell, ha majd folytatjuk:**
    "hozd a saját fiókod" — a vállalkozó maga nyit/fizet Billingo/Számlázz.hu
    fiókot, mi csak az ő API-kulcsával kötjük össze a rendszerünket (nekünk
    nulla többletköltség).
    Kontextus: Számlázz.hu (KBOSS.hu Kft.) 2025: ~6,42 milliárd Ft árbevétel,
    943 049 regisztrált vállalkozás; Billingo Technologies Zrt. 2025:
    ~1,6 milliárd Ft árbevétel, ~200 000 felhasználó (2024-es adat) — óriási,
    bejáratott piac, tiszta számlázásra specializálódva, ezért tudnak
    1690-3999 Ft/hó körül maradni; a Cégfókusz ettől eltérő kategória
    (NAV-monitoring+egyeztetés+anomália-észlelés), ezért a magasabb árazás
    nem feltétlenül indokolatlan, de ezt a különbséget a marketingnek
    világosan kell kommunikálnia.
18. ⛔ NAV adószámla-lekérdezés egy gombbal — BLOKKOLVA, nincs rá céges technikai
    felhasználós NAV API (ellentétben az Online Számla/Pénztárgép API-kkal),
    csak személyes Ügyfélkapus bejelentkezéssel érhető el a NAV Ügyfélportálon.
    Az Ügyfélkapu-automatizálás (scraping) aránytalanul nagy biztonsági/jogi
    kockázat lenne. Helyette a sidebar menübe (Beállítások alá) került egy
    "NAV adószámla" link (kész, élesítve) — új fülön nyitja meg a NAV
    Ügyfélportál adószámla-oldalát, nem automatizál semmit. Ha a NAV valaha
    kiad hivatalos API-t erre,
    érdemes újranézni.
19. ✅ Manuális "Adatok frissítése" gomb a dashboardon — kész és élesben
    végigtesztelve, működik (`supabase/functions/trigger-sync/` Supabase Edge
    Function indítja a GitHub Actions szinkront, csak az adott cégre). Áttéve
    Vercel-ről Supabase-re, mert a Vercel Custom Environments Pro-only, de ez
    nem kell hozzá — a sima Environment Variables ingyenes is lett volna,
    csak Supabase-re egyszerűbb volt átállni.
    Élesítés közben felmerült és javított hibák (mind megoldva):
    - hiányzott az `apikey` fejléc a hívásból (az új Supabase kulcsrendszeren
      ez is kell, nemcsak a felhasználó saját tokenje)
    - a Supabase platform-rétege ("@supabase/server" wrapper) JSON-ként
      próbálja beolvasni a kérés törzsét — üres body esetén 500-at dobott;
      most `{}`-t küldünk body-ként
    - a "Verify JWT with legacy secret" kapcsolót ki kellett kapcsolni a
      függvénynél (a kód saját maga ellenőrzi a bejelentkezést)
    - a GitHub tokent többször "fine-grained" típusúra hozta létre a
      felhasználó "classic" helyett, ez sosem engedte a workflow-indítást
    - végül a helyes classic PAT (repo + workflow scope) sem másolódott át
      helyesen kézi kijelöléssel — a beépített másoló ikonnal sikerült
20. ✅ Bejelentkezés-hiba javítva — a domain gyökere (`index.html`) korábban egy
    statikus, elavult "Email cím megerősítve" placeholder volt, ami zsákutca
    volt, ha valaki közvetlenül ide navigált. Mostantól teljes értékű, működő
    bejelentkező oldal, és csak akkor mutat megerősítő üzenetet, ha az URL
    ténylegesen `type=signup`/`type=email_change` paramétert tartalmaz. A
    "Cégfókusz" fejléc a login/register/reset-password oldalakon mostantól
    kattintható link a főoldalra (eddig nem volt az, ezért tűnt úgy, mintha
    "visszadobna" egy dead-endre).
