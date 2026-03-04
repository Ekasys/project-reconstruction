# Cranial Measurements

This folder holds transcribed cranial measurements from the Smithsonian measurement sheet for the case.

## Source

- **Document:** `Artifacts/Measurements/82-012633 MEASUREMENT CHARTS DATED 05181983 (2).pdf`
- **Note:** Copy quality is poor; transcribe manually and double-check values.

## Template

Use `transcribed-measurements.csv` as the data entry template. Fill in:

- **measurement_id:** Short code (e.g. g-op, n-b, zy-zy).
- **name:** Full name of the measurement (e.g. maximum cranial length, nasion–bregma chord).
- **value_mm:** Numeric value in millimeters (or use value_deg for angles).
- **value_deg:** Leave empty unless the measurement is an angle (degrees).
- **notes:** Illegible, inferred, or source note.

Leave rows empty or delete unused rows. Add rows for any additional measurements on the sheet.

## Use in workflow

The main workflow document (`docs/Forensic-Skull-Reconstruction-Workflow.md`) uses this transcription to scale and morph the reference skull and to validate the final model (Section 6).
