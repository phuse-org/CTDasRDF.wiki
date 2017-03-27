## SDTM Data

Source from the PhUSE CDISCPILOT01 study SDTM files here:
https://github.com/phuse-org/phuse-scripts/blob/master/data/sdtm/cdiscpilot01/

With data augmentation as needed to fill out test cases.

Initial domains for conversion:
* DM
* VS

## Ontologies and Terminology Files

## TTL Files
**study.ttl** is the starting point for each new study and contains the items needed to derive the blank case report form and the DEFINE file. Protocol-specific items are added to the **cdiscpilot01-protocol.ttl** file which is customized for each study.  
Later development may included additional classes like "Protocol-Specified Activity", "Planned Activity", "Scheduled Activity", "Performed Activity", etc., but these are not currently needed for this project. These items can be derived as owl:Restriction(s) based on the properties of the Activity. For example, a Protocol Specified Activity is any Defined Activity that is associated with a Start Rule; A Planned Activity, is an instance of a Protocol Specified Activity that is associated with a Subject, ....etc. [Note: This items are also of importance to the PhUSE "Protocol as RDF" project.

File | Description
-----|-------------
study.ttl | A generic study schema, not associated with any particular protocol.
cdiscpilot01-protocol.ttl | Protocol-specific activities for the pilot study
