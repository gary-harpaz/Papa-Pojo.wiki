By default an artifact file is created in the same folder as the template in which it is defined. In this section two methods are reviewed that can affect the resulting path to artifact file.
####The Path Parameter###
To change the output path you can set artifact _path_ property. Its value is the relative path between the template folder and artifact output folder. For Example:
````json
{
  "fields": {
    "firstName": "String",
    "lastName": "String",
    "age": "int"
  },
  "artifacts": [
    {
      "type": "Pojo",
      "name": "Person1",
      "path": "java//main"
    },
    {
      "type": "Pojo",
      "name": "Person2",
      "path": "../"
    }
  ]
}
````
The _Person1.java_ artifact will be created in a sub folder "java/main" relative to the template folder.
The _Person2.java_ artifact will be created in the templates parent folder.
###Schema Link Templates####
