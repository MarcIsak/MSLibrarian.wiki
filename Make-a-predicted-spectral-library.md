# Brief background

In this wiki, we will use MSLibrarian to create a predicted spectral library. For demonstration purposes, the spectral library will be created to analyse DIA runs Yeast samples (_Saccharomyces cerevisiae_). 

# Create a Calibration Library

In this Wiki, we will demonstrate how to create a Calibration Library in MSLibrarian. This library will be used to extract predicted fragment ion intensities and calibrate iRT predictions. In this way, a predicted spectral library that reflects the experimental setting can be created.

Preparations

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

In the second step, we define the protein sequence FASTA file to use:

`projectFolder = "D:/demo_mslibr_yeast"`\
`fasta = "D:/Databases/Uniprot_Swissport_Yeast_210710/Canonical_Isoforms/uniprot_swissprot_yeast.fasta"`\
`searchEngine = "msfragger"`\
`irt = "biognosys_irt"`

`create.calibration.lib(projectFolder = projectFolder,`\
                       ´fasta = fasta,`\
                       ´diaFiles = diaFiles,`\
                       ´searchEngine = searchEngine,`\
                       ´irt = irt)`