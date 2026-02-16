# Red Flag Monitor — Prompt Documentatie

Een AI-prompt voor systematische bedrijfsrisicoanalyse. Ontworpen voor journalisten, analisten en investeerders die snel en gestructureerd rode vlaggen willen identificeren bij bedrijven — van Nederlandse scale-ups tot beursgenoteerde multinationals.

---

## Wat is dit?

De Red Flag Monitor is een gestructureerde prompt die je aan een AI-model (zoals Claude) geeft om een integraal risicoprofiel van een bedrijf te bouwen. De prompt dwingt het model om:

- Data te verzamelen uit meerdere bronnen (financieel, gebruikerssentiment, intern, strategisch)
- Bevindingen te toetsen aan **sectorspecifieke drempelwaarden** in plaats van generieke benchmarks
- Elk risico te scoren via een consistente formule (de Composite Risk Score)
- De output te structureren als een leesbaar dashboard met een overall risicooordeel

Het resultaat is een gestandaardiseerde analyse die je kunt vergelijken over meerdere bedrijven en in de tijd kunt herhalen.

---

## Voor wie is dit bedoeld?

- **Journalisten** die bedrijven onderzoeken voor publicatie en een systematisch startpunt willen
- **Analisten en investeerders** die bedrijven screenen op vroege waarschuwingssignalen
- **Ondernemers en adviseurs** die concurrenten of partners doorlichten
- **Iedereen** die snel een gestructureerd beeld wil van de gezondheid van een organisatie

---

## Hoe werkt de prompt?

De prompt bestaat uit twee lagen:

```
┌─────────────────────────────────────────┐
│  SECTOR CONFIG BLOCK  ← pas dit aan     │
│  (Stap 0)                               │
├─────────────────────────────────────────┤
│  UNIVERSELE KERN      ← nooit aanpassen │
│  (Stap 1 t/m 5)                         │
└─────────────────────────────────────────┘
```

**De universele kern** bevat de checklist met flags, de scoringsformule en het outputformat. Die werkt voor elk bedrijf in elke sector en hoeft nooit aangepast te worden.

**De Sector Configuration Block** (Stap 0) is de inwisselbare schil. Die bevat de sectorspecifieke drempelwaarden, databronnen en wegingen. De huidige standaardinvulling is geconfigureerd voor de **digitale economie** (e-commerce, SaaS, fintech, marketplaces — primair EU/NL). Voor andere sectoren vervang je dit blok volledig.

---

## Hoe gebruik je de prompt?

### Stap 1 — Kopieer de volledige prompt

Kopieer de inhoud van `red-flag-monitor-v2.4.md` en plak die in een nieuw gesprek met een AI-model dat webzoekaccess heeft (zoals Claude met zoekfunctie aan).

### Stap 2 — Vul de bedrijfsnaam in

De prompt begint met:

```
Opdracht: Voer een integrale Red Flag scan uit voor het bedrijf: [VUL NAAM IN]
```

Vervang `[VUL NAAM IN]` door de naam van het bedrijf dat je wilt analyseren. Voeg eventueel de beurs- of tickernaam toe voor beursgenoteerde bedrijven (bijv. `Rio Tinto plc (RIO.L / RIO.AX)`).

### Stap 3 — Controleer de sectorconfiguratie

Kijk of Stap 0 klopt voor het bedrijf dat je analyseert.

- **Digitale economie** (e-commerce, SaaS, fintech, marketplace, D2C)? → Gebruik de prompt as-is.
- **Andere sector**? → Vervang het Sector Configuration Block. Zie het volgende onderdeel.

### Stap 4 — Voer de prompt uit

Plak de complete prompt in het model en laat het zijn werk doen. Met een AI-model dat internettoegang heeft, verzamelt het zelf actuele data. Zonder internettoegang werkt de prompt op basis van trainingsdata — vermeld dan expliciet welk jaar de analyse betreft.

---

## De Sector Configuration Block vervangen

Wil je de prompt gebruiken voor een sector buiten de digitale economie — denk aan luchtvaart, mijnbouw, biotech, verzekeringen of industriële engineering — vervang dan het blok tussen de twee kaders:

```
╔══════════════════════════════════════════════════════════════╗
║  BEGIN SECTOR CONFIG — AANPASSEN VOOR JOUW CONTEXT          ║
╚══════════════════════════════════════════════════════════════╝
```
en
```
╔══════════════════════════════════════════════════════════════╗
║  END SECTOR CONFIG                                          ║
╚══════════════════════════════════════════════════════════════╝
```

