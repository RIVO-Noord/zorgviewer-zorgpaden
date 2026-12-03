# Terminologiemapping pancreaszorgpad

## Status en interpretatie

Dit is een conceptmapping van de lokale codes uit de CodeSystems. Alleen bevestigde equivalenties zijn als `equivalent` gemarkeerd. `Wider`, `narrower`, `inexact` en `relatedto` betekenen dat de doelcode informatie verliest, specifieker is, of alleen verwant is; behandel die niet als exacte vervanging. Niet-gemapte begrippen zijn bewust open gelaten als de API geen passende code bood of de betekenis te breed/onzeker was.

De gevraagde systemen zijn niet voor elk soort begrip van toepassing:

- Diagnoses/ziekteclassificaties: SNOMED CT en ICD-10-NL.
- Meetgegevens en bevindingen: doorgaans LOINC en waar passend SNOMED CT.
- Verrichtingen/activiteiten: SNOMED CT en NZa Zorgactiviteiten (ZA).
- Contacten en planbare diensten: kandidaatcodes uit SNOMED CT en ZA; klassen voor `Encounter.class` afzonderlijk uit HL7 ActCode. Niet iedere verrichtings- of declaratiecode is geschikt als contacttype of afspraakdienst.
- Een lege cel betekent “geen passende, voldoende onderbouwde mapping gevonden” of “niet van toepassing”; het betekent niet dat het concept niet voorkomt.

## Diagnoses en ziekteclassificaties

| Lokale code | SNOMED CT | ICD-10-NL | Relatie en beperking |
| --- | --- | --- | --- |
| `suspected-pancreatic-carcinoma` | — | — | Geen match; een verdenking mag niet als bevestigde maligniteit worden gecodeerd. |
| `suspected-periampullary-process` | — | — | Geen eenduidige match; zowel anatomie als diagnose blijven onzeker. |
| `pancreatic-carcinoma` | `372003004` — Primary malignant neoplasm of pancreas | `C25.9` — Maligne neoplasma van pancreas, niet gespecificeerd | SNOMED wider: primaire maligniteit specificeert geen carcinoom; ICD-10 equivalent volgens de bestaande conceptmapping. DHD concept `85890`. |
| `periampullary-process` | `363417006` — Malignant neoplasm of ampulla of Vater; `254609000` — Carcinoma of ampulla of Vater; `363416002` — Malignant neoplasm of extrahepatic bile duct; `363403002` — Malignant neoplasm of duodenum; `372119009` — pancreaskop | `C24.1` ampulla van Vater; `C24.0` extrahepatische galweg; `C17.0` duodenum; `C25.0` pancreaskop | Alle `relatedto`: “periampullair proces” is geen specifieke diagnose, maar een verzamelterm voor tumoren rond de papil (ampulla, distale galweg, duodenum, pancreaskop). Het zorgpad noemt geen codes; DHD concepten `1109`, `98203`, `1108`, `1065`. Klinische review vereist; benigne varianten (D13.x) zijn niet opgenomen. |
| `pancreatic-cyst` | `31258000` — Cyst of pancreas | `K86.2` — Cyste van pancreas | Equivalent; DHD T-Rex diagnosethesaurus concept `6383`. |
| `resectable-pancreatic-carcinoma` | `372003004` | `C25.9` | Wider: doelcodes behouden de primaire maligniteit, niet de resectabiliteit. |
| `borderline-resectable-pancreatic-carcinoma` | `372003004` | `C25.9` | Wider: borderline-resectabiliteit ontbreekt in de doelcodes. |
| `locally-advanced-pancreatic-carcinoma` | `372003004` | `C25.9` | Wider: lokale uitbreiding/stadium ontbreekt in de doelcodes. |
| `unresectable-pancreatic-carcinoma` | `372003004` | `C25.9` | Wider: irresectabiliteit ontbreekt in de doelcodes. |
| `metastatic-pancreatic-carcinoma` | `372003004` | `C25.9` | Wider en onvolledig: metastasen en hun locatie worden niet weergegeven. |

De vijf ziekteclassificaties met een `wider`-mapping mogen niet worden gebruikt voor stadium- of behandelbesluiten zonder de lokale classificatie apart te behouden. Er is geen ICD-10-code voor de onzekerheid van de twee verdenkingen in de bron gevonden.

