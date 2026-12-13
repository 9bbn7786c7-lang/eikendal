# Oakenreach (Firebase)

> Het spel heette eerst *Eikendal*. De technische namen (Firebase-project `eikendal-422b8`, repo `eikendal`, de link en de interne e-mailadressen van accounts) blijven bewust hetzelfde, zodat bestaande accounts en de link blijven werken.

Een kleine online RPG. Spelers maken een account met gebruikersnaam en wachtwoord en spelen samen in dezelfde wereld.

## Wat er in deze map zit

- `index.html` – het hele spel (één bestand)
- `database.rules.json` – beveiligingsregels voor de databank
- `LEESMIJ.md` – deze uitleg

## 1. Firebase-project maken

1. Ga naar https://console.firebase.google.com en log in met je Google-account.
2. Klik op **Project maken**, geef een naam (bijvoorbeeld `eikendal`) en zet Google Analytics uit.

## 2. Inloggen met wachtwoord aanzetten

1. Ga in het menu naar **Build > Authentication** en klik op **Aan de slag**.
2. Kies bij **Sign-in method** de optie **E-mail/wachtwoord** en zet de **eerste** schakelaar aan.
   Laat "Link via e-mail" uit.
3. Klik op **Opslaan**.

## 3. Databank maken

1. Ga naar **Build > Realtime Database** en klik op **Databank maken**.
2. Kies als locatie **België (europe-west1)**.
3. Kies **Starten in vergrendelde modus**.
4. Ga naar het tabblad **Regels**, vervang alles door de inhoud van `database.rules.json` en klik op **Publiceren**.

## 4. Spel koppelen

1. Klik linksboven op het tandwiel en kies **Projectinstellingen**.
2. Klik onder **Jouw apps** op het web-icoon `</>`.
3. Geef de app een naam. Firebase Hosting hoef je niet aan te vinken.
4. Je krijgt een stukje code met `const firebaseConfig = { ... }`.
   Kopieer de waarden: `apiKey`, `authDomain`, `databaseURL`, `projectId` en `appId`.
   Staat `databaseURL` er niet bij? Kopieer dan de link bovenaan de pagina Realtime Database.
5. Open `index.html`:

   ```
   code index.html
   ```

6. Vul bovenaan je waarden in bij `window.EIKENDAL_CONFIG`.

Deze gegevens mogen openbaar zijn. De beveiliging zit in de regels uit stap 3.

## 5. Online zetten

**Via Vercel (een link om te delen):**

```
npm i -g vercel
vercel --prod
```

Voer dit uit in deze map. Je krijgt een link, bijvoorbeeld `https://eikendal.vercel.app`.

**Als download:**
Je kunt `index.html` ook doorsturen. Openen in een browser zou moeten werken, maar via een link is het betrouwbaarder.

## Hoe het werkt

- **Accounts:** Firebase Authentication. Achter de schermen wordt de gebruikersnaam een nep-e-mailadres (`naam@spelers.eikendal.game`). Spelers zien daar niets van.
- **Voortgang:** wordt elke 10 seconden opgeslagen onder `saves/<speler>`, en ook bij het sluiten van het tabblad.
- **Multiplayer:** iedere speler schrijft zijn positie naar `online/<speler>`. Bij het afsluiten verdwijnt die automatisch.

## Tutorial Island

Nieuwe spelers beginnen op Tutorial Island en kunnen daar niet weg (geen teleport, geen pad) tot ze bij Guide Gilbert alle stappen hebben gedaan:
boom hakken, vuur maken, vissen, koken, koper en tin mijnen, een bronze bar smelten, een item smeden, een rat doden, de botten begraven.
Daarna vraagt Gilbert of je klaar bent voor de echte wereld en word je naar Oakvale gebracht. Bestaande accounts slaan de tutorial over.

## Smithing en uitrusting

- **Smelten:** tik op een furnace (in de Smithy en op Tutorial Island). Bronze = 1 copper + 1 tin; iron, mithril, adamantite, runite en dragon ore geven elk 1 bar.
- **Smeden:** tik op een anvil met een hammer in je rugzak. Per metaal: sword (1 bar), boots (1), full helm (2), kiteshield (2), platelegs (3), platebody (5).
- **Metalen** van zwak naar sterk: bronze, iron, mithril, adamant, rune, dragon. Smithing-level: 1 / 15 / 30 / 50 / 70 / 85. Dragen vraagt Combat 1 / 5 / 20 / 30 / 40 / 60.
- **Ertsen:** copper en tin in de mijn; iron, mithril, adamantite en runite in de grot; dragon ore alleen in de drakengrot achteraan (Cave dragon, level 62).
- **Gear-tab:** tik op harnas in je rugzak om het aan te trekken, tik op een vak om het uit te doen. Bij de bank: *Deposit worn items*.

## Quests

