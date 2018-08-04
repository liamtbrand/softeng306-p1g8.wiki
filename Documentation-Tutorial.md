Each module needs to be documented in the [Architectural Design](./Architectural-Design) section of the wiki.

When you create or update a module, make sure to update the corresponding documentation in the wiki.

To create documentation for the module, create a new page for the module in the wiki with the module name, followed by Module, and add it to the sidebar, as well as to the [Architectural Design](./Architectural-Design) page.

Documentation for a module should include:
- Data Flow Diagram
- UML Diagram (if applicable)
- Description

[draw.io](http://draw.io/) is used to create the diagrams for both the Data Flow Diagram, and UML Diagram. You can use UMLet to generate initial diagram from the source code.
The UML Diagram ideally also includes the responsibilities of each class/interface.

To upload the diagrams to the wiki, clone with wiki repository and upload both the .xml for the diagram, as well as the rendered .png, with the same names. Important: don't forget the .xml as we don't want to have to recreate the diagram to modify it later.

To add the images to the module's wiki page, use the following markdown formatting:<br>
```![Alternative Text](./Image%20Name.png)```

If there is an open issue for missing documentation on github, please close the issue when you have finished documenting it.