In the EDI world, each business transaction is defined with an EDI spec (or EDI schema, or EDI rule). There is no common format for defining these rules, the closest to it would be the open SEF format, which is not actively supported anymore to my best understanding. Each EDI rule describes a particular business document, e.g. an invoice or a purchase order and is tied up to a version. The governing bodies of the two most popular EDI formats, X12 and EDIFACT are ASC and UNECE respectively, and they release new versions of the rules once or twice per year.

EdiFabric uses its own format to represent the EDI specs and it is an extension to [ISO/TS 20625](https://www.iso.org/obp/ui/#iso:std:iso:ts:20625:ed-1:v1:en). The specification can be downloaded from [here](http://edifabric.com/files/rulesdiy.pdf).  

### Excerpt from a sample EDI spec 

[[https://github.com/DonZoeggerle/ediFabric/blob/master/Wiki/edispec.png|alt=octocat]]  

ediFabric provides a collection of ready to use and standard compliant specs covering the most widely used transaction sets and versions for X12, Edifact and Hipaa. These packages are offered at a cost.  

The internal meta-format is very simple and allows you to create specs in no time. Each spec is split across two parts and in two different files. Each file is fully stand-alone and has no external dependencies. This ensures that changes to a spec do not affect any of the others and they can be deployed and updated separately.  

* C# File  
The first file contains the C# classes that represent loosely the syntax structure of an EDI Spec, e.g. the hierarchy of a transaction set, the sequence in which the segments can appear (as opposed to the sequence in which they must appear) and the position of the data within a segment. This subset of information is sufficient for being able to read and create messages but it does not ensure that the data is valid or if the message is structurally correct. 

* XSD file  
The second file contains an XSD that also represents the syntax structure of an EDI spec but in a more comprehensive way. It contains information such as how many times the same segment can repeat, whether segments are mandatory, the type and length of the data and any system codes. All of this ensures that any transaction set adheres to its spec.  

The reason for having two files per EDI spec is to increase performance and to be able to parse transaction sets even if they are only partially correct. Pure C# classes would require extra work to be able to represent such a hierarchical structure as they lack the out-of-the-box tooling, whereas XSD is fully equipped for that.  

ASC and UNECE offer their official EDI specs as XSD as well, you can take a look here for [X12](http://store.x12.org/store/healthcare-4050-5010-tr3-schemas) and [Edifact](https://www.unece.org/cefact/xml_schemas/index.html)  

All of the C# classes are auto-generated from the XSD files and therefore if a change needs to be made, only the XSD file is amended and the C# is then re-generated out of it.

The classes and XSD adhere to the official standard EDI specs, but being just C# and XSD files they can be amended to fit any custom trading partner dialect. This is important to allow exchanging EDI documents with every partner regardless of whether they use the standard rules or their proprietary ones.


