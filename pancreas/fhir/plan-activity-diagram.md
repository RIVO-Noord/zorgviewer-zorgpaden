# Pancreaszorgpad: PlanDefinitions en ActivityDefinitions

Dit diagram toont alle 18 PlanDefinitions en 11 ActivityDefinitions in deze map. Een doorgetrokken pijl is een `action.definitionCanonical`-verwijzing; een gestippelde pijl wijst naar een actie zonder afzonderlijke definitieverwijzing. De labels tussen haakjes zijn resource-id's.

Het diagram toont de structuur van de definities, **geen volledig klinisch beslisschema of patiëntspecifiek behandelplan**. De strategie bevat daarnaast tijdsrelaties voor responsbeoordeling na 2, 4 en 6 maanden; de gekoppelde voorwaarden zijn niet uitvoerbaar. Alle resources zijn concept en vereisen klinische en technische beoordeling.

```mermaid
flowchart LR
    P_regionaal_pancreaszorgpad["Regionaal zorgpad pancreastumoren<br/>(regionaal-pancreaszorgpad)"]

    P_pancreas_diagnostiek_verwijzing["Diagnostiek en regionale verwijzing<br/>(pancreas-diagnostiek-verwijzing)"]
    P_pancreas_biliaire_drainage["Biliaire drainage<br/>(pancreas-biliaire-drainage)"]
    P_pancreas_systeemtherapie_lapc["Systeemtherapie en lokaal gevorderd pancreascarcinoom<br/>(pancreas-systeemtherapie-lapc)"]
    P_pancreas_operatieve_behandeling["Operatieve behandeling<br/>(pancreas-operatieve-behandeling)"]
    P_pancreas_nazorg_en_symptoomzorg["Nazorg en symptoomgerichte ondersteuning<br/>(pancreas-nazorg-en-symptoomzorg)"]
    P_pancreas_coordinatie_van_zorg["Coördinatie van zorg<br/>(pancreas-coordinatie-van-zorg)"]

    P_pancreas_beeldvormingsadvies["Pancreasbeeldvorming volgens regionaal protocol<br/>(pancreas-beeldvormingsadvies)"]
    P_pancreas_eus_advies["EUS met FNB volgens indicatie<br/>(pancreas-eus-advies)"]
    P_pancreas_mdo_beoordeling["Regionale pancreas-MDO-beoordeling<br/>(pancreas-mdo-beoordeling)"]
    P_pancreas_ercp_na_ct["ERCP na CT-abdomen<br/>(pancreas-ercp-na-ct)"]
    P_pancreas_alternatieve_drainage["Alternatieve biliaire drainage na ERCP<br/>(pancreas-alternatieve-drainage)"]
    P_pancreas_systeemtherapieplanning["Besluitvorming over systeemtherapie<br/>(pancreas-systeemtherapieplanning)"]
    P_pancreas_responsbeoordeling["Responsbeoordeling tijdens systeemtherapie<br/>(pancreas-responsbeoordeling)"]
    P_pancreas_hpb_beoordeling["Beoordeling voor pancreaschirurgie<br/>(pancreas-hpb-beoordeling)"]
    P_pancreas_postoperatieve_followup["Postoperatieve follow-up<br/>(pancreas-postoperatieve-followup)"]
    P_pancreas_symptoomzorg["Beoordeling van pijn en ondersteuningsbehoefte<br/>(pancreas-symptoomzorg)"]
    P_pancreas_zorgoverdracht["Overdracht van zorg tussen centra<br/>(pancreas-zorgoverdracht)"]

    A_pancreas_staging_imaging["Pancreas-stadiëringsbeeldvorming<br/>(pancreas-staging-imaging)"]
    A_pancreas_eus_fnb["EUS met FNB<br/>(pancreas-eus-fnb)"]
    A_pancreas_mdo_review["Regionale pancreas-MDO-beoordeling<br/>(pancreas-mdo-review)"]
    A_pancreas_ercp_after_ct["ERCP na CT-abdomen<br/>(pancreas-ercp-after-ct)"]
    A_pancreas_alternative_biliary_drainage["Alternatieve biliaire drainage<br/>(pancreas-alternative-biliary-drainage)"]
    A_pancreas_systemic_therapy_planning["Besluitvorming over systeemtherapie<br/>(pancreas-systemic-therapy-planning)"]
    A_pancreas_response_assessment["Responsbeoordeling tijdens systeemtherapie<br/>(pancreas-response-assessment)"]
    A_pancreas_hpb_surgical_assessment["Beoordeling voor pancreaschirurgie<br/>(pancreas-hpb-surgical-assessment)"]
    A_pancreas_postoperative_followup["Postoperatieve follow-up<br/>(pancreas-postoperative-followup)"]
    A_pancreas_symptom_care["Beoordeling van pijn en ondersteuningsbehoefte<br/>(pancreas-symptom-care)"]
    A_pancreas_care_transition["Overdracht van zorg tussen centra<br/>(pancreas-care-transition)"]

    N_verwijzing["Verwijzing en beoordeling van verdenking"]
    N_baseline["Besluitvorming en baseline vóór systeemtherapie"]
    N_start["Start systeemtherapie<br/>(conceptueel tijdsanker)"]
    N_resectie["Pancreasresectie in pancreascentrum"]
    N_ablatie["Lokale ablatie"]
    N_informatie["Informatieoverdracht en bewaken van doorlooptijden"]
    N_evaluatie["Escalatie en jaarlijkse evaluatie"]

    P_regionaal_pancreaszorgpad --> P_pancreas_diagnostiek_verwijzing
    P_regionaal_pancreaszorgpad --> P_pancreas_biliaire_drainage
    P_regionaal_pancreaszorgpad --> P_pancreas_systeemtherapie_lapc
    P_regionaal_pancreaszorgpad --> P_pancreas_operatieve_behandeling
    P_regionaal_pancreaszorgpad --> P_pancreas_nazorg_en_symptoomzorg
    P_regionaal_pancreaszorgpad --> P_pancreas_coordinatie_van_zorg

    P_pancreas_diagnostiek_verwijzing --> P_pancreas_beeldvormingsadvies
    P_pancreas_diagnostiek_verwijzing --> P_pancreas_eus_advies
    P_pancreas_diagnostiek_verwijzing --> P_pancreas_mdo_beoordeling
    P_pancreas_diagnostiek_verwijzing -.-> N_verwijzing
    P_pancreas_biliaire_drainage --> P_pancreas_ercp_na_ct
    P_pancreas_biliaire_drainage --> P_pancreas_alternatieve_drainage
    P_pancreas_systeemtherapie_lapc --> P_pancreas_systeemtherapieplanning
    P_pancreas_systeemtherapie_lapc -->|"na 2 maanden"| P_pancreas_responsbeoordeling
    P_pancreas_systeemtherapie_lapc -->|"na 4 maanden"| P_pancreas_responsbeoordeling
    P_pancreas_systeemtherapie_lapc -->|"na 6 maanden, LAPC"| P_pancreas_responsbeoordeling
    P_pancreas_systeemtherapie_lapc -.-> N_baseline
    P_pancreas_systeemtherapie_lapc -.-> N_start
    P_pancreas_operatieve_behandeling --> P_pancreas_hpb_beoordeling
    P_pancreas_operatieve_behandeling -.-> N_resectie
    P_pancreas_nazorg_en_symptoomzorg --> P_pancreas_postoperatieve_followup
    P_pancreas_nazorg_en_symptoomzorg --> P_pancreas_symptoomzorg
    P_pancreas_nazorg_en_symptoomzorg -.-> N_ablatie
    P_pancreas_coordinatie_van_zorg --> P_pancreas_zorgoverdracht
    P_pancreas_coordinatie_van_zorg -.-> N_informatie
    P_pancreas_coordinatie_van_zorg -.-> N_evaluatie

    P_pancreas_beeldvormingsadvies --> A_pancreas_staging_imaging
    P_pancreas_eus_advies --> A_pancreas_eus_fnb
    P_pancreas_mdo_beoordeling --> A_pancreas_mdo_review
    P_pancreas_ercp_na_ct --> A_pancreas_ercp_after_ct
    P_pancreas_alternatieve_drainage --> A_pancreas_alternative_biliary_drainage
    P_pancreas_systeemtherapieplanning --> A_pancreas_systemic_therapy_planning
    P_pancreas_responsbeoordeling --> A_pancreas_response_assessment
    P_pancreas_hpb_beoordeling --> A_pancreas_hpb_surgical_assessment
    P_pancreas_postoperatieve_followup --> A_pancreas_postoperative_followup
    P_pancreas_symptoomzorg --> A_pancreas_symptom_care
    P_pancreas_zorgoverdracht --> A_pancreas_care_transition

    classDef pathway fill:#dcecff,stroke:#31669a,color:#122a42
    classDef strategy fill:#e4f3e7,stroke:#438350,color:#183d20
    classDef recommendation fill:#fff1d9,stroke:#a36c19,color:#49320b
    classDef activity fill:#ece7fa,stroke:#6f55a3,color:#302047
    classDef narrative fill:#f5f5f5,stroke:#777,color:#333,stroke-dasharray: 5 5
    class P_regionaal_pancreaszorgpad pathway
    class P_pancreas_diagnostiek_verwijzing,P_pancreas_biliaire_drainage,P_pancreas_systeemtherapie_lapc,P_pancreas_operatieve_behandeling,P_pancreas_nazorg_en_symptoomzorg,P_pancreas_coordinatie_van_zorg strategy
    class P_pancreas_beeldvormingsadvies,P_pancreas_eus_advies,P_pancreas_mdo_beoordeling,P_pancreas_ercp_na_ct,P_pancreas_alternatieve_drainage,P_pancreas_systeemtherapieplanning,P_pancreas_responsbeoordeling,P_pancreas_hpb_beoordeling,P_pancreas_postoperatieve_followup,P_pancreas_symptoomzorg,P_pancreas_zorgoverdracht recommendation
    class A_pancreas_staging_imaging,A_pancreas_eus_fnb,A_pancreas_mdo_review,A_pancreas_ercp_after_ct,A_pancreas_alternative_biliary_drainage,A_pancreas_systemic_therapy_planning,A_pancreas_response_assessment,A_pancreas_hpb_surgical_assessment,A_pancreas_postoperative_followup,A_pancreas_symptom_care,A_pancreas_care_transition activity
    class N_verwijzing,N_baseline,N_start,N_resectie,N_ablatie,N_informatie,N_evaluatie narrative
```

**Legenda:** blauw = pathway-PlanDefinition; groen = strategie-PlanDefinition; geel = aanbevelings-PlanDefinition; paars = ActivityDefinition; gestippeld = actie zonder definitieverwijzing.

De resource-id's verwijzen naar de gelijknamige `PlanDefinition-*.json`- en `ActivityDefinition-*.json`-bestanden in deze map. Zie [bronmapping](source-mapping.md) voor de herkomst en beperkingen.
