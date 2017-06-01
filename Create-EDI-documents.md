## This wiki refers to version 7.3.0 only. For the latest please visit www.edifabric.com

### Overview

Creating EDI documents from scratch allows you to exchange EDI with any trading partner that is EDI-compliant.   

To create an EDI message you start by instantiating an object of the EDI Spec class you need. The values are populated according to the spec just like a regular .NET object. You don't have to build any of the trailers as this will be automatically done by the framework and your values will be discarded.  

When the message(s) are ready it's time to wrap them in their respective groups. Combine messages of the same type in a single functional group. Groups are mandatory for X12 and not mandatory (and are rarely used) for the Edifact. Refer to your specification if groups are required when using Edifact.  

The groups should then be wrapped in an interchange (or envelope). The interchange contains values such as the sender and receiver codes and qualifiers (which should have been agreed between the partners), time stamp and control number.
Please note that the combination of sender code (ISA06) + receiver code (ISA08) + control number (ISA13) should be unique. Trading partners will detect duplicates based on this combination and your document may be rejected.  

Once the interchange object was constructed you can call _GenerateEdi_ to prepare a set of segment text lines. This takes a custom separator set as a parameter or applies the default per standard, which is:  
* Edifact  
  Component = :  
  DataElement = +  
  Escape = ?  
  Repetition = *  
  Segment = '    
* X12  
  Component = >    
  DataElement = *    
  Escape = null  
  Repetition = ^   
  Segment = ~  

The final segments are provided as a list because this way you can select to post-fix them. A post-fix should be applied to every segment line and the value of the post-fix should have been agreed with your trading partner.  

**Note:** The acknowledgment flag (ISA14 for X12 and 0031 for Edifact) can be set to a 0 (zero) or a positive number. This flag is used by the destination application to determine whether technical acknowledgment is required. The acknowledgments will usually be sent automatically. To turn it off set it to 0. To turn it on set it to 1.  

**Note:** The test message flag (ISA15 for X12 and 0035 for Edifact) allows you to mark a message as a test message. This is useful if you need to test a production channel at any time, running test messages along side production messages.     

### Functional groups  

A group has a header, a trailer and a list of messages.
Create a group by using:  
* Edifact  
```cs
var ediGroup = new EdifactGroup<M_INVOIC>(null);
```  
Pass in a _null_ if no group header\trailer are required.  
* X12  
```cs
var ediGroup = new X12Group<M_810>(YourGroupHeader);
```  

You can only contain messages of the same type in a group. 

Add each message to the group:  
`ediGroup.AddItem(YourMessage/InstanceOfTheSpec);`  

The order in which messages are added is irrelevant.   
 
### Interchanges  

An interchange has a header, a trailer and a list of groups.  
Create an interchange by using:  
* Edifact  
```cs
var ediInterchange = new EdifactInterchange(YourInterchangeHeader);
```    
* X12  
```cs
var ediInterchange = new X12Interchange(YourInterchangeHeader);
```  

Add each group to the interchange:  
```cs
ediInterchange.AddItem(ediGroup);
```  

The order in which groups are added is irrelevant.  

### Create the EDI document  

Create the document by calling _GenerateEdi_:  
```cs
IEnumerable<string> ediSegments = ediInterchange.GenerateEdi();
```  

The default separators will be used if not explicitly supplied. If you need to create EDI document with custom separators use:  
* Edifact  
```cs
var defaultSep = Separators.DefaultEdifact();
var newSep = new Separators('>', ':',
defaultSep.DataElement,
defaultSep.RepetitionDataElement,
defaultSep.Escape);

IEnumerable<string> ediSegments = ediInterchange.GenerateEdi(newSep);
```
* X12  
```cs
var defaultSep = Separators.DefaultX12();
var newSep = new Separators('>', ':',
defaultSep.DataElement,
defaultSep.RepetitionDataElement, null);

IEnumerable<string> ediSegments = ediInterchange.GenerateEdi(newSep);
```

**Note:** In ISA header the values for D_701_16 (component) and D_726_11 (repetition) will be populated from the separator set (either supplied or default). Any values manually set in the ISA header for these two fields will be discarded.  
 
The returned collection of segments can then be post-fixed (or not) to produce the final EDI:  
* With post-fix  
```cs
string edi = ediSegments.Aggregate("", (current, segment) => current + segment);
```  
* Without a postfix  
```cs
string edi = ediSegments.Aggregate("", (current, segment) => current + segment + 
YourPostFix);
```  

### Sample code

Please visit the [SDK](https://github.com/DonZoeggerle/ediFabric.Sdk.ObjectToEdi) for working samples.