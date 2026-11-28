
========================================================================
PedigreeLikelihood - Version [3.1.6]
========================================================================

OVERVIEW
--------
This program calculates the likelihood ratio of two or more pedigrees given their
 STR typing data. It provides the same results as the commonly used Familias program
but includes a some additional features, namely the ability to handle individuals
originating from different populations, to handle mixtures of the maternal and child
samples and the drawing of the respective pedigrees. The program uses Excel files to
read the input data.


INCLUDED FILES
--------------
- PedigreeLikelihood.exe : The main Windows executable program.
- 56696_final.xlsx : Sample input file to compare the likelihoods of two 
  three-generation pedigrees.
- Trio_mix_DO.xlsx : Sample input file to compare two trios where there 
  is a mixture of the maternal and child samples and there is allele dropout.
- README.txt : This instruction file.


SYSTEM REQUIREMENTS
-------------------
- Windows 10 or Windows 11 (64-bit)
- Microsoft Excel


HOW TO RUN
----------
1. Extract all files from the ZIP archive into a single folder on your PC.
2. Double-click PedigreeLikelihood.exe to launch the program.
   (Note: If Windows SmartScreen displays a "Windows protected your PC"
   message, click "More info" and then "Run anyway". This happens because
   the executable is not digitally signed with a commercial certificate.)
3. Open one of the included example files (56696_final.xlsx)
   or your own formatted Excel file and Run the analysis.
4. Results, Hypotheses & validation, Full report and Pedigree
   drawings are shown.


EXCEL INPUT FILE FORMAT
-----------------------
To use your own data, carefully follow the instructions and structure 
in 56696_final.xlsx and/or Trio_mix_DO.xlsx.
Enter your own allele frequencies in the Population sheet.


Important Notes:
- Do not rename or delete the column headers.
- Close the Excel file before loading it into the application.


SUPPORT & FEEDBACK
------------------
For bug reports, questions, or updates, visit the GitHub repository:
https://github.com/mrw0407


LICENSE
-------
Copyright (c) 2026 Martin Whittle. All rights reserved.
This software is provided free for personal and non-commercial use.
Redistribution or reverse engineering without permission is prohibited.
========================================================================