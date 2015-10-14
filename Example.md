To demonstrate the power of Papa Pojo the following template file is provided:  
_sample.pppj_  
```json
{
  "fields": {
    "firstName": "String",
    "lastName": "String",
    "age": "int"
  },
  "artifacts": [
    {
      "type" : "Pojo",
      "name" : "Person",
      "implement" : [ "IPerson" ],
      "pojoCopyStyles" : [ "copyConstructor" ]
    },
    {
      "type" : "Interface",
      "name" : "IPerson",
      "isReadOnly" : true
    },
    {
      "type" : "ImmutableClass",
      "name" : "PersonRO",
      "dataArtifact" : "Person"
    },
    {
      "type" : "FluentBuilder",
      "name" : "PersonBuilder",
      "dataArtifact" : "Person"
    },
    {
      "type" : "FieldEnum",
      "name" : "PersonFields"
    }
  ]
}
```  
This is sufficient to produce the five following source files:  
_Person.java_
````java
package com.company.sample;



public class Person implements IPerson {

    private String _firstName;
    private String _lastName;
    private int _age;

    public String getFirstName() { return _firstName; }
    public void setFirstName(String firstName) { this._firstName = firstName; }
    public String getLastName() { return _lastName; }
    public void setLastName(String lastName) { this._lastName = lastName; }
    public int getAge() { return _age; }
    public void setAge(int age) { this._age = age; }

    public Person() {
    }

    public Person(Person source) {
        this._firstName = source.getFirstName();
        this._lastName = source.getLastName();
        this._age = source.getAge();
    }

}
````  
_IPerson.java_
````java
package com.company.sample;



public interface IPerson {

    String getFirstName();
    String getLastName();
    int getAge();

}
````  
_PersonRO.java_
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
_PersonBuilder.java_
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
_PersonFields.java_  
````java
package com.company.sample;



public enum PersonFields {

    firstName,
    lastName,
    age

}
````  
