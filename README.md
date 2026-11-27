
# Achtergrond

* https://build.fhir.org/ig/HL7/cqf-recommendations/
* https://drive.google.com/file/d/1Ydeio_u8XwUQ97VPlQC796MM2p5y5M4R/view?ct=1795788965670

# Markitdown

Gebruik markitdown om docx om te zetten

```
git clone https://github.com/microsoft/markitdown.git
cd markitdown
docker build -t markitdown:latest .
```

Run it
```
docker run --rm -i markitdown:latest < Versie_0_99_Werkbestand_Zorgpad_TTNNO_Pancreas.docx > output.md
```

# Notes

* Terminology
    * dhd-rex-api
    * terminonogy.nictiz.nl via API
    * tx.fhir.org via API
* FHIR R4 gebruik ai.zip

# Skills

Voor het omzetten van het narratieve zorgpad naar traceerbare FHIR CPG-artefacten is de workspace-skill `pancreas-zorgpad-fhir` beschikbaar onder `.github/skills/`.