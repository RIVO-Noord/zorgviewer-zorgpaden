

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

Voor het omzetten van het narratieve zorgpad naar traceerbare FHIR CPG-artefacten is de workspace-skill `pancreas-zorgpad-fhir` beschikbaar onder `.github/skills/`.