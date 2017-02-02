EdiFabric Framework is a simple to use API for reading, creating from scratch and validating of EDI documents.
It is distributed as a NuGet package consisting of a single DLL file.

The purpose of the framework is to isolate the complexity of the EDI syntax and to provide a friendly wrapper for manipulating EDI documents.

EdiFabric is intended for everyone building their own\inhouse EDI applications. It can be integrated into new or existing business applications to play the role of an adapter to\from EDI syntax. 

EdiFabric allows EDI documents to be:
* read into .NET objects  
* created from .NET objects
* validated according to their specs
* acknowledged with technical, functional and implementation acknowledgements (commercial plugin)

The .NET objects are instances of the classes represented by our own meta-format.
For example, to support an EDI invoice of a particular version, the corresponding class must be present. There can be only one class in a file.  

The supported .NET version is 4.5 and above.