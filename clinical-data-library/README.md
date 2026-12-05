# Clinical Data Library

This directory contains openly available and synthetic clinical datasets for clinical programming, statistical analysis, and AI development.

## Directory Structure

- `CDISC_Pilot`: SDTM and ADaM datasets.
- `Gilead_Clinical`: Synthetic clinical trial datasets.
- `NIHPO_Synthetic`: Synthetic clinical trial data.
- `Pharmacovigilance`: Drug safety and adverse event datasets.
- `Real_World_Data`: Publicly accessible de-identified clinical datasets.

## Data Formats

SAS, XPT, CSV, TXT, RDS, and Parquet. For CDISC Pilot 01, the original XPT files are provided; CSV copies are omitted because CDISC's terms prohibit altering the data.

## Intended Use

- SAS and R programming practice.
- Clinical data management.
- SDTM and ADaM mapping.
- Clinical trial analysis.
- PROC SQL and DATA step exercises.
- LLM development and validation.

## Dataset Catalogue

See [`CDISC_Pilot/catalog.csv`](CDISC_Pilot/catalog.csv) for the CDISC Pilot 01 dataset inventory, source URLs, download date, license terms, file sizes, checksums, and validation results. The XPT files and study-specific notes are in [`CDISC_Pilot/CDISC_Pilot_01`](CDISC_Pilot/CDISC_Pilot_01).

## Data Governance

Every dataset must include its original source URL, licence, description, and download date. Dataset-specific terms must be followed. CDISC Pilot 01 is distributed with attribution under CDISC's custom Terms of Use; it is not presented as a standard open-source license. Those terms prohibit fee-based distribution, redistribution without CDISC attribution, and modifying or altering the data. See the study README for the source disclaimer.

Do not upload identifiable patient information or restricted clinical trial data.

## Important

This repository is intended for educational, research, and software development purposes. Dataset-specific licence terms must be followed.
