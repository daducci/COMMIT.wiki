# Comparison between COMMIT and LIFE on STN96 data from the LiFE original pubblication

## Download data

1. Download precomputed data (CSD reconstruction + probabilistic tracking) from:
   (http://hardi.epfl.ch/static/data/COMMIT_demos/STN96_scan1.zip)
2. Unzip the file into the `STN96/scan1` folder in your data directory
3. Download the original DWI data from:
   (https://stacks.stanford.edu/file/druid:cs392kv3054/life_demo_data.tar.gz)
4. Extract the file `life_demo_scan1_subject1_b2000_150dirs_stanford.nii.gz` from the archive, unzip it and move it into the `scan1` folder with the name `DWI.nii`, i.e.
```bash 
gunzip life_demo_scan1_subject1_b2000_150dirs_stanford.nii.gz
mv life_demo_scan1_subject1_b2000_150dirs_stanford.nii data/STN96/scan1/DWI.nii
```

## Process data with LiFE

```matlab
clearvars, clearvars -global, clc
COMMIT_Setup

%% SETUP & DATA
%  ============
CONFIG = COMMIT_Config( 'STN96', 'scan1' );
CONFIG.doDemean	= true;
DATA_Load

%% KERNELS
%  =======
CONFIG.kernels.namePostfix  = 'LIFE';
CONFIG.kernels.d            = 1.7;
CONFIG.kernels.Rs           = [ 0 ];
CONFIG.kernels.ICVFs        = [  ];
CONFIG.kernels.dISOs        = [  ];

% Calculate the kernels
KERNELS_CreateFolderForHighResolutionKernels( CONFIG );
KERNELS_PrecomputeRotationMatrices();
KERNELS_StickZeppelinBall_Generate( CONFIG );
KERNELS_ActiveAx_RotateAndSave( CONFIG );

% Processing
KERNELS = KERNELS_Load( CONFIG );
CONFIG.kernels.doNormalize = false;
KERNELS_ProcessAtoms

%% LINEAR OPERATORS A and A_t
%  ==========================
CONFIG.TRACKING_path		= fullfile(CONFIG.DATA_path,'Tracking','PROB');
DICTIONARY_LoadSegments

CONFIG.OPTIMIZATION.nTHREADS = 4;
OPTIMIZATION_Setup

%% SOLVE inverse problem
%  =====================
OPTIMIZATION_Solve
OPTIMIZATION_SaveResults
```

## Process data with COMMIT
```matlab
clearvars, clearvars -global, clc
COMMIT_Setup

%% SETUP & DATA
%  ============
CONFIG = COMMIT_Config( 'STN96', 'scan1' );
CONFIG.doDemean	= false;
DATA_Load

%% KERNELS
%  =======
CONFIG.kernels.namePostfix  = 'COMMIT';
CONFIG.kernels.d            = 1.7;
CONFIG.kernels.Rs           = [ 0 ];
CONFIG.kernels.ICVFs        = [ 0.7 ];
CONFIG.kernels.dISOs        = [ 3.0 1.7 ];

% Calculate the kernels
KERNELS_CreateFolderForHighResolutionKernels( CONFIG );
KERNELS_PrecomputeRotationMatrices();
KERNELS_StickZeppelinBall_Generate( CONFIG );
KERNELS_ActiveAx_RotateAndSave( CONFIG );

% Processing
KERNELS = KERNELS_Load( CONFIG );
CONFIG.kernels.doNormalize = false;
KERNELS_ProcessAtoms

%% LINEAR OPERATORS A and A_t
%  ==========================
CONFIG.TRACKING_path		= fullfile(CONFIG.DATA_path,'Tracking','PROB');
DICTIONARY_LoadSegments

CONFIG.OPTIMIZATION.nTHREADS = 4;
OPTIMIZATION_Setup

%% SOLVE inverse problem
%  =====================
OPTIMIZATION_Solve
OPTIMIZATION_SaveResults
```
