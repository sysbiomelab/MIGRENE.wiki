Welcome to the MIGRENE Toolbox tutorial! This tutorial provides a step-by-step guide to using the MIGRENE Toolbox for generating cacterial Genome-Scale Metabolic Models (GEMs).

## Prerequisites

Before starting, make sure you have the following:

- MATLAB installed on your system.
- COBRA Toolbox installed. You can install it from [here](https://opencobra.github.io/cobratoolbox/latest/installation.html).

### Installation

1. Clone or download the MIGRENE Toolbox repository ([here](https://github.com/sysbiomelab/MIGRENE/blob/master/README.md?plain=1#L5)).
2. Add the MIGRENE Toolbox directory to your MATLAB path ([here](https://github.com/sysbiomelab/MIGRENE/blob/master/README.md?plain=1#L5)).

### Usage

The tutorial is divided into several sections:

1. **Setting up Paths**: Specify paths to necessary files and directories.

```Matlab
% get the path to where the MIGRENE Toolbox is located
MIGDIR = fileparts(which('MIGRENE_pipeline'));
% provides the path to bacterial species (MSP) gene info and taxonomy information.
CATDIR=[MIGDIR filesep 'data'];
taxo=[CATDIR filesep 'Taxonomy.xlsx'];
speciesGeneInfo=[CATDIR filesep 'MSPgeneProfile.txt'];
% provides the path to microbiome reference GEM and bibliome data.
MATDIR=[MIGDIR filesep 'mat'];
MODEL=[MATDIR filesep 'microbiomeGEM.mat'];
BIBLIOME=[MATDIR filesep 'bibliome.mat'];
% define a directory to save GEMs
SAVEDIR=[MIGDIR filesep 'saveDir'];
% number of cores specified for parallelization. it can be a positive integer or a range specified as a 2-element vector of integers
numWorkers=4
```

2. **Initializing COBRA Toolbox**: Initiate the COBRA Toolbox for constraint-based modeling. After installation, initiate COBRA 

```matlab
initCobraToolbox()
```

3. **Loading Reference Model**: Load the microbiomeGEM model as a reference GEM.

```matlab
load(MODEL) % load microbiomeGEM as a reference model
```

4. **Constraining the Model**: Constrain the model based on different dietary inputs.

You can constrain the model before generating your bacterial GEMs. for example here, the reference model is constrained based on the high Fibre omnivore.

Five diets have been provided by the toolbox: 1: high Fibre Plant Based, 2: high Fibre omnivore, 3: high Protein Plant based, 4: high protein omnivore, 5:UK average. Set the number of the diet for constraining the model.

```matlab
dietNumber=2; % high Fibre omnivore
[microbiomeGEM]=DietConstrain(microbiomeGEM,dietNumber);
% acetate and lactate are added as popular carbon sources for bacteria
microbiomeGEM.lb(find(strcmp(microbiomeGEM.rxns, 'Ex_Acetate')))= -2.597426442;
microbiomeGEM.lb(find(strcmp(microbiomeGEM.rxns, 'Ex_L-Lactate')))= -0.074862638;
```

6. **Processing Species Gene Info**: gather gene-level data for bacterial species in a structure.

```matlab
T = readtable(speciesGeneInfo);
MSPinfo = struct();
MSPinfo.genes=table2cell(T(:,1));
MSPinfo.msp=T.Properties.VariableNames;
MSPinfo.msp=transpose(MSPinfo.msp(1,2:end));
MSPinfo.expression=table2array(T(1:end ,2:end));
```

7. **Generating Reaction Profiles**: Generate reaction states for each bacterial species.
8. **Collecting MSP Information**: Collect information about the bacterial species.
9. **Calculating Reaction Scores**: Convert reaction states to reaction scores.
10. **Collecting Bibliome Data**: Collect phenotypic features data for the bacteria.
11. **Generating Context-Specific Models**: Generate context-specific models for each bacterial species.
12. **Saving Model Information**: Save model information to Excel spreadsheets.


