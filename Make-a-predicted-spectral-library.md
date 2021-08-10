# Brief background

In this wiki, we will use MSLibrarian to create a predicted spectral library. For demonstration purposes, the spectral library will be created to analyse DIA runs Yeast samples (_Saccharomyces cerevisiae_). 

# Create a Calibration Library

In this Wiki, we will demonstrate how to create a Calibration Library in MSLibrarian. This library will be used to extract predicted fragment ion intensities and calibrate iRT predictions. In this way, a predicted spectral library that reflects the experimental setting can be created.

<details>
  <summary>Click to expand!</summary>

## Preparations

First we start by finding the paths to the DIA runs. 

`diaFolder = "Y:/imp_bioms/CK/mslibr_test/YeastDIA/"  # The folder with DIA MS files in RAW format`\
`diaFiles = list.files(diaFolder, pattern = ".raw$", full.names = T) # Extracts the full paths to all raw files`\
`diaFiles # prints the file names.`

"Y:/imp_bioms/CK/mslibr_test/YeastDIA/CK_P2005_306.raw"\
"Y:/imp_bioms/CK/mslibr_test/YeastDIA/CK_P2005_307.raw"\
"Y:/imp_bioms/CK/mslibr_test/YeastDIA/CK_P2005_308.raw"\
"Y:/imp_bioms/CK/mslibr_test/YeastDIA/CK_P2006_079.raw"\
"Y:/imp_bioms/CK/mslibr_test/YeastDIA/CK_P2006_080.raw"\
"Y:/imp_bioms/CK/mslibr_test/YeastDIA/CK_P2006_085.raw"

In the second step, we define some parameters to use for the first function:

`projectFolder = "D:/demo_mslibr_yeast" # Project folder to save all MSLibrarian outputs into`\
`fasta = "D:/Databases/Uniprot_Swissport_Yeast_210710/Canonical_Isoforms/uniprot_swissprot_yeast.fasta # Path to protein sequence FASTA"`\
`searchEngine = "msfragger # Database search engine to use (default = "comet")`\
`irt = "biognosys_irt # "Use Biognosys iRT values as RT scale. If argument is not provided, retention times will be in seconds."`  

## Run _create.calibration.lib()_

To create the Calibration Library, we run the following MSLibrarian function:

`create.calibration.lib(projectFolder = projectFolder, fasta = fasta, diaFiles = diaFiles, searchEngine = searchEngine, irt = irt)`

Once the the function execution has completed, there should be a Calibration Library in OpenSwath (*tsv) format, located in the Project folder that 
you created ("D:/demo_mslibr_yeast/library/calibration_lib.tsv")

</details>

# Process the Calibration Library

Once a Calibration Library has been created, it is possible to compare experimental spectra in the Calibration Library to spectra predicted by Prosit at different collision energies. In this way, the optimal Prosit collision energies can be determined for extracting predicted fragment ion intensities that are most similar to experimental intensities. 

## Setting up parameters 

Before comparing experimental spectra to predicted spectra, we need to specify some new parameters. 

`predictionDb = "D:/Data_PROSIT/Libraries/Yeast/210710/SQLITE/yeast_prosit_hcd_intensity_2020_irt_2019.sqlite" # Path to Prosit prediction SQLite DB`\
`rt = "iRT" # The type of retention time scale to use for the latter library building`\

## Run _process.calibration.lib()_

To run comparisons between experimental spectra and predicted spectra, we run the following function: 

`process.calibration.lib(projectFolder = projectFolder,
                         predictionDb = predictionDb,
                         rt = rt) # Should be read from some file that was created during create.calibration.lib()` 
 



