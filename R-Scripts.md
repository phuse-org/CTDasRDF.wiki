## This and other pages are being moved from the Wiki to R Markdown!  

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
buildRDF-Driver.R | Main/Driver program for building the TTL file for the SDTM domains from the CDISCPILOT01 example data. Loads all libraries, sources all .R scripts, writes out TTL.
graphMeta.R| Create the RDF Triples for metadata (when triples created, software used, etc.)
prefixes.csv | List of namespace prefixes.
misc_F.R | Miscellaneous functions include readXPT(), addPersonID(), assignDateType()
createFrag_F.R | Functions that create URI "fragments" used to create URIs when building the triples. Includes functions like createDateDict(), addDateFrag(), createFragOneDomain(). 
DM_impute.R | Create DM values not in the original source data for testing and development purposes.
VS_impute.R | Create VS values not in the original source data for testing and development purposes.
DM_frag.R | Create DM fragment values
DM_process.R | Create DM triples
SUPPDM_process.R | Create SUPPDM triples
VS_frag.R | Create VS fragment values
VS_process.R | Create VS triples

## Validation
File | Description
-----|-------------
CompTriples-Shiny.R| R Shiny App to facilitate comparison of .TTL file created by TW's R script with the ontology instances created by AO using TopBraid or Protege.

## Visualization
/r/vis

File | Description
-----|-------------
Person-MultLevel-VisNetwork-ForceNetwork.R| Triples attached to Person_1 in cdiscpilot01.TTL as a force network graph using visNetwork. Functionality includes: selection by node or group, node selection by mouse click, mouseover of relations.



