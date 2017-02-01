EdiFabric Framework is a simple to use API for reading, creating from scratch and validating of EDI documents.
It is distributed as a NuGet package consisting of a single DLL file.

The purpose of the framework is to isolate the complexity of the EDI syntax and provide a friendly wrapper for manipulating EDI documents.

EdiFabric is intended for everyone building their own\inhouse EDI applications. It can be integrated into new or existing business applications to play the role of an adapter to\from EDI syntax. 

In the EDI world, each business transaction is defined with an EDI spec (or EDI schema, or EDI rules). There is no common format for defining these rules, the closest to it would be the open SEF format, which is not actively supported anymore to my best understanding. Each EDI rule describes a particular business document, e.g. an invoice or a purchase order and is tied up to a version. The governing bodies of the two most popular EDI formats, X12 and EDIFACT are ASC and UNECE respectively, and they release new versions of the rules once or twice per year.

EdiFabric uses its own format to represent EDI specs. This can be viewed as a meta-format and is an extension to [ISO/TS 20625](https://www.iso.org/obp/ui/#iso:std:iso:ts:20625:ed-1:v1:en). The format specification can be downloaded from [here](http://edifabric.com/files/rulesdiy.pdf).

EdiFabric allows for EDI documents to be:
* read into .NET objects  
* created from .NET objects
* validated according to their specs

The .NET objects are instances of the classes represented by our own meta-format mentioned above.
For example, to support an EDI invoice of a particular version, the corresponding class must be present. There can be only one class in a file.

We have a collection of pre-built such classes which cover most of the officially published rules by ASC X12 and UNECE EDIFACT. The packages can be purchased from www.edifabric.com and are distributed under the LGPLv3 license.

The supported .NET version is 4.5 and above.