# RRDF Package
The project currently uses Egon Willighagen's R package rrdf (https://github.com/egonw/rrdf) for creating and querying RDF. The package is not available from CRAN. You must install it using the instructions provided below. 

## Installation Instructions
Perform the following commands from RStudio console

`install.packages("rJava") # if not present already`

`install.packages("devtools") # if not present already`

`library(devtools)`

If an error occurs, the following two steps may be needed on some systems:

`library(httr)`

`set_config(config(ssl_verifypeer = 0L))`

Then:

`install_github("egonw/rrdf", subdir="rrdflibs")`

`install_github("egonw/rrdf", subdir="rrdf", build_vignettes = FALSE)`

The package is now available for use from R.

### Additional Installation Troubleshooting
* If the installation fails during installation of rJava, try re-installing your Java JRE. 
* Ensure your Java versions match your OS: `java -version` should display "32-bit" for 32 bit OS, "64-bit" for 64 bit OS. 

# R Scripts used in the Project
**Caution: List is likely out of date.**

[[https://github.com/phuse-org/SDTMasRDF/blob/master/Wiki/Images/CTDasRDFProgramFlow.png|alt=R Script program flow]]

The list of files on this page will not match the repository if changes have not been committed from branch to mainline, or if I've been lazy and not kept the Wiki up to date. Both are highly possible scenarios.

## TTL File Creation
File | Description
-----|-------------
buildRDF-Driver.R | Master program for building the TTL file for the SDTM domains from the CDISCPILOT01 example data. Loads all libraries. Writes out TTL.
graphMeta.R| Create the RDF Triples for metadata (when triples created, software used, etc.)
dataImportFnts.R | Data Import Functions called when importing the domains. 
createFrag.R | Create URI fragments for Dates, Ages and other fields in the DM domain that are shared between various resources.  Eg: A date (DATE_1) may be both a study start date and a product administration date. 
processDM.R | Create DM domain triples
processSUPPDM.R | Create triples from the DM supplemental domain
processVS.R | Create VS domain triples

## Validation
File | Description
-----|-------------
compareTTL.R | Compare .TTL file created by TW's R script with the one created by AO using TopBraid.

## Visualization
/r/vis

File | Description
-----|-------------
TBD | TBD



