# Background

# Make Prosit input files (*.csv) for upload to the Prosit server

To create input files for the Prosit prediction server, we can start by defining some parameters 

`mouseDb = make.prosit.csv(fasta = "D:/Databases/Uniprot_Swissprot_Mouse_210710/Canonical_Isoforms/uniprot-filtered-proteome_UP000000589+AND+reviewed_yes+AND+organism__Mus--.fasta", 
                chargeRange = c(2,3), 
                ceRange = c(20,40), 
                prefix = "mouse_210710", 
                outputFolder = "D:/Data_PROSIT/Input/Mouse/210710/",
                threads = 8)
`

