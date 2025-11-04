#  Create a data conversion pipeline in NANSEN

An updated step-by-step tutorial is available in [Google Docs](https://docs.google.com/document/d/1L-mNvQndJAmCoKHh_3m2bU1brHJnXJ_U9yFflwdR_RA/edit?usp=sharing).

### Find variables of interest

1. Switch from Overview to File Viewer
1. Right click on a .mat file
1. Select “Create New Variable From File”
1. You get a pop-up window with drop down, Data Variable Selector
1. Pick the variable
1. Create New Variable

### File Adapter 

File adapters are used to read and convert variables. A NANSEN FileAdapater tutorial is located on
https://github.com/VervaekeLab/NANSEN/wiki/File-Adapter-Tutorial


### Convert to NWB

1. Go to Tools > Nwb > Configure NWB File
1. Select
   ```
   PrimaryGroupName = Acquisition
   NwbModule = base
   NeuroDataType = TimeSeries 
1. Go back to Overview session tables
1. Select session
1. Go to `Data > Nwb > Write NWB File`



# Convert data programmatically using PyNWB, MatNWB and or NeuroConv

Todo: Link to repositories

# Convert data using NWB Guide

Todo: Link to NWB Guide
