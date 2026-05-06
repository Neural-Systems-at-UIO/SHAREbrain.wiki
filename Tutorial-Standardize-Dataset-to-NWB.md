# Standardize a dataset and export NWB files

This tutorial walks through a NANSEN workflow for turning the Bojarskaite 2025 example dataset into NWB files. It is based on the UiO SHAREbrain tutorial:

[NANSEN pipeline documentation example Bojarskaite 2025](https://www.uio.no/english/services/it/research/competency-hubs/sharebrain/subprojects/metadata/tutorial/)

## Requirements

- MATLAB R2022b to R2024b.
- NANSEN with the **Two Photon Imaging**, **NANSEN-NWB**, and **SHAREbrain** modules enabled.
- Optional project context: [Neural-Systems-at-UIO/SHAREbrain](https://github.com/Neural-Systems-at-UIO/SHAREbrain).

## Downloads

Before setting up the project, download:

1. **Toy dataset**
   - [hypertensionproject-data.zip](https://www.uio.no/english/services/it/research/competency-hubs/sharebrain/subprojects/metadata/tutorial/downloads/hypertensionproject-data.zip)
   - Unzip it into your data folder.
   - The tutorial refers to this location as:

```text
[data folder]/HypertensionProject
```

2. **Custom file adapters**
   - [+fileadapter.zip](https://www.uio.no/english/services/it/research/competency-hubs/sharebrain/subprojects/metadata/tutorial/downloads/+fileadapter.zip)
   - You will copy the unzipped `+fileadapter` package into the project folder in [Step 3](#step-3-find-variables-of-interest).

## Workflow

1. [Setup new project](#step-1-setup-new-project)
2. [Add data to the NANSEN project](#step-2-add-data-to-the-nansen-project)
3. [Find variables of interest](#step-3-find-variables-of-interest)
4. [Convert data into NWB](#step-4-convert-data-into-nwb)

## Step 1: Setup new project

### Create a new project

In MATLAB, run:

```matlab
nansen.createProject()
```

Then:

- Enter a short project name, for example `Bojars2025`.
- Select the root folder where the project should be saved.
- Click **Create New Project**.
- Continue to the next setup page.

The project folder will be:

```text
[root folder]/Bojars2025
```

<img src="images/sharebrain_metadata_tutorial/img1a.png" alt="Create a new NANSEN project" width="600">

### Select modules

Select:

- **Two Photon Imaging**
- **NANSEN-NWB**
- **SHAREbrain**

Then continue to data-location setup.

<img src="images/sharebrain_metadata_tutorial/img1b.png" alt="Select project modules" width="600">

## Step 2: Add data to the NANSEN project

### Add data locations

Add one root folder for raw data and one folder for processed output:

- **Rawdata**

```text
[data folder]/HypertensionProject
```

- **Processed**

```text
[data folder]/HypertensionProject/Processed
```

NANSEN can create the processed-data folder if it does not already exist.

<img src="images/sharebrain_metadata_tutorial/img2a.png" alt="Add raw and processed data locations" width="600">

### Specify data organization

Describe the subfolder structure of the dataset. Add these folder levels:

| Example folder | Folder type |
| --- | --- |
| `Labview` | `Other` |
| `2024-12-04_102815` | `Date` |
| `trial_001` | `Session` |

Add each row before continuing.

<img src="images/sharebrain_metadata_tutorial/img2b.png" alt="Specify data organization" width="600">

### Filter

Use **Show Filter Options...** to exclude folders that should not become sessions.

On the `trial_001` / `Session` row:

- Add `Preflight` to the exclusion list.
- Continue to the next page.

This prevents preflight acquisition folders from being detected as experimental sessions.

<img src="images/sharebrain_metadata_tutorial/img2c.png" alt="Open filter options" width="600">

<img src="images/sharebrain_metadata_tutorial/img2d.png" alt="Exclude preflight sessions" width="760">

### Detect data information

Use the folder names to fill in session information:

- **SubjectID**: leave blank.
- **SessionID**: choose **Select multiple folders...**.

Select both relevant folder levels, for example:

- `2025-10-24_135136`
- `trial_001`

Then confirm and continue.

<img src="images/sharebrain_metadata_tutorial/img3b.png" alt="Select folder levels for session identifiers" width="600">

> [!TIP]
> Use substring selection if only part of a folder name should be used. Use multiple folder levels when the session identifier should combine information from more than one folder.

### Session table

NANSEN should now show a session table with the detected sessions.

<img src="images/sharebrain_metadata_tutorial/img3g.png" alt="Generated session table" width="860">

## Step 3: Find variables of interest

This step adds custom variables from the dataset using file adapters.

### Install the custom file adapters

Unzip `+fileadapter.zip` and copy the `+fileadapter` package to:

```text
[project folder]/code/+[project name]/+fileadapter
```

For the example project name, this is:

```text
[root folder]/Bojars2025/code/+Bojars2025/+fileadapter
```

To locate the current project folder from MATLAB:

```text
Nansen > Change current folder > Current Project
```

### Load data file

Choose which file within each session should provide the new variables:

1. Switch from **Dataset Explorer** to **File Viewer**.
2. Right-click `Wheel.csv`.
3. Select **Create New Variable from File...**.

<img src="images/sharebrain_metadata_tutorial/img4b.png" alt="Create a variable from Wheel.csv" width="760">

### Choose variables

In **Data Variable Selector**, choose:

- `dt`
- `dist_tot`
- `avrg_speed_n_sec`

Click **Select**.

<img src="images/sharebrain_metadata_tutorial/img4c.png" alt="Select variables from the data file" width="640">

### Choose file adapter

In **Create New Variable**, use:

| Setting | Value |
| --- | --- |
| File name expression | `Wheel` |
| File adapter | `Wheel` |

Confirm the dialog to register the variables.

<img src="images/sharebrain_metadata_tutorial/img4d.png" alt="Choose the Wheel file adapter" width="430">

### Check variable

Inspect the registered custom variables from:

```text
Nansen > Configure > Variables
```

<img src="images/sharebrain_metadata_tutorial/img5b.png" alt="Inspect registered variables" width="860">

## Step 4: Convert data into NWB

### Configure NWB variables

Open:

```text
Tools > Nwb > Configure NWB File
```

Select **Show Custom Variables** and configure the custom variables:

| Field | Value |
| --- | --- |
| `PrimaryGroupName` | `Acquisition` |
| `NwbModule` | `behavior` |
| `NeuroDataType` | `BehavioralTimeSeries` |

Choose **Save and Close**.

<img src="images/sharebrain_metadata_tutorial/img5a.png" alt="Open NWB configuration" width="760">

<img src="images/sharebrain_metadata_tutorial/img5c.png" alt="Configure custom variables for NWB" width="640">

### Write NWB files

Return to **Dataset Explorer**.

1. Select the sessions to convert.
2. Run:

```text
Data > Nwb > Write NWB File
```

<img src="images/sharebrain_metadata_tutorial/img5e.png" alt="Write NWB files from selected sessions" width="760">

### Done

The NWB files are written to the processed data folder:

```text
[data folder]/HypertensionProject/Processed
```

<img src="images/sharebrain_metadata_tutorial/img5g.png" alt="Completed NWB export" width="860">

## Suggested checks

After writing the NWB files, check:

- The expected number of `.nwb` files was created.
- Each selected session has a corresponding NWB file.
- The custom wheel variables are present under the expected acquisition/behavior NWB location.
- A small sample file can be opened with your preferred NWB inspection tool.

These checks are worth doing because this tutorial exercises the main fragile points in the workflow: folder parsing, file-adapter registration, variable mapping, and NWB schema placement.
