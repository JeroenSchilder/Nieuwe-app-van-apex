# Installatie in Base44

De module is geschreven volgens de officiële Base44-conventies: Vite + React, shadcn/ui, `base44/entities/*.jsonc` met RLS, en een backend-functie. Alles staat in `base44-app/`, in **exact dezelfde mappenstructuur als je Base44-app**. Je kopieert dus 1-op-1.

## Wat er bij komt

| Map in `base44-app/` | Inhoud |
|---|---|
| `base44/entities/` | 14 nieuwe entiteiten (`Leer*.jsonc`), met rechten (RLS): content, voortgang, inzendingen, agenda, aan- en afmeldingen, instellingen, herinneringenlog en vragen aan de coach |
| `base44/entities/User.velden-toevoegen.jsonc` | 5 velden die je **toevoegt** aan je bestaande `User.jsonc`. Dit is geen nieuw bestand |
| `base44/functions/leer-toegang/entry.ts` | Backend-functie waarmee een admin pakketten toekent |
| `base44/functions/leer-coach/` | De A.I.-coach (`entry.ts` + `zoeken.js`). Antwoordt alleen uit lessen van het eigen pakket, met daglimiet en logboek |
| `base44/functions/leer-herinneringen/entry.ts` | Backend-functie voor de herinneringen: inactieve leden (7/30/30 dagen) en agenda (dag van tevoren) |
| `base44/workflows/Leeromgeving herinneringen.jsonc` | Workflow die die functie elke ochtend om 08:47 draait (Builder-plan of hoger) |
| `base44/functions/leer-afmelding-check/entry.ts` | Controleert na elke afmelding of iemand vaker dan de drempel heeft afgezegd, en stuurt dan een bericht aan het lid en de trainer |
| `base44/functions/leer-afmelding-webhook/entry.ts` | Ontvangt afmeldingen van buiten de app, bijvoorbeeld uit Trainin via Zapier of Make |
| `base44/workflows/Leeromgeving afmeldingen.jsonc` | Workflow die de controle start bij elke nieuwe afmelding |
| `src/pages/` | `Leeromgeving.jsx` (leden), `LeerCoach.jsx` (coach), `LeerBeheer.jsx` (admin) |
| `src/components/leeromgeving/` | Alle onderdelen en de logica |
| `../content/leeromgeving-seed.json` | Alle startcontent: 171 lessen en 19 opdrachten |

Er worden geen nieuwe npm-packages gebruikt. Alles draait op wat Base44 standaard heeft: react-router-dom, lucide-react, react-markdown en shadcn/ui.

---

## Stand van zaken (2 december 2026)

Geïnstalleerd in de Base44-app **APEX**, op de branch `leeromgeving` (testversie, nog niet live). Routes `/leren`, `/leren/coach` en `/leren/beheer` staan in `src/App.jsx`; links staan in het menu voor leden (Meer → Leeromgeving), coaches (Leeromgeving) en admins (Coaching inhoud). Let op: op een branch gelden de rechtenregels (RLS) en veldvergrendelingen pas na het samenvoegen met main.

## Route A: ik zet het er direct in (aanbevolen, 0 Base44-tokens)

Base44 heeft een officiële MCP-koppeling waarmee een AI-agent rechtstreeks in de sandbox van je app schrijft. Dan kost het je geen Base44-credits.

1. Ga in Base44 naar je app en klik in de editor op **"Send to Coding Agent"**, of voeg in claude.ai de connector `https://app.base44.com/mcp` toe (Instellingen → Connectors).
2. Start een gewone claude.ai-chat met die connector, of geef mij in deze omgeving toegang tot Base44 (zie hieronder).
3. Zeg: *"Zet de Apex leeromgeving uit de repo `Nieuwe-app-van-apex`, map `base44-app/`, in mijn app."*

Wat de agent dan doet:
- schrijft alle bestanden naar dezelfde paden;
- voegt de User-velden samen in je bestaande `User.jsonc`;
- zet de routes in `src/App.jsx` (zie stap 3 hieronder);
- draait `npm run build` als controle;
- maakt een checkpoint, zodat je in de versiegeschiedenis terug kunt.

**In deze Claude Code-omgeving** kan ik het ook met de `base44` CLI (`base44 sandbox write …`). Daarvoor moet `app.base44.com` in de netwerkinstellingen van deze omgeving worden toegestaan en moet je één keer inloggen.

## Route B: zelf met de Base44 CLI (op je eigen computer)

```bash
npm install -g base44
base44 login
git clone https://github.com/jeroenschilder/nieuwe-app-van-apex && cd nieuwe-app-van-apex/base44-app
# per bestand, bijvoorbeeld:
base44 sandbox write src/pages/Leeromgeving.jsx --app-id <JOUW_APP_ID> < src/pages/Leeromgeving.jsx
base44 sandbox checkpoint --app-id <JOUW_APP_ID>
```

## Route C: handmatig in de Base44-editor

Kopieer de bestanden via de code-editor van Base44. Laat de AI van Base44 alleen de routes toevoegen; dat zijn weinig tokens.

---

## Stap 1: User-velden

Open in je app `base44/entities/User.jsonc` en voeg de 6 velden uit `User.velden-toevoegen.jsonc` toe aan `properties`. Laat de bestaande velden staan.

Alle velden behalve het mobiele nummer zijn vergrendeld: een lid kan zichzelf geen toegang, coach, ronde of startdatum geven. Jij past ze aan via **Beheer → Leden & toegang**, dat de functie `leer-toegang` gebruikt, of via het Base44-dashboard (Data → Users).

