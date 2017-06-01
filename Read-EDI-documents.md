## This wiki refers to version 7.3.0 only. For the latest please visit www.edifabric.com

### Overview  

Reading EDI documents allows you to access the data they contain as typed objects, which are instances of their respective EDI Spec classes.   

ediFabric reads byte by byte from the incoming stream and probes for interchange headers, ISA or UNA\UNB, depending on the standard. Having found a match, it will then probe it further according to its structure, until a valid segment terminator is found. ISA and UNA segments contain all of the separators used in the envelope. When no UNA is present, the default separators for Edifact will be loaded.  

Once a valid interchange header is found and a valid set of separators is loaded the parsing of the document begins. ediFabric supports multiple interchanges in a file therefore it will always probe for interchange header and will load new separators if one is found. This allows not only to read files with multiple interchanges but also multiple interchanges with different separators each. 

The reader will skip over any blank spaces, carriage return or line feeds found before the interchange header, between the segments and after the interchange trailer. When one of these is used as a segment separator it will be excluded from the list.  

The reader will try to find a valid interchange header and will skip over all data until a valid one is found. It reads segment by segment from the stream, until a segment terminator is found, therefore there is only one segment worth of data loaded in the memory at any time. In case a segment terminator can't be found in the first 10000 characters, the search for segment will stop and the accumulated memory will be released. The interchange will be marked as corrupt and the reader will continue searching for the next interchange.  

### The readers  

To read an EDI document it first needs to be converted into stream. This is usually trivial as they are distributed as files or streams anyway.  
There are two readers available - X12Reader for reading X12 or Hipaa documents and EdifactReader for reading Edifact documents.  
The constructor always takes at least two parameters - the EDI document stream and the assembly or its name, containing the EDI spec classes.

* Create reader with assembly name. 
```cs
var ediReader = EdifactReader.Create(EdiStream, 
   "EdiRuleClassesAssemblyName");
```
* Create reader with delegate.  
```cs
var ediReader = EdifactReader.Create(EdiStream, 
   mc => Assembly.Load("EdiRuleClassesAssemblyName", 
   mc => "EdiFabric.Rulest", 
   Encoding.ASCII));
``` 
The assembly name can be found in Visual Studio by right-clicking on the project that contains all of the EDI Spec C# files:  
[[https://github.com/DonZoeggerle/ediFabric/blob/master/Wiki/assemblyname.png|alt=octocat]]  

The rule of the thumb is - use assembly name if all of the EDI Specs are stored in a single project and use a delegate if the EDI Specs are stored in multiple assemblies. The delegate can implement a factory to return the correct assembly based on the format, version or tag of the EDI document.  

The readers can also be created with custom encoding or custom namespace prefix for the EDI Spec classes (read the section about EDI Specs). 

All readers implement _IDisposable_ and have to be disposed of.  

### Reading

There are two reading modes - read to end and read item by item. Read to end reads the stream to the end and loads all items into the memory. Reading item by item only loads the currently read item into the memory.  
* Read to end  
```cs
List<object> ediItems = ediReader.ReadToEnd().ToList();
var messages = ediItems.OfType<M_INVOIC>();
```
Internally it uses iterator blocks to yield the results and therefore the result set needs to be iterated before any items are available.  
* Read item by item  
```cs
while (ediReader.Read())
{
   object currentItem = ediReader.Item;
   if (currentItem is M_INVOIC) {}
}
```
_Item_ can be:  
1. Control segment (interchange or goup headers and trailers)  
2. ParsingException (a control segment trailer or a failed message)  
3. Valid message  

### Handling exceptions  

The reader will not break when a fault occurs. The exception will be wrapped up as a _ParsingException_ and reading will continue. This ensures that all available information in a file can be extracted even when some of the data is corrupt and all interchanges\groups can be gracefully acknowledged.  

_ParsingException_ contains the line at which the exception occurred, the reason code and optionally the _ErrorContext_ which drills down to the exact position and element that had failed. The exception _Message_ is usually a custom message whereas the _InnerException_ is always the original.  

### Sample code  

Please visit the [SDK](https://github.com/DonZoeggerle/ediFabric.Sdk.EdiToObject) for working samples.