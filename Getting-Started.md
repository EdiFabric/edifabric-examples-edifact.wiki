## This wiki refers to version 7.3.0 only. For the latest please visit www.edifabric.com

1. First, install NuGet. Then, **install ediFabric.Framework** from the package manager console: 

  `PM> Install-Package ediFabric.Framework`

2. [**Purchase or handcraft**](http://edifabric.com/index.html#pricing) the classes needed for reading and creating.  

3. **Add the classes to**:  

   1. **A single assembly**  
Add the selected classes to a project in your Visual Studio solution and add a reference to that project.  
When reading EDI documents, the name of the project must be passed in as a parameter and will be used by the framework to resolve the assembly. 

   1. **Multiple assemblies**  
Add the selected classes to multiple projects in your Visual Studio solution and add references to these projects. When reading EDI documents you must wrap the following delegate:  
`Func<MessageContext, Assembly> RulesAssembly`  
This delegate takes MessageContext and returns an Assembly. The **MessageContext** contains properties extracted from the EDI document, such as Format (X12 or Edifact or else), Version (004010 or D97B), Tag (810 or INVOIC) and the name of the XSD file, which is a combination of these (EF_X12_004010_810.xsd or EF_EDIFACT_D97B_INVOIC.xsd). 

1.  **Add the XSD files to**:  

   1. **A single assembly**  
Add the selected XSD files to a project in your Visual Studio solution and add a reference to that project. Set the Build Action of each XSD file to Embedded Resource. When validating EDI documents, the name of the project must be passed in as a parameter and will be used by the framework to resolve the assembly.  

   1. **Multiple assemblies or external storage**  
Add the selected XSD files to multiple projects in your Visual Studio solution and add references to these projects.  
Set the Build Action of each XSD file to Embedded Resource. You can also store the XSD files in an external database or elsewhere. When validating EDI documents you must wrap the following delegate:  
`Func<MessageContext, Stream> XsdStream`  
This delegate takes MessageContext and returns the XSD as a Stream. This way you can tackle the large size of the XSD files by implementing an efficient way of retrieving them.

**Note:** Class files and XSD files can both be added to the same project, or to an existing project as well. They can only be added to the root level of the project and not into project subfolders.

**Note:** The framework resolves the assemblies by calling `System.Reflection.Assembly.Load`. You can supply compiled assemblies on the fly, without a project reference, by either dropping them to the GAC or to an [assembly load path](https://msdn.microsoft.com/en-us/library/yx7xezcf.aspx).  

**Note:** ediFabric Framework is signed with our internal key which is not included with the source code.  

**Note:** All XSD streams are cached internally and a copy is always retrieved from the cache. To update this the AppDomain must be unloaded. The cache uses the XSD name from MessageContext as the key.  

**EDI spec namespaces**  

You are allowed to change the prefix of the EDI Spec namespaces (the C# classes) in case you want to conform to a naming convention you might have in place. This is the only thing that can be customised in the specs, so ensure that no other changes were accidentally made, otherwise the spec will be rendered invalid. The namespace format is defined as:   
**{prefix}.{format}{version}{tag}**  
where:   
{prefix} is a free string (_EdiFabric.Rules_ by default)  
{format} is X12 or EDIFACT  
{version} is the EDI document version  
{tag} is the EDI document tag (or message ID)  

Change the {prefix} to anything you want. After you had changed it and rebuilt the assembly, the new prefix needs to be passed in either as a string (when storing all classes in a single project) or as a delegate (when storing the classes in multiple assemblies). It uses a similar delegate as for the assembly:  
`Func<MessageContext, string> RulesNamespacePrefix`  
which resolves the prefix string based on the information in the MessageContext. 


  