# Project Reconstruction

Forensic digital reconstruction of a human skull from limited historical evidence (photographs and cranial measurements), for 3D printing and use in facial reconstruction and identification.

## Case context

Cold case (1982); female victim; remains cremated without DNA. Evidence: four skull photographs (frontal, left lateral, underside, dentition) and a Smithsonian cranial measurement sheet. Goal: produce a scientifically defensible 3D skull model for a forensic facial reconstruction specialist.

## Repository layout

| Path | Contents |
|------|----------|
| **docs/** | [Forensic Skull Reconstruction Workflow](docs/Forensic-Skull-Reconstruction-Workflow.md) — full technical workflow and [docs README](docs/README.md) |
| **Artifacts/Request/** | [Initial Request](Artifacts/Request/Initial%20Request.txt) — formal specification for the workflow |
| **Artifacts/Images/** | Four skull photographs (frontal, left lateral, underside, teeth) |
| **Artifacts/Measurements/** | Smithsonian measurement sheet (PDF) |
| **measurements/** | [Transcription template](measurements/README.md) for cranial measurements (CSV) |

## Quick start

1. Read the workflow: [docs/Forensic-Skull-Reconstruction-Workflow.md](docs/Forensic-Skull-Reconstruction-Workflow.md)
2. Transcribe measurements from the Smithsonian PDF into `measurements/transcribed-measurements.csv`
3. Follow the workflow sections 1–7; use Section 8 for documentation at each step

## Documentation and admissibility

The workflow is written to support chain-of-custody, step-by-step documentation, and validation so the process remains admissible and scientifically transparent. See Section 8 and Section 9 of the workflow document.
