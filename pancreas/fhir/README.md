# Concept FHIR-artefacten — zorgpad pancreas

Deze map bevat een conceptuele eerste omzetting van het narratieve zorgpad. De resources hebben `status: draft` en zijn niet geschikt voor klinisch gebruik of automatische ordergeneratie.

## Bestanden

- `PlanDefinition-regionaal-pancreaszorgpad.json` — CPGPathwayDefinition.
- Zes `PlanDefinition-pancreas-*.json` deelplannen — CPGStrategyDefinition-resources.
- `PlanDefinition-pancreas-*-advies.json` en overige aanbevelingsbestanden — CPGRecommendationDefinition-resources gekoppeld aan hun ActivityDefinition.
- `ActivityDefinition-pancreas-*.json` — CPGComputableActivityDefinition-templates; aanvraagstatus en intent worden op draft/proposal gezet.
- [plan-activity-diagram.md](./plan-activity-diagram.md) — diagram van alle PlanDefinitions, ActivityDefinitions en hun definitieverwijzingen.
- `CodeSystem-pancreas-care-activity-codes.json` en drie `ValueSet-pancreas-*-activiteiten-activitydefinition-code.json` bestanden — lokale conceptcodes en bijbehorende sets voor `ActivityDefinition.code`.
- `CodeSystem-pancreas-diagnosis-codes.json` en `ValueSet-pancreas-diagnoses-condition-code.json` — lokale kandidaatconcepten voor diagnoses en ziekteclassificaties uit de bron.
- `CodeSystem-pancreas-observation-codes.json` en `ValueSet-pancreas-relevante-observaties-observation-code.json` — lokale `Observation.code`-concepten voor sociale anamnese, relevante meetgegevens en bevindingen uit de bron.
- `ConceptMap-pancreas-*.json` — conceptuele mappings naar SNOMED CT, LOINC, ICD-10-NL en NZa Zorgactiviteiten, waar een voldoende passende code beschikbaar is.
- `ValueSet-pancreas-standaardcodes-condition-code.json`, `ValueSet-pancreas-standaardcodes-procedure-code.json` en `ValueSet-pancreas-standaardcodes-observation-code.json` — standaarddoelcodes uit de drie ConceptMaps, opgesplitst per FHIR-element (`Condition.code`, `Procedure.code`, `Observation.code`), inclusief bredere, specifiekere en inexacte kandidaten.
- `ValueSet-pancreas-standaardcodes-procedure-code-diagnostisch.json` en `ValueSet-pancreas-standaardcodes-procedure-code-therapeutisch.json` — diagnostische en therapeutische verrichtingscodes; de Procedure-ValueSet verwijst naar beide. Generieke ERCP-codes kunnen in beide voorkomen.
- `CodeSystem-pancreas-contactcodes.json`, `ValueSet-pancreas-contacttypen-encounter-type.json` en `ValueSet-pancreas-afspraakdiensten-appointment-servicetype.json` — lokale kandidaatcontacttypen en planbare diensten, zonder patiëntgebonden contacten of afspraken.
- `ConceptMap-pancreas-contacten.json`, `ValueSet-pancreas-standaardcodes-encounter-type.json`, `ValueSet-pancreas-encounter-class.json`, `ValueSet-pancreas-standaardcodes-appointment-servicetype.json` en `ValueSet-pancreas-standaardcodes-appointment-appointmenttype.json` — kandidaatcoderingen voor `Encounter.type`, `Encounter.class`, `Appointment.serviceType` en `Appointment.appointmentType`. Op verzoek zijn ActEncounterCode-klassen ook kandidaat voor de typevelden; de veldbetekenissen blijven verschillend en voor het afspraaktype geldt een preferred FHIR-binding met HL7 v2-0276. MDO wordt niet automatisch als patiëntcontact beschouwd.
- `ValueSet-pancreas-standaardcodes.json` — overkoepelende inventaris van de resource- en contactspecificaties.
- `terminology-mapping.md` — overzicht van gevonden mappings, niet-toepasselijke systemen, onzekere/partiële matches en API-bronnen.
- `Questionnaire-ercp-eus-verwijzing.json` — formulierdefinitie naar Appendix 1.
- `source-mapping.md` — bronkoppelingen, scope en klinische reviewpunten.

Canonicals gebruiken de door de gebruiker opgegeven basis `http://rivo-noord.nl/fhir`. Resourceversie `0.1.0` duidt deze conceptuele export aan; de bron zelf is versie 0.99 CONCEPT. De resources volgen de profielnamen uit HL7 CPG IG 3.0.0-ballot (FHIR R4 4.0.1).

De bestandsnaam, FHIR `ValueSet.name`, `id` en canonieke URL vermelden het bedoelde element wanneer de set voor één element is bedoeld. De overkoepelende standaardcodeset heeft meerdere doelen en daarom geen element in de naam. De eerder gebruikte id's en canonieke URL's zijn gewijzigd; externe gebruikers moeten verwijzingen migreren.

De aanbevelingen en activiteiten zijn concepttemplates. `action.condition` bevat alleen beschrijvingen zonder uitvoerbare expressie; `language: text/cql` is een aanduiding voor beoogde logica en er is geen CQL of Library. Een ontbrekende expressie betekent niet dat een actie altijd toepasselijk is. Pas de resources niet toe op patiënten en gebruik ze niet voor automatische orders. De strategie voor systeemtherapie legt 2-, 4- en 6-maandsrelaties vast ten opzichte van een conceptuele startactie; koppeling aan de werkelijke start en bronverschillen vereisen review. Zie de [voorwaarden- en timingmapping](./source-mapping.md#voorwaarden-vertakkingen-en-tijdsafspraken).

De domein-ValueSets bevatten lokale bronconcepten; de ConceptMaps leggen gevonden standaardcoderingen vast en markeren partiële/inexacte relaties. De gecombineerde standaardcodes-ValueSet is uitsluitend een inventaris: lidmaatschap bewijst geen equivalentie of geschiktheid voor een bepaald FHIR-element. Waar onderbouwd zijn ook directe bredere en specifiekere DHD-begrippen opgenomen; die zijn geen exacte vervanging en mogen niet zonder aanvullende gegevens worden toegepast. Niet ieder concept heeft een geldige code in elk terminologiestelsel; zie [terminology-mapping.md](./terminology-mapping.md) en laat mappings klinisch en terminologisch beoordelen. De diagnose-ValueSet bevat ook ziekteclassificaties, geen gevalideerde klinische terminologie. De observatie-ValueSet definieert alleen concepten voor `Observation.code`; er zijn geen patiëntgebonden Observations, waarden, eenheden of referentiegebieden gegenereerd. Er zijn geen medicatieorders of Library/CQL-logica gegenereerd. Zie [source-mapping.md](./source-mapping.md) voor de overige beperkingen en reviewpunten.
