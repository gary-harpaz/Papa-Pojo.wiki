Papa Pojo processes template files in JSON format to produce its code output. By default it searches for files with .pppj extension but this can be configured. The most basic template type is a __Schema Source Template__. The data entity fields are declared directly in the template file. For example a Person schema may be declared as:
````
{
  "fields": {
    "firstName": "String",
    "lastName": "String",
    "age": "int"
  }
}
````  
In order to produce any code a template needs to define one or more __Schema Artifacts__. At a minimum the artifact should have a name and a type. The following example adds a Pojo artifact type named Person to the template:
````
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
This will produce a file Person.java with a Pojo class called Person. For interface and enum artifact types the name will determine the names of the interface and enum respectively.  
The artifacts will be created in the same folder as the template file. There two methods to control the artifact output folder. The first is using the path property. The second is using a template link.