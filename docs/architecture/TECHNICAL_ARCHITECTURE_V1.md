# Mustika Rasa: Technical Architecture v1

**Versie:** 1.0
**Datum:** 2026-01-09
**Auteurs:** Manus, Senior Technical Architect + Solution Architecture team

## Inleiding

Dit document beschrijft de technische architectuur (v1) voor het Mustika Rasa-project. Het ontwerp is strikt gebaseerd op de bestaande governance, capabilities en documentatie. Het introduceert geen nieuwe autoriteits- of canon-mechanismen en respecteert de vastgestelde kaders, zoals beschreven in de projectvisie [1].

Het doel is een systeem dat de redactionele workflow ondersteunt met traceerbaarheid, reproduceerbaarheid en gecontroleerde autonomie, waarbij de menselijke poortwachter de enige autoriteit blijft voor canonieke beslissingen [2].

## 1. Systeemoverzicht

Het Mustika Rasa-systeem is ontworpen als een pijplijn van samenwerkende agents die redactionele voorstellen genereren. Deze voorstellen worden vervolgens onderworpen aan menselijke validatie (Human Gate) voordat ze een canonieke status krijgen. De architectuur is gebaseerd op een strikte scheiding tussen het genereren van voorstellen (non-canoniek) en het nemen van beslissingen (canoniek).

### Componenten

| Component | Beschrijving | Referenties |
| :--- | :--- | :--- |
| **Agents** | Gespecialiseerde AI-entiteiten die taken uitvoeren binnen een specifieke capability (bv. vertaling, leesbaarheid). Ze fungeren als sensoren en voorstel-producenten, zonder beslissingsbevoegdheid. | [3], [4] |
| **Orchestrator** | Coördineert de workflow, roept agents aan in de juiste volgorde en bewaakt de naleving van templates en governance-regels. | [2] |
| **CLI Runner** | De command-line interface (`mustikarasa_codex_cli.py`) die de workflow initieert en de agent-pijplijn uitvoert in een gecontroleerde omgeving. | [2] |
| **Sandbox** | Een geïsoleerde runtime-omgeving waarin elke agent-run wordt uitgevoerd. Dit garandeert dat runs geen onbedoelde neveneffecten hebben en dat alle artefacten traceerbaar zijn. | [5] |
| **Storage (Archief)** | Een gestructureerd bestandssysteem dat alle artefacten opslaat, inclusief logs, agent-outputs (JSON), review-notities en canonieke besluiten. De structuur is ontworpen voor traceerbaarheid. | [6] |
| **Human Gate** | Het formele, menselijke reviewproces. Dit is de enige route waarlangs een voorstel een canonieke status kan verkrijgen. | [7], [8] |
| **Validators & Gates** | Geautomatiseerde controles (scripts) die de output van agents valideren tegen vooraf gedefinieerde contracten (Output Contracts) voordat deze wordt geaccepteerd voor verdere verwerking. | [2], [9] |

### Data Flow

De data flow volgt een voorspelbaar en traceerbaar pad:

1.  **Input**: Een brondocument (excerpt) wordt geselecteerd voor verwerking.
2.  **Executie**: De `CLI Runner` start de `Orchestrator` met het brondocument in een nieuwe `Sandbox`-sessie.
3.  **Agent Pijplijn**: De `Orchestrator` roept een sequentiële pijplijn van `Agents` aan (bv. Translation -> Readability -> Fidelity).
4.  **Voorstel Generatie**: Elke agent produceert een output (voorstel) in een gestructureerd formaat (JSON). Deze outputs zijn strikt **non-canoniek**.
5.  **Output Contract Validatie**: De output van de pijplijn wordt gevalideerd door een `Output Contract Validator` script. Een `FAIL` blokkeert verdere verwerking.
6.  **Archivering**: Alle outputs, logs en metadata van de run worden opgeslagen in de `Storage (Archief)` met een unieke run-ID.
7.  **Signalering voor Review**: Als een agent een onzekerheid of risico signaleert, of als de output klaar is voor beoordeling, wordt dit gemarkeerd voor de `Human Gate`.
8.  **Menselijke Review**: Een menselijke reviewer beoordeelt de gearchiveerde voorstellen en de bijbehorende context.
9.  **Canoniek Besluit**: De reviewer creëert een `Canonical Decision Record`, een onveranderlijk document dat de beslissing, de rationale en de links naar de onderliggende artefacten bevat. Dit record wordt opgeslagen in het canonieke deel van de `Storage`.

