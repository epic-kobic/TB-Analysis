# TB-Analysis

This repository contains test beam data analysis software developed and maintained by the Korea Barrel Imaging Calorimeter group.
(This document is created as an example and will be updated.)

## Beam Test Analyses

| Beam Test | Facility | Date | Maintainer |
|---|---|---|---|
| [2407CERN](./2407CERN) | CERN PS T10 | July 2024 | jbok |
| [2503KEK](./2503KEK/) | KEK PF-AR TBL | March 2025 | jbok |
| [2507CERN](./2507CERN/) | CERN PS T10 | July 2025 | jbae |
| [2605KEK](./2605KEK/) | KEK PF-AR TBL | May 2026 | jbok |
| [2608CERN](./2608CERN/) | CERN PS T09 | August 2026 | jryu, bgseo |

The August 2026 [BICDAQ analysis](./2608CERN/BICDAQ/) covers Bulk and SFIL calorimeter calibration, energy reconstruction, and beam-detector QA.

## Repository Structure

Each beam test directory contains analysis software, configuration files, and documentation specific to the corresponding beam test.
(Reusable analysis tools may be shared across different beam tests.)

## Documentation

Each analysis directory should include a README.md describing:

- Overview and purpose of the analysis
- Maintainers
- Software requirements
- Input data and data location
- Analysis procedure and usage
- References and known issues, if applicable

## Contribution Guidelines

- Create a separate branch for development and updates.
- Submit a pull request for review before merging into the main branch.
- Update the relevant README.md when modifying the analysis procedure.
- Do not upload large raw data files or analysis output files to this repository.

## Raw data files
- It will be located in NPL server and KNU server. You will get access by contacting jbok.
