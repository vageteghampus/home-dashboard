# Hemma – dashboard för Homey Pro

En sida för väggplatta eller mobil som visar väder (SMHI), elpris och förbrukning (Tibber) och styr lampor, Sonos och stämningar via din Homey Pro.

- Rum och lampor hämtas automatiskt från Homeys zoner. Lägger du till en lampa i Homey dyker den upp på sidan.
- Sidan fungerar bara när enheten är på ditt hemma-wifi.
- API-nyckel och Tibber-token sparas bara i den enhetens webbläsare, aldrig i filerna.
- Utan inställningar visas exempeldata, så du kan titta på sidan direkt.

## Meddelanden från Flows

Ett Flow i Homey kan visa ett meddelande överst på dashboarden, t.ex. "Tvätten är klar" eller "Ställ ut matavfall och plast ikväll". Meddelandet syns också på vilo- och nattskärmen, så du ser det när du går förbi.

1. Skapa en **textvariabel** i Homey (Mer → Variabler) vars namn börjar med **Dashboard**, t.ex. "Dashboard tvätt". Du kan ha flera, en per sak.
2. Låt ett Flow sätta variabeln till texten du vill visa (Logik-kortet "Ange värde för variabel").
3. Sätt variabeln till tom text för att ta bort meddelandet, t.ex. när tvättmaskinen startar igen.

Tryck ✕ för att ta bort ett meddelande. Om API-nyckeln får **ändra variabler** töms variabeln i Homey. Annars döljs meddelandet bara på den här plattan, tills Flowet skriver en ny text. Tryck på texten för att läsa ett långt meddelande i sin helhet.

API-nyckeln behöver behörighet att **se variabler**. Saknas den står det under Status → Kontakt.

## Vyer

På en platta finns en meny till vänster med klocka, datum och väder. Under varje val står läget just nu, t.ex. "27 öre · billigt nu" eller "1 sak att kolla". På mobilen ligger samma val i en rad längst ner.

- **Hem:** startvyn med väder, elpris, stämningar och rum. Överst står en sammanfattning, t.ex. "Allt lugnt · 3 lampor tända · torktumlaren går".
- **Rum:** alla rum med alla enheter, så du kan styra allt utan att öppna rum för rum.
- **Klimat:** temperatur, luftfuktighet och, om sensorn mäter det, koldioxid (CO₂) och partiklar (PM2,5) per rum, med trend senaste timmen och en kurva för senaste dygnet. Visas bara om du har sådana sensorer.
- **Energi:** förbrukning per timme idag, senaste veckan och vad som drar mest just nu.
- **Väder:** SMHI:s varningar, prognos för kommande dygnet och veckan, vind och sol.
- **Status:** enheter som inte svarar, låga batterier, larm (t.ex. vattenläcka eller rök), lampor som är på men inte drar någon ström, och om kontakten med Homey, Tibber, Pulse och SMHI fungerar.
  - **Anslutning:** plattan för en logg över när enheter tappar kontakten med Homey och kommer tillbaka, de senaste 7 dagarna. Du ser antal avbrott, när det senast hände och hur länge enheten var borta. Har en enhet tappat kontakten minst 3 gånger senaste dygnet hamnar den under "Att kolla". Loggen sparas i plattans webbläsare och räknas bara när plattan har kontakt med Homey, så den finns bara på den enhet där dashboarden står på.
  - **Tysta sensorer:** sensorer som inte har skickat något värde på över 3 timmar, trots att Homey säger att de är anslutna.
  - Protokoll (Zigbee, Matter/Thread, Z-Wave) visas när Homey avslöjar det. Riktig signalstyrka kan dashboarden inte läsa; den finns i Homeys utvecklarverktyg (Zigbee) och i UniFi (wifi).

En vy visas bara om det finns något att visa i den. När skärmen gått i vila vaknar den alltid till Hem.

Filer: `index.html` (själva sidan), `manifest.webmanifest` och ikonerna (för "Lägg till på hemskärmen").

---

## 1. Lägg upp sidan på GitHub Pages