Dit proces garandeert dat elke canonieke wijziging herleidbaar is tot een specifieke agent-run, een menselijke beslissing en een expliciete rationale, zoals vereist door het centrale principe: "zo was het — zo is het — en dit is waarom het veranderde" [1].

## 2. Scheiding Canoniek vs. Non-Canoniek

Een fundamenteel principe van de architectuur is de strikte scheiding tussen canonieke (gezaghebbende) en non-canonieke (werk-)data. Deze scheiding wordt zowel in de opslagstructuur als in de toegangspaden gehandhaafd om te voorkomen dat voorstellen van agents onbedoeld een gezaghebbende status krijgen [7].

### Opslagstructuur

| Laag | Pad (Voorbeeld) | Status | Beschrijving | Toegang |
| :--- | :--- | :--- | :--- | :--- |
| **Non-Canoniek (Sandbox)** | `sandbox/crew/run_outputs/{run_id}/` | Werkdata | Bevat alle door agents gegenereerde artefacten, zoals JSON-outputs, logs en tijdelijke bestanden. Deze data is vluchtig en dient enkel als input voor de review-fase. | Agents (schrijven), Mens (lezen) |
| **Non-Canoniek (Archief)** | `docs/pilots/`, `docs/reviews/` | Documentair | Bevat menselijke review-notities, reflecties en voorstellen die uit de sandbox zijn verplaatst voor beoordeling. Deze artefacten hebben geen canonieke status maar vormen de basis voor besluitvorming. | Mens (schrijven/lezen) |
| **Canoniek (Besluiten)** | `docs/decisions/{decision_id}.md` | Gezaghebbend | Bevat de onveranderlijke, door mensen geschreven `Canonical Decision Records`. Elk record documenteert een expliciet redactioneel besluit. | Mens (alleen schrijven via Human Gate proces) |
| **Canoniek (Index)** | `CANONICAL_INDEX.md` | Ingangspunt | Een centraal, door mensen beheerd, register dat alle canonieke besluiten indexeert en linkt naar de onderliggende bewijsstukken (zowel canoniek als non-canoniek). | Mens (alleen schrijven via Human Gate proces) |

### Toegangspaden

De toegang tot de verschillende opslaglagen is strikt gereguleerd:

1.  **Agenten -> Sandbox**: Agents hebben uitsluitend schrijftoegang tot hun eigen run-directory binnen de `sandbox`. Ze kunnen geen bestanden buiten deze omgeving aanpassen of aanmaken [5].
2.  **Sandbox -> Archief**: Het verplaatsen van een voorstel van de `sandbox` naar het `docs` archief voor review is een expliciete, gelogde actie die alleen door een mens (of een daartoe gedelegeerd script) mag worden uitgevoerd. Het voorstel behoudt zijn non-canonieke status, gemarkeerd met `lifecycle_stage: proposal` [5].
3.  **Archief -> Canoniek**: De enige weg naar een canonieke status is via de **Human Gate**. Een menselijke reviewer creëert een `Canonical Decision Record` in de `docs/decisions/` map. Dit proces kan niet worden geautomatiseerd [7].
4.  **Canoniek -> Index**: Het `Canonical Decision Record` wordt vervolgens handmatig geïndexeerd in `CANONICAL_INDEX.md` om de traceerbaarheid te voltooien [6].

Deze workflow garandeert dat er geen "stille promotie" van data kan plaatsvinden en dat elke canonieke bewering wordt gedekt door een expliciet, menselijk besluit.

## 3. Runtime Execution Model

Het runtime-model is ontworpen voor gecontroleerde, reproduceerbare en traceerbare executie van de agent-pijplijn. Elke run vindt plaats in een geïsoleerde sandbox-omgeving en volgt een strikte directorystructuur en logging-protocol.

### CLI Runner

De executie wordt geïnitieerd via de command-line interface `mustikarasa_codex_cli.py` [2]. Deze tool is verantwoordelijk voor:

