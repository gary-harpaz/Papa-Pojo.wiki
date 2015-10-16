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
}
````
The immutable class artifact must be linked to a Pojo artifact. This is expressed in the _"dataArtifact"_ property. The resulting immutable class:
````java
package com.company.sample;

import com.company.sample.Person;


public class PersonRO {

    public PersonRO(Person data) {
        this._data = data;
    }

    private final Person _data;

    public String getFirstName() { return _data.getFirstName(); }
    public String getLastName() { return _data.getLastName(); }
    public int getAge() { return _data.getAge(); }


}
````
It is also possible to link to a Pojo artifact in another file if the immutable class is declared in a linked template. In this case Papa Pojo will also try to match _"dataArtifact"_ to artifacts defined by the _"linkTo"_ template.


