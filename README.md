# Mölndalstrafik – administration

## Starta
Packa upp ZIP-filen och öppna `admin/index.html` i en modern webbläsare. Internet krävs för kartor (Leaflet/OpenStreetMap hämtas från CDN).

## Rekommenderad arbetsordning
1. Lägg in hållplatser. Placera hållplatsen och skapa hållplatslägen på kartan.
2. Skapa linjer och välj trafikslag, färg och destination.
3. Skapa en eller flera körvägar per linje. Välj hållplatser i rätt ordning, välj hållplatsläge för varje stopp och rita sträckningen på kartan.
4. Lägg in tidtabeller med giltighetsdatum, trafikdagar, ankomst-/avgångsminuter och avgångstider.
5. Kontrollera hållplatskarta, avgångstavlor, reseplanerare och fordonskarta. Spara en säkerhetskopia regelbundet.

## Nya och utökade delar
- **Reseplanerare:** söker direktresor och resor med ett byte bland registrerade tidtabeller och kontrollerar giltighetsdatum/trafikdag.
- **Hållplatskarta:** visar hållplatser och hållplatslägen tillsammans med sökbar hållplatslista.
- **Kommuner:** rita kommunområden genom att klicka ut polygonpunkter på kartan.
- **Tågspår:** rita och spara spårgeometri. Tågfordon kan kopplas till ett spår och positioneras längs det med 0–100 procent.
- **Trafikinformation:** separata vyer för att lägga in och visa meddelanden.
- **To Go:** lokal prototyp med reseformulär, reseförslag, avgångar, biljettvy och konto-vy. Biljettköp/inloggning är inte anslutna.
- **Fordonskarta:** visar registrerade manuella fordonspositioner, körvägar och tågspår.
- **Utseende:** Kollektiv-typsnitten och trafikslagsikonerna ligger i `assets/` och används i gränssnittet.

## Kartor
OpenStreetMap fungerar utan nyckel. Google Maps kan väljas under Inställningar, men kräver en egen Google Maps JavaScript API-nyckel med API:t aktiverat och fakturering konfigurerad.

## Lagring och begränsningar
Uppgifterna sparas lokalt i webbläsarens localStorage. De synkas inte automatiskt mellan datorer. Använd Säkerhetskopia för export/import. Trafik- och fordonsinformation är lokal testdata; livepositioner, biljettbetalning och kontoinloggning kräver externa anslutningar som inte ingår i denna lokala version.