-   Het aanroepen van de `Orchestrator` met de juiste context (bv. een specifiek brondocument of *excerpt*).
-   Het opzetten van de `sandbox`-omgeving voor de run.
-   Het doorgeven van de benodigde parameters en configuraties.

Een typische aanroep start de 3-fasen pijplijn (Translation, Readability, Fidelity) voor een gegeven input.

### Sandbox Run Directories

Elke run creëert een unieke set directories binnen de `sandbox` om de isolatie en traceerbaarheid te garanderen. De structuur, zoals gedefinieerd in de archiefarchitectuur [6], is als volgt:

-   **Run Logs**: `sandbox/crew/run_logs/{excerpt_id}/RUN_{excerpt_id}_{timestamp}.log`
    -   Bevat de volledige console-output van de run, inclusief de CrewAI TUI, waarschuwingen en eventuele foutmeldingen. Deze logs zijn *append-only* en mogen niet worden gewijzigd.

-   **Run Outputs**: `sandbox/crew/run_outputs/{excerpt_id}/{run_id}/`
    -   Deze directory bevat de gestructureerde outputs van de agents, doorgaans in JSON-formaat (bv. `annotator_primary.json`, `challenger_primary.json`).
    -   Elk output-bestand bevat metadata die de run (`run_id`, `timestamp`) en de bron (`excerpt_id`, `source`, `version`) identificeert, wat essentieel is voor de traceerbaarheid.

### Logging

Logging is cruciaal voor het vastleggen van de systeemtoestand en het traceren van beslissingen. Naast de run-specifieke logs in de sandbox, worden er centrale logs bijgehouden voor governance-doeleinden [5]:

-   `logs/warnings.log`: Voor niet-fatale waarschuwingen.
-   `logs/stop.log`: Registreert alle `STOP`-events (soft-stop, governance-stop, human-gate). Dit is een verplicht log-artefact.
-   `logs/governance_notes.log`: Voor notities die relevant zijn voor het governance-proces.

Daarnaast wordt elke verplaatsing van een voorstel van de sandbox naar het `docs`-archief gelogd in `docs/CODEX_SESSION_LOG.md` om de overgang van werkdata naar review-kandidaat expliciet te maken [5].

## 4. Output-Contract en Gate Enforcement Model

Om de kwaliteit en structurele consistentie van de agent-outputs te waarborgen, wordt een "Output Contract"-model gehanteerd. Elke agent-run moet een output produceren die voldoet aan een vooraf gedefinieerd contract. De naleving van dit contract wordt afgedwongen door een geautomatiseerde "Gate".

### Output Contract

Het output-contract is een set regels waaraan de `final.txt` van een run moet voldoen. Voorbeelden van deze regels zijn [2]:

-   De hoofdtekst mag niet leeg zijn.
-   Er mogen geen governance-termen zoals "definitieve" in de tekst voorkomen, om te vermijden dat de output een onterechte autoriteit claimt.
-   Opmerkingen (`Opmerkingen:`) moeten duidelijk gescheiden zijn van de hoofdtekst door een witregel.

### Validator Plaatsing (Gate)

De handhaving van het contract gebeurt door een `validator`-script, dat fungeert als een **Gate**. Dit script wordt direct na de voltooiing van een CLI-run uitgevoerd.

-   **Script**: `sandbox/tools/phase8_output_contract_validator.sh` [9]
-   **Plaatsing**: De validator wordt aangeroepen als een verplichte stap na elke `mustikarasa_codex_cli.py` run die een `final.txt` produceert.
-   **Input**: Het script neemt de `run_dir` als argument en inspecteert het `outputs/final.txt` bestand binnen die directory.

### Enforcement Model

Het enforcement-model is binair en strikt [2]:

1.  **Uitvoering**: De validator voert een serie controles uit op het output-bestand.
2.  **Rapportage**: Het script genereert een rapport in `eval/output_contract_checks.txt`, met daarin een `overall_status: PASS` of `overall_status: FAIL`.
3.  **Exit Code**: Het script eindigt met `exit 0` bij een `PASS` en `exit 1` bij een `FAIL`.
4.  **Gevolg van FAIL**: Een run die resulteert in een `FAIL` wordt beschouwd als **ongeldig**. De output mag niet worden gebruikt voor verdere verwerking, export of als basis voor review. Het dient enkel voor diagnostische doeleinden. Een `PASS` is vereist voordat de artefacten van de run als geldig resultaat worden geaccepteerd.

