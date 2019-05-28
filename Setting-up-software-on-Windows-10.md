With the WSL getting better, I'm testing out a Windows 10 laptop after five years on Mac.

## R
Install R, under user's directory not systems directory to avoid later issues in permissions. E.g. my installation is under C:\Users\lishu\myApplications\R-3.6.0.

## Install Bioconductor
https://bioconductor.org/install/

`if (!requireNamespace("BiocManager", quietly = TRUE))`

   `install.packages("BiocManager")`
     
`BiocManager::install()`

## Install XCMS

` BiocManager::install("xcms")`
