# Integritetspolicy för Skolschema Be On Time (Privacy Policy)

Den här policyn beskriver hur **Skolschema Be On Time** (iOS och Android, inklusive kompatibla koduppdateringar) behandlar uppgifter på enheten och vid nätverksanrop. Policyn uppdateras när appens databehandling ändras.

Senast uppdaterad: 31 december 2026 (version 3.0.16).

## 1. Offentliga klass-, sal- och lärarscheman samt Schema-ID (Skola24)

- **Offentliga scheman:** När du väljer en skola och en offentlig klass, sal eller lärare hämtar appen schemat direkt från Skola24 (`web.skola24.se`) med skolans värd, tekniska identifierare och vald vecka. Skola24 tar emot vanlig anslutningsinformation (såsom IP-adress och klientbeteckning) enligt sina egna villkor.
- **Lokalt sparat klassval och veckocache:** Valet av skola och klass samt upp till åtta hämtade veckor (högst 512 KiB, återanvänds i högst 21 dagar) sparas lokalt i appens dokumentområde på enheten för snabb visning. Originalvyn kan sparas separat som normaliserad vektordata (högst åtta underlag och 512 KiB i upp till 21 dagar).
- **Schema-ID / elev-ID:** Om en skola stöder Schema-ID skickas ID:t direkt till Skola24 för att hämta valt schema. Det stödda ID:t, skolans tekniska val och en veckobild (högst 256 KiB, återanvänds i högst 21 dagar) lagras endast lokalt på enheten. ID:t används aldrig i filnamn, loggar eller analys.

## 2. Kalenderlänk (`.ics`) — direkt hämtning och lokal cache

- **Direkt anslutning från enheten:** När du anger en kalenderlänk (`.ics` via `https://`, `webcal://` eller `webcals://`, max 2 MiB per hämtning) från exempelvis Skola24, SchoolSoft, Vklass eller TimeEdit ansluter appen direkt från din enhet till den kalenderadress du har angett. Den externa tjänsten tar emot vanlig anslutningsinformation (såsom IP-adress) enligt sina egna villkor.
- **Skickas aldrig till vår server:** Kalenderlänken (inklusive eventuella privata prenumerationsnycklar i URL:en), ditt valda kortnamn och det hämtade schemat sparas **endast lokalt på enheten** och **skickas aldrig till våra egna servrar, loggar eller analys**.
- **Widget på iOS:** För en kalenderlänk (`.ics`) är iOS-widgeten (iOS 17 och senare) avstängd tills du själv aktiverar den. Android har ingen hemskärmswidget.

## 3. Skolmatsedel — direkt hämtning från vald leverantör

- **Direkt anslutning från vald leverantör:** När du lägger till eller söker efter en frivillig skolmatsedel (Skolmaten, Matilda, Mashie, Skolmat.info eller Mateo, max 1 MiB per svar) ansluter appen direkt från din enhet till den valda matsedelstjänsten. Om du skriver ett skolnamn eller trycker på sökknappen för din skola omvandlas skolnamnet lokalt till motsvarande `skolmaten.se/<slug>`-adress.
- **Lokal cache:** Matsedelslänken och upp till fyra hämtade matsedelsveckor (högst 128 KiB, återanvänds i högst 7 dagar) sparas **endast lokalt i appens dokumentområde** och skickas aldrig till våra egna servrar.
- **Radering:** Du kan ta bort matsedeln separat i Inställningar eller rensa allt via **Glöm sparat schema**.

## 4. Mina scheman (lokala favoriter)

- **Upp till åtta sparade scheman:** Du kan spara upp till åtta favoritscheman i **Mina scheman** (offentliga klass-, sal- eller lärarscheman, stödda Schema-ID:n eller `.ics`-kalenderlänkar). Favoritlistan (högst 16 KiB), lokal jämförelse av gemensamma håltimmar och upp till 16 cachade favoritveckor (högst 512 KiB, återanvänds i högst 21 dagar) lagras och beräknas **endast lokalt på enheten**.
- **Kontroll och radering:** Favoritlistan skickas aldrig till våra servrar. Du kan ta bort enskilda favoriter i Inställningar eller radera samtliga sparade scheman, länkar, veckocachar och matsedeln med **Glöm sparat schema**. På iOS är filer i appens dokumentområde inte undantagna från enhetsbackup; tidigare säkerhetskopior hanteras separat från appens radering.