| Quest | NPC | Opdracht | Beloning |
|---|---|---|---|
| Rat Catcher | Shopkeeper | 10 giant rats doden | 300 munten, 600 Combat xp, Iron sword |
| Lumber for Liam | Lumberjack Liam | 10 oak logs | 250 munten, 1.200 Woodcutting xp, 600 Firemaking xp, Iron axe |
| Fisher's Feast | Fisher Fiona | 5 gekookte trout | 300 munten, 1.500 Fishing xp, 1.000 Cooking xp |
| Goblin Runes | Wizard Wendell | 8 cave goblins doden | 2.000 Magic xp, runen |
| Rest in Peace | Brother Ansel (Chapel) | 8 big bones | 500 munten, 4.000 Prayer xp |
| The Smith's Apprentice | Smith Garrick | 1 iron platebody | 3.000 Smithing xp, 1.500 Mining xp, 5 mithril bars |
| Troll Trouble | Guard Gwen (bij de mijn) | 3 cave trolls doden | 1.500 munten, 6.000 Combat xp, 2.500 Hitpoints xp, Rune full helm |
| Dragon Slayer | Guard Gwen (na Troll Trouble) | de Cave dragon doden | 5.000 munten, 15.000 Combat xp, 6.000 Hitpoints xp, Dragon sword |
| Wolf Hunt | Captain Roderick (Highkeep) | 10 wolven doden | 800 munten, 3.000 Combat xp, 1.200 Hitpoints xp, Mithril shield |
| Lobster Dinner | Old Salty (Sandport) | 10 gekookte lobsters | 1.000 munten, 4.000 Fishing xp, 3.000 Cooking xp |
| Sting Operation | Trader Yusuf (Dunestead) | 8 schorpioenen doden | 1.200 munten, 4.000 Combat xp, Ruby |
| Bog Bother | Granny Willow (Willowmere) | 6 bog crawlers doden | 900 munten, 5.000 Combat xp, 1.500 Prayer xp |

De quests staan bovenaan `index.html` in `QUESTS` en zijn makkelijk aan te passen.

## De wereld

De wereld is nu veel groter, met zes steden. Alle steden hebben Engelse namen (het spel heet Oakenreach). Je begint (na Tutorial Island) in **Oakvale**, de startstad linksboven.

| Stad | Ligging | Wat er is |
|---|---|---|
| Oakvale | noordwest (start) | bank, winkels, smidse, kapel, mijn met grot |
| Highkeep | noordoost | bank, Armoury, rune-winkel, kasteel met Captain Roderick; dennenbos met wolven en taxusbomen (yew) |
| Falconridge | oost | bank, Mining Co. met oven en aambeeld, mijnplaats; bandieten in de buurt |
| Willowmere | zuid-midden, aan het moeras | bank, kruidenwinkel; bog crawlers in het moeras |
| Sandport | zuidwest, aan de kust | bank, vishandel (lobster pot), lobsters en shrimp vangen |
| Dunestead | zuidoost, in de woestijn | bank, handelspost; schorpioenen in de woestijn |

### Grand Exchange

Midden op de kaart ligt de **Grand Exchange** (GE). Praat met een GE Clerk of tik op de GE-kraam.

- **Sell:** kies een item, hoeveel en de prijs per stuk. De items gaan uit je rugzak naar de GE (max. 8 aanbiedingen).
- **Buy:** zie wat andere spelers te koop zetten, zoek op naam en koop een aantal.
- **My offers:** zie je aanbiedingen, annuleer ze (onverkochte items komen terug) en haal je geld op met *Collect*.
- Je krijgt een melding zodra iemand iets van je koopt, ook als je op een andere plek bent.
- Snel heen: de spreuk *Grand Exchange Teleport* (Magic 30).

### Teleports naar elke stad (Magic-tab)

| Spreuk | Magic-level | Runen |
|---|---|---|
| Oakvale Teleport | 10 | 3 air, 1 law |
| Sandport Teleport | 18 | 4 air, 1 law |
| Lake Teleport | 25 | 4 air, 1 fire, 1 law |
| Grand Exchange Teleport | 30 | 3 air, 1 fire, 1 law |
| Willowmere Teleport | 33 | 4 air, 1 nature, 1 law |
| Falconridge Teleport | 40 | 4 air, 2 fire, 2 law |
| Highkeep Teleport | 45 | 5 air, 2 law |
| Dunestead Teleport | 50 | 5 air, 3 fire, 2 law |

- **Wereldkaart:** klik op de wereldbol rechtsboven (of druk op `M`). Tik op de kaart om ergens heen te lopen.
- **Oakvale (startstad):** zes huizen waar je in kunt lopen. Het dak verdwijnt als je binnen bent.
  - *General Store* – Shopkeeper: brood, houwelen, zwaarden; koopt alles.
  - *Bank* – bankkist.
  - *Magic* – Wizard Wendell: runen.
  - *Axes & Logs* – Lumberjack Liam: bijlen; koopt hout (betaalt meer).
  - *Fishing* – Fisher Fiona: hengel; koopt vis (betaalt meer).
  - *Chapel* – altaar: botten offeren geeft dubbele Prayer-xp.
- **Grot:** ingang in de mijn (linksonder). Cave goblins, giant spiders en cave trolls; ijzer en goud.

## Gereedschap

Gereedschap zit gewoon als item in je rugzak (geen vast vakje meer). Je kunt het droppen, ruilen, in de bank leggen en op de Grand Exchange verkopen.

- **Bijl** (hout hakken) en **houweel** (mijnen) in brons, ijzer, mithril, adamant, rune en dragon. Het spel kiest automatisch de beste die je mag gebruiken.
  - Benodigd level (Woodcutting voor bijlen, Mining voor houwelen): bronze 1, iron 1, mithril 20, adamant 30, rune 40, dragon 60.
  - Elk hoger metaal hakt/mijnt sneller.
  - Te koop bij Lumberjack Liam, de General Store en Foreman Duncan, of zelf maken op een aambeeld (1 bar).
- **Small fishing net** voor shrimps, **fishing rod** voor trout en salmon, **lobster pot** voor lobsters.
- Nieuwe spelers beginnen met een bronze axe, bronze pickaxe en small net. Bestaande spelers krijgen hun oude gereedschap automatisch als items (in de bank als de rugzak vol is).

