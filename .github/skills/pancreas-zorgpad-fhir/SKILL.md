---
name: pancreas-zorgpad-fhir
description: Zet een Nederlandstalig narratief zorgpad om naar traceerbare HL7 FHIR CPG-artefacten, met expliciete klinische en technische reviewpunten.
---

# Narratief zorgpad naar FHIR CPG-artefacten

Gebruik deze skill wanneer de gebruiker een narratief zorgpad, in het bijzonder het regionale zorgpad pancreascarcinoom, wil modelleren als HL7 FHIR-artefacten. De bron is leidend; maak geen patiëntspecifiek behandelplan en geef geen nieuw medisch advies.

## Bronnen en versiebeheer

- Inspecteer eerst de volledige opgegeven Markdown-bron en de projectconfiguratie, bestaande FHIR-resources, canonieke URL-basis, FHIR-versie, IG-package en validatiecommando's. Volg bestaande projectconventies.
- De standaardbron in deze workspace is `pancreas/Versie_0_99_Werkbestand_Zorgpad_TTNNO_Pancreas.md`.
- Lees de HL7 CPG Recommendations AI-bundel via <http://build.fhir.org/ig/HL7/cqf-recommendations/en/ai.zip>. Gebruik `index.md` eerst om de taak en formele publicatieversie te bepalen, daarna de relevante profiel-, resource- en voorbeeldbestanden uit de ZIP (vooral de `*.ai.md` bestanden). Deze bundel beschrijft CPG IG v3.0.0-ballot op FHIR R4 (4.0.1); de continuous build/ballot is veranderlijk en niet hetzelfde als een definitieve publicatie.
- Als de ZIP niet beschikbaar is, meld dit expliciet en gebruik de bereikbare officiële CPG-on-FHIR documentatie als uitgangspunt. Volg altijd de FHIR-/CPG-versie uit de projectconfiguratie als die bestaat. Als projectconfiguratie of gebruikersdoel strijdig is met de ZIP-versie of geen passende canonieke URL-basis bevat, vraag om bevestiging voordat je publiceerbare artefacten maakt; conceptuele analyse en mapping mogen wel met gemarkeerde open punten.
- Relevante documentatie buiten de AI-bundel: <https://build.fhir.org/ig/HL7/cqf-recommendations/> en de CPG-secties [Profiles](https://build.fhir.org/ig/HL7/cqf-recommendations/profiles.html), [Terminology](https://build.fhir.org/ig/HL7/cqf-recommendations/terminology.html), [Computable guideline artifacts](https://build.fhir.org/ig/HL7/cqf-recommendations/documentation-approach-04-05-computable-guideline-artifacts.html), [CPG Plan](https://build.fhir.org/ig/HL7/cqf-recommendations/documentation-approach-12-03-cpg-plan.html) en [Common Pathway](https://build.fhir.org/ig/HL7/cqf-recommendations/documentation-approach-12-06-cpg-common-pathway.html).

## Werkwijze