Dit model zorgt ervoor dat alleen structureel correcte en contract-conforme data de pijplijn verlaat, wat de betrouwbaarheid van de input voor de menselijke review-fase verhoogt.

## 5. Proposal Lifecycle Representatie

De architectuur behandelt alle door agents gegenereerde outputs als **voorstellen** (proposals), die een expliciete, non-canonieke levenscyclus doorlopen. Deze levenscyclus wordt gedocumenteerd met behulp van een gestandaardiseerd `Proposal Record` [10]. Dit mechanisme zorgt ervoor dat observaties, risico's en aanbevelingen op een gestructureerde manier worden vastgelegd zonder dat dit een beslissing impliceert.

### Proposal Record

Het `Proposal Record` is een gestructureerd document dat de volgende elementen bevat:

-   **Header**: Unieke ID, datum, herkomst (`origin`: agent, mens, run-ID), capability-context en status.
-   **Status**: De status van een voorstel volgt een gedefinieerd pad: `draft` -> `under review` -> `deferred` | `rejected` | `accepted (non-canonical)`.
-   **Secties**: Het record bevat secties voor een samenvatting, herkomst (provenance), de geobserveerde kwestie, de potentiële impact en geïdentificeerde risico's.

### Levenscyclus

1.  **Creatie (Draft)**: Een agent (of mens) signaleert een kwestie en genereert een `Proposal Record` in de `sandbox`. De status is `draft`.
2.  **Verplaatsing voor Review**: Het voorstel wordt (na een `PASS` van de output-gate) verplaatst naar de `docs/` structuur voor menselijke beoordeling. Deze actie wordt gelogd [5].
3.  **Beoordeling (Under Review)**: Een menselijke reviewer pakt het voorstel op. De status wordt `under review`.
4.  **Afhandeling**: De reviewer kan het voorstel:
    -   **Accepteren (Accepted, non-canonical)**: Het voorstel wordt geaccepteerd als een valide observatie, maar dit leidt niet direct tot een canonieke wijziging. Het kan de basis vormen voor een later canoniek besluit.
    -   **Uitstellen (Deferred)**: De beslissing wordt bewust uitgesteld en gedocumenteerd.
    -   **Verwerpen (Rejected)**: Het voorstel wordt met een rationale verworpen.

Belangrijk is dat de `Proposal Record` zelf **nooit canoniek** wordt. Het is een documentair artefact dat de redeneer- en besluitvormingsprocessen ondersteunt. De uiteindelijke canonieke beslissing wordt vastgelegd in een apart `Canonical Decision Record` [7].

## 6. Signal → Gate → Closure Mapping

De architectuur hanteert een conceptueel patroon genaamd "Signal → Gate → Closure" om op een traceerbare manier om te gaan met belangrijke, niet-triviale redactionele situaties. Dit patroon is een documentair model, geen workflow, en is bedoeld om oordeelsvorming zichtbaar te maken in plaats van acties af te dwingen [11].

### Conceptuele Mapping

| Fase | Beschrijving | Rol in Architectuur |
| :--- | :--- | :--- |
| **Signal** | De herkenning dat er iets is gebeurd dat ambiguïteit, risico of onzekerheid met zich meebrengt en niet routinematig kan worden afgehandeld. | Een agent detecteert een inconsistentie, een cultureel gevoelige term, of een potentieel veiligheidsrisico. De agent markeert dit in zijn output, bijvoorbeeld met een specifieke tag of in een `notes` veld van de JSON-output. Dit is een **signaal**. |
| **Gate** | Het punt waarop automatische doorverwerking onverantwoord zou zijn en expliciet menselijk oordeel of uitstel vereist is. De autoriteitsgrens wordt relevant. | De `Orchestrator` of een `validator`-script herkent het signaal van de agent. In plaats van het probleem zelf op te lossen, wordt de normale workflow gepauzeerd voor dit artefact en wordt het gemarkeerd voor menselijke review. Dit is de **Gate**. De `Human Gate` is de ultieme poort voor alle canonieke beslissingen [7]. |
| **Closure** | De gedocumenteerde vastlegging van hoe het signaal is afgehandeld. Dit kan een acceptatie, afwijzing, uitstel of een gedocumenteerde openstaande onzekerheid zijn. | Een menselijke reviewer analyseert het signaal en de bijbehorende artefacten. De uitkomst wordt vastgelegd in een `Proposal Record` (status `deferred`, `rejected`, etc.) of, indien een canonieke wijziging nodig is, in een `Canonical Decision Record`. Dit document vormt de **Closure**. Het feit dat een signaal open blijft staan, is zelf ook een vorm van closure [11]. |

