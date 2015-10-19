Papa Pojo produces Java code files from JSON formated template files. By default it searches for files with _.pppj_ extension but this can be configured. The most basic template type is a _Schema Source Template_. It declares the data object fields directly in the template file.  
This template example defines a Person schema as:
````json
{
  "fields": {
    "firstName": "String",
    "lastName": "String",
    "age": "int"
  }
}
````  
To produce any code a template needs to define one or more __Schema Artifacts__. At a minimum the artifact should have a name and a type. The following example adds a Pojo artifact type named Person to the template:
````json
{
  "fields": {
    "firstName": "String",
    "lastName": "String",
    "age": "int"
  },
  "artifacts": [
    {
      "type" : "Pojo",
      "name" : "Person"
    }
  ]
}
````
This will produce a file _Person.java_ with a [[Pojo]] class called Person. Interface and enum names are also set using the artifact "name" property.  
By default artifacts are created in the same folder as the template file. There are two methods to change the output folder. The first is using the "path" artifact property. The second is using a _schema link template_. For further details see [[Custom Artifact Paths]]. 
Papa Pojo supports many options for customizing the output artifacts. For example the previous template will produce getter and setter methods capitalized according to the camelCase naming convention (getAge, setAge etc.). This is the default value. To change the convention to PascalCase (GetAge, SetAge etc.) the option can be specified such:
````json
    {
      "type" : "Pojo",
      "name" : "Person",
      "propertyCapitalization" : "PascalCase"
    }
````
When specified in this manner the option will only effect the Person class.  
Consider the following template:
````json
{
  "fields": {
    "firstName": "String",
    "lastName": "String",
    "age": "int"
  },
   "options" : {
      "getterPrefix" : ""
  },
  "artifacts": [
    {
      "type" : "Pojo",
      "name" : "Person1",
      "propertyCapitalization" : "PascalCase"
    },
    {
      "type" : "Pojo",
      "name" : "Person2"
    }
  ]
}
````
This example shows how to specify the _getterPrefx_ option at the template level. This will effect all artifacts defined in the template. Person1 will have Age and SetAge, Person2 will have age and setAge.   
Even more powerful is the ability to define a _Default Options Template_. This template contains only options and nothing else. For instance assume the following template is defined:  
_MyJavaProject/src/main/java/DefaultOptions.pppj_
````json
{
    "options" : {
        "getterPrefix" : "",
        "privateFieldPrefix" : "m_",
        "propertyCapitalization" : "PascalCase"
  }
}
````
It will effect all templates which are placed in the default options sub path such as:
_MyJavaProject/src/main/java/com/company/Person.pppj_ and
_MyJavaProject/src/main/java/com/company/Order.pppj_  
Both templates will be effected by the default values. Naturally options defined at the template level override the default template values and options defined at the artifact level override the options defined at the template level.  
Thus it is possible to define default options according your teams specific code conventions once and mostly forget about it. If necessary it is always possible to override options at more specific levels.  
See the [[default options|Default Options]] file used by Papa Pojo and tweak it to fit your conventions.