1. Gå till github.com och skapa ett nytt repo, t.ex. `hemma`. Välj **Public** (GitHub Pages är gratis för publika repon; inga hemligheter ligger i filerna).
2. I repot: **Add file → Upload files**. Dra in alla filer från mappen och tryck **Commit changes**.
3. Gå till **Settings → Pages**. Under *Build and deployment* väljer du **Deploy from a branch**, branch **main** och mapp **/ (root)**. Spara.
4. Efter en minut finns sidan på `https://DITT-ANVÄNDARNAMN.github.io/hemma/`.

Öppna länken i mobilen. Du ska se dashboarden med exempeldata.

## 2. Skapa en API-nyckel i Homey

1. Öppna Homeys webbapp (my.homey.app) och gå till **Inställningar → API-nycklar → Ny API-nyckel**.
2. Ge den ett namn, t.ex. "Väggplatta", och kryssa i behörigheterna för att:
   - **visa enheter** och **styra enheter**
   - **visa zoner**
   - **visa Flows** och **starta Flows**
3. Kopiera nyckeln direkt (den visas bara en gång).

Ta inte med fler behörigheter än så. När låset kopplas in senare kan sidan bara **låsa**, aldrig låsa upp.

Ta också reda på Homeys IP-adress (finns i Homey-appen under Inställningar, eller i routerns lista över anslutna enheter). Ge gärna Homey en **fast IP-adress** i routern så att den inte ändras.

## 3. Hämta en Tibber-token

1. Logga in på developer.tibber.com med ditt Tibber-konto.
2. Öppna **Access token** och kopiera din token.

**Flera hem i samma Tibber-konto:** en token gäller hela kontot. Har kontot flera hem (t.ex. villa och fritidshus) visas inställningen **Tibber-hem** med hemmens adresser. Välj rätt hem där, annars används det första och en påminnelse visas under Energi och Status. Valet gäller priser, förbrukning och Pulse, och sparas per enhet, så en platta i varje hus kan använda samma token.

Förbrukningen kräver att Tibber får mätvärden, t.ex. via Tibber Pulse. Annars står det "Ingen förbrukningsdata än".

**Tibber Pulse:** har du en Pulse visas "Just nu 2,4 kW" med en kurva över den senaste halvtimmen. Tappar Pulsen kontakten står det "Pulse har ingen kontakt · senast 14:32" och sidan använder Tibbers timdata i stället (som ofta kommer med några timmars fördröjning). Sidan försöker koppla upp sig igen av sig själv, även när anslutningen ser öppen ut men har varit tyst i tre minuter.

## 4. Skapa Flows för stämningarna

Knapparna Morgon, Kväll, Hemma och Borta startar Flows i Homey med **exakt samma namn**.

- **Vanligt Flow:** välj startkortet *"Detta Flow startas"* under Logik, och lägg sedan till vad som ska hända (tänd/släck lampor, starta en Mood osv).
- **Avancerat Flow:** använd startkortet *Start*.

Knappar utan ett matchande Flow är gråa, och sidan talar om vilka som saknas. Vill du ha andra namn ändrar du dem under Inställningar.

## 5. Koppla ihop på mobilen eller plattan

1. Öppna sidan och tryck på **kugghjulet**.
2. Fyll i Homeys IP-adress, API-nyckeln och Tibber-token. Latitud/longitud är förifyllda för Sundsvall.
3. Tryck **Spara**.

**Fullskärm som en app:**
- iPhone/iPad: Safari → Dela → **Lägg till på hemskärmen**. Obs: appen på hemskärmen har egna inställningar, så fyll i kugghjulet en gång till när du öppnat den därifrån.
- Android: Chrome → meny → **Lägg till på startskärmen** / **Installera app**.

## Inställningar