### Directe DHD-hiërarchierelaties

De [diagnose-ConceptMap](ConceptMap-pancreas-diagnoses.json) bevat aanvullend:

- Voor pancreascarcinoom en de vijf classificaties: SNOMED CT `363418001` (maligne neoplasma van pancreas) en ICD-10-NL `C25` (maligne neoplasma van pancreas), beide breder. Dit zijn directe bovenliggende begrippen van respectievelijk DHD-concept `85890` en ICD-10 `C25.9`; classificatie en primaire oorsprong zijn niet uit deze bredere codes af te leiden.
- Voor pancreascarcinoom: SNOMED CT `1651000119109` (primair adenocarcinoom van pancreas) is specifieker. De directe DHD-kinderen voor pancreaslichaam `93715005`, staart `94082003`, kop `372119009`, ductus `93939009` en eilandjes van Langerhans `93843007` zijn `inexact` ten opzichte van de lokale carcinoomcode: zij specificeren een primaire maligniteit op die locatie, niet noodzakelijk een carcinoom. Een DHD-kindrelatie met de bredere primaire maligniteit bewijst niet zelfstandig dat de doelcode een subtype van de lokale carcinoomcode is.
- Voor pancreascyste: SNOMED CT `3855007` (aandoening van pancreas) is breder en `204808002` (congenitale pancreascyste) specifieker. De bron stelt geen congenitale oorzaak vast.

Deze relaties zijn op 2026-11-27 getoetst aan de DHD SNOMED-boom en conceptdetails; `C25` is getoetst aan de DHD ICD-10-boom. De specifieke codes vereisen aanvullende gegevens en klinische review; ze zijn geen vervanging van de lokale code. SNOMED-kinderen van de algemene maligniteit zijn niet automatisch gemapt naar afzonderlijke resectabiliteits- of stadiumklassen: hun onderlinge relatie is niet vastgesteld.

### ICD-10-locatiecodes

Op verzoek zijn voor pancreascarcinoom en de vijf ziekteclassificaties de volgende ICD-10-NL-codes als `inexact` toegevoegd:

| Code | Omschrijving | DHD-concept |
| --- | --- | --- |
| `C25.0` | Maligne neoplasma van pancreaskop | `36312` |
| `C25.1` | Maligne neoplasma van corpus van pancreas | `36310` |
| `C25.2` | Maligne neoplasma van cauda van pancreas | `36311` |

Dit zijn directe kinderen van `C25`, maar broers van `C25.9`, niet kinderen daarvan. DHD geeft ze als actieve ICD-10-afleidingen van de betreffende locatie-specifieke SNOMED-concepten. De lokale codes stellen de locatie niet vast en de ICD-10-codes specificeren geen histologie of resectabiliteits-/stadiumclassificatie. Kies een locatiecode alleen als die locatie afzonderlijk is vastgesteld; behoud eventuele classificatie apart. Deze kandidaatmappings vereisen klinische en terminologische review.

## Relevante observaties