## 5. Summerad användningsräkning och skolaktivitet utan ID

Appen använder för närvarande inga annonser, egna användarkonton eller tredjeparts annons-SDK:er. För att förstå om funktioner fungerar skickar appen endast begränsade, aggregerade räknare till vår driftmiljö:

- **Funktions- och användningsräknare (`/api/usage`):** Skickar enbart `{ platform, event, version }` (t.ex. skolvalssteg, schemaläsning, öppning eller misslyckad laddning av `.ics`, byte av favorit i Mina scheman, sparad skolmatsedel, visningsläge, veckobläddring, lektionsdetaljer, delningsförsök och öppning av Inställningar). Söktext, skola, klass, kalenderlänk, matsedelslänk, favoritnamn och Schema-ID skickas **aldrig**. En grov dagsuppskattning på servern använder en dygnssaltad envägshash av anslutningsinformation utan sparat installationsnummer.
- **Aktivitetsräknare för öppna katalogskolor (`/api/usage/school`):** Endast för verifierade öppna klasslisteskolor i appens katalog skickas `{ slug, event }` (`setup` eller `schedule_load`), högst en gång per `(event, slug)` och UTC-dygn per appstart. Denna räknare skickas **aldrig** för Schema-ID/elev-ID, aldrig för `.ics`-kalenderlänkar och aldrig för skolor utanför den öppna katalogen. Ingen plattform, appversion, klass, söktext, IP-adress eller installations-ID lagras i räknaren, och siffror redovisas internt först vid tröskeln **`k >= 5`** (minst fem händelser).

## 6. Frivillig statistik på iOS, feedback, delning och uppdateringar

- **Frivillig användningsstatistik (endast iOS):** Avstängd som standard. Först om du uttryckligen väljer **Ja, dela** skapas ett lokalt slumpnummer för anonym aktivitetsräkning; du kan stänga av när som helst i Inställningar varpå numret raderas.
- **Frivillig feedback:** Endast den kategori och text du själv skriver skickas (utan schema, skola, klass, länkar eller analys-ID). Meddelanden raderas inom 30 dagar.
- **Dela länk:** Delning av skola eller öppen klass lägger klassnamnet i webblänkens lokala `#klass=`-fragment som läses lokalt i webbläsaren/appen och inte skickas i HTTP-förfrågan till servern.
- **Appuppdateringar (EAS Update):** Appen kan hämta kompatibla koduppdateringar via Expo EAS Update med teknisk plattforms- och versionsinformation utan ditt schema, dina länkar eller Schema-ID.

---

### English Summary

- **Direct `.ics` calendar & school lunch fetches:** Calendar URLs (`.ics`, max 2 MiB) and school lunch URLs (Skolmaten, Matilda, Mashie, Skolmat.info, Mateo; max 1 MiB) are fetched directly from your device to the chosen provider. URLs, tokens, custom labels, and local week caches (`.ics` / favorites up to 16 weeks / 512 KiB / 21 days; lunch up to 4 weeks / 128 KiB / 7 days) stay strictly on device and are never sent to our servers.
- **`Mina scheman` local favorites:** Up to 8 saved schedules (max 16 KiB list) are stored locally on device only and can be removed individually or cleared via **Glöm sparat schema**.
- **Zero-ID open-catalog school activity counter:** For verified open directory `class` routes only, the app sends strictly `{ slug, event }` (`setup` or `schedule_load`) at most once per `(event, slug)` per UTC day per process—never for Schema-ID, never for `.ics`, and without platform, version, class, search text, IP storage, or install ID. Server reporting enforces a `k >= 5` threshold.
- **Coarse feature counters:** Anonymous `{ platform, event, version }` counters record coarse usage (including `.ics` open/fail, favorite switches, and lunch saves) without URLs, school names, classes, or IDs. The app currently has no user accounts or ads.
