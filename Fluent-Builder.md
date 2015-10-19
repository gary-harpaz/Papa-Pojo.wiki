Fluent API's make code more readable and less verbose. In Papa Pojo a fluent builder artifact is a class wrapper around a single Pojo artifact instance. For every field defined by the template the builder class will have a fluent setter method. For example:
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
      "type" : "FluentBuilder",
      "name" : "PersonBuilder",
      "dataArtifact" : "Person"
    }
  ]
}
````
The fluent builder class artifact must be linked to a Pojo artifact. This is expressed in the _"dataArtifact"_ property. The resulting builder class:
````java
package com.company.sample;

import com.company.sample.Person;


public class PersonBuilder {

    public PersonBuilder() {
        reset();
    }

    private Person _data;


    public static PersonBuilder newBuilder() {
        return new PersonBuilder();
    }

    public Person reset() {
        Person result = _data;
        _data = new Person();
        return result;
    }

    public Person getData() {
        return _data;
    }
    public PersonBuilder setFirstName(String firstName) {
        _data.setFirstName(firstName);
        return this;
    }
    public PersonBuilder setLastName(String lastName) {
        _data.setLastName(lastName);
        return this;
    }
    public PersonBuilder setAge(int age) {
        _data.setAge(age);
        return this;
    }

}
````
It is also possible to link to a Pojo artifact in another file if the builder class is declared in a [[linked template|Custom Artifact Paths#schema-link-templates]]. In this case Papa Pojo will also try to match _"dataArtifact"_ to artifacts defined by the _"linkTo"_ template.
####Using The Builder####
To create a new builder it is recommended to use the static _"newBuilder"_ method and follow up with setting the field values. You can change the name of the method using the _"fluentNewBuilderName"_ option.  
After initializing the fields you can invoke the _"getData"_ or _"reset"_ methods to get the new Pojo instance. The former will just return the data instance while the latter will also create a new instance. This lets you reuse the builder to create more data instances. To change these method names set the _"fluentGetDataName"_ and _"fluentResetBuilderName"_ options respectively.
This demonstrates the effect of these options:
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
      "type" : "FluentBuilder",
      "name" : "PersonBuilder",
      "dataArtifact" : "Person",
      "fluentNewBuilderName" : "createBuilder",
      "fluentGetDataName" : "returnInstance",
      "fluentResetBuilderName" : "resetInstance"
    }
  ]
}
````
This Yields the builder class:
````java
package com.company.sample;

import com.company.sample.Person;


public class PersonBuilder {

    public PersonBuilder() {
        resetInstance();
    }

    private Person _data;


    public static PersonBuilder createBuilder() {
        return new PersonBuilder();
    }

    public Person resetInstance() {
        Person result = _data;
        _data = new Person();
        return result;
    }

    public Person returnInstance() {
        return _data;
    }
    public PersonBuilder setFirstName(String firstName) {
        _data.setFirstName(firstName);
        return this;
    }
    public PersonBuilder setLastName(String lastName) {
        _data.setLastName(lastName);
        return this;
    }
    public PersonBuilder setAge(int age) {
        _data.setAge(age);
        return this;
    }

}
````
####Properties####
Name | Type | Description
--- | --- | ---
dataArtifact | String | Determines the Pojo artifact name which provides the underlying data for the builder class. This is a required property. 
extend | String | Used if the resulting builder class should extend from another class. The value is the base class name.
implement | String Array | Used if the resulting builder class should implement one or more interfaces. The values are the interface names to implement.

####[[Options|Option Reference]]####
_indentString, propertyCapitalization, setterPrefix, imports, privateFieldPrefix, privateFieldName, fluentNewBuilderName, fluentGetDataName, fluentResetBuilderName_