| Lokale code | SNOMED CT | LOINC | ICD-10-NL | Relatie en beperking |
| --- | --- | --- | --- | --- |
| `who-performance-status` | — | `89247-1` — ECOG Performance Status score | — | Kandidaat-equivalent; bevestig klinisch dat de WHO-scoredefinitie uit de bron overeenkomt met de ECOG-score. |
| `ca-19-9` | — | `109070-3` — Cancer Ag 19-9 [Measurement] in Serum or Plasma | — | Analyte/specimen passen bij de bron; assay niet gespecificeerd. |
| `cea` | — | `110108-8` — Carcinoembryonic Ag [Measurement] in Serum or Plasma | — | Analyte/specimen passen bij de bron; assay niet gespecificeerd. |
| `igg4` | — | `2469-5` — IgG subclass 4 [Mass/volume] in Serum | — | Inexact: specimen en meeteigenschap zijn niet gespecificeerd in de bron. |
| `bilirubin` | — | `14631-6` — Bilirubin.total [Moles/volume] in Serum or Plasma | — | Inexact: de bron noemt µmol/L maar specificeert totaal versus direct bilirubine niet. |
| `height` | — | `8302-2` — Body height | — | Equivalent. |
| `body-weight` | — | `29463-7` — Body weight | — | Equivalent. |
| `weight-loss` | `267024001` — Abnormal weight loss | — | `R63.4` — Abnormaal gewichtsverlies | Narrower: de bron zegt gewichtsverlies, niet expliciet abnormaal gewichtsverlies; DHD concept `11553`. |
| `jaundice` | `18165001` — Jaundice (finding) | — | `R17.0` — Hyperbilirubinemie met vermelde geelzucht | SNOMED equivalent; ICD-10-NL inexact omdat die code meer specificeert; DHD concept `11345`. |
| `tobacco-use` | — | `72166-2` — Tobacco smoking status | — | Begripsmatch; codeert niet de status/hoeveelheid van een patiënt. |
| `alcohol-use` | — | `112318-1` — Alcohol use status | — | Begripsmatch; codeert niet de status/hoeveelheid van een patiënt. |
| `drug-use` | — | `112064-1` — Drug use status [Interpretation] | — | Begripsmatch; codeert niet middel of gebruiksstatus van een patiënt. |
| `primary-tumor-location` | — | `21855-2` — Primary site Cancer | — | Inexact: LOINC is een oncologische primaire-sitecode; de bron beschrijft radiologische lokalisatie. |
| `primary-tumor-size` | — | `33728-7` — Size.maximum dimension in Tumor | — | Begripsmatch voor de grootste tumordoorsnede. |
| `vascular-involvement` | — | — | — | Geen voldoende specifieke match gevonden. |
| `lymph-node-involvement` | — | `76397-9` — Lymph node involvement | — | Begripsmatch. |
| `distant-metastases` | — | `21907-1` — Distant metastases.clinical [Class] Cancer | — | Inexact: LOINC betreft klinische classificatie; de bron beschrijft radiologische beoordeling en locatie. |
| `radiological-tnm-classification` | — | `75620-5` — TNM clinical staging before treatment panel Cancer | — | Inexact: de code is niet specifiek radiologisch. |
| `recist-response` | — | — | — | Geen passende LOINC-code gevonden voor de ongespecificeerde RECIST-versie/responsevraag. |
| `pancreatic-duct-diameter` | — | — | — | Geen passende radiologische LOINC-code gevonden; gevonden code `111896-7` is endoscopie-specifiek en daarom niet overgenomen. |
| `common-bile-duct-diameter` | — | — | — | Geen voldoende specifieke code gevonden. |
| `pathology-diagnosis` | — | `34574-4` — Pathology report final diagnosis | — | Relatedto: past doorgaans bij `DiagnosticReport.code`, niet bij `Observation.code`. |

De LOINC-mappings zijn gezocht en code voor code geverifieerd via de NLM Clinical Tables LOINC API. De T-Rex API bevat geen LOINC-code system. De gekozen codes zijn conceptuele matches; meetmethode, specimen, schaal, referentiebereik en antwoordwaarden moeten afzonderlijk worden afgestemd.

Voor de bestaande DHD-SNOMED-mappings van icterus en gewichtsverlies zijn geen voor dit zorgpad relevante directe hiërarchierelaties toegevoegd: het gevonden kind van icterus betreft neonatale icterus; voor gewichtsverlies gaf de DHD-boom geen kinderen. De ICD-10-ouder van `R17.0` specificeert nog steeds hyperbilirubinemie, wat niet zonder meer uit de lokale icteruscode volgt. Er is dus geen bredere equivalentie verondersteld. DHD biedt geen LOINC-hiërarchie.

## Activiteiten