1. **Inventariseer de bron.** Leg versie, datum, status, hoofdstukken, tabellen, bijlagen, voetnoten en figuurverwijzingen vast. Gebruik hoofdstuk- en paragraafnummers als traceerbare bronlocaties. Behandel tekst, tabellen en bijlagen als bron; sla beeldinhoud niet stilzwijgend over.
2. **Scheid aanbevelingen van context.** Classificeer elk relevant fragment als aanbeveling/actie, conditie of doelgroep, timing, uitzondering/contra-indicatie, rol/verantwoordelijkheid, workflow/overdracht, meetgegeven, achtergrond, contactinformatie of redactionele notitie. Alleen klinische aanbevelingen en expliciet vastgelegde voorwaarden worden computable logica.
3. **Maak eerst een mapping en onzekerhedenlijst.** Koppel iedere kandidaat aan het exacte bronfragment en noteer ontbrekende gegevens, tegenstrijdigheden, dubbelingen, onduidelijke terminologie en status (bijvoorbeeld concept of wens). Verzin geen oplossing; laat tegenstrijdige bronpassages naast elkaar staan en vraag om klinische besluitvorming.
4. **Selecteer proportionele artefacten.** Modelleer alleen artefacten die de bron en het beoogde gebruik ondersteunen. Voor ieder geselecteerd actiegericht advies modelleer je standaard een gekoppelde `CPGRecommendationDefinition` en `CPGComputableActivityDefinition`; leg alleen bij een gemotiveerde uitzondering uit waarom een advies geen afzonderlijke activiteit krijgt. Leg de keuze en uitsluitingen vast voordat je een grote set bestanden genereert.
5. **Genereer conceptartefacten.** Gebruik projectconventies: bestaande FSH/SUSHI-workflow indien aanwezig, anders geldige FHIR JSON. Gebruik consistente ids, versie-, status-, datum- en provenance-informatie waar onderbouwd. Maak passende `ValueSet`s voor de activiteitencodes en neem iedere `ActivityDefinition.code` op in ten minste één inhoudelijk passende `ValueSet`. Hergebruik standaardterminologie alleen als de betekenis voldoende onderbouwd is; gebruik anders herkenbare lokale conceptcodes met een expliciete lokale `CodeSystem`. Gebruik geen nep-canonicals, fictieve standaardcodes of lege placeholders die als publiceerbare resources kunnen worden gelezen.
6. **Valideer en rapporteer.** Voer de bestaande FHIR validator/build uit als die beschikbaar is. Controleer daarnaast de keten pathway → strategie → aanbeveling → activiteit, de canonicals/references en dat iedere `ActivityDefinition.code` in de bedoelde `ValueSet` voorkomt. Rapporteer structuur-, profiel-, terminologie- en referentiefouten afzonderlijk van inhoudelijke onzekerheden. Een technisch geldige resource bewijst geen klinische juistheid.

## CPG-modelleringsregels

- Gebruik de toepasselijke CPG-profielen in de vastgestelde versie, waaronder `CPGPathwayDefinition` voor longitudinale padstructuur, `CPGStrategyDefinition` voor samenhangende strategieën, `CPGRecommendationDefinition` voor herbruikbare event-condition-action-aanbevelingen en `CPGComputablePlanDefinition` als gemeenschappelijke basis. Controleer hun exacte constraints in de corresponderende `StructureDefinition-*.ai.md`-bestanden; baseer conformance niet alleen op deze samenvatting.
- Gebruik `CPGComputableActivityDefinition` of een passende specifiekere ActivityDefinition-profile voor een herbruikbare activiteit waar nodig. Een activity definition beschrijft de activiteit vóór die voor een patiënt wordt voorgesteld; de patiëntspecifieke aanvraag is een afzonderlijke resource. Definieer geen medicatievoorschrift, dosering, procedure-instructie of order tenzij de bron die details expliciet en ondubbelzinnig bevat en het gekozen FHIR-model dit ondersteunt.
- Modelleer de keten expliciet: pathway verwijst naar strategieën, strategieën naar aanbevelingen, en iedere actiegerichte aanbeveling naar de passende `ActivityDefinition`. Maak voor de daadwerkelijk beschreven activiteiten een of meer thematisch passende `ValueSet`s. Elke `ActivityDefinition.code` moet opgenomen zijn in ten minste één passende `ValueSet`; groepeer codes naar betekenisvol domein en neem ze niet automatisch in iedere set op. Als de bron onvoldoende basis biedt voor een code of activiteit, behoud die onzekerheid in de mapping en verzin geen klinische of terminologische inhoud.
- Gebruik `Library`/CQL alleen voor logica die expliciet uit de bron afleidbaar is. Maak voorwaarden, tijdsintervallen, inclusies, exclusies en gegevensvereisten zichtbaar. Houd onbekend, ontbrekend, niet verricht en negatief van elkaar onderscheiden; behandel ontbrekende informatie niet als een negatieve bevinding.
- Gebruik passende standaardterminologie voor activiteitencodes wanneer de bron en beoogde betekenis dit voldoende ondersteunen. Anders zijn expliciet lokale conceptcodes in een lokale `CodeSystem` toegestaan; label ze als lokaal en ongevalideerd en maak geen onbevestigde `ConceptMap`s. `ValueSet`s groeperen de gebruikte activiteitencodes en vervangen geen terminologische beoordeling.
- Een `CarePlan` is patiëntspecifiek; gebruik dit niet als container voor een generiek zorgpad. Evenzo zijn patiëntgebonden aanvragen, observaties, episodes en uitgevoerde gebeurtenissen geen generieke guideline-definities. Houd definitie, voorstel/aanvraag en werkelijk uitgevoerde zorg gescheiden.
- Maak alleen een `ImplementationGuide`-pakket wanneer de gebruiker dat vraagt of de repository al een IG-project is. Voeg geen extra profielen, measures, questionnaires, CDS Hooks, SMART-configuratie of patiëntresources toe zonder concrete bronbehoefte.
- Neem organisatieafspraken, verantwoordelijkheden, overdrachtsmomenten en tijdsnormen op als pathway-structuur of aanbevelingen wanneer ze relevant zijn; modelleer lokale logistiek niet automatisch als universele klinische beslislogica.
- Bewaar de normatieve kracht van de brontekst: “overweeg”, “bij voorkeur”, “streef” en “moet” zijn niet uitwisselbaar. Maak aanbevelingen niet sterker of zwakker dan de bron.
- De pancreasbron is versie 0.99 CONCEPT en bevat redactionele notities en mogelijk afwijkende intervallen of dubbelingen. Behoud die onzekerheid; maak een conceptstatus passend bij de bron en eis inhoudelijke beoordeling door bevoegde pancreaszorgprofessionals vóór implementatie of publicatie.

