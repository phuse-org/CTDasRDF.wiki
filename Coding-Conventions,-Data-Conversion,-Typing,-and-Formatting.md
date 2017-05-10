## Coding Conventions
* CamelCase for classes 
* CamelCase_(n)  for instances of classes. 

## Data Types
### Dates
Date values are evaluated during the conversion to RDF. 
* Date values (as represented in fields like rfstdtc, rfendtc, rfxendtc, etc.) with complete and valid year, month, and data values are typed as **xsd:date**. 
* Incomplete date values or values that have incomplete dateTime values (missing seconds, for example) are typed as xsd:string, since **xsd:dateTime** would be semantically incorrect. See discussion at: http://stackoverflow.com/questions/25165456/is-this-a-valid-xsddatetime-if-so-why 
 At a later time, incomplete date values may be coded to their corresponding components (year,day,hour..) using the TIME ontology. _Not currently implemented_.