**Definieer in het nieuwe blok altijd deze vijf elementen:**

| Element | Wat je invult |
|---|---|
| 1. Financiële benchmarks | Gezonde marges, schuldratio's en groeipercentages voor deze sector |
| 2. Relevante databronnen | Beschikbare en betrouwbare bronnen (10-K, sectordatabases, regulatory filings) |
| 3. Sentimentbronnen | Waar klagen klanten publiekelijk — of doen ze dat niet? |
| 4. Categoriegewichten | Welke van de drie categorieën (Financieel / Sentiment / Strategisch) weegt het zwaarst? |
| 5. Geografische context | Boekhoudstandaard (IFRS/GAAP/lokaal), regulatoir regime, regionale normen |

**Voorbeeld:** Voor Rio Tinto (mijnbouw/resources, genoteerd in Londen en Sydney) vervang je de digitale marktplacedrempels door mining-benchmarks (EBITDA-marge 35–50%, Net Debt/EBITDA <1.5x, commodity price exposure als leading indicator) en verschuif je het categoriegewicht volledig naar Financieel en Strategisch. UX/Sentiment is in deze sector niet van toepassing — klantconcentratie bij staalproducenten en autofabrikanten is de relevante equivalent.

---

## De scoringsformule

Elke gevonden flag krijgt een Composite Risk Score (CRS):

```
CRS = (Severity × 2) + |Trend| + (Structural × 2) − Management Action + Context
```

| Variabele | Waarden |
|---|---|
| Severity | Critical=10 · High=7 · Medium=4 · Low=2 |
| Trend | Worsening=2 · Slightly Worsening=1 · Stable=0 · Improving=−1 · Rapidly Improving=−2 |
| Structural | Moeilijk te fixen=2 · Cosmetisch/snel oplosbaar=0 |
| Management Action | Bewezen resultaat=−3 · Actie in uitvoering=−2 · Alleen erkenning=−1 · Geen/ontkenning=0 |
| Context | Alleen dit bedrijf=2 · Enkele peers=1 · Industry-wide=0 |

Flags in categorieën met gewicht **Zeer Hoog** (gedefinieerd in Stap 0) worden vóór amplificatie vermenigvuldigd met **×1.2**.

Bij correlerende flags gelden aanvullende multipliers:

| Combinatie | Multiplier |
|---|---|
| Product/Service Crisis + Financial Churn | ×1.5 |
| Talent Drain + Strategic Failure | ×1.5 |
| Accounting Red Flag + CFO Exit | ×1.8 |
| Triple Threat (Finance + User + Strategy) | ×2.0 |

---

## Outputformaat

De prompt genereert altijd een dashboard met zeven vaste onderdelen:

1. **Sector & Data Context** — Gebruikte sector, drempelwaarden, databeperkingen
2. **Executive Summary** — Risicooordeel 🔴🟠🟡🟢 + Overall Risk Score (0–20)
3. **Critical Red Flags** — Gedetailleerde lijst met bewijs, bronnen en CRS-score
4. **Product/Service Deep Dive** — Gezondheid van product of dienst en retentie-impact
5. **Internal Health** — Medewerkers, management, Glassdoor-trends
6. **Investment Thesis Check** — Welke pilaren zijn Intact / At Risk / Broken
7. **Actieplan** — Immediate (deze week) en Short-term (deze maand)

---

## Beperkingen

- De kwaliteit van de analyse is afhankelijk van de beschikbaarheid van publieke data. Voor niet-beursgenoteerde bedrijven zijn financiële flags vaak niet verifieerbaar — de prompt instrueert het model dit expliciet te melden.
- De drempelwaarden in Stap 0 zijn indicatief, geen absolute waarheid. Gebruik ze als startpunt, niet als vonnis.
- De prompt produceert geen beleggingsadvies. Het is een gestructureerd onderzoeksinstrument.
- Herhaal de analyse bij voorkeur periodiek (kwartaal of halfjaars) om trendontwikkeling te zien.

---

## Versiehistorie

| Versie | Wijziging |
|---|---|
| v2.1 | Originele volledige checklist met 60+ flags |
| v2.2 | Toevoeging UX/UI-verzwaring en Glassdoor/CFO-checks |
| v2.3 | Sectormatrix toegevoegd (digitale economie) |
| v2.4 | Modulair systeem: Sector Configuration Block als inwisselbare schil |

---

*Ontwikkeld voor gebruik met Claude (Anthropic). Werkt ook met andere grote taalmodellen die webzoekfunctionaliteit ondersteunen.*