## Veiligheid en traceerbaarheid

- Verwerk alleen zorgpad-/richtlijninhoud. Vraag niet om patiëntidentificeerbare gegevens; voeg die niet toe aan artifacts, voorbeelden, tests of logs.
- Koppel elk gegenereerd artefact aan een bronhoofdstuk/paragraaf en een korte onderbouwing. Neem in een mappingbestand per aanbeveling de bronlocatie, artefact-id, modelkeuze, eventuele omzetting en open vragen op.
- Behoud exacte klinische betekenis, getallen, eenheden, tijdsankers, voorwaarden en uitzonderingen. Normaliseer taal alleen als de betekenis niet verandert. Noteer afwijkende bronfragmenten letterlijk of verwijs er precies naar.
- Voeg menselijke reviewpunten toe voor ten minste: klinische inhoud, workflow-eigenaarschap, terminologie, FHIR-profielconformiteit en publicatiestatus. Markeer ongevalideerde logica en artefacten nadrukkelijk als concept.

## Verwachte oplevering

Lever, passend bij de vraag en repositoryconventies:

1. FHIR-resourcebestanden of FSH-bronbestanden voor de geselecteerde artefacten.
2. Voor actiegerichte aanbevelingen: gekoppelde `CPGRecommendationDefinition`- en `CPGComputableActivityDefinition`-resources, plus passende `ValueSet`s waarin de gebruikte activiteitencodes zijn opgenomen. Documenteer eventuele gemotiveerde uitzonderingen.
3. Een traceability/mapping-overzicht met bronlocaties, artefactkoppelingen en gebruikte FHIR-profielen/versies.
4. Een reviewlijst met conflicten, ontbrekende beslisregels, aannames die níet gemaakt zijn en benodigde klinische/terminologische besluiten.
5. Validatieresultaten met exacte commando's en eventuele niet-uitgevoerde checks.

Gebruik de validatie-/reviewchecklists en de voorbeelden in de gekozen CPG IG-versie. Controleer minimaal resource-type en profile-conformance, interne references/canonicals, de aanbeveling-naar-activiteit-koppelingen, activiteitencode-lidmaatschap in de bijbehorende `ValueSet`s, terminologie, afhankelijke artifacts en eventuele CQL/library data requirements. Rapporteer ook welke lokale data mappings, runtime-integratie en workflowafspraken buiten de gegenereerde knowledge artifacts blijven.

Begin met analyse en mapping; genereer geen grote batch definitieve artefacten voordat onopgeloste klinische conflicten en ontbrekende basiskeuzes zichtbaar zijn. Als de gebruiker expliciet om conceptbestanden vraagt, maak die met duidelijke conceptstatus en open punten in plaats van de taak onnodig te blokkeren.
