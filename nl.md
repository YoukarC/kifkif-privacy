---
title: Privacybeleid - Kif-Kif
---

# Privacybeleid van Kif-Kif

**Laatst bijgewerkt: 14 december 2026**
**Geldt voor de Android-app Kif-Kif (Google Play, id `com.youkar.equilibre`).**
**Uitgever: Youkar.** Contact: YoukarC@hotmail.com

Talen: [Français](./) · Nederlands · [English](en.html)

> Deze tekst beschrijft nauwkeurig wat de app doet. Het is geen juridisch
> advies.

## In één zin

Kif-Kif werkt zonder account en zonder server van de uitgever: wat je erin
bijhoudt, blijft op je telefoon, en de uitgever ontvangt er niets van. Na de
eerste 7 dagen toont de gratis versie reclame via Google AdMob, dat bepaalde
technische gegevens kan verzamelen (zie hieronder).

## Wat op je toestel blijft

Alles wat je invoert of aanmaakt terwijl je de app gebruikt: de voornamen (of
teamnamen) die je invult, een emoji en een kleur per persoon, de rituelen en
spellen die je aanmaakt (hun vrije namen en instellingen), de geschiedenis van
de momenten (datum, uur, waarde en, als je er een schrijft, een notitie), de
potjes en hun scores, en je instellingen (trillingen, minder beweging,
speelhouding).

De app maakt ook een willekeurige toestel-ID aan, op je telefoon zelf. Die dient
alleen om je momenten te ordenen en een back-up samen te voegen; hij wordt aan
niemand doorgegeven.

Alles staat in de privéruimte van de app, waar andere apps niet bij kunnen. Als
je Kif-Kif verwijdert, worden deze gegevens gewist.

## Wat je toestel verlaat

De uitgever beheert geen server en ontvangt geen enkel gegeven van jou: de app
stuurt niets naar de uitgever. Wel communiceren twee Google-componenten in de
app met de servers van Google: Google Play Billing (aankoop) en, na 7 dagen
zonder Kif-Kif+, de Google Mobile Ads / AdMob-SDK (reclame). Live delen blijft
op je lokale netwerk. Elk geval wordt hieronder toegelicht.

### Aankoop Kif-Kif+ (Google Play)

Kif-Kif+ is een eenmalige aankoop, volledig afgehandeld door **Google Play**
(Google Play Billing-bibliotheek). De app ziet je betaalmiddel of identiteit
niet; ze bewaart alleen op het toestel een markering "aanbod ontgrendeld". Om de
prijs te tonen, de aankoop uit te voeren en een eerdere aankoop terug te vinden
(ook bij het opstarten van de app, zonder dat je iets koopt) kan de
factureringsbibliotheek van Google met de servers van Google communiceren, en ze
voegt er haar eigen werkingsgegevens aan toe. Daarom staat de
internetmachtiging in de app. Die uitwisselingen vallen onder Google en zijn
privacyregels: https://policies.google.com/privacy

### Android-back-up (Google)

Als je de back-up van je telefoon hebt ingeschakeld, kan Android de gegevens
van Kif-Kif op je Google-account bewaren en op een nieuwe telefoon
terugzetten. Kif-Kif vraagt dat dit **alleen gebeurt als die back-up
versleuteld is**. Het is een dienst van Google, die je instelt (of uitschakelt)
in de instellingen van je telefoon.

### Bestanden die je zelf aanmaakt (back-up, CSV-export en lokaal delen)

Via Instellingen → Jullie gegevens kun je een volledige back-up maken
(ZIP-bestand, versleuteld als je een wachtwoordzin kiest, **anders niet
versleuteld**), of vanuit een ritueel "Dit ritueel delen" gebruiken om alleen
dat ritueel lokaal te delen (Quick Share, AirDrop, berichtendienst…). Met
Kif-Kif+ kun je ook de geschiedenis als CSV exporteren. Deze bestanden gaan
naar het deelmenu van het systeem: **jij** kiest de bestemming. Een back-up of
gedeeld ritueel terugzetten betekent het gekozen bestand samenvoegen.

