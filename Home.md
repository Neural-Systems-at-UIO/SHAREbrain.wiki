# SHAREbrain
[![Open in MATLAB Online](https://www.mathworks.com/images/responsive/global/open-in-matlab-online.svg)](https://matlab.mathworks.com/open/github/v1?repo=Neural-Systems-at-UIO/SHAREbrain&file=sharebrain_install.m) 

SHAREbrain is a workflow aimed to help researchers prepare data and metadata in a standardised manner for sharing via the EBRAINS Data &amp; Knowledge service

[Poster at FENS 2025](https://drive.google.com/file/d/1gYpa-w5NxsT3-31k1xSkk0G4R6g7ENYn/view?usp=sharing)

## Workflow Diagram
<img width="1579" alt="SHAREbrain workflow" src="https://github.com/user-attachments/assets/f1d35783-3940-4357-b240-6a302257b47d" >

https://github.com/user-attachments/assets/f1d35783-3940-4357-b240-6a302257b47d


## Getting Started

### Requirements
- MATLAB R2022b to R2024b (R2025a and later compatibility under testing)
  - Image Processing Toolbox (NANSEN)
  - Statistics and Machine Learning Toolbox (NANSEN) 
- Python 3.9 or later (Please refer to [this table](https://se.mathworks.com/support/requirements/python-compatibility.html) for an overview of versions compatible with your MATLAB release)

### Installation
Clone this repository and run:
```matlab
sharebrain_install
```
### Modules

NANSEN to NWB
1. [NANSEN](https://github.com/VervaekeLab/NANSEN/tree/dev) `branch: dev`
2. [NANSEN-SHAREbrain module](https://github.com/NansenModules/SHAREbrain)
3. [NANSEN-NWB module](https://github.com/NansenModules/NANSEN-NWB)

NANSEN to openMINDS / EBRAINS
1. [openMINDS-MATLAB](https://github.com/openMetadataInitiative/openMINDS_MATLAB)
2. [openMINDS-KG-Sync](https://github.com/ehennestad/openminds-kg-sync)
3. [openMINDS-MATLAB-GUIDE](https://github.com/ehennestad/openMINDS-MATLAB-GUI)
4. [EBRAINS_MATLAB](https://github.com/ehennestad/EBRAINS-MATLAB)


## Workflow Steps

1. [Create NANSEN project](Create-NANSEN-project)
Use NANSEN to create a project to manage your dataset, enabling you to enter metadata and standardise data both programmatically and interactively

1. [Add metadata](Add-metadata)
Add high-level metadata using the EBRAINS Metadata Wizard and experiment-specific data using NANSEN's metadata tables

1. [Convert and standardise data](Convert-and-standardise-data)
Convert data to NWB using NANSEN. This steps lets you interactively create NWB conversion pipelines using modular file adapters and conversion plugins.

1. [Organize data files in a BIDS-like manner](Organize-data-files-in-a-BIDS---like-manner)
1. [Request dataset curation](Request-dataset-curation)
1. [Upload data](Upload-data)


## Acknowledgements
This project is funded by the University of Oslo via the Hub-Node SHAREbrain