Dit model zorgt ervoor dat het systeem "georganiseerde twijfel" kan accommoderen [1]. In plaats van onzekerheden te negeren of stilzwijgend op te lossen, worden ze expliciet gemaakt, beoordeeld en wordt de afhandeling ervan traceerbaar vastgelegd. Dit is essentieel voor de intellectuele eerlijkheid en de auditeerbaarheid van het project.
 voor wat als canoniek is vastgesteld. Het is de startpunt voor elke audit-trail. Het bevat alleen entries die de `Human Gate` zijn gepasseerd [6].
-   **`docs/navigation/EDITORIAL_INDEX.md`**: Dit is een bredere navigatie-index die alle relevante documenten voor het redactionele proces omvat, inclusief non-canonieke artefacten zoals pilot-reflecties, workflow-specificaties en review-notities [6]. Het dient als een gids voor het begrijpen van het *waarom* achter de beslissingen, niet alleen het *wat*.

## 8. Governance Lagen Mapping

De architectuur is ontworpen om de drie gedefinieerde governance-lagen (GOV-A, GOV-B, BRIDGE) te respecteren en te implementeren. Elke component en elk proces in het systeem kan worden toegewezen aan een van deze lagen, wat zorgt voor duidelijkheid over autoriteit en verantwoordelijkheid [12].

| Component / Artefact | Governance Laag | Rationale |
| :--- | :--- | :--- |
| `docs/VISION_AND_STRATEGY.md` | **GOV-A** (Project Governance) | Definieert de overkoepelende doelen en strategische kaders van het project. Het is een sturend document voor het ontwerp van het systeem, niet voor de runtime. |
| `docs/WORKFLOW.md` | **GOV-A** (Project Governance) | Beschrijft de ontworpen workflow en de rollen van de verschillende agents. Het is een design-time artefact. |
| `mustikarasa_codex_cli.py` | **GOV-B** (System Governance) | Dit is een runtime component die de workflow daadwerkelijk uitvoert en daarmee de gedefinieerde processen afdwingt. |
| `phase8_output_contract_validator.sh` | **GOV-B** (System Governance) | Dit script is een actieve handhaver (enforcer) van het output-contract. Het is een pure runtime-validatie die de systeemintegriteit bewaakt. |
| `AGENT_AUTONOMY_ENVELOPE.md` | **BRIDGE** | Dit document beschrijft de beleidsmatige grenzen waarbinnen agents mogen opereren en wanneer ze moeten escaleren. Het verbindt de GOV-A intentie (gecontroleerde autonomie) met de GOV-B realiteit (stop-condities in de runtime). |
| `P7_CANONICAL_TRAIL_SPEC.md` | **BRIDGE** | Specificeert het beleid voor hoe een voorstel een canoniek besluit wordt, inclusief de rol van de Human Gate. Het is een beleidsdocument dat de basis vormt voor de implementatie van de canonieke opslag (GOV-B). |
| `Canonical Decision Record` | **GOV-B** (System Governance) | Hoewel gecreëerd door een mens, is dit een formeel runtime-artefact van het systeem. Het is het bewijs van een succesvolle passage door de Human Gate en heeft een afgedwongen, onveranderlijke status binnen het systeem. |
| `Proposal Record` | **GOV-A** (Project Governance) | Een documentair artefact voor het vastleggen van observaties. Het heeft geen afgedwongen status in de runtime en dient het project- en reviewproces. |

Deze mapping zorgt ervoor dat de scheiding tussen het *ontwerpen* van het systeem (GOV-A), het *beleid* voor het systeem (BRIDGE), en de daadwerkelijke *handhaving* door het systeem (GOV-B) helder blijft. Dit voorkomt dat beleidsdocumenten ten onrechte als runtime-garanties worden gezien, en dat runtime-componenten beleid gaan maken.