| Fält | Vad det gör |
|---|---|
| Homeys IP-adress | T.ex. `192.168.1.50`. Sidan pratar med `https://192-168-1-50.homey.homeylocal.com`. |
| Homey API-nyckel | Från steg 2. Tomt = exempelenheter. |
| Tibber-token | Från steg 3. Tomt = exempelpriser. |
| Latitud / Longitud / Ortnamn | Var väder och vädervarningar hämtas för. Tryck **Använd min plats** så fylls de i automatiskt (kräver att du tillåter platsåtkomst). |
| Stämningar | Namnen på dina Flows, upp till fyra. |
| Favoriter | Enhetsnamn som ska ligga som snabbknappar. Tomt = fasaden och Sonos väljs automatiskt. |
| Rumsordning | T.ex. `Hall, Kök, Vardagsrum`. Rum som inte nämns hamnar sist i bokstavsordning. Ändrar bara ordningen, skapar inga rum. |
| Vila efter / Nattläge | Minuter innan vilovyn visas (standard 3, 0 = aldrig) och tider då vilovyn dimmas (standard 23–06). |
| Apparater | En apparat per rad för "Bästa tid att köra": tid i timmar, förbrukning per körning och en tidsregel. Exempel: `Diskmaskin: 2 h, 1 kWh, klar 07:00` (ska vara färdig senast 07), `Tvättmaskin: 2 h, 1 kWh, 07–22` (får bara gå mellan 07 och 22), `Elbil: 4 h, 25 kWh, klar 06:30`. |

## Väder

Väderkortet visar vädret nu, soluppgång och solnedgång och en prognos för de närmaste timmarna. Tryck på prognosen för att öppna vyn Väder med hela dygnet och veckan. Har SMHI utfärdat en varning som gäller din plats, till exempel för snöfall, halka eller vind, syns den överst på kortet och i vilovyn. Bara varningar för de närmaste två dygnen visas.

## Vila- och nattläge

När ingen har rört skärmen på några minuter byter sidan till en lugn vy med stor klocka, datum, väder, elpris och eventuell vädervarning. Under nattlägets tider dimmas vyn ner kraftigt så att den inte lyser upp rummet. Ett tryck var som helst visar dashboarden igen (trycket når inte knappar under). Tiderna ställer du in under kugghjulet: "Vila efter" (0 stänger av) och "Nattläge", t.ex. `23–06`. Själva skärmljusstyrkan styrs av plattan, t.ex. i Fully Kiosk.

## Energi

- **Bästa tid att köra** visar när det är billigast att köra det du lagt in under kugghjulet, inom de tider du angett, och vad en körning kostar jämfört med att köra nu.
  - Förbrukning per körning hittar du på energimärkningen (kWh per 100 körningar delat med 100), i bruksanvisningens programtabell, genom att titta på timförbrukningen i Tibber-appen när maskinen gått, eller med ett smart uttag med energimätning.
- **Elkortet** visar elpriset, effekten just nu (med Pulse) och förbrukningen idag jämfört med samma tid igår.
- **Tryck på raden "Idag …"** längst ner på elkortet, eller välj Energi i menyn, för att öppna energivyn: förbrukning per timme idag färgad efter om timmen var billig eller dyr, de senaste sju dagarna. Där syns också vilka enheter som drar mest just nu.
- **Rumsrutorna** visar hur många watt rummet drar just nu.
- Effekten per enhet och rum är antingen uppmätt (smarta uttag, termostater) eller Homeys egen uppskattning för lampor, samma siffror som i Energi-fliken i Homey-appen. Uppskattningen går att justera per enhet i Homey under enhetens energiinställningar.

## Temperatur och luftfuktighet

Temperatur- och fuktsensorer (t.ex. IKEA TIMMERFLOTTE) som ligger i ett rum i Homey visas direkt på rummets ruta, t.ex. "20,6° · 35 %". Har rummet flera sensorer visas medelvärdet. Bara riktiga sensorer och termostater räknas, inte lampor och uttag som rapporterar sin egen inre temperatur. Namnet på sensorn spelar ingen roll, det är rummet som avgör.

Vyn **Klimat** visar mer: trendpil för senaste timmen, kurva för senaste dygnet, varmaste och kallaste rummet, inne jämfört med ute, och en lista med sådant att hålla koll på:
- **Luftfuktighet:** under 25 % är torrt, 25–60 % normalt, över 60 % högt och över 70 % mycket fuktigt.
- **Koldioxid (CO₂):** under 1 000 ppm är bra, 1 000–1 400 ppm betyder dags att vädra och över 1 400 ppm är dålig luft.
- **Fönster öppet?** visas om temperaturen i ett rum sjunker minst 1,5° på en halvtimme.

