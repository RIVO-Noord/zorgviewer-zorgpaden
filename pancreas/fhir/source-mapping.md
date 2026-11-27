# FHIR-conceptmapping zorgpad pancreas

## Scope en status

- Bron: `Versie_0_99_Werkbestand_Zorgpad_TTNNO_Pancreas.md` (versie 0.99 CONCEPT).
- Canonieke basis: `http://rivo-noord.nl/fhir` (door de gebruiker opgegeven).
- Doelmodel: FHIR R4 4.0.1 met HL7 CPG IG 3.0.0-ballot, conform de aangeleverde `en/ai.zip`.
- Alle resources hebben `status = draft` en `experimental = true`. Dit is een eerste, beschrijvende modellering en geen gevalideerde implementatie.

## Bron naar resources

| Bron | Resource | Modellering en begrenzing |
| --- | --- | --- |
| Introductie en hoofdstukken 1-11 | `PlanDefinition/regionaal-pancreaszorgpad` | CPGPathwayDefinition met zes verwijzingen naar deelstrategieën. De actievolgorde is inhoudsstructuur en legt geen klinische volgorde of automatisch patiënttraject vast. |
| Hoofdstukken 1-3 en 5 | `PlanDefinition/pancreas-diagnostiek-verwijzing` plus `PlanDefinition/pancreas-beeldvormingsadvies`, `pancreas-eus-advies`, `pancreas-mdo-beoordeling` en bijbehorende `ActivityDefinition`-resources | CPGStrategyDefinition groepeert drie draft-aanbevelingen; deze verwijzen naar conceptactiviteittemplates. Indicaties en toepasselijkheid zijn niet uitvoerbaar gecodeerd. |
| Hoofdstuk 4 | `PlanDefinition/pancreas-biliaire-drainage`, aanbevelingen `pancreas-ercp-na-ct` en `pancreas-alternatieve-drainage`, met twee ActivityDefinitions | Behoudt CT-voor-ERCP en alternatieve drainage als narratieve voorwaarden; geen automatische selectie of timing. |
| Hoofdstukken 6 en 8 | `PlanDefinition/pancreas-systeemtherapie-lapc`, aanbevelingen `pancreas-systeemtherapieplanning` en `pancreas-responsbeoordeling`, met twee Task ActivityDefinitions | Geen geneesmiddelorders, patiëntselectie of computable timing. |
| Hoofdstuk 7 | `PlanDefinition/pancreas-operatieve-behandeling`, aanbeveling `pancreas-hpb-beoordeling` en ActivityDefinition `pancreas-hpb-surgical-assessment` | Beoordeling/voorbereiding, niet een operatieve order of indicatieregel. |
| Hoofdstukken 9 en 10 | `PlanDefinition/pancreas-nazorg-en-symptoomzorg`, aanbevelingen `pancreas-postoperatieve-followup` en `pancreas-symptoomzorg`, met twee Task ActivityDefinitions | Schema's en uitzonderingen blijven beschrijvend totdat klinische verschillen zijn afgestemd. |
| Hoofdstuk 11 | `PlanDefinition/pancreas-coordinatie-van-zorg`, aanbeveling `pancreas-zorgoverdracht` en ActivityDefinition `pancreas-care-transition` | Geen patiëntspecifieke verantwoordelijken, ontvangers of lokale workflow-instellingen. |
| Hoofdstukken 1-11 | `CodeSystem/pancreas-care-activity-codes` plus diagnostische, biliaire en behandeling/nazorg-`ValueSet`-resources | Lokale bronconceptcodes voor de `ActivityDefinition.code`-elementen; beschikbare standaardmappings staan afzonderlijk in de activiteiten-`ConceptMap`. |
| Hoofdstukken 1, 2, 6 en Appendix 4 | `CodeSystem/pancreas-diagnosis-codes` en `ValueSet/pancreas-diagnoses` | Lokale codes voor verdenking op pancreascarcinoom/periampullair proces, pancreascarcinoom, pancreascyste en de in de bron genoemde resectabiliteits-/ziekteclassificaties. Deze classificaties zijn niet gevalideerd als standaarddiagnoseterminologie. |
| Hoofdstukken 1, 2, 5, 6, 8 en Appendix 4 | `CodeSystem/pancreas-observation-codes` en `ValueSet/pancreas-relevante-observaties` | Lokale `Observation.code`-concepten voor WHO-performance status, CA 19-9, CEA, IgG4, bilirubine, lengte/gewicht, icterus/gewichtsverlies, tabaks-/alcohol-/drugsgebruik en expliciet genoemde radiologische/pathologische bevindingen. Geen patiëntwaarden, eenheden, referentiegebieden of uitvoerbare meetregels. |
| Diagnoses, meetgegevens, bevindingen en activiteiten in de voorgaande rijen | Drie `ConceptMap`-resources en `terminology-mapping.md` | DHD T-Rex is gebruikt voor diagnose-/verrichtingencodes; LOINC is afzonderlijk opgezocht via NLM Clinical Tables. Alleen toepasselijke matches zijn opgenomen; de relatie (`equivalent`, `wider`, `narrower`, `inexact` of `relatedto`) en beperkingen zijn vastgelegd. |
| Appendix 1 | `Questionnaire/ercp-eus-verwijzing` | Conceptformulier met de aangeleverde verwijsvragen en antwoordopties. Dit is geen QuestionnaireResponse. |
| Appendix 2-3 | Niet gemodelleerd | Namen, directe contactgegevens en personeelslijsten zijn niet in herbruikbare computable artifacts overgenomen. |
| Appendix 4 | Gedeeltelijk genoemd bij diagnostiek | Checklist is niet als gecodeerde questionnaire of computable data requirements gemodelleerd; terminologie en datamodel vereisen review. |
| Appendix 5 en afbeeldingen | Niet gemodelleerd | De flowchart is in deze run niet als machineleesbare bron ontsloten. Laat de inhoud door een domeinexpert controleren en expliciet aan hoofdstuk 11 koppelen. |

