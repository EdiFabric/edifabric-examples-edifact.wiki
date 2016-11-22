1. First, install NuGet. Then, install ediFabric.Framework from the package manager console: 

  `PM> Install-Package ediFabric.Framework`

2. Purchase or handcraft the classes needed for parsing and generation.
3. Add the selected classes to a project in your Visual Studio solution and add a reference to that project.
4. Update the *.config file to point to the assembly name of the project where you added the classes:

    `<appSettings>`  
      `<add key="EdiFabric.RulesAssemblyName" value="YourRulesAssemblyName"/>`  
    `</appSettings>`

5. Add the selected XSD files to a project in your Visual Studio solution and add a reference to that project.
6. Set the Build Action of each XSD file to Embedded Resource.
7. Update the *.config file to point to the assembly name of the project where you added the XSD files:  

    `<appSettings>`  
    `<add key="EdiFabric.XsdAssemblyName" value="YourXSDAssemblyName"/>`  
    `</appSettings>`

**Note:** Class files and XSD files can both be added to the same project, or to an existing project as well. They can only be added to the root level of the project and not into project subfolders.