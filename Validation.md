## This wiki refers to version 7.3.0 only. For the latest please visit www.edifabric.com

### Overview  

It is essential that valid documents are exchanged between trading partners. Accuracy is one of the benefits that EDI provides over paper document processing and estimates suggest that providing accurate data results in 30% faster delivery time.  
The EDI standards define the format of all messages that need to be exchanged as part of each business process. Each of these messages need to conform to the rules outlined in the EDI Spec for that transaction set and version.  

ediFabric allows you to quickly establish if a message is valid or not, and provides you with the exact position and reason of any inaccuracies. To determine this it uses the XSD files from the EDI Spec package. Internally it serializes each object to XML and validates it against the XSD. It then runs an additional syntax analysis to determine if an issue is due to a multiple repetition or a missing mandatory node and the whereabouts of the offending bits.  

A message is validated in isolation and not as part of a group or interchange. The validation does not detect duplication, semantic discrepancies or issues with control segments. It purely validates that the format of the message adheres to its EDI Spec.  

### The validator 

There is a single validator _EdiValidator_ for validating EDI messages. You can create one by either specifying the assembly name of the project where you stored the XSD files or by passing a delegate to resolve the correct XSD and return it as a stream. Use the assembly name if all of your XSD files are stored in the same project and a delegate if they are spread across multiple projects, or stored externally (as in a database or files on the disc).  

* Create validator with assembly name.
```cs
var ediValidator = EdiValidator.Create("EdiRuleXsdAssemblyName");  
```  
* Create validator with delegate.  
```cs
var ediValidator = EdiValidator.Create(XsdDelegate);  
...  
Stream XsdDelegate(MessageContext mc)
{
     // based on mc.XsdName, mc.Format, mc.Tag, mc.Version
     return YourStream;
} 
```  
Internally the validator uses XmlSerializer to serialize the instance to XML. All serializers are cached for reuse and the key to identify them is the full type name of the instance (_Type.FullName_).  
The validator also loads each XSD the first time only and then caches it for reuse. The key to identify the XSD's is the _XsdName_ as in the _MessageContext_ class.  
Both of the internal caches (XmlSerializers and XSD) will be recycled after a threshold is reached. The limits for both are configurable and can be set when creating the validator. The default value for both is 20.
* Create validator with cache thresholds.
```cs
var ediValidator = EdiValidator.Create("EdiRuleXsdAssemblyName", 10, 30);  
``` 
### Validate  

* Validate a message  
```cs
var ediMessage = YourMessage;
var result = EdiValidator.Create("EdiRuleXsdAssemblyName").Validate(ediMessage);  
```  
* Inspect the validation result  
```cs
if (result.HasErrors)
{
     List<string> errors = result.Flatten().ToList();
     // Inspect errors
     foreach (var error in errors)
     {
          // Log error, etc.
     }

     // Inspect error details and position
     var errorDetails = result.ErrorContext;
}    
```  
### The ErrorContext  

The context gives you additional information such as the tag and control number of the message, the error code which tells you what was the reason for the error and the collection of segment errors. The context represent a hierarchical structure with the message at the top, then drills a level down for a collection of segment errors grouped by segment and then another level down for data element errors per segment, grouped by the data element.  
You can either inspect the hierarchy in depth or call _Flatten_ on the validation result to present it as a list of errors.  
A flattened error message would look like this:  
> [BIG at pos 2] [245 at pos 1 with value 20070129] Data element is too long.  
[BIG at pos 2] [323 at pos 3 with value 20070129] Data element is too long.  
[NTE at pos 3] [3 at pos 2 with value If 0% VAT is charged and your VAT ID number is displayed above, this] Data element is too long.  
[NTE at pos 5] [3 at pos 2 with value This supply is exempt from VAT according to the section 64 of the Czec] Data element is too long.  
[PER at pos 31] [366 at pos 1 with value CN] Invalid code value.  
[N1 at pos 37] [98 at pos 1 with value DU] Invalid code value.  
[DTM at pos 39] [373 at pos 2 with value 20070129] Data element is too long.  
[TXI at pos 43] [955 at pos 4 with value noval] Invalid code value.  
[TXI at pos 43] [956 at pos 5 with value Customer VAT Number] Data element is too long.  

### Sample code

Please visit the [SDK](https://github.com/DonZoeggerle/ediFabric.Sdk.ObjectToEdi) for working samples.  