### Uitgestelde reclame (Google AdMob)

Volledige toegang tot Kif-Kif is gratis en **de eerste 7 dagen volledig
reclamevrij** (de app start de reclame-SDK in die periode niet en vraagt geen
advertenties op, en nooit als je Kif-Kif+ hebt; bij het opstarten laadt Android
alleen een onderdeel van de bibliotheek van Google, dat geen advertenties opvraagt).

Na 7 dagen zonder Kif-Kif+ kan **Google AdMob** (Google Mobile Ads-SDK)
hoogstens **2 interstitial-advertenties per lokale kalenderdag** tonen, met
minstens 5 minuten ertussen, nooit tijdens een timer of een potje. Vóór de
allereerste advertentie verschijnt een infoscherm. Waar de wet het vereist
(Europese Economische Ruimte, Verenigd Koninkrijk, Zwitserland) wordt een
toestemmingsformulier getoond (Google User Messaging Platform); je kunt je keuze
altijd herbekijken via Instellingen → Advertentiekeuzes.

Zolang de SDK van Google actief is, verzamelt en deelt hij automatisch met
Google, volgens de officiële pagina van Google
(https://developers.google.com/admob/android/privacy/play-data-disclosure):

- je **IP-adres** (waaruit een globale locatie kan worden afgeleid);
- **interacties met advertenties en de app** (app starten, tikken, bekeken
  video's);
- **diagnostische gegevens** (crashrapporten, opstarttijd, vastlopers,
  energieverbruik);
- **toestel-ID's** (app set-ID; nooit de Android-advertentie-ID, zie
  hieronder).

**Reclame geschikt voor alle leeftijden.** Kif-Kif is bedoeld voor personen
van 13 jaar en ouder en vraagt niemand naar zijn leeftijd. Elke
advertentieaanvraag krijgt daarom de behandeling voor kinderen: geen reclame
op basis van interesses, geen remarketing, geen overdracht van de
Android-advertentie-ID, en alleen advertenties waarvan de inhoud voor iedereen
geschikt is (classificatie G). De app verwijdert ook de machtigingen die de
bibliotheek van Google aangeeft voor de advertentie-ID en de Privacy
Sandbox-API's (interesses, attributie).

Deze gegevens dienen voor reclame, analyse en fraudepreventie en worden tijdens
de overdracht versleuteld (TLS). De uitgever van Kif-Kif ontvangt er niets van.
Het privacybeleid van Google is van toepassing:
https://policies.google.com/privacy. De eenmalige aankoop Kif-Kif+ (zonder
abonnement) haalt de reclame voorgoed weg: de app start de reclame-SDK dan
nooit en vraagt nooit een advertentie op.

### Live delen (lokaal netwerk)

Deze functie start alleen als je in een potje of ritueel op "Live delen" tikt.
De telefoon opent dan een **tijdelijke** server, die **alleen op het lokale
netwerk** bereikbaar is (dezelfde wifi, of de hotspot van deze telefoon). De
toegang is beveiligd met een willekeurig token van 128 bit in de QR-code.
Wie de QR-code scant, ziet op het eigen toestel de voornamen, scores en tellers
van het ritueel of het potje, en kan ze alleen aanpassen als jij dat toestaat.

Let op: op het lokale netwerk is de verbinding **niet versleuteld** (HTTP). Wie
op dat netwerk de link in handen krijgt, zou deze informatie dus kunnen zien;
deel de QR-code alleen met aanwezige personen. Er wordt niets naar de uitgever
of via internet verstuurd. De server stopt zodra je het scherm verlaat (en na 5
minuten op de achtergrond).

## Widget en melding

- **Widget op het startscherm**: de app bereidt wat hij toont voor (titel van
  het ritueel, wiens beurt het is, voornamen, waarden) in een lokale opslag van
  de app, die alleen de launcher van je telefoon leest om het weer te geven.
- **Melding**: Kif-Kif toont er maar één, terwijl een timer loopt. Ze is lokaal
  en de toestemming wordt gevraagd bij de eerste timer.

## Reclame