## 9. Risico's, Gaten en Aannames

Deze architectuur is gebaseerd op de meegeleverde documentatie. Een analyse van deze documenten brengt de volgende risico's, gaten en aannames aan het licht.

| Categorie | Beschrijving | Bewijs / Referentie |
| :--- | :--- | :--- |
| **Risico** | **Schaalbaarheid van Menselijke Review**: De architectuur leunt zwaar op de `Human Gate` voor alle canonieke beslissingen. Naarmate het aantal voorstellen toeneemt, kan de review-last een bottleneck worden. | `P7_CANONICAL_TRAIL_SPEC.md` stelt dat review in batches gebeurt, maar de schaalbaarheid hiervan is niet gekwantificeerd [7]. |
| **Risico** | **Consistentie van Governance Agents**: Governance-agents zoals de `Methodology Archivist` en `Technical Advisor` zijn ontworpen maar nog niet geïntegreerd in de runtime [3]. Het risico bestaat dat hun output niet consistent wordt gegenereerd of geraadpleegd, waardoor de governance-laag verzwakt. | `AGENTS.md` toont de status 'ontworpen — nog niet geïntegreerd' voor meerdere governance-agents [3]. |
| **Gat** | **Batch Processing Implementatie**: De workflow voor het verwerken van batches of hele hoofdstukken is beschreven als een ontwerp (`docs/CHAPTER_BATCH_WORKFLOW.md`), maar er is nog geen runtime-implementatie [2]. De huidige architectuur is primair gericht op de verwerking van losse *excerpts*. | `WORKFLOW.md` vermeldt expliciet dat dit een ontwerp is zonder runtime-implementatie [2]. |
| **Gat** | **Geautomatiseerde Feedback Loop**: De `phase8_output_contract_validator.sh` [9] signaleert een `FAIL`, maar er is geen geautomatiseerd proces beschreven om deze feedback terug te koppelen naar de `Orchestrator` of de agents voor een 'self-healing' poging. De afhandeling van een `FAIL` is momenteel een manueel proces. | De documentatie beschrijft de `FAIL` als een blokkade, niet als een trigger voor een geautomatiseerde herstelpoging [2]. |
| **Aanname** | **Stabiliteit van Output Contracts**: De architectuur gaat ervan uit dat de output-contracten relatief stabiel zijn. Frequente wijzigingen in deze contracten zouden leiden tot een groot aantal ongeldige runs en vereisen een robuust versiebeheer-mechanisme dat nog niet expliciet is beschreven. | De `phase8_output_contract_validator.sh` implementeert een specifieke set regels zonder versie-informatie [9]. |
| **Aanname** | **Toereikendheid van Sandbox Isolatie**: Er wordt aangenomen dat de sandbox-omgeving, zoals geïmpliceerd door de directorystructuur, voldoende isolatie biedt. Er is geen expliciete beschrijving van de onderliggende container- of virtualisatietechnologie die deze isolatie garandeert. | `AGENT_RUNTIME_HARNESS.md` en `P6_ARCHIVE_ARCHITECTURE.md` beschrijven de directorystructuur, maar niet de technische implementatie van de sandbox zelf [5, 6]. |
| **Aanname** | **Beschikbaarheid van Reviewers**: De `Human Gate` is afhankelijk van de beschikbaarheid en expertise van menselijke reviewers. Er wordt aangenomen dat deze resources beschikbaar zijn en dat de review-criteria consistent worden toegepast. | `P6_HUMAN_REVIEW_WORKFLOW.md` beschrijft de workflow, maar niet de resource-planning of kwaliteitsborging van de reviewers zelf [8]. |

## 10. Minimale Implementatie Roadmap

Deze roadmap beschrijft de minimale stappen om de hier beschreven architectuur te realiseren, met strikte naleving van de constraint om geen nieuwe autoriteits- of governance-mechanismen te introduceren. De focus ligt op het formaliseren en verbinden van de bestaande componenten.

### Fase 1: Formaliseren van de Core Pipeline en Archivering

**Doel**: Een robuuste, traceerbare executie- en archiverings-backbone opzetten.

