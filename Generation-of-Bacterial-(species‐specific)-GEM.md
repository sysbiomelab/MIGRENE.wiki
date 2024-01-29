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
 Generate reaction state (absent/present reaction) for bacteria and prune the genes based on the bacterial (metagenome species (MSP)) profile for each species.

```
if ~exist([SAVEDIR filesep 'reactionProfile'], 'dir')
    mkdir([SAVEDIR filesep 'reactionProfile'])
end
for h=1:length(MSPinfo.msp)
    if ~exist([SAVEDIR filesep 'reactionProfile' filesep MSPinfo.msp{h} '.mat']) 	
            metagenomeData=struct();
            metagenomeData.gene=MSPinfo.genes;
            metagenomeData.value=MSPinfo.expression(:,h);
            [RxnState, modelforMSP] = MetagenomeToReactions(microbiomeGEM, metagenomeData);
            % save RxnState and modelforMSP in a mat file entitled the
            % corresponding bacterium (MSP)
            save([SAVEDIR filesep 'reactionProfile' filesep MSPinfo.msp{h} '.mat'],'RxnState','modelforMSP');
    else
        disp(['the reaction state and modelforMSP for ' MSPinfo.msp{h} ' are already generated. see your directory'])
    end 
end
```

8. **Collecting MSP Information**: Collect information about the bacterial species.

Set path to where RxnState and modelforMSP for each bacterium (MSP) were saved.

```
RXNDIR=[SAVEDIR filesep 'reactionProfile'];
```

The following function generates MSPInformation, a structure that includes the following fields:

taxoLevel, the taxonomy names.

taxoInfo, taxonomy information for each species.

taxoGroup: taxonomy group for bacteria.

rxns, the reaction name in the reference model. 

bacteria, list of MSP IDs.

BacteriaNames, list of species names. 

RxnStateAll, the reaction state (absent/present) for each bacteria

```
[MSPInformation]= GenerateMSPInformation(taxo,RXNDIR,microbiomeGEM)
```

9. **Calculating Reaction Scores and threshold**: Convert reaction states to reaction scores. calculate the threshold for gap filling

```
for h=1:length(MSPInformation.bacteria)
    % add the msp name into MSPInformation 
    MSPInformation.species=MSPInformation.bacteria{h};
    [reactionScore, threshold] = MetaGenomicsReactionScore(MSPInformation);
	%adds new variables to the corresponding MAT-file
    save([RXNDIR filesep MSPInformation.bacteria{h} '.mat'],'reactionScore','threshold','-append');
end 
```

10. **Collecting Bibliome Data**: Collect phenotypic features data for the bacteria.

If you have any bibliome data about phenotypic features of the bacteria that you are making GEM, provide it as a structure with four fields:

"bacteria" is a cell array listing the names of the bacteria

"rxn" lists the name of the reactions having bibliome

"value" is a matrix of numbers: zero means no information, 1 means consumed, 2 means produced, -1 means not consumed
and -2 means not produced by the corresponding bacteria.

"aerobeInfo" a cell array provides the info that the bacteria require oxygen for growth or not, specifying with "aerobe", "anaerobe" or "facultative".

**Note**: if you do not provide the information, then the models are just generated and tuned based on the reactionScore and threshold.

```
load(BIBLIOME)
```

11. **Generating Context-Specific Models**: Generate context-specific models for each bacterial species.

```
%collect all exchange and transport reactions
indexEx=strfind(microbiomeGEM.rxns,'Ex');
IndexEx = find(not(cellfun('isempty',indexEx)));
indexTr=strfind(microbiomeGEM.rxns,'t_');
IndexTr = find(not(cellfun('isempty',indexTr)));
indexOfTrEx=union(IndexEx,IndexTr);
modelseed='true' %if the reference model is based on KBase or modelSEED  
for h=1:length(MSPInformation.bacteria)
    load([RXNDIR filesep MSPInformation.bacteria{h} '.mat'])
    %to keep all the exchange reactions and transport reactions in the models
    %and prune it later, before generating the species-specific GEMs (MAGMA)
    %the score of the reaction changed as 1
    reactionScore(indexOfTrEx,:)=1;
    % add a field, named species, to the biblome for finding the
    % corresponding info in the structure including all the bacteria
    bibliome.species=MSPInformation.bacteria{h};
    [contextSpecificModel] = contextSpecificModelGenertion(modelforMSP,reactionScore,threshold,bibliome);
    MSPInformation.species=MSPInformation.bacteria{h};
    [contextSpecificModel, modelInfo] = contextSpecificModelTune(contextSpecificModel,MSPInformation,reactionScore,threshold,modelseed);
    %adds new variables to the corresponding MAT-file
    save([RXNDIR filesep MSPInformation.bacteria{h} '.mat'],'contextSpecificModel','modelInfo','-append');
end
```
12. **Saving Model Information**: Save model information to Excel spreadsheets.

Collect modelInfo Tables and save as excel file. regarding the level and the pecentage of gapfilling, you can decide which bacterial models were generated based on enough gene info and discard the poor models.

``` 
modelInfoFinal=table()
for h=1:length(MSPInformation.bacteria)
    load([RXNDIR filesep MSPInformation.bacteria{h} '.mat'],'modelInfo')
    modelInfo=[table(MSPInformation.bacteria(h)) modelInfo];
    modelInfoFinal=[modelInfoFinal;modelInfo];
end

% Write Data to Excel Spreadsheets
filename=[RXNDIR filesep 'modelInfoFinal.xlsx']
writetable(modelInfoFinal,filename,'Sheet',1,'Range','A1')
```


