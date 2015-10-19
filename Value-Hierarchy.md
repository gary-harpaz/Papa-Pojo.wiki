Papa Pojo templates have three levels of option values:
* Default Options Level - Affects all template files within the same folder as the default options template or its child folders. A default options template can not define schemes, sub schemes or artifacts. Only options. See [[Default Options]] for an example.
* Template Options Level - Affects all artifacts defined by the template file. Override the default option template level.
* Artifact Level - Affect only the specific artifact the option is applied to. Overrides options at the template level and default options template levels.  

The following example demonstrates applying options:
````json
{
  "fields": {
    "firstName": "String",
    "lastName": "String",
    "age": "int"
  },
   "options" : {
      /* Option applied at the template level */
      "getterPrefix" : ""
  },
  "artifacts": [
    {
      "type" : "Pojo",
      "name" : "Person1",
      /* Option applied at the artifact level */
      "propertyCapitalization" : "PascalCase"
    },
    {
      "type" : "Pojo",
      "name" : "Person2"
    }
  ]
}
````

