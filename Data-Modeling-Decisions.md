# Introduction
The traditional SDTM data model is limited by its row x column structure and modeling decisions that can be solved by the RDF ontologies and a multi-dimensional data structure. This section of the project wiki documents the details of the RDF data model and the issues in SDTM that are resolved using Linked Data approaches. Expect this page to change as the model evolves during the project.

"SDTM model" refers to the various approved SDTM versions published by CDISC and "RDF Model" refers to the model under development as part of this project. 

## Treatment Arms
SDTM allows "fake" arms, like SCRNFL (screen failure) and NOT TREATED, for valid values for Arm and ArmCD. In the RDF model we treat them as real Arms so we can do the roundtripping back out to SDTM from RDF, but we exclude them from participating as values of Outcomes for "Randomization Activity", since no one is randomized to a screen failure or Not Treated arm. 

## Observations
SDTM recognizes three types of Observations:  
1. Findings 
2. Interventions
3. Events

### Findings & Interventions
In stark contrast to the SDTM Model, the RDF Model defines Findings as a type of Intervention, thus providing a single standard approach to document the process that leads to either a Finding or a therapeutic Intervention. For example, some procedures like cardiac catheterization involve both concepts:
a) Finding: determines there is a blocked artery 
b) (therapuetic) Intervention: inserts a stent to keep artery open 

All Findings are Interventions in the sense that "someone has to do something" (that one wouldn't ordinarily do in the course of the subject's daily routine, i.e. to intervene) to make and record the Finding. This is true for simple measures like temperature through to more complex tests like a biopsy. It is often important to document the more complex procedures. For example, to record collection of a biospecimen collection and its processing, and/or the use of a medical device. 

### Events
The RDF model defines certain Events like Adverse Events not as Observations, but as Medical Conditions that are identified as an AsessmentOutcome. The SDTM model does not capture the Assessment information that led to the Outcome. In SDTM, assessment information is usually either 1) lumped together with observation data, 2) saved in SUPPQUAL, or 3) relegated to custom domains. The RDF model fixes this modeling problem  **[ADD PRECISELY HOW]**  while making it challenging to recreate SDTM datasets that perpetuate the modeling error. Automation across submissions may also prove difficult.  **[ADD MORE HERE ABOUT THE AUTOMATION ISSUE]**

## Miscellaneous
SDTM variables --CAT and --SCAT have no consistent meaning across submissions and so cannot be modeled consistently in the RDF ontology. This is also true for the entire RELREC domain which relates records with each other **[ADD MORE DETAIL ON CURRENT USE].  In the semantically consistent the RDF model the concept of a record disappears where concepts and data values are related _by design_.