| Lokale code | SNOMED CT | NZa Zorgactiviteit (ZA) | Relatie en beperking |
| --- | --- | --- | --- |
| `pancreas-staging-imaging` | `169069000` — CT thorax; `97531000146100` — CT abdomen met IV-contrast; `98671000146101` — MRI bovenbuik met contrast | `085042` — CT thorax; `087042` — CT abdomen met IV-contrast; `087097` — MRI abdomen | Narrower: dit zijn afzonderlijke modaliteiten/componenten, geen volledige vervanging voor de samengestelde beeldvormingsactiviteit. DHD concepten `75859`, `75913`, `75994`. |
| `eus-fnb` | `240221000146100` — Fine needle biopsy of pancreas using endoscopic ultrasonography guidance | `034388` — Endo-echografie bovenbuikorganen, inclusief eventuele biopten | SNOMED equivalent volgens de Engelse FSN in T-Rex concept `74292`; ZA is wider en specificeert FNB niet. |
| `regional-mdt-review` | — | — | Geen passende code gevonden in T-Rex. |
| `ercp` | `712470002` — ERCP onder röntgendoorlichting met contrast | `034694` — ERCP | Equivalent; DHD T-Rex concept `69361`. |
| `alternative-biliary-drainage` | — | — | Geen eenduidige code: de activiteit omvat alternatieve drainagekeuzes; geen passende T-Rex-code voor de beschreven combinatie gevonden. |
| `systemic-therapy-planning` | — | — | Geen afzonderlijke verrichting; geen passende code gevonden. |
| `systemic-response-assessment` | `135721000146100` — PET F18-FDG van kruin tot lies | `120501` — PET WB oncologie | Narrower: PET is slechts één conditionele component van de samengestelde responsbeoordeling. DHD T-Rex concept `76299`. |
| `hpb-surgical-assessment` | — | — | Geen specifieke code voor de beschreven HPB-beoordeling gevonden. |
| `pancreaticoduodenectomy` | `116241004` — Pancreaticoduodenectomy; `1344964008` — Laparoscopic pancreaticoduodenectomy | `035430` — Pancreatico-duodenectomie volgens Whipple | SNOMED `116241004` wider: specificeert pylorusresectie of toegang niet. Laparoscopische SNOMED en ZA inexact. De bron noemt een open “pyloris-resecting” ingreep en robot-geassisteerde laparoscopie als toekomstig streven. DHD concepten `69676`, `69675`; klinische beoordeling van de bronterm en relatie noodzakelijk. |
| `distal-pancreatectomy-with-splenectomy` | `89631000146108` — Open excision of tail of pancreas; `90541000146109` — Laparoscopic excision of tail of pancreas | `035496` — Pancreas operatie, open; `035497` — Laparoscopische pancreas operatie | Inexact: de toegang is specifieker dan het lokale bronconcept, maar geen doelcode specificeert de bijbehorende splenectomie; de ZA-codes specificeren ook de locatie niet. DHD concepten `69686`, `69692`, `106703`. |
| `postoperative-follow-up` | — | — | Geen specifieke code gevonden; een generieke controlecode zou te breed zijn. |
| `symptom-care` | — | — | Samengesteld zorgconcept; geen enkele code dekt de beschreven opties. |
| `care-transition` | — | — | Workflow-/overdrachtsconcept, geen bijpassende verrichtingscode. |

Voor de geselecteerde ZA-afleidingen retourneerde T-Rex `active=true` en `authorized=false`. De API-documentatie verklaart `authorized` niet; behandel deze codes daarom als kandidaten en bevestig hun gebruiksstatus bij DHD/NZa voordat ze voor declaratie of productie worden gebruikt.

Voor de operatiecodes zijn DHD T-Rex-conceptdetails en de SNOMED-boom geraadpleegd op 2026-12-03, peildatum 2026-12-03, specialisme Heelkunde `0303`. De genoemde concepten zijn actief; de gebruikte ZA-afleidingen zijn `active=true`, `authorized=false`. API-resultaten vermelden geen SNOMED-editie of releaseversie. Het DHD-concept `106703` voor robot-geassisteerde caudale resectie bevat geen SNOMED-code; `035497` specificeert robotassistentie niet. Een gecombineerd doelconcept dat ook splenectomie specificeert is in de onderzochte DHD-resultaten niet gevonden. De bron noemt “pyloris-resecting”: de gevonden pylorussparende code `116242006` is daarom niet toegevoegd; laat de bedoelde techniek klinisch bevestigen. De lokale operatiecodes beschrijven bronactiviteiten, geen nieuwe ActivityDefinitions of operatieorders.

De Procedure-ValueSet verwijst naar aparte [diagnostische](ValueSet-pancreas-standaardcodes-procedure-code-diagnostisch.json) en [therapeutische](ValueSet-pancreas-standaardcodes-procedure-code-therapeutisch.json) sets. Generieke ERCP-codes `712470002` en `034694` staan in beide, omdat hun omschrijving diagnostisch of therapeutisch gebruik niet onderscheidt; stent-specifieke codes staan alleen in de therapeutische set. Lidmaatschap zegt niets over het doel van een individuele verrichting. De sets bevatten uitsluitend de huidige ConceptMap-doelen en zijn geen volledige inventaris van alle in het zorgpad genoemde ingrepen: onder meer PTCD, EUS-geleide drainage en lokale ablatie zijn nog niet afzonderlijk gecodeerd.

