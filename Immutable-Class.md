An immutable class has one or more fields that can be initialized once during the class constructor and remain constant afterwards. It is much more write proof then a read only interface. For this reason it has great importance in multi threaded applications. An immutable object accessed by multiple thread is inherently thread safe without any need for thread synchronization.  
There are several methods to implement immutable objects. Within the context of Papa Pojo templates an immutable class is a wrapper class around a single Pojo artifact intance. By exposing only getter methods that refer to the Pojo getters the "data" is protected from writes at compile time.  
Consider this example:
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
      "type" : "ImmutableClass",
      "name" : "PersonRO",
      "dataArtifact" : "Person"
    }
  ]
````



