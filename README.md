# ELIADE Detector Data Analysis Framework

Computational pipeline for event-by-event processing, calibration, and validation of radiation detector data from complex multi-detector experimental systems.

## Experimental Systems

- **ELIADE**: Clover HPGe, BGO, CsI, CeBr detectors  
- **ELIFANT**: HPGe, BGO, LaBr, CeBr + Si DSSD  
- **ELIGANT**: neutron detector  

---

## Overview

The framework implements a complete workflow for:

- Event-by-event sorting from raw detector signals  
- Energy calibration of detector channels  
- Time calibration of detector channels  
- Data validation and consistency checks  
- Preparation of physics-ready datasets (TH1, TH2, JSON, etc.)  

Designed for high-resolution experiments requiring precise timing (ps range), accurate energy calibration, and complex detector correlations.

---

## Physics Context

The pipeline is used in nuclear spectroscopy experiments involving heterogeneous detector arrays.

Key challenges addressed:

- Time-coincident event reconstruction across multiple detectors  
- Energy calibration and drift correction  
- Background suppression and signal validation  
- Handling large-scale datasets with high event rates  

---

## Project Structure

- [EliadeSorting](https://github.com/barbes123/EliadeSorting) → event building and sorting  
- [py_calib](https://github.com/barbes123/py_calib) → calibration routines (energy, timing)  
- [EliadeManual](https://github.com/barbes123/EliadeManual) → detailed documentation and workflow  

- Analysis configuration repositories → experiment-specific processing:
  - https://github.com/barbes123/onlineAnalysis  
  - https://github.com/barbes123/onlineEligant  
  - https://github.com/barbes123/onlineEliade  

---

## Methodology

### 1. Event Sorting
- Reconstruction of detector events from ROOT data  
- Coincidence matching across detector channels  
- Filtering of invalid or noisy signals  

### 2. Calibration
- Energy calibration using reference peaks  
- Channel alignment and correction  
- Stability monitoring over time  

### 3. Validation
- Cross-detector consistency checks  
- Verification of reconstructed physical observables  
- Identification of systematic effects  

---

## Validation Approach

The correctness of the pipeline is verified through:

- Calibration against known reference sources  
- Stability of energy and timing distributions  
- Cross-detector consistency checks  
- Identification of systematic uncertainties  

---

## Example Workflow

1. Load raw detector data  
2. Run sorting algorithm to reconstruct events  
3. Apply calibration parameters  
4. Validate output distributions (energy spectra, timing)  
5. Export processed dataset for physics analysis  

---

## Requirements

- Python 3.x  
- NumPy, SciPy  
- CERN ROOT  

---

## Results / Applications

- Used in real experimental campaigns at nuclear physics facilities  
- Supports detector performance optimization and physics data analysis  
- Enables reproducible validation of experimental datasets  

---

## Notes

This code reflects real experimental workflows and is intended for research use.  
Some components may depend on experiment-specific configurations.

---

## Author

Dmitry Testov  