De [activiteiten-ConceptMap](ConceptMap-pancreas-activiteiten.json) bevat daarnaast het direct bovenliggende SNOMED-concept `426808008` (endo-echografie van pancreas) als breder dan EUS-FNB, en de directe ERCP-kinderen `85201000146103` (metalen stent) en `85191000146100` (plastic stent) als specifieker. Het gekozen stenttype en de locatie moeten apart vaststaan; deze mappings schrijven geen behandeling voor. De DHD-ZA-afleidingen voor deze kinderen en de ouder zijn dezelfde reeds opgenomen ZA-codes; er is geen extra ZA-hiërarchie verondersteld. Bij samengestelde beeldvormings- en responsactiviteiten is een hiërarchierelatie met één procedurecomponent niet automatisch een relatie met de volledige activiteit; daarom zijn die kinderen niet automatisch toegevoegd.

## Contacten en afspraken

| Bronconcept | SNOMED CT | ZA | Beperking |
| --- | --- | --- | --- |
| `first-outpatient-visit` | `105251000146109` — First consultation with outpatient | `190060` — Eerste polikliniekbezoek | `relatedto`; hoofdstuk 11.1 noemt een eerste polibezoek maar definieert geen declaratie of consultdetails. DHD `68316`. |
| `postoperative-surgical-check`, `postoperative-followup` | `93881000146109` — Follow-up consultation with outpatient | `190013` — Herhaal-polikliniekbezoek | `relatedto`; de bron specificeert niet voor elke controle een herhaal-polikliniekconsult. DHD `68303`. |
| `ercp-intake`, `casemanager-phone-followup` | `448337001` — Telemedicine consultation with patient | — | `relatedto`; intake kan telefonisch zijn, het casemanagergesprek is niet noodzakelijk een consult. ZA `190162` voor een belconsult ter vervanging van een herhaal-polikliniekbezoek is niet toegevoegd: dit blijkt niet uit de bron. DHD `68314`. |
| `dietitian-consult` | — | `192990` — Individuele zitting diëtetiek (per kwartier) | `relatedto`; de bron bepaalt noch een individuele zitting noch de declaratie-eenheid. DHD `67141`. |
| `postoperative-hospital-stay` | `32485007` — Hospital admission | `190021` — Klinische opname | `relatedto`; opname is niet hetzelfde als het volledige verblijf. DHD `68307`. |
| `regional-mdt-review` | `384682003` — Multidisciplinary care conference | `190005` — Multidisciplinair overleg | `wider`; geen afzonderlijke patiënt-Encounter verondersteld. DHD `68300`. |

De details van DHD-verrichtingconcepten en ZA-afleidingen zijn op 2026-12-03 geraadpleegd met peildatum 2026-12-03; de relevante consult- en MDO-concepten vermelden onder meer Heelkunde `0303`, Inwendige geneeskunde `0313` en MDL `0318` als basisspecialismen. Het diëtetiekconcept vermeldt geen specialisme; geen specialisme is verzonnen. De concepten en genoemde ZA-afleidingen waren actief; de afleidingen meldden `authorized=false`, waarvan de betekenis niet gedocumenteerd is. Voor de kandidaat-telefooncode, MDO en opname bevestigde tx.fhir.org R4 `$lookup` op 2026-12-03 de internationale SNOMED-versie `20260701`; de Nederlandse uitbreidingscodes voor polikliniekbezoeken waren daar niet beschikbaar en komen uit DHD, zonder aangeleverde editieversie.

De lokale [contacttypen](ValueSet-pancreas-contacttypen-encounter-type.json) en [afspraakdiensten](ValueSet-pancreas-afspraakdiensten-appointment-servicetype.json) beschrijven kandidaatconcepten, geen patiëntgebonden resources. De [Encounter-typecodes](ValueSet-pancreas-standaardcodes-encounter-type.json) bevatten naast de eerder gemapte verwante codes op verzoek ook HL7 ActCode `AMB`, `IMP` en `VR`. Die codes zijn afzonderlijk opgenomen als [Encounter-klassen](ValueSet-pancreas-encounter-class.json), en op verzoek als kandidaten voor [Appointment.appointmentType](ValueSet-pancreas-standaardcodes-appointment-appointmenttype.json). `AMB` betekent ambulant (waaronder poliklinisch), `IMP` een klinische opname met overnachting en `VR` een virtueel contact. De velden hebben verschillende betekenis: bepaal afspraakstijl, geplande setting en feitelijke contactklasse afzonderlijk; kopieer codes niet automatisch. De code `VR` is alleen relevant als het telefonische contact of de geplande setting lokaal als virtueel wordt geregistreerd.