## 3D-weergave (standaard)

Het spel opent nu standaard in **3D**. Met de knop **2D view** rechtsboven schakel je naar de klassieke 2D-weergave (of open `?2d=1`); met **3D view** (of `?3d=1`) ga je terug. Je keuze wordt onthouden op dat toestel. Werkt 3D niet op een toestel, dan valt het spel automatisch terug op 2D.

- Camera: slepen om te draaien, scrollen of knijpen (pinch) om te zoomen, pijltjestoetsen werken ook. De camerastand wordt onthouden.
- Klikken/tikken en rechtsklikken (lang drukken) werken zoals in 2D.
- Heuvels, water, huizen met daken (verdwijnen als je binnen bent), schaduwen, mist, en een fakkel in de grot.

## Update: ranks, vrienden, GE 2.0, capes, cannon en arena

**Commando's** — typ `::commands` voor een venster met alle commando's die jouw rank mag gebruiken.

| Rank | Commando's |
|---|---|
| Normal (geen teken) | `::commands`, `::drop <monster>` (droptabel), `::players` |
| Donator (rood $) | zelfde als normal (extra's volgen later) |
| Moderator (zilveren kroon) | `::announce <tekst>`, `::mute <naam> <minuten>`, `::unmute <naam>`, `::kick <naam>`, `::goto <naam>` |
| Owner (gouden kroon) | alle moderator-commando's én alle owner-commando's, plus `::rank <naam> <normal\|donator\|moderator>` |

**Gebruikersnamen** mogen nu spaties bevatten (bv. `The owner`). `The owner` en `theowner` zijn twee verschillende accounts.

**Vrienden en privéberichten** — Online-tab: voeg vrienden toe op naam, zie wie online is en stuur een bericht.

**Grand Exchange 2.0**
- Zoek naar *elk* item in het spel en plaats een **kooporder** met je eigen prijs. Zodra iemand verkoopt voor jouw prijs of minder, krijg je het meteen. Bij meerdere kopers krijgt maar één speler het item.
- Verkopen gaat eerst naar de hoogste kooporder.
- Afgehandelde aanbiedingen verdwijnen vanzelf zodra je je munten/items ophaalt.
- Nieuw tabblad **History**, en een **Bank**-knop (ook via rechtsklik op een GE Clerk).

**Bank-notes** — kies in de bank *Withdraw as: Note* om items als stapel (note) op te nemen. Notes leg je terug met *Deposit all*, en je kunt ze op de GE verkopen.

**Uitrusting**
- Nieuwe vakken: **cape**, **gloves** en **ring** (ringen volgen later).
- Bijlen en houwelen kun je ook in het wapenvak dragen (en dan gewoon hakken/mijnen).
- **Magic-gear**: wizard-set en staffs (Wizard Wendell), mystic-set (Archmage Elara in Highkeep), staff of air/fire geven oneindig air/fire runes, ancient staff (drop). Magic bonus verhoogt raak- en schadekans van spreuken.
- **Ranged-gear**: leather (Lumberjack Liam), green/blue d'hide (Highkeep Armoury), red/black d'hide (slayer-drops). Ranged bonus verhoogt raak- en schadekans.

**Skillcapes** — **Cape Merchant Aldric** bij de Grand Exchange: een cape per skill bij level 99 (99.000 munten), de **Max cape** bij 99 in alles (2.277.000) en de **Quest point cape** bij alle quests. Capes zijn niet te ruilen, verkopen of droppen (wel te vernietigen en opnieuw te kopen).

**Quests** — tik op een quest voor een stappenlijst; afgewerkte stappen zijn doorstreept.

**Wereldkaart** — slepen met de muis, zoomen met het scrollwiel of − / +.

**Dwarf multicannon** (zelf smeden)
- Op het aambeeld: cannon base (4 adamant bars, Smithing 60), stand (4 adamant, 65), barrels (4 rune, 75), furnace (4 rune, 80).
- Cannonballs: in de oven met een **ammo mould** (Smith Garrick / Foreman Duncan) en iron bars, Smithing 35, 4 per bar.
- Tik de cannon base in je rugzak om hem op te zetten, tik de cannon om te laden (max 30) en te vuren. Hij schiet om de 2,4 seconden zelf op monsters binnen 6 vakjes; die komen dan allemaal op jou af (multi-combat). Rechtsklik → *Pick up* om hem op te ruimen.

**Ironhold en de Duel Arena** — nieuwe stad ten westen (teleport: *Ironhold Teleport*, Magic 22, of `::tp ironhold`). Rechtsklik een speler in Ironhold → **Challenge**. Kies samen de inzet (munten en items), accepteer twee keer en vecht in de arena. De winnaar krijgt alles. Wie tijdens het gevecht uitlogt, verliest.

## Ranged

- **Bogen** (vuren pijlen): shortbow, oak, willow, yew en magic shortbow. Hoe beter de boog, hoe betere pijlen hij aankan (shortbow tot iron, magic shortbow tot dragon).
- **Kruisbogen** (vuren bolts): bronze t/m dragon. Een kruisboog vuurt bolts tot zijn eigen metaal. Trager dan een boog, maar harder.
- Munitie zet je in het **Ammo-vak** (Gear-tab, rechts van het hoofd): tik op een stapel pijlen of bolts in je rugzak. Je schiet tot 7 vakjes ver; 1 op 5 schoten raak je je munitie niet kwijt.
- Ranged-level nodig om te dragen: zie de winkel of het item. Beste drop: **Dark bow** van abyssal demons.

## Fletching

1. **Flax** plukken in het vlasveld ten zuiden van Oakvale, en spinnen aan het **spinnewiel** ernaast → bow strings.
2. **Feathers** van kippen (ten westen van Oakvale) of uit de General Store.
3. Met een **knife** (General Store / Lumberjack Liam) op logs: arrow shafts, ongespannen bogen of een crossbow stock.
4. Op het **aambeeld**: arrowtips (15 per bar), unfinished bolts (10 per bar) en crossbow limbs.
5. Samenvoegen (tik op het mes of op het materiaal): shafts + feathers → headless arrows → + arrowtips → arrows. Unfinished bolts + feathers → bolts. Ongespannen boog + bow string → boog. Stock + limbs → ongespannen kruisboog → + bow string → kruisboog.
- Nieuw: **magic trees** bij Highkeep (Woodcutting 75) voor magic logs.

## Thieving

Tik op (of rechtsklik → Pickpocket) een persoon. Hoe hoger je level, hoe meer munten je steelt. Mislukt het, dan krijg je wat schade en ben je 4 seconden verdoofd.

| Doelwit | Level | Waar |
|---|---|---|
| Man / Woman | 1 | Oakvale, Sandport |
| Farmer | 10 | bij het vlasveld (soms flax) |
| Warrior | 25 | Falconridge |
| Guard | 40 | Highkeep |
| Knight of Highkeep | 55 | in het kasteel van Highkeep |
| Desert merchant | 65 | Dunestead (soms edelstenen) |
| Hero | 80 | bij de Grand Exchange (soms law runes, edelstenen) |

## Slayer

- **Slayer Master Varga** staat in de hal van de **Slayer Tower** in **Mortmire**, een moerasstad ten zuiden van het vlasveld (weg vanaf de hoofdweg naar het oosten; teleport: *Mortmire Teleport*, Magic 35, of `::tp mortmire`). Zij geeft taken: X monsters van één soort, passend bij je combat- en slayer-level.
- Per kill op je taak krijg je Slayer-xp (gelijk aan de hitpoints van het monster). Een afgewerkte taak geeft **Slayer points**, meer naarmate het monster sterker is en de taak groter.
- **Slayer-monsters** wonen allemaal in de Slayer Tower (Slayer-level nodig om aan te vallen): zuidelijke kamer Cave bug (7) en Banshee (15), daarboven Basilisk (40), bovenaan Gargoyle (55, west) en Abyssal demon (70, oost).
- **Enchanted gem** (1 munt bij Mortmire Supplies): tik erop om je taak, je voortgang en je punten te zien, en waar je taakmonsters leven. Met *Show on world map* zie je de plek met een rode cirkel op de kaart.
- In Mortmire: een bank, **Mortmire Supplies** (Witch Morwen: enchanted gem, eten, pijlen, bolts, cannonballs, slayer ring voor munten) en een kampvuur. Abyssal demons laten soms een **Abyssal whip** of **Dark bow** vallen, gargoyles een **Granite maul**.
- **Beloningen**: Slayer helmet (150 punten: +15% raak- en schadekans tegen je taakmonster), Slayer ring (60 punten: 8 teleports naar Varga of je taak), taak overslaan (30), monster blokkeren (100, max. 3).

## Runecrafting

Mijn **rune essence** bij de essence-rotsen ten oosten van de mijn van Oakvale (houweel nodig) en breng ze naar een altaar:

| Altaar | Level | Waar | Extra runen per essence |
|---|---|---|---|
| Air | 1 | bos ten noorden van Oakvale | +1 per 11 levels |
| Mind | 2 | ten zuiden van het meer | +1 per 14 levels |
| Fire | 14 | oostelijke woestijn | +1 per 35 levels |
| Nature | 44 | rand van het moeras | +1 per 91 levels |
| Law | 54 | noordoosten, voorbij Highkeep | – |

## Vaardigheden

Combat, Hitpoints, Magic, Prayer, Woodcutting, Firemaking, Mining, Fishing, Cooking.

- **Magic:** koop runen bij Wizard Wendell (monsters laten ze ook vallen). Tik op een aanvalsspreuk om hem automatisch te gebruiken in gevechten (bereik 5 tegels). Teleports en Low Alchemy werken meteen.
- **Firemaking:** maak een tinderbox van 1 copper ore + 1 logs (rechtsklik op het erts), tik dan op hout in je rugzak. Op het vuur kun je koken.
- **Prayer:** tik op botten om ze te begraven, of offer ze bij het altaar in de Chapel voor dubbele xp.

## Rugzak, munten en runen

- De rugzak heeft 28 vakken (4 × 7), zoals in RuneScape.
- Munten en runen zijn stapelbare items: ze nemen één vak in, hoeveel je er ook hebt. Rechtsklik voor *Drop 1 / 10 / X / all*.
- Nieuwe items: Cake (General Store), Raw salmon en Salmon (zalmplekken in de rivier, Fishing 30), Gold bar (oven, Smithing 40) en edelstenen (Sapphire, Emerald, Ruby, Diamond) die je soms vindt bij het mijnen of als drop.

## Op de achtergrond

Als je naar een ander tabblad gaat, loopt het spel door: hakken, mijnen, vissen, smelten en vechten gaan verder.
Sluit je het tabblad of de browser, dan stopt het. Op iPhone en iPad pauzeert Safari pagina's op de achtergrond altijd.

## Items op de grond

Rechtsklik op een item in je rugzak > *Drop* (of zet de Drop-knop aan).
Een gevallen item is 2 minuten alleen voor jou zichtbaar, daarna 2 minuten voor iedereen, en dan verdwijnt het.
Alles wat een monster laat vallen (ook munten en runen) komt op de grond. Jij ziet het meteen, anderen pas na 2 minuten.

## Andere spelers

Klik met de rechtermuisknop op een speler, of druk er lang op op een telefoon:

- **Volg** – je loopt achter de speler aan tot je ergens anders klikt.
- **Handel met** – stuurt een handelsverzoek. De andere speler tikt op *Handelen* of klikt zelf ook op *Handel met*.
- **Loop hierheen** – je loopt naar die plek.

Bij een handel bieden beide spelers items en munten aan en accepteren ze allebei.
Daarna volgt een bevestigingsscherm met de namen van alle items. Pas als beide spelers daar ook accepteren, wordt er geruild.
Past een aanbod niet meer in je rugzak, dan kun je niet accepteren. Wordt een aanbod aangepast, dan moeten beide spelers opnieuw accepteren.

## Eigenaar en commando's

Wie in de databank onder `admins/<uid>` de waarde `true` heeft, is eigenaar.
Dat kan alleen via de Firebase-console (Realtime Database > Data), niet vanuit het spel.
De eigenaar typt commando's in de chat:

| Commando | Wat het doet |
|---|---|
| `::help` | Toont alle commando's |
| `::level <skill\|all> <1-99>` | Zet een level |
| `::xp <skill> <amount>` | Geeft xp |
| `::item <name\|all> [amount]` | Geeft items (wat niet past, gaat naar de bank) |
| `::coins <amount>` | Geeft munten |
| `::rank <naam> <rank>` | Geef iemand een rank (owner) |
| `::gear` | Geeft een dragon axe, dragon pickaxe, hengel, visnet en lobster pot |
| `::heal` | Volledig genezen |
| `::tp <place>` of `::tp <x> <y>` | Teleporteren (oakvale, town, forest, mine, lake, rats, kobolds, orcs, shop, bank, chapel, cave, trolls, dragon, smithy, island, ge, highkeep, falconridge, sandport, willowmere, dunestead, desert, swamp, pines) |
| `::empty` | Maakt je rugzak leeg |
| `::items` | Venster met alle items, zoekbalk en *Take X* |
| `::runes <amount>` | Geeft van elke rune dat aantal |
| `::armour <metal>` | Geeft een volledige set (bronze t/m dragon) |
| `::skiptut` | Slaat Tutorial Island over |
| `::announce <text>` | Mededeling voor alle spelers |

Skills: wc, mining, fishing, cooking, combat, hp. De oude Nederlandse namen werken ook nog.

Het spel zelf is in het Engels.

## Bekende beperkingen

- **Geen wachtwoord-reset:** er is geen e-mail. Je kunt een account wel verwijderen in Firebase > Authentication > Users, waarna de speler opnieuw kan registreren.
- **Monsters zijn niet gedeeld:** iedereen vecht tegen zijn eigen exemplaar.
- **Valsspelen is mogelijk:** de browser houdt de levels bij.
- **Limieten van het gratis Spark-abonnement:** maximaal 100 spelers tegelijk verbonden, 1 GB opslag en 10 GB dataverkeer per maand. Voor een groep vrienden is dat ruim genoeg.

## Slayer Tower – verdiepingen
- De Slayer Tower in Mortmire heeft nu 3 verdiepingen, verbonden met ladders (rechterklik: Climb-up / Climb-down).
- Nieuwe slayer-monsters: Bloodveld (50), Spectre (60), Kurask (70), Nechryael (80) en Dark beast (90). Gargoyles en Abyssal demons zitten nu boven.
- De Enchanted gem vertelt op welke verdieping je taakmonsters zitten.

## Construction
- Koop een **saw** in de General Store en laat bij **Sawmill Operator Holt** (naast het huisportaal in Oakvale) planken zagen van je logs.
- Koop bij het **House portal** een huis voor 5000 coins. Ieder huis is een eigen, afgesloten plek.
- Bouw kamers (Garden, Parlour, Kitchen, Workshop, Bedroom, Menagerie, Chapel, Portal room) en meubels met hammer + saw + planken.
- Anderen kunnen alleen binnen op **uitnodiging**: Manage house → Invite. Ze krijgen een PM en kiezen bij het portaal *Visit*. Met *Lock house* trek je alle uitnodigingen in.
- Meubels doen iets: stove = koken, bed = genezen, chest = bank, altar = extra prayer-xp, portals = teleport.

## Petting
- Huisdieren koop je bij **Pet Keeper Mira** naast het huisportaal in Oakvale: chicken (Petting 1, 500), cat (5, 2.500), rat (10, 5.000), wolf (30, 25.000), scorpion (45, 75.000), basilisk (60, 200.000), dragon (99, 1.000.000). Je kunt elk huisdier maar één keer hebben.
- Laat je een huisdier vallen (klik of *Drop*), dan verdwijnt het uit je inventory en loopt het achter je aan. Rechterklik op het dier: *Feed*, *Pick up* of *Examine*.
- Voer het zijn eigen voer: elke maaltijd geeft een kans van **1 op 50** dat het tam wordt (soms na 2 keer, soms na 75+). Bij het temmen krijg je een eenmalige bonus Petting-xp volgens de moeilijkheid: kip 300, kat 500, rat 700, wolf 1.800, schorpioen 2.800, basilisk 4.400, draak 10.000.
- De **drakenpet** (Petting 99) spuwt vuur op elk monster dat je raakt: meestal 1–2 schade, soms 3–4, heel af en toe 5 (max).
- Alleen een tam huisdier kan trucjes leren.
- Leer trucjes in de **Menagerie** van je huis via het pet house: sit, paw, roll, fetch, play dead, hoop, dance en flip.

## Droprates
Waardevolle loot is bewust zeldzaam, zodat je ervoor moet grinden:
- items van 300–1000 coins: max 1/32
- 1000–5000: 1/96
- 5000–20.000: 1/200
- 20.000–100.000: 1/400
- vanaf 100.000 (Abyssal whip, Dark bow, Ancient staff): 1/600
- runite, dragon ore en rune bars: 1/24

## Carpentry
- Bouw een **workbench** in de Workshop van je huis (Wooden: Construction 15, Oak: 35 en 10% sneller).
- Klik op de werkbank of kies *Saw* op logs in je inventory en zaag 1 / 5 / X / All. Je hebt een saw nodig.
- Logs → plank (Carpentry 1), oak (15), yew (50), magic (75). Hoe hoger je level boven het vereiste level, hoe sneller je zaagt (tot 4× sneller).

## Owner
- `::maxhouse` bouwt je huis volledig uit met alle kamers en de beste meubels.
- `::mighty` geeft **The Mighty Sword**: alleen de owner kan dat zwaard dragen, en elk monster dat hij ermee raakt is in één klap dood.

## Tidal Caves – Water cape
- De ingang (een draaikolk) ligt in Mortmire, met **Tide Keeper Nerissa** ernaast.
- Je vecht alleen, in je eigen arena: 16 waves van tide crabs, sea eels, stinging jellies, naga warriors en sea serpents.
- Wave 16 is de **Leviathan** (lvl 350). Hij valt van ver aan met waterstralen. Onder de helft van zijn hp komen 3 Tidekin die hem genezen, dus dood die eerst.
- Als je wint, krijg je de **Water cape** (+12 def, +4 atk/magic/ranged) en 10.000 coins. Daarna geeft elke nieuwe overwinning 25.000 coins.
- Sterf je, dan verlies je niets, maar je begint opnieuw bij wave 1. Vertrekken via de uitgang stopt de run.

## Brewing
- Pluk wilde kruiden: Marshleaf (1) in Mortmire en Oakvale, Bogroot (15) in het moeras, Tidegrass (30) bij Sandport.
- Klik op een kruid of kies *Brew*. Je hebt ook een vial of water nodig (General store / Mortmire Supplies). Brouwen kan 1 / 5 / X / All tegelijk.
- Potions: Attack (1), Defence (15), Healing (30), en de zeldzame Super attack (45), Tide potion (65, halve schade van zeewezens in de Tidal Caves) en Dragon brew (85).
- De zeldzame kruiden (Sunpetal, Moonbloom, Dragonvine) groeien alleen in het **herb patch** in je tuin (Construction 20). Plant er een zeldzaam zaadje: na 2 uur (120 minuten) oogst je, ook als je offline bent. Zaadjes vind je met Diving en Archaeology. Zeldzame potions hebben ook honing nodig.

## Diving
- Er zijn 4 duikplekken (bubbels in het water): Shallow reef (1) bij Sandport, Kelp forest (25) bij Willowmere, Coral reef (50) bij het eiland en Abyssal trench (75) bij Dunestead.
- Bovenaan zie je je zuurstofmeter. Hoe langer je onder water blijft, hoe beter de vondsten. Klik op **Surface** voordat je zuurstof op is, anders verlies je je hele duiktas en alle xp van die duik.
- Vondsten: schelpen, parels, koraal, coins, zeldzame zaadjes, sunken chests en black pearls.

## Archaeology
- Koop een trowel in de General Store. Er zijn 5 opgravingsplekken: Old farm (1), Highkeep ruins (20), Desert tomb (40), Sunken bog shrine (60) en Ancient cave forge (80, in de grot).
- Je vindt fragmenten (1/3, 2/3, 3/3), oude munten, edelstenen en zeldzame zaadjes.
- Breng de 3 fragmenten naar **Curator Edda** bij de kapel in Oakvale. Zij restaureert het artefact voor het museum: veel xp en coins. Staan alle 5 artefacten in het museum, dan krijg je 25.000 coins extra.

## Beekeeping
- Oogst wilde bijenkorven (1, 30, 60). Pas op, bijen steken; op een hoger level gebeurt dat minder.
- Bouw een **beehive** in je tuin (Construction 10, Oak: 40). Je bijen maken honingraten terwijl je weg bent: max 10 (Oak: 20). Op een hoger level gaat het sneller.
- Met *Extract* knijp je een honingraat uit tot honing (eten, en nodig voor zeldzame potions) en beeswax.

## Skillgids
- Klik in het Skills-tabblad op een skill: je ziet een lijst van wat je op welk level kunt doen. Wat je nog niet kunt, is grijs.

## Crafting
- Koop een **ring mould** in de General Store. Aan een **furnace** maak je via "Make jewellery" ringen van gold bars met een sapphire, emerald, ruby of diamond, of met een pearl, coral of black pearl.
- Van beeswax maak je **kaarsen**. Die heb je nodig om te graven in de donkere Ancient cave forge. Van 3 seashells maak je een **shell bracelet**.
- **Enchant** (Magic + 1 law + 1 nature rune):
  - sapphire → Ring of magic
  - emerald → Ring of might
  - ruby → Ring of fury
  - diamond → Ring of wealth (zeldzame drops 15% vaker)
  - black pearl → Ring of the tides (halve schade in de Tidal Caves)

## Collection log, emotes, hiscores
- In het **Quests**-tabblad staan knoppen voor de collection log (alle zeldzame vondsten), de hiscores en de emotes.
- **Emotes**: gebruik de 😀-knop naast Say. Iedereen in de buurt ziet je emote. 3 emotes moet je vrijspelen: Flex (total level 500), Splash (Water cape) en Crown (volledig museum).
- **Hiscores per skill**: kies een skill en zie de top 25 en je eigen rang.

## Clue scrolls
- Monsters vanaf level 5 droppen soms een clue scroll: **easy** (1/55) of, vanaf monsterlevel 40, **hard** (1/70). Je kunt er maar één tegelijk hebben.
- Lees de scroll voor de volgende stap. Er zijn 4 soorten stappen:
  - graven met een trowel bij een plek uit een raadsel
  - praten met een NPC
  - een emote doen op een plek
  - (hard) een monster verslaan
- De beloningskist bevat coins en runes, cosmetische hoeden (bandana, beret, boater, masker, Robin hood hat, kapiteinshoed, top hat) en capes. Bij een hard clue is er 1/250 kans op een **partyhat**; de hele server krijgt dan een melding. Soms krijg je een nieuwe emote (Jig, Fireworks).
- Hoeden zie je echt op je hoofd, in 2D en 3D, en andere spelers zien ze ook.

## Achievement diaries
- In het Quests-tabblad, onder 📜 Diaries: 5 steden (Oakvale, Highkeep, Sandport, Mortmire en Dunestead), elk met een easy-, medium- en hard-tier.
- Elke afgewerkte tier geeft coins en een xp-lamp: 2.000, 10.000 of 40.000 xp in een skill naar keuze.
- Heb je alle hard-tiers af, dan krijg je de **Achievement diary cape**.
- Tellers zoals "Kill 10 wolves" beginnen vanaf deze update te tellen.

## Clans
- In het Quests-tabblad, onder 🛡 Clan: richt een clan op voor 50.000 coins, met een naam en een tag van 2–4 letters. De tag staat boven je naam, bijvoorbeeld [OAK].
- Rangen: **owner** (alles), **admin** (uitnodigen, members kicken, uit de bank halen) en **member**.
- **Clanchat**: begin je chatbericht met `/`, bijvoorbeeld `/hallo allemaal`.
- **Clanbank**: iedereen kan items en coins storten, alleen admins en de owner kunnen eruit halen. De beveiliging zit in de Firebase-regels.
- Owner: "Disband" (twee keer klikken) verwijdert de clan, de bank en de chat.

## Verhaalquests (📖 in het Quests-tabblad)
1. **The Honey Thief** (Baker Bram, Oakvale): cave goblins stalen zijn honingpot. Versla ze tot je de pot vindt, die blijkt gebarsten. Breng 2 honing en 2 beeswax. Beloning: honey cake, Beekeeping- en Cooking-xp.
2. **The Drowned Bell** (Harbourmaster Nell, Sandport; Diving 10): duik op het rif naar de klepel. Smith Garrick repareert hem met 2 iron bars, daarna breng je hem terug.
3. **Bog Fever** (Granny Willow; Brewing 15): Witch Morwen kent de remedie en vraagt bogroot, een vial en een spinnenoog. Zij brouwt de cure, jij brengt die naar Granny.
4. **The Lost Expedition** (Curator Edda; Archaeology 20): doorzoek het verlaten kamp bij de woestijntombe. Schorpioenen hebben de kaart van Pip gestolen. Graaf met je trowel op de X bij Dunestead, geef Pip brood en breng het dagboek terug. Beloning: **Golden trowel**.
5. **A Ring for a Lady** (Captain Roderick; Crafting 34): maak een ruby ring, breng een liefdesbrief naar Lady Elena in Highkeep en breng haar antwoord terug.
- Samen 12 extra quest points. De Quest cape vraagt nu ook deze quests.

## Wereldbazen
- Elke 2 uur verschijnt er een wereldbaas, beurtelings **Bog Hydra** (Mortmire), **Sand Colossus** (woestijn bij Dunestead) en **Storm Wyrm** (pine forest bij Highkeep). Iedereen krijgt een melding, en na 30 minuten verdwijnt de baas weer.
- De levens van de baas worden gedeeld: alle spelers vechten tegen dezelfde baas.
- Na de kill krijgt iedereen met minstens 30 schade loot, en hoe meer schade, hoe meer coins. Wie 25% of meer deed, krijgt een extra roll, en de MVP ook.
- Unieke drops (1/40 per roll): Hydra fang, Colossus shield, Storm bow.
- `::boss` toont waar en wanneer de volgende baas komt.

## Run / walk
- Klik op 🚶/🏃 naast je levens, of druk op **R**. Wandelen gaat 3 tegels per seconde, rennen precies dubbel zo snel (6 per seconde), maar kost run energy (0,9% per tegel).
- Energy herstelt vanzelf, sneller als je stilstaat. Energy potion (Brewing 20, marshleaf + honeycomb, ook in de General Store) geeft +40%. Stamina potion (Brewing 52, bogroot + honey) vult tot 100% en halveert 3 minuten lang het verbruik.

## Owner en rangen
- `::quests` voltooit alle quests, `::diaries` alle diaries, `::spawnboss` laat meteen een wereldbaas verschijnen.
- Nieuwe rang **streamer** met icoon 🎥 (paars), zonder extra rechten: `::rank <naam> streamer`.

## Earth cape, Wind cape en Elemental cape
- **Stone Hollow** (bij de mijn, Stonewarden Brom): 16 waves van rock golems, giant moles, scarab swarms, earth warriors en stone giants, met als eindbaas de **Earth Titan**. Je hebt de Water cape nodig om binnen te mogen.
- **Sky Spire** (bij Highkeep, Windcaller Aeris): storm gulls, harpies, wind spirits, griffins en thunderbirds, met als eindbaas de **Tempest**. Je hebt de Earth cape nodig.
- Elke eindbaas valt van ver aan en krijgt onder de helft van zijn levens genezers.
- Draag je de Water, Earth en Wind cape in je inventory, dan kies je *Combine* om ze samen te voegen tot de **Elemental cape** (def +18, atk/magic/ranged +7).

## Huisdier-iconen
- Elk huisdier heeft een eigen getekend icoon in de inventory en in de dierenwinkel.

## Raid: The Sunken Citadel (1–5 spelers)
- De ingang ligt bij Falconridge (Raid Master Thorne). Maak een party of word lid van een open party. De leider start de raid, en dan ga je met de hele party samen naar binnen.
- **Kamer 1, de pilarenzaal:** steek 4 pilaren aan in de volgorde uit het raadsel. Kies je fout, dan verschijnen er bewakers en begin je opnieuw.
- **Kamer 2:** de **Citadel Warden**.
- **Kamer 3:** de **Drowned King**. Op 66% en 33% van zijn levens roept hij bewakers op.
- De bazen worden sterker per speler in de party. De levens van de monsters worden gedeeld, dus alle spelers vechten tegen dezelfde monsters.
- Sterven in de raid is veilig: je komt terug aan de ingang van de Citadel.
- Beloning per speler: 20.000–60.000 coins, kans op zeldzame items en een hard clue. Met 1/15 krijg je een unieke drop: **Drowned King's crown**, **Citadel blade** of **Drowned robe**.

## ::items
- De owner-lijst toont nu altijd alle items, ook nieuw toegevoegde (zoeken kan nog steeds). Elk verhandelbaar item heeft automatisch een noted-versie.

## Castle Wars
- In Ironhold staat het kasteelportaal, met **Lanthus** ernaast. Kies *Join a team*: je komt automatisch in het kleinste team, rood of blauw.
- Het spel start zodra beide teams een speler hebben, en duurt 10 minuten.
- Pak de vijandelijke vlag en breng die naar je eigen vlaggenstok. Dat telt alleen als je eigen vlag thuis staat.
- Vijandelijke spelers val je aan met rechterklik → *Attack*. Wie sterft, laat de vlag vallen. Een gevallen vlag van je eigen team breng je terug door erop te klikken. Sterven in Castle Wars is veilig.
- Boven je hoofd staat 🔴 of 🔵, en 🚩 als je de vlag draagt. Bovenaan zie je de score en de resterende tijd.
- Winnaars krijgen 2 tickets, verliezers en gelijkspel 1. Die wissel je bij Lanthus in voor de Castle hood (10), de Castle cape (20) en de Decorative helm (35).

## Overig
- `::heal` vult nu ook je run energy aan.
- De 3D-camera draait ongeveer half zo snel (muis, pijltjes en zoomen).

## Auto retaliate
- Met de knop **⚔ Auto** bovenaan zet je auto retaliate aan of uit. Staat hij aan (geel) en val je een monster aan terwijl je niets doet, dan vecht je automatisch terug. Uit: je doet niets terug.

## Special attacks
- Draag je een wapen met een special, dan zie je de knop **⚡**. Klik erop: je volgende aanval is de special. Je special energy vult zich vanzelf terug aan (1% per 3 seconden).
- Dark bow – *Descent of Darkness* (55%): 2 donkere pijlen, 30% harder, minstens 8 per pijl.
- Storm bow – *Lightning Volley* (65%): 3 pijlen tegelijk.
- Abyssal whip – *Energy Drain* (50%): een zekere treffer, +10% run energy.
- Granite maul – *Quick Smash* (50%): 2 klappen tegelijk.
- Hydra fang – *Venom Bite* (50%): vergiftigt voor 5 × 4 schade.
- Citadel blade – *Tidal Slash* (60%): raakt alle monsters naast je.
- Ancient staff – *Ice Barrage* (50%): bevriest het doel 5 seconden.
- Leaf-bladed sword – *Leaf Storm* (40%): 50% harder tegen slayer-monsters.
- The Mighty Sword – *Mighty Roar* (25%): volledige genezing (alleen de owner).
- **Rubber chicken** (nieuw, easy clue) – *SQUAWK!* (25%): geen schade, maar het doel staat 4 seconden verdoofd.
- **Frying pan** (nieuw, hard clue) – *BONK!* (50%): een gegarandeerde max hit × 1,5.
- **Grotere Castle Wars-kaart:** elk kasteel heeft een slotgracht met één brug naar de poort. De vlag staat in een binnenburcht met een deur aan de achterkant. In het midden stroomt een rivier met maar 2 bruggen (helemaal boven en onder), plus rotsen. Van je spawn naar de vijandelijke vlag is ongeveer 150 tegels.
- **Voorraadtafel** in elk kasteel: *Castle ration* (heelt 25) en *Castle bandage* (heelt 10, +30% run energy). Dit eten bestaat alleen in Castle Wars en verdwijnt uit je inventory en bank zodra je vertrekt, het spel eindigt of je opnieuw inlogt.
