# Terminologiemapping pancreaszorgpad

## Status en interpretatie

Dit is een conceptmapping van de lokale codes uit de drie CodeSystems. Alleen bevestigde equivalenties zijn als `equivalent` gemarkeerd. `Wider`, `narrower`, `inexact` en `relatedto` betekenen dat de doelcode informatie verliest, specifieker is, of alleen verwant is; behandel die niet als exacte vervanging. Niet-gemapte begrippen zijn bewust open gelaten als de API geen passende code bood of de betekenis te breed/onzeker was.

De gevraagde systemen zijn niet voor elk soort begrip van toepassing:

- Diagnoses/ziekteclassificaties: SNOMED CT en ICD-10-NL.
- Meetgegevens en bevindingen: doorgaans LOINC en waar passend SNOMED CT.
- Verrichtingen/activiteiten: SNOMED CT en NZa Zorgactiviteiten (ZA).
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
| `postoperative-follow-up` | — | — | Geen specifieke code gevonden; een generieke controlecode zou te breed zijn. |
| `symptom-care` | — | — | Samengesteld zorgconcept; geen enkele code dekt de beschreven opties. |
| `care-transition` | — | — | Workflow-/overdrachtsconcept, geen bijpassende verrichtingscode. |

Voor de geselecteerde ZA-afleidingen retourneerde T-Rex `active=true` en `authorized=false`. De API-documentatie verklaart `authorized` niet; behandel deze codes daarom als kandidaten en bevestig hun gebruiksstatus bij DHD/NZa voordat ze voor declaratie of productie worden gebruikt.

De [activiteiten-ConceptMap](ConceptMap-pancreas-activiteiten.json) bevat daarnaast het direct bovenliggende SNOMED-concept `426808008` (endo-echografie van pancreas) als breder dan EUS-FNB, en de directe ERCP-kinderen `85201000146103` (metalen stent) en `85191000146100` (plastic stent) als specifieker. Het gekozen stenttype en de locatie moeten apart vaststaan; deze mappings schrijven geen behandeling voor. De DHD-ZA-afleidingen voor deze kinderen en de ouder zijn dezelfde reeds opgenomen ZA-codes; er is geen extra ZA-hiërarchie verondersteld. Bij samengestelde beeldvormings- en responsactiviteiten is een hiërarchierelatie met één procedurecomponent niet automatisch een relatie met de volledige activiteit; daarom zijn die kinderen niet automatisch toegevoegd.

## Bronnen en reproduceerbaarheid

- DHD T-Rex: zoek in de diagnosethesaurus met `thesaurus=1`, in de verrichtingenthesaurus met `thesaurus=2`; haal detail en afleidingen op via `/api/concept/{conceptId}`. Zoekdatum: 2026-11-27. Zie [dhd-trex-api.md](../../.github/skills/dhd-trex-api.md).
- NLM Clinical Tables LOINC API: <https://clinicaltables.nlm.nih.gov/api/loinc_items/v3/search>. De LOINC-code en display zijn per gekozen code opgevraagd; de API-response leverde geen releaseversie voor de codeset.
- Code-system-URI's: SNOMED CT `http://snomed.info/sct`; LOINC `http://loinc.org`; ICD-10-NL `http://hl7.org/fhir/sid/icd-10-nl`; NZa Zorgactiviteiten `urn:oid:2.16.840.1.113883.2.4.3.27.15.5`. De ICD-10-NL- en ZA-identificaties zijn gecontroleerd tegen de openbare RIVO-Noord [ValueSet-CodeSystems.json](https://raw.githubusercontent.com/RIVO-Noord/zorgviewer-ig/08ccd7638a975175fec2c81b45dfbcd5065bd3c2/input/vocabulary/ValueSet-CodeSystems.json).
- Mappingresources: `ConceptMap-pancreas-diagnoses.json`, `ConceptMap-pancreas-observaties.json` en `ConceptMap-pancreas-activiteiten.json`.

Alle mappingresources blijven `draft`/`experimental`. Klinische terminologie-experts moeten de inexacte en bredere relaties controleren; volledige FHIR-profielvalidatie is niet uitgevoerd.