De drie ActCodes staan expliciet in `compose.include.concept` van elk van deze drie ValueSets. De afzonderlijke [Appointment.serviceType-set](ValueSet-pancreas-standaardcodes-appointment-servicetype.json) bevat ze niet, omdat die set diensten en geen afspraaktypen beschrijft.

De door de gebruiker genoemde ValueSet-URI `http://hl7.org/fhir/ValueSet/v3-ActEncounterCode` werd door tx.fhir.org R4 niet herkend. De actuele HL7-ValueSet-canonical is `http://terminology.hl7.org/ValueSet/v3-ActEncounterCode` (ValueSet-versie `3.0.0`); de bijbehorende `Coding.system` is `http://terminology.hl7.org/CodeSystem/v3-ActCode` (CodeSystem-versie `11.0.0`). Deze canonicals en de codes zijn op 2026-12-03 gecontroleerd via tx.fhir.org R4 `ValueSet/$expand` en `CodeSystem/$lookup`. De oude ValueSet-URI is niet als CodeSystem-URI gebruikt. In FHIR R4 heeft `Appointment.appointmentType` een **preferred**, geen verplichte, binding met `http://terminology.hl7.org/ValueSet/v2-0276` voor de afspraakstijl. ActEncounterCode betreft normaal een contactklasse; gebruik in het afspraaktype is een expliciete lokale keuze die beoordeling op interoperabiliteit en de toepasselijke profielen vereist.

De [Appointment-servicetypes](ValueSet-pancreas-standaardcodes-appointment-servicetype.json) hergebruiken naast contact- en MDO-codes de verrichtingsinventaris; zij zijn uitsluitend kandidaten, omdat een code voor een uitgevoerde procedure of declarabele activiteit niet vanzelf een geschikt `Appointment.serviceType` is. De bron bepaalt niet bij elk onderzoek of iedere behandeling of een afzonderlijke afspraak nodig is. Die set codeert geen `Appointment.appointmentType` of afspraakstatus. Voor onder andere alternatieve drainage, systeemtherapieplanning, chirurgische beoordeling en symptoomzorg zijn nog geen specifieke afspraakservicetypes gemapt.

## Bronnen en reproduceerbaarheid

- DHD T-Rex: zoek in de diagnosethesaurus met `thesaurus=1`, in de verrichtingenthesaurus met `thesaurus=2`; haal detail en afleidingen op via `/api/concept/{conceptId}`. Zoekdatum: 2026-11-27. Zie [dhd-trex-api.md](../../.github/skills/dhd-trex-api.md).
- NLM Clinical Tables LOINC API: <https://clinicaltables.nlm.nih.gov/api/loinc_items/v3/search>. De LOINC-code en display zijn per gekozen code opgevraagd; de API-response leverde geen releaseversie voor de codeset.
- Code-system-URI's: SNOMED CT `http://snomed.info/sct`; LOINC `http://loinc.org`; ICD-10-NL `http://hl7.org/fhir/sid/icd-10-nl`; NZa Zorgactiviteiten `urn:oid:2.16.840.1.113883.2.4.3.27.15.5`. De ICD-10-NL- en ZA-identificaties zijn gecontroleerd tegen de openbare RIVO-Noord [ValueSet-CodeSystems.json](https://raw.githubusercontent.com/RIVO-Noord/zorgviewer-ig/08ccd7638a975175fec2c81b45dfbcd5065bd3c2/input/vocabulary/ValueSet-CodeSystems.json).
- Mappingresources: `ConceptMap-pancreas-diagnoses.json`, `ConceptMap-pancreas-observaties.json` en `ConceptMap-pancreas-activiteiten.json`.

Alle mappingresources blijven `draft`/`experimental`. Klinische terminologie-experts moeten de inexacte en bredere relaties controleren; volledige FHIR-profielvalidatie is niet uitgevoerd.
