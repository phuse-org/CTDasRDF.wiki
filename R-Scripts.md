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

### Installation Troubleshooting
* If the installation fails during installation of rJava, try re-installing your Java JRE. 
* Ensure your Java versions match your OS: `java -version` should display "32-bit" for 32 bit OS, "64-bit" for 64 bit OS. 

#### Additional Notes from J. Ulander for Windows installs:
The command:
`install_github("egonw/rrdf", subdir="rrdflibs")`
may result in an error for `rJava`. A likely cause is the fact that the Java download defaults to the 'bits' of your web browser application, not the Windows OS itself. Eg: On Windows 10 you likely need 64-bit Java for RStudio, but if your browser is 32 bit, you will get the wrong version of Java! To get the correct (in this case, 64-bit) Java version, go here:
https://www.java.com/en/download/manual.jsp
and pick the 64-bit version. Both 32-bit and 64 bit Java should be able to co-exist on the same machine if you need both for other applications.

# R Scripts used in the Project
**Caution: List is likely out of date.**

[[https://github.com/phuse-org/SDTMasRDF/blob/master/Wiki/Images/CTDasRDFProgramFlow.png|alt=R Script program flow]]

The list of files on this page will not match the repository if changes have not been committed from branch to mainline, or if I've been lazy and not kept the Wiki up to date. Both scenarios are highly probable.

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
CompTriples-Shiny.R| R Shiny App to facilitate comparison of .TTL file created by TW's R script with the ontology instances created by AO using TopBraid or Protege.

## Visualization
/r/vis

File | Description
-----|-------------
Person-MultLevel-VisNetwork-ForceNetwork.R| Triples attached to Person_1 in cdiscpilot01.TTL as a force network graph using visNetwork. Functionality includes: selection by node or group, node selection by mouse click, mouseover of relations.