## Grenzen van de gegenereerde artifacts

De CPGRecommendationDefinition- en ActivityDefinition-resources zijn draft concepttemplates. Ze hebben geen computable applicability-conditions, data requirements of complete patiëntcontext; pas ze niet toe op patiënten en gebruik ze niet voor automatische orders. Activiteiten-, diagnose- en observatiecodes blijven lokale bronconcepten; de drie ConceptMaps leggen alleen gevonden standaardcoderingen vast. Partiële/inexacte mappings bewaren niet alle broninformatie en zijn geen gelijkwaardige vervangingen. De diagnose-ValueSet bevat mede ziekteclassificaties; de observatie-ValueSet beschrijft alleen concepten voor `Observation.code` en bevat geen meetresultaten. Zie `terminology-mapping.md` voor de volledige mappingstatus en herkomst.

Er zijn geen Library/CQL, medicatieorders of patiëntgebonden Requests aangemaakt. Een terminologische review blijft nodig, vooral voor inexacte en bredere mappings. De StrategyDefinition-acties verwijzen naar de geselecteerde recommendations; overige bronpassages blijven narratieve acties totdat de klinische decompositie is beoordeeld.

## Klinische en inhoudelijke reviewpunten

1. **Versie/datum:** documenttitel noemt versie 0.99 “november 2026”; het colofon vermeldt 19-06-2026. Bevestig welke datum als publicatiedatum hoort.
2. **LAPC-responsmomenten:** hoofdstuk 6 noemt herbeoordeling na 2 en 4 maanden; hoofdstuk 8 noemt eveneens 6 maanden. Een tabel in hoofdstuk 8 noemt FDG-PET na 8 weken, terwijl andere passages PET na 4 maanden noemen en ook 6 maanden in de responstabel staat. Deze momenten zijn niet samengevoegd.
3. **Postoperatieve controles:** hoofdstuk 9 noemt de eerste controle na 2 weken, controles per kwartaal in jaar 1 en vervolgens zes- en twaalfmaandelijks; dezelfde paragraaf noemt ook “2x chirurgische controle”. De precieze verhouding tussen deze afspraken is onduidelijk.
4. **Resectabiliteit:** de criteria in hoofdstuk 6 en de radiologische meet-/rapportagegrenzen in Appendix 4 zijn niet zonder klinische en radiologische validatie tot één beslisregel te reduceren.
5. **Status van aanbevelingen:** onderscheiden tussen vastgestelde regionale afspraak, voorkeur, overweging, streefnorm, wens en conceptnotitie voordat aanbevelingen naar computable logic gaan.
6. **Klinische terminologie:** CA 19-9/CA19.9, WHO-status, vaatbetrokkenheid, LAPC-subtypen, medicatieregimes, procedures en beeldvormingsmodaliteiten hebben terminologische/datamapping-review nodig voor eventuele uitvoerbare artifacts.
7. **Diagnose- en observatiecodes:** beoordeel alle relaties in `terminology-mapping.md`, met name `wider`/`inexact`-mappings. Controleer ook of ziekteclassificaties als diagnoses gecodeerd horen te worden of als afzonderlijke tumorstadium-/resectabiliteitsobservaties.
8. **Verwijsformulier:** controleer de antwoordopties en inform consent-velden van Appendix 1 tegen het huidige lokale formulier en privacy-/verwijsbeleid. De vragenlijst is alleen een formulierdefinitie.
9. **Workflow en eigenaarschap:** controleer of centra, hoofdbehandelaarschap, rolverdeling, contactroutes, Vecozo/XDS en MDO-planning nog actueel zijn. Deze lokale afspraken zijn niet als universele klinische regels behandeld.

## Validatiegrenzen

De JSON moet syntactisch geldig zijn en de interne canonicals moeten naar resources in deze map verwijzen. Een FHIR-validator/SUSHI-project en de afhankelijke IG-package zijn niet aanwezig in de repository. Daarom is CPG-profileconformance, terminology binding, CQL execution en runtime gedrag nog niet vastgesteld. De ballot-versie is bovendien geen definitieve gepubliceerde release.
