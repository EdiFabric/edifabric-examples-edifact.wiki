In the EDI world, each business transaction is defined with an EDI spec (or EDI schema, or EDI rule). There is no common format for defining these rules, the closest to it would be the open SEF format, which is not actively supported anymore to my best understanding. Each EDI rule describes a particular business document, e.g. an invoice or a purchase order and is tied up to a version. The governing bodies of the two most popular EDI formats, X12 and EDIFACT are ASC and UNECE respectively, and they release new versions of the rules once or twice per year.

EdiFabric uses its own format to represent the EDI specs and is an extension to [ISO/TS 20625](https://www.iso.org/obp/ui/#iso:std:iso:ts:20625:ed-1:v1:en). The specification can be downloaded from [here](http://edifabric.com/files/rulesdiy.pdf).  

### EDI spec excerpt

[[https://github.com/DonZoeggerle/ediFabric/blob/master/edispec.png|alt=octocat]]

 Additional info can be found here:  
[Wikipedia](https://en.wikipedia.org/wiki/Electronic_data_interchange)  
[Edi Basics](http://www.edibasics.co.uk/) 
