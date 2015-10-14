#### Option Value Hierarchy ####
In Papa Pojo templates there are three levels of option values:
* Default Options Level - Affects all template files within the same folder or child folders of the default options template. A default options template can not define schemes, sub schemes or artifacts. Only options. 
* Template Options Level - Affects all artifacts that are defined in the template file. Override options defined by the default options template.
* Artifact Level - Affect only the specific artifact in which the option is defined. Overrides options at the template level and default options template levels.  

For an example how to apply options at each level see [[Key Concepts]].  
#### Common Options ####
Some options are specific to a single artifact type while others may apply to all or many artifact types. This section discusses the latter common options.
##### Imports Option #####
This option applies to all artifact types. It determines which import statements will be output at the top of the artifact _.java_ file. This is useful if your field types include classes that need to be imported. The value is specified using a JSON array of strings.  
For example in the following template:
````json
{
  "fields": {
    "firstName": "String",
    "lastName": "String",
    "age": "int",
    "phoneNumbers" : "List<String>"
  },
  "artifacts": [
    {
      "type" : "Pojo",
      "name" : "Person",
      "imports" : [ "java.util.List" ]
    }
  ]
}
````