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
It is also possible to link to a Pojo artifact in another file if the immutable class is declared in a [[linked template|Custom Artifact Paths#schema-link-templates]]. In this case Papa Pojo will also try to match _"dataArtifact"_ to artifacts defined by the _"linkTo"_ template.
####Copying The Data###
It is a common requirement for immutable classes to be able to copy their underlying data on demand. It can then be modified and encapsulated again to a new immutable class instance. This is common when updating cached data because it creates a "transaction like" behavior for in memory data.  
To expose a copy member you must set the _"immutableCopyDataMember"_ option. It determines the method name used to copy the data.  
Another issue with immutable classes is called "defensive copying". The code responsible to create the immutable class can also keep a reference to the data passed in the class constructor. It can potentially be used to change the underlying data.  
If you want to protect against such a scenario set the _"immutableDefensiveCopy"_ option to true. This will cause the class constructor to create a copy of the source parameter before setting the immutable data field. The cost is a potentially redundant copy operation every time an immutable object is created.
This example demonstrates the effects of these options:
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
      "dataArtifact" : "Person",
      "immutableCopyDataMember" : "cloneData",
      "immutableDefensiveCopy" : true
    }
  ]
````
Yields the artifact:
````java
package com.company.sample;

import com.company.sample.Person;


public class PersonRO {

    public PersonRO(Person data) {
        data =  new Person(data);
        this._data = data;
    }

    private final Person _data;

    public String getFirstName() { return _data.getFirstName(); }
    public String getLastName() { return _data.getLastName(); }
    public int getAge() { return _data.getAge(); }

    public Person cloneData() {
        return new Person(_data);
    }

}
````
If the Pojo artifact declared in _"dataArtifact"_ has no [[Copy Styles|Pojo#copy-styles]] a _"copyConstructor"_ style will be automatically added to it.
####Properties####
Name | Type | Description
--- | --- | ---
dataArtifact | String | Determines the Pojo artifact name which provides the underlying data for the immutable class. This is a required property. 
extend | String | Used if the resulting immutable class should extend from another class. The value is the base class name.
implement | String Array | Used if the resulting immutable class should implement one or more interfaces. The values are the interface names to implement.

####[[Options|Option Reference]]####
_indentString, propertyCapitalization, getterPrefix, imports, privateFieldPrefix, privateFieldName, immutableCopyDataMember, immutableDefensiveCopy_