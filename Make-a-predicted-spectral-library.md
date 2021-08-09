# Brief background

In this wiki, we will use MSLibrarian to create a predicted spectral library. For demonstration purposes, the spectral library will be created to analyse DIA runs Yeast samples (_Saccharomyces cerevisiae_). 

## Create a Calibration library


In this Wiki, we will demonstrate how to create a Calibration Library in MSLibrarian. A Calibration Library can be used to extract 



`diaFolder = "Y:/imp_bioms/CK/mslibr_test/YeastDIA/"  # The folder with DIA MS files in RAW format`
`diaFiles = list.files(diaFolder, pattern = ".raw$", full.names = T) # Extracts the paths to all raw files in the folder.`
`diaFiles # prints the file names.`