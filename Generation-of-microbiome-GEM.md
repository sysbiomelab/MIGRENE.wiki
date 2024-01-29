## Input data
Ensure you have the MIGRENE Toolbox installed. The tutorial assumes that the MIGRENE path has been set with `addpath(genpath("MIGRENE"))`. Make sure to set the paths to the microbiome catalog (`data`), reference metabolic model (`mat`), the directory to save the microbiome GEM (`mat`) and define the Number of thread workers (`numWorkers`).
```matlab
MIGDIR = fileparts(which('MIGRENE_pipeline'));
CATDIR = [MIGDIR filesep 'data'];
MATDIR = [MIGDIR filesep 'mat'];
SAVEDIR = [MIGDIR filesep 'mat'];
numWorkers = 4; % Number of cores for parallelization
```
Load the microbiome catalog from a text file. The catalog should contain gene information and taxonomy details.

```matlab
catalog = [CATDIR filesep 'SubSet_hs_10_4_igc2_annot.txt'];
T = readtable(catalog);
catalogData = table2cell(T);
```
## Check and Rearrange Catalog:
Ensure the catalog is structured correctly and rearrange it if needed.

```matlab
[catalogFileChecked] = checkCatalog(catalogData, numWorkers);
```
## Convert Catalog Annotations:
Convert KO annotations to KEGG reaction IDs. If no mapping file is provided, the latest information is automatically downloaded from the KEGG API.

```matlab
mapping = {};
inputFile = catalogFileChecked;
[catalogConverted] = convertCatalogAnnotation(inputFile, mapping, numWorkers);
```
## Generate Microbiome reference GEM
Integrate the catalog genes into the reference metabolic model to create a generic microbiome GEM.

```matlab
load([MATDIR filesep 'RefMetabolicModel.mat']);
genericModel = model;
annotationFile = {};
[microbiomeGEM] = microbiomeGEMgeneration(genericModel, catalogConverted, annotationFile, numWorkers);
```

## Save Microbiome reference GEM
Save the generated microbiome GEM to a MAT-file.

```matlab
save([SAVEDIR filesep 'microbiomeGEM.mat'], 'microbiomeGEM');
```