> Backend-functies vragen een betaald Base44-abonnement. Heb je dat niet, dan zet je pakketten via het dashboard.

## Stap 2: entiteiten, functies en workflow

Zet de 14 `Leer*.jsonc`-bestanden in `base44/entities/`, alle vijf de mappen uit `base44/functions/` en de twee workflowbestanden in `base44/workflows/`. In de sandbox staan ze live zodra ze zijn weggeschreven.

## Stap 2b: herinneringen aanzetten

Herinneringen staan standaard **uit**, met proefmodus aan. Zo gaat er niets per ongeluk de deur uit.

1. Ga naar **Beheer → Herinneringen**.
2. Controleer de dagen (standaard 7, 30 en 30), de tekst en de link.
3. Klik op **Proefrun** om te zien wie er nu een mail zou krijgen.
4. Is dat goed? Vink *Herinneringen aan* aan en haal *Proefmodus* weg.

De mails gaan via Base44 (SendEmail) naar je app-gebruikers.

## Stap 2c: meldingen bij herhaaldelijk afzeggen

1. Ga naar **Beheer → Afmeldingen**. Stel daar in:
   - de drempel, bijvoorbeeld 3 keer binnen 30 dagen;
   - eventueel alleen late afmeldingen, bijvoorbeeld binnen 24 uur voor de training;
   - de teksten en het e-mailadres van de trainer.
2. Afmeldingen komen op drie manieren binnen:
   - **In de app:** een lid meldt zich af voor een agenda-item.
   - **Handmatig:** jij registreert een afmelding in Beheer, bijvoorbeeld als iemand via WhatsApp afzegt.
   - **Automatisch uit Trainin:** via de webhook-functie `leer-afmelding-webhook`. Zet in Base44 → Secrets een geheim `AFMELDING_WEBHOOK_SECRET`. Laat Zapier of Make bij elke afmelding in Trainin `{secret, email, training, start}` naar die functie sturen.
3. **WhatsApp:** Base44 kan zelf geen WhatsApp versturen. Vul een webhook-URL in van een dienst die dat wel kan (Zapier, Make of Twilio met WhatsApp Business). De app stuurt per bericht `{to, message, name, type}`. Het mobiele nummer van een lid zet je bij **Leden & toegang**.

## Stap 3: routes in `src/App.jsx`

Bij de andere page-imports (bij `// Add page imports here`):

```jsx
import Leeromgeving from "./pages/Leeromgeving";
import LeerCoach from "./pages/LeerCoach";
import LeerBeheer from "./pages/LeerBeheer";
```

Binnen `<Routes>`, vóór de `*`-route:

```jsx
<Route path="/leren" element={<Leeromgeving />} />
<Route path="/leren/coach" element={<LeerCoach />} />
<Route path="/leren/beheer" element={<LeerBeheer />} />
```

Zet daarna een knop **"Leeromgeving"** in je bestaande menu met `<Link to="/leren">`.

## Stap 4: content importeren

1. Log in als admin en ga naar `/leren/beheer`.
2. Open de tab **Import / export** en kies `content/leeromgeving-seed.json`.
3. Je krijgt 5 leerlijnen, 27 modules, 171 lessen en 19 opdrachten.

Het importeren kun je veilig herhalen: bestaande items worden overgeslagen.

## Stap 5: leden toegang geven

Ga naar **Beheer → Leden & toegang** en stel per lid in:

- **Pakket(ten):** Small Group / Small Group+ / 90 Dagen / Performance. Coaches krijgen *Team / coach (alles)*.
- **Rol:** coach, als iemand opdrachten mag nakijken.
- **Coach:** wie de opdrachten van dit lid beoordeelt.
- **Ronde:** voor de 90 dagen challenge. De weken komen dan automatisch vrij en de deadlines staan goed.

Een nieuwe ronde (bijvoorbeeld *90 dagen Q1-2027*) maak je aan in **Leerlijnen & rondes**: naam, maandag van week 1 en de Zoom-link.

## Stap 6: Vimeo-instelling (belangrijk)

Vimeo-video's spelen alleen in de app als het embedden is toegestaan. Zet in Vimeo per video, of voor de map in één keer: **Privacy → Waar kan deze video worden ingesloten → "Specifieke domeinen"**. Voeg je app-domein toe (bijvoorbeeld `app.apexonlinecoaching.nl` en je `*.base44.app`-domein). De verborgen links (met hash) blijven werken.

## Optioneel: Apex-kleuren

De module gebruikt de thema-tokens van je app (`bg-primary`, `text-muted-foreground`, …). Wil je de goud/petrol-stijl van de preview, neem dan de waarden uit `prototype/src/index.css` over in je `src/index.css`. Alleen `--primary` is genoeg voor het goud: `--primary: 37 55% 56%;`.

## Beveiliging in het kort

| Entiteit | Lezen | Schrijven |
|---|---|---|
| LeerLes | alleen als een pakket van het lid in `access_packages` staat (of admin) | admin |
| LeerTraject / Module / Opdracht / Pakket / Cohort | ingelogde gebruikers | admin |
| LeerInstelling / LeerHerinnering | alleen admin | admin |
| LeerInzending / LeerVoortgang | het lid zelf, de coach (`coach_email`) en admin | het lid zelf, en de coach voor feedback |
