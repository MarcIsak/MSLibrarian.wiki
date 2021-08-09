# Brief background

In this Wiki, we will demonstrate how to create a Calibration Library in MSLibrarian. A Calibration Library can be used to extract 



`diaFolder = "Y:/imp_bioms/CK/mslibr_test/YeastDIA/"  # The folder with DIA MS files in RAW format`
`diaFiles = list.files(diaFolder, pattern = ".raw$", full.names = T) # Extracts the paths to all raw files in the folder.`
`diaFiles # prints the file names.`