Historiken sparas i plattans webbläsare ett dygn bakåt. Trender och kurvor dyker därför upp först en stund efter att sidan börjat användas på en ny enhet.

## Uttag

Uttag som inte är lampor (t.ex. ett element) får en strömknapp. Maskiner som tvättmaskin, diskmaskin och torktumlare (sätt "Inkopplad" i Homey, eller ha ordet i namnet) visar "Igång" eller "Står still", och sidan frågar innan strömmen slås av. Sitter en lampa i ett uttag, sätt "Inkopplad" till Lampa så blir det en vanlig lampa.

## Robotdammsugare

Har du en robotdammsugare i Homey (t.ex. Roborock via appen **Roborock Cloud**) visas ett eget kort med status, batteri, senaste städningen och knapparna **Städa allt**, **Pausa**, **Åk hem** och **Hitta** (roboten piper). Har den fastnat eller fått problem syns det i rött.

**Dammsug ett rum:** öppna ett rum på plattan och tryck **Dammsug**. Knappen visas när ett rum i robotens karta heter likadant som zonen i Homey, så döp rummen lika i Roborock-appen (t.ex. "Kök" på båda ställena). Står det "Hämta rum från roboten" på dammsugarkortet, tryck där först så att Homey läser in robotens rum. Rum som roboten känner till visas på plattan även om de saknar lampor, med en dammsugarknapp direkt på rutan.

**Dammsug och moppa:** skapa två Flows i Homey (Advanced Flow eller vanliga), med exakt dessa namn:
- **Robot: dammsug och moppa**, som med Roborock-appens kort "Ställ in städläge" väljer dammsugning och moppning.
- **Robot: bara dammsug**, som väljer bara dammsugning.

Då dyker knappen **Dammsug + moppa** upp i varje rum och under **Hela hemmet** i vyn Rum. Dashboarden startar först rätt Flow, väntar några sekunder och startar sedan städningen. Vanliga **Dammsug** kör Flowet "bara dammsug" först (om det finns), så att roboten inte råkar moppa för att moppläget låg kvar sedan sist. Moppen måste du sätta på själv. Finns Flowen inte fungerar allt som förut, utan moppknapp.

## Felsökning

**"Kunde inte nå Homey"**
- Är enheten på hemma-wifi (inte mobildata eller gästnätverk)?
- Stämmer IP-adressen?
- **Webbläsaren kan fråga** om sidan får nå enheter i ditt lokala nätverk – svara *Tillåt*.
- **Routerns DNS-rebinding-skydd** kan blockera adresser som `…homey.homeylocal.com`. Testa att öppna `https://192-168-1-50.homey.homeylocal.com` (med din IP) direkt i webbläsaren. Går det inte, lägg till `homeylocal.com` som undantag för DNS-rebinding i routerns inställningar.

**"Homey godkände inte API-nyckeln"** – Kontrollera att nyckeln är rätt kopierad och har behörigheterna i steg 2. Skapa annars en ny.

**Stämningsknapparna är gråa** – Det finns inget Flow med exakt det namnet, eller så är Flowet avstängt. Ett tillfälligt avbrott gör dem inte gråa; då behålls de senast hämtade Flows.

**Vädret saknas** – SMHI svarar inte just nu. Sidan försöker igen var 30:e minut.

## Bra att veta

- Enheterna uppdateras var 15:e sekund när någon använder plattan och en gång i minuten i vila och nattläge (inte alls när sidan inte syns), och direkt efter att du tryckt på något. Elpriserna hämtas var 15:e minut, men priset "just nu" byts vid varje timskifte även om Tibber inte svarar. Vädret hämtas var 30:e minut. Väder- och elkortet visar när de senast uppdaterades; texten blir orange om det dröjt för länge. Tappar sidan kontakten med Homey syns det uppe till höger.
- Sidan håller skärmen vaken medan den är öppen och laddar om sig själv efter kl 03 varje natt. Går sidan inte att nå just då, eller om någon använder plattan, försöker den igen varje minut.
- På en väggplatta: använd en kioskwebbläsare (t.ex. Fully Kiosk Browser på Android) eller Guidad åtkomst på iPad.
- Väderdata: SMHI, licens CC BY 4.0.
