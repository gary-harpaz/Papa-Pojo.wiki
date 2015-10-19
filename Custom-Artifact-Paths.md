By default an artifact file is created in the same folder as the template in which it is defined. In this section two methods are reviewed that can affect the resulting path to the artifact file.
####The Path Parameter###
To change the output path you can set the artifact _path_ property. Its value is the relative path between the template folder and artifact output folder. Template example _Person.pppj_:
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
A _Schema Link Template_ does not declare any schema fields. Instead in is linked to a _schema source template_ which contains the actual schema field definitions. Artifacts declared in the link template will be created relative to the link template folder.   
Assuming the previous template file resides in a folder named "people", a link template can be placed in a sibling folder "more-people" and declared as:
````json
{
  "linkTo": "../people/Person.pppj",
  "artifacts": [
    {
      "type": "Pojo",
      "name": "Person3"
    }
  ]
}
````
In this example _Person3_ artifact path will be "more-people/Person3.java".  
The _linkTo_ parameter value is the relative path between the link template folder to the source template file. Another interesting feature provided by link templates is the ability to declare artifacts that belong to the same schema in different files. 