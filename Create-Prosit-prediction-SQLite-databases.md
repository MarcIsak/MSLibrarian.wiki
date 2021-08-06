# Background

In this wiki, we will go through the necessary steps to create our very own Prosit prediction SQLite database. These databases can be used to quickly create Prosit-predicted spectral libraries in MSLibrarian without having to submit jobs to a prediction server every time. As a demonstration, we will create a SQLite database for the the entire reviewed proteome of _Drosophila Melanogaster_ (Fruit fly) that has been downloaded as a FASTA from Uniprot/Swissprot. 

# Make Prosit input files (*.csv) for upload to the Prosit server

## Preparations 

To create a SQLite database, we begin by defining some parameters:

`fasta = "D:/Databases/Uniprot_Swissprot_FruitFly_210806/uniprot_swissprot_drosophila_melanogaster_210806.fasta"`\
`chargeRange = c(2,3) # Allowed precursor charges. DO NOT CHANGE THIS!`\
`ceRange = c(20,40) # Set the range of Prosit collision energies for which fragment ion intensities will be predicted`\
`prefix = "drosophila_melanogaster" # Prefix of input CSV files to be uploaded to the Prosit online tool.`\
`outputFolder = "D:/Data_PROSIT/Input/Fruitfly/210806/" # Path to folder where Prosit input files will be added.`

## Create Prosit input files 

To create input files for the Prosit prediction server, we use the function `MSLibrarian::make.prosit.csv()` and add the parameters 
specified above as arguments. We save the function output containing meta data for the latter SQLite database build into variable `fruitflyDb` 

`library(MSLibrarian)`\
`fruitflyDb = make.prosit.csv(fasta = fasta, chargeRange = chargeRange, ceRange = ceRange, prefix = prefix, outputFolder = outputFolder)`

<details>
  <summary>Click to expand!</summary>
  
  ## Heading
  1. A numbered
  2. list
     * With some
     * Sub bullets
</details>
