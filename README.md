
# Achtergrond

* https://build.fhir.org/ig/HL7/cqf-recommendations/
* https://drive.google.com/file/d/1Ydeio_u8XwUQ97VPlQC796MM2p5y5M4R/view?ct=1795788965670
* https://fevir.net/

# Markitdown

Gebruik markitdown om docx om te zetten

```
git clone https://github.com/microsoft/markitdown.git
cd markitdown
docker build -t markitdown:latest .
```

Run it
```
docker run --rm -i markitdown:latest < narrative.docx > output.md
```

# Notes

* FHIR R4 gebruik ai.zip
* "Kan je de valueset met alle standaardcodes splitsen per soort, dus voor Condition, Procedure en Observation?"

# Skills

Voor het omzetten van een narratief zorgpad naar traceerbare FHIR CPG-artefacten is de workspace-skill `zorgpad-to-fhir` beschikbaar onder `.github/skills/`.