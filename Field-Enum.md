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
####Enum Options####
Many developers, such as myself, are not fond of handling nulls. This is a big topic well documented in coding articles. When parsing some string representation of our Pojo artifact checking the field name validity can be done by converting the name to its corresponding enum member.  
When the string does not match a valid field name instead of using a null enum value consider using an undefined enum member. Such a member can be added to the artifact by setting the _"undefinedMember"_ option.  
To set the member capitalization style, use the _"enumCapitalization"_ option. The following example demonstrates the effects of these options:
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
      "name" : "PersonFields",
      "undefinedMember" : "None",
      "enumCapitalization" : "ALL_CAPS"
    }
  ]
}
````
Yield the enum artifact:
````java
package com.company.sample;



public enum PersonFields {

    NONE,
    FIRST_NAME,
    LAST_NAME,
    AGE

}
````
####[[Options|Option Reference]]####
_indentString, enumCapitalization, undefinedMember, imports_