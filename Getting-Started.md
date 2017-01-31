### Single project
 
1. First, install NuGet. Then, **install ediFabric.Framework** from the package manager console: 

  `PM> Install-Package ediFabric.Framework`

2. [**Purchase or handcraft**](http://edifabric.com/index.html#pricing) the classes needed for parsing and generation.
3. Add the selected classes to a project in your Visual Studio solution and add a reference to that project.
4. Add the selected XSD files to a project in your Visual Studio solution and add a reference to that project.
5. Set the Build Action of each XSD file to Embedded Resource.

**Note:** Class files and XSD files can both be added to the same project, or to an existing project as well. They can only be added to the root level of the project and not into project subfolders.

When reading or validating an EDI document, the name of the project will be passed in as a parameter. The name of the project will be used by the framework to resolve the assembly. 

**Note:** The framework resolves the assemblies by calling `System.Reflection.Assembly.Load`. You can supply compiled assemblies on the fly, without a project reference, by either dropping them to the GAC or to an [assembly load path](https://msdn.microsoft.com/en-us/library/yx7xezcf.aspx).

ediFabric Framework is signed with our internal key which is not included with the source code.

### Advanced options

You can store your classes or XSD files across multiple projects. In this case, you will need to provide a delegate when reading or validating that specifies the following: 
  
1. **Reading**  
`Func<MessageContext, Assembly> RulesAssembly`  
This delegate takes MessageContext and returns the Assembly. The MessageContext contains properties extracted from the EDI document, such as Format (X12 or Edifact or else), Version (004010 or D97B), Tag (810 or INVOIC) and the name of the XSD file, which is a combination of these (EF_X12_004010_810.xsd or EF_EDIFACT_D97B_INVOIC.xsd) 
   
2. **EDI spec namespaces**  
You are allowed to change the prefix of the EDI Spec namespaces (the C# classes). This is will allow you to conform to any naming convention you might have in place. This is the only thing that can be customised so ensure that no other changes were accidentally made, otherwise the spec will be rendered invalid. The namespace format is defined as:   
**{prefix}.{format}{version}{tag}**  
where: 
{prefix} is a free string (_EdiFabric.Rules_ by default)  
{format} is X12 or EDIFACT  
{version} is the EDI document version  
{tag} is the EDI document tag (or message ID)  

Once you had changed the prefix and rebuilt the assembly, the new prefix needs to be passed either as a string (when storing all classes in a single project) or as a delegate (when storing the classes in multiple assemblies) to EdiReader.


  