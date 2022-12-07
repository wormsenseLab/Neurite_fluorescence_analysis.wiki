The analysis script reads a metadata file to obtain information about the images being analysed. This metadata file is the excel spreadsheet titled "strain_key.xlsx", included in the repository.

Update the spreadsheet to add the details of the new strain to be analyzed.

**Strain_code** - This is the string used to identify the strain in naming the image files, if an official strain name has not been assigned yet.

**Strain** - This is the official strain name, according to the _C. elegans_ strain naming convention.

Note: If either "Strain_code" or "Strain" is unknown, add the same string in both fields as shown in the selected cells in the image below.

**Allele** - The background mutation in the strain.

**Label** - Description of the fluorescent protein labels. For dual channel images, enter the description of the protein in the red channel first followed by the green channel. Keep the syntax consistent.

**Channel** - If the image is monochrome (grayscale) then enter "monochrome". For RGB images, enter the channel(s) in which the images were collected. Keep the syntax consistent.

**Binning** - binning (1x1, 2x2, etc). 
For images collected on Keyence, High resolution mode = 1x1, Standard mode = 2x2, etc.

<img width="960" alt="image" src="https://user-images.githubusercontent.com/42414664/206142766-9aa0d5c0-4d83-4107-a1b4-f00bf67e5943.png">