Geen reclame tijdens de eerste 7 dagen, en nooit met de eenmalige aankoop
Kif-Kif+. Na 7 dagen in de gratis versie: hoogstens 2 advertenties per dag via
Google AdMob, niet gepersonaliseerd en geschikt voor alle leeftijden, met het
toestemmingsformulier waar vereist (zie hierboven).

## De machtigingen, en waarom

- **Google Play-facturering** — Kif-Kif+ kopen.
- **Internet en netwerkstatus** — gebruikt door Google Play Billing (aankoop
  Kif-Kif+) en, na 7 dagen zonder Kif-Kif+, door Google AdMob (toestemming en
  advertenties) en, voor live delen, door de tijdelijke lokale server. Je
  rituelen en namen worden nooit naar de uitgever of naar Google verstuurd.
- **Advertentie-ID** — **niet gevraagd**: de app verwijdert de machtiging
  `AD_ID` die Google AdMob aangeeft, en die van de Privacy Sandbox-API's.
- **Meldingen** — de lopende timer tonen. Optioneel: de app werkt ook zonder.
- **Wekken en opstarten van het toestel** — machtigingen van de Android-planner
  die de widget gebruikt om up-to-date te blijven.

Kif-Kif vraagt **geen toegang** tot je camera, microfoon, locatie, contacten of
de gedeelde opslag van je telefoon.

## Wat de app niet doet

Je hoeft **geen account** aan te maken: geen e-mailadres, geen wachtwoord.

Er is **geen bezoekersmeting van de uitgever**, geen analyse- of
crashrapporttool van de uitgever en geen telemetrie van de uitgever. De enige
componenten van derden die communiceren zijn die van Google, hierboven
beschreven (Play Billing en, na 7 dagen zonder Kif-Kif+, AdMob).

Niets van wat je bijhoudt wordt door de uitgever verkocht, verhuurd of
doorgegeven: hij krijgt er geen kopie van.

## Gesloten testversies

Alleen in gesloten testversies maakt een knop "Mijn gebruikscijfers delen" een
anonieme samenvatting: het model van elk ritueel, het aantal personen, de
gekozen weergave en het aantal momenten per week. Er staan geen voornamen, geen
ingevoerde namen, geen notities en geen uren in. De tester stuurt ze **zelf**
door, als hij dat wil. Deze knop bestaat niet in de gepubliceerde versie.

## Kinderen

Kif-Kif is bedoeld voor personen van 13 jaar en ouder. De app is niet
ontworpen voor kinderen jonger dan 13 en maakt geen deel uit van het
Gezinsprogramma van Google Play. Omdat sommige gebruikers volgens de wet van
hun land als kind kunnen gelden, maakt de app geen account aan, vraagt ze
niemand naar zijn leeftijd en behandelt ze elke advertentieaanvraag alsof ze
van een kind komt (zie "Uitgestelde reclame").

## Je rechten

De AVG geeft je recht op inzage, rectificatie, wissing en overdraagbaarheid. De
uitgever heeft geen enkel persoonsgegeven van jou: ze staan op je telefoon en
jij houdt de controle.

- **Inzage en rectificatie**: alles wordt in de app getoond en is aanpasbaar.
- **Overdraagbaarheid**: de back-up en de CSV-export (Kif-Kif+) maken bestanden
  die je meeneemt.
- **Wissing**: een item verwijderen in de app haalt het uit beeld (het blijft
  in de database van de app, op de telefoon, zodat het hersteld kan worden);
  verwijder de app om alles van het toestel te wissen. Als je de Android-back-up hebt ingeschakeld, beheer je die
  kopie in de instellingen van je telefoon en je Google-account.
- **Advertentiegegevens**: de uitgever heeft er geen; voor wat Google verwerkt,
  gebruik je de controles van Google (Instellingen → Advertentiekeuzes in de
  app).

Vragen? YoukarC@hotmail.com

## Wijzigingen

Als dit beleid verandert, wordt de datum bovenaan bijgewerkt. Omdat de app je
niet kan bereiken, moet je hier kijken.

## Contact

YoukarC@hotmail.com
