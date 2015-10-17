A field enum artifact is quite simply an enum whose members correspond to the schema fields names. It has two common use cases.  
Iterating the schema fields is easy via the _"(EnumName).values()"_ method. It also helps when interfacing with generic key-value like API's, such as query strings. The enum members can be used as keys. When a schema has changed and the artifact is rebuilt you should get a compile time error which for instance can alert you to change an ajax get request parameters etc..  
Example template:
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
    },
    {
      "type" : "FieldEnum",
      "name" : "PersonFields"
    }
  ]
}
````
Yields this enum:
````java
package com.company.sample;



public enum PersonFields {

    firstName,
    lastName,
    age

}
````
