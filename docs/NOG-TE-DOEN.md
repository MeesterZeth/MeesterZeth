# Eilandrijk – nog te doen tot de App Store

**App Store-link:** https://apps.apple.com/app/eilandrijk-strategie/id6838846370

Vink af wat klaar is. Bij elke stap staat wie wat doet.

## ✅ Al gedaan
- [x] Spel gemaakt, getest en verbeterd (versie 1.0.1)
- [x] Apple Developer-account, Paid Apps-overeenkomst, bankgegevens en belastingformulier
- [x] App aangemaakt in App Store Connect ("Eilandrijk: Strategie")
- [x] Eerste versie geüpload en via TestFlight op je eigen iPhone
- [x] Producten Premium en Kleurenpakket aangemaakt
- [x] Support- en privacypagina gemaakt

## 1. RevenueCat (aankopen) – jij, ± 30 min
- [x] Account en project "Eilandrijk" aanmaken op revenuecat.com
- [x] App toevoegen: App Store, bundle ID `nl.meesterzeth.eilandrijk`
- [x] In-App Purchase Key maken bij Apple (Users and Access → Integrations → In-App Purchase), het .p8-bestand downloaden en **goed bewaren**
- [x] .p8-bestand, Key ID en Issuer ID in RevenueCat zetten
- [x] Producten toevoegen: `nl.meesterzeth.eilandrijk.premium` en `nl.meesterzeth.eilandrijk.kleuren`
- [x] Rechten (entitlements) `premium` en `colors` aanmaken en koppelen aan de producten
- [x] De **publieke sleutel** (begint met `appl_`) naar Claude sturen

## 2. AdMob (reclame) – jij, ± 30 min
- [x] Account aanmaken op admob.google.com
- [x] App toevoegen: platform iOS, "Staat de app al in de winkel?" → Nee, naam Eilandrijk
- [x] Twee advertentie-eenheden maken: **Rewarded** (beloonde video) en **Interstitial** (tussenadvertentie)
- [x] Bij **Privacy & messaging**: een **GDPR-bericht** (Europa) en een **IDFA-uitleg** (iOS) maken en publiceren
- [x] Het **App-ID** (`ca-app-pub-…~…`) en de **twee advertentie-ID's** (`ca-app-pub-…/…`) naar Claude sturen

## 3. Claude zet de sleutels in de app
- [x] Claude vult de RevenueCat-sleutel en de AdMob-ID's in
- [x] **Vóór de App Store-versie:** in `www/js/store.js` `useTestAds: true` → `false` gezet (versie 1.0.3)

## 4. Nieuwe versie uploaden – jij, ± 20 min
- [x] Nieuwe ZIP van GitHub downloaden, `www`, `src`, `scripts` en `package.json` vervangen
- [x] In Terminal: `cd ~/Documents/eilandrijk` en `npm run ios:update`
- [x] In Xcode bij **General** het **Build**-nummer met 1 ophogen (bijv. 1 → 2)
- [x] **Any iOS Device** kiezen → **Product → Archive** → **Distribute App → App Store Connect → Upload**

## 5. Testen op je iPhone via TestFlight – jij
- [x] Premium kopen (in TestFlight is dat gratis: het is een test)
- [x] Aankopen herstellen
- [x] Toestemmingsvenster (Europa) en volg-vraag verschijnen
- [x] Testadvertentie bekijken (beloonde video)

## 6. Medestudenten laten testen (optioneel) – jij
- [ ] TestFlight → Test Information invullen (beschrijving, feedback-mail, privacy-URL)
- [ ] Groep "Medestudenten" bij External Testing, build toevoegen, **Submit for Review**
- [ ] Na goedkeuring: **Public Link** aanzetten en doorsturen

## 7. Beslissingen – jij
- [ ] KvK-check doen op kvk.nl ("Moet ik mij inschrijven?")
- [x] DSA: handelaar (trader) – goedgekeurd op 9 december 2026
- [x] Supportpagina staat op openbaar (controleren in een privévenster)

## 8. De App Store-pagina invullen – jij, met hulp van Claude
- [x] **App Information:** categorie Games → Strategy, leeftijdsclassificatie (vragenlijst), content rights
- [x] **Pricing and Availability:** gratis, alle landen behalve China
- [x] **App Privacy:** vragenlijst over gegevens (reclame via AdMob, aankopen via RevenueCat)
- [x] **Versie 1.0:** screenshots uit `store/screenshots`, teksten uit `docs/APP-STORE-TEKSTEN.md`
- [x] Support-URL: `https://claude.ai/artifact/C7YiKVce1wFsuhrsr8kPAw`
- [x] Privacy-URL: `https://claude.ai/artifact/C7YiKVce1wFsuhrsr8kPAw#privacy`
- [x] Build kiezen en de twee **In-App Purchases** toevoegen
- [x] App Review Information: contactgegevens, geen inlog nodig

## 9. Insturen 🚀
- [x] **Add for Review → Submit** (ingestuurd op 25 november 2026)
- [x] Wachten op Apple – **goedgekeurd op 26 november 2026!** 🎉
- [ ] Goedgekeurd? Op **Release** drukken!

## Daarna
- Reviews lezen en beantwoorden
- Feedback verzamelen en naar Claude sturen voor updates
- Inkomsten bijhouden voor de belastingaangifte

## AdMob app-ads.txt
- [ ] Repository `MeesterZeth.github.io` aanmaken op GitHub (openbaar)
- [ ] `website/app-ads.txt`, `website/index.html` en `website/icon.png` uploaden
- [ ] Settings → Pages → Deploy from branch `main` / root
- [ ] Controleren: https://meesterzeth.github.io/app-ads.txt
- [ ] Bij update 1.0.4: **Marketing URL** in App Store Connect op `https://meesterzeth.github.io`
- [ ] AdMob → Apps → Eilandrijk → app-ads.txt → **Controleren op updates**

## AdMob: overstap naar de gekoppelde app (in update 1.0.4)
- [x] Nieuwe codes in de app: App-ID `~9808204573`, Startgoud `/6580240157`, Tussen levels `/4668392683`
- [ ] Update 1.0.4 uploaden en live zetten
- [ ] Daarna in AdMob de oude app "Eilandrijk" (`~6234576059`) verbergen
- [ ] Bij de nieuwe app op **App laten verifiëren** klikken (na app-ads.txt + Marketing URL)