1.  **Implementeer de Archiefstructuur**: Schrijf scripts om de directorystructuur zoals gedefinieerd in `P6_ARCHIVE_ARCHITECTURE.md` [6] programmatisch aan te maken voor elke run.
2.  **Integreer de Output Contract Validator**: Maak de `phase8_run_with_gate.sh` [13] de standaardmanier om de CLI-pipeline aan te roepen, zodat de `output_contract_validator.sh` [9] na elke run wordt uitgevoerd.
3.  **Centraliseer Logging**: Pas de `mustikarasa_codex_cli.py` aan om `STOP`-events en waarschuwingen naar de centrale `logs/`-directory te schrijven, zoals beschreven in `AGENT_RUNTIME_HARNESS.md` [5].

### Fase 2: Versterken van de Governance Bridge

**Doel**: De beleidsdocumenten (BRIDGE) beter verbinden met de runtime, zonder de runtime zelf te wijzigen.

1.  **Ontwikkel Review Tooling**: Creëer een eenvoudig script dat een `Proposal Record` [10] template genereert op basis van een `run_id`. Dit verlaagt de drempel voor reviewers om gestructureerde feedback te geven.
2.  **Implementeer de `Proposal Mover`**: Bouw een script dat een gevalideerde (`PASS`) run-output uit de `sandbox` kan verplaatsen naar de `docs/reviews` directory, waarbij automatisch een log-entry in `docs/CODEX_SESSION_LOG.md` wordt aangemaakt [5].
3.  **Creëer de `Canonical Decision` Workflow**: Ontwikkel een CLI-tool voor reviewers om een `Canonical Decision Record` [7] aan te maken. Dit script moet de gebruiker door de vereiste velden leiden (rationale, links naar artefacten) en het record op de juiste locatie opslaan. Het script mag **geen** automatische promotie doen, alleen het aanmaken van het record faciliteren.

### Fase 3: Integratie van Governance Agents (Read-Only)

**Doel**: De output van governance-agents beschikbaar maken voor reviewers zonder de core-pipeline te verstoren.

1.  **Asynchrone Governance Runs**: Pas de `Orchestrator` aan om, na de hoofd-pipeline, optioneel de ontworpen governance-agents (zoals `Methodology Archivist`) aan te roepen in een aparte, read-only modus. Hun output wordt opgeslagen in een sub-directory van de run (`run_outputs/{run_id}/governance/`).
2.  **Link Governance Output**: De review-tooling uit Fase 2 wordt uitgebreid om automatisch te controleren op de aanwezigheid van deze governance-outputs en deze te linken in het `Proposal Record` of `Canonical Decision Record`.

Deze gefaseerde aanpak zorgt ervoor dat de fundamenten van traceerbaarheid en validatie eerst worden gelegd (Fase 1), vervolgens de menselijke review-processen worden versterkt (Fase 2), en ten slotte de inzichten van de governance-agents op een veilige, non-intrusieve manier worden geïntegreerd (Fase 3).

## Appendix: Gebruikte Bronnen

[1]: VISION_AND_STRATEGY.md "Vision & Strategy — Mustikarasa Project"
[2]: WORKFLOW.md "WORKFLOW OVERVIEW"
[3]: AGENTS.md "Mustikarasa Agents"
[4]: AGENTS_AS_SENSORS.md "Agents as Sensors"
[5]: AGENT_RUNTIME_HARNESS.md "Agent Runtime Harness"
[6]: P6_ARCHIVE_ARCHITECTURE.md "Phase-6 Archive Architecture (Runs, Artefacts, Reviews)"
[7]: P7_CANONICAL_TRAIL_SPEC.md "Phase-7 — Canonical Decision Trail Specification"
[8]: P6_HUMAN_REVIEW_WORKFLOW.md "Phase-6 Human Review Workflow"
[9]: phase8_output_contract_validator.sh "Output Contract Validator Script"
[10]: PROPOSAL_RECORD.md "Canonical Proposal Record (Documentary)"
[11]: SIGNAL_GATE_CLOSURE.md "Signal → Gate → Closure (Documentary Pattern)"
[12]: GOV_A_B_CLASSIFICATION.md "Governance Classification: GOV-A, GOV-B, and BRIDGE"
[13]: phase8_run_with_gate.sh "Run with Gate Script"
