## SDTM Data

Source from the PhUSE CDISCPILOT01 study SDTM files here:
https://github.com/phuse-org/phuse-scripts/blob/master/data/sdtm/cdiscpilot01/

With data augmentation as needed to fill out test cases.

Initial domains for conversion:
* DM
* VS

## Ontologies and Terminology Files

## TTL Files
### Core files 

File | Description
-----|-------------
cdiscpilot01-protocol.ttl | Protocol information for the pilot study. Protocol-specific items are added to the **cdiscpilot01-protocol.ttl** file which is customized for each study.<br>Later development may include the addition of classes like "Protocol-Specified Activity", "Planned Activity", "Scheduled Activity", "Performed Activity", etc.. They are not currently needed for this project and can be derived as owl:Restriction(s) based on the properties of the Activity. For example, a Protocol Specified Activity is any Defined Activity that is associated with a Start Rule; A Planned Activity, is an instance of a Protocol Specified Activity that is associated with a Subject, ....etc. [Note: This items are also of importance to the PhUSE "Protocol as RDF" project.
cdiscpilot01.ttl  | Data file containing clinical study results for a subset of patients.
code.ttl | all standard terms needed for pilot study 
customterminology.ttl | All custom terms for the pilot study. Contains extensible codes for extensible code lists. E.g.: An unapproved drug is not defined in WHO Drug (no whodd:Product code) so a custom code is created in this file under the custom:Product class and then linked to the protocol file.
sdtm.ttl | Mini study ontology in RDF/OWL. Used to generate the SDTM domains in the prototype (currently DM DMSUPP and VS data)
study.ttl | Generic study schema, not associated with any particular protocol.**study.ttl** is the starting point for each new study and contains the items needed to derive the blank case report form and the DEFINE file.
sdtm-cdisc01.ttl  | Links cdiscpilot01local.ttl with study.ttl for round-tripping the data back to the SDTM standard.