EdiFabric Framework is a simple to use API for parsing and generating EDI documents.
It is distributed as a NuGet package consisting of a single DLL file.

The purpose of the framework is to isolate the complexity of the EDI syntax and provide a friendly wrapper for manipulating EDI documents.

For more information on what comprises an EDI document, please read [here](http://www.edibasics.co.uk/what-is-edi/what-comprises-an-edi-document/).

EdiFabric is intended for everyone building their own\inhouse EDI applications. It can be easily integrated into any business documents workflow to play the role of an adapter to\from EDI syntax. 

In the EDI world, each business transaction is defined with EDI spec, also known as EDI rules. There is no common format for defining rules, the closest to it would be the open SEF format, which is not actively supported anymore to my best understanding. Each EDI rule describes a particular transaction set, e.g. an invoice or a purchase order and is tied up to a version. The governing bodies of the two most popular EDI formats, X12 and EDIFACT are ASC and UNECE respectively, and they are releasing new versions of the rules once or twice per year.

EdiFabric uses its own format to represent transaction sets. This can be viewed as a meta-format for describing EDI documents. The guide can be downloaded from [here](http://edifabric.com/edifabricweb/EdiClassGuide.pdf).

EDI documents are linear sequences of what are called 'segments' and are usually distributed as text files or streams. The complexity around dealing with EDI is how to seamlessly bridge that linear representation of segments with the hierarchical structure described by the EDI rules.

EdiFabric allows for EDI documents to be:
* parsed into .NET objects  
* generated out of .NET objects

The objects must be instances of any class that adheres to our own EDI rules meta-format mentioned above.
For example, to support EDI invoice of a particular version, a class defining the rules for that invoice and version must be created following our meta-format guide. There can be only one class in a file.

We have a collection of pre-built such classes which cover most of the officially published rules by ASC X12 and UNECE EDIFACT. The packages can be purchased from www.edifabric.com and are distributed under the LGPLv3T license.

The supported .NET version is 4.5 and above.