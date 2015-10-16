A Pojo is a "Plain Old Java Object". It is used to represent simple data objects. Most ORM's (Object relational Mapper) frameworks such as hibernate, map database query results to Pojo objects.  
Using templates Pojo artifacts can be created either with or without getters and setters. The following example demonstrates these variants:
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
      "name" : "Person1",
      "encapsulateFields" : true

    },
    {
      "type" : "Pojo",
      "name" : "Person2",
      "encapsulateFields" : false
    }
  ]
}
````  
This yields two Pojo artifacts.  
_Person1.java_
````java
package com.company.sample;



public class Person1 {

    private String _firstName;
    private String _lastName;
    private int _age;

    public String getFirstName() { return _firstName; }
    public void setFirstName(String firstName) { this._firstName = firstName; }
    public String getLastName() { return _lastName; }
    public void setLastName(String lastName) { this._lastName = lastName; }
    public int getAge() { return _age; }
    public void setAge(int age) { this._age = age; }

}
````
_Person2.java_
````java
package com.company.sample;



public class Person2 {

    public String firstName;
    public String lastName;
    public int age;

}
````
You can fine tune capitalization of public members and prefixes as well. See [[Naming Conventions]] for details.
####Copy Styles####
Pojo artifacts can automatically generate class members that copy object data to another object instance. This is done using the "pojoCopyStyles" option. For Example:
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
      "name" : "Person",
      "pojoCopyStyles" : [ "copyConstructor" ]
    }
  ]
}
````
Yields this artifact code:
````java
ckage com.company.sample;



public class Person {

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
This uses the _"copyConstructor"_ style. There are six copy styles altogether:  

Style | Default Method Name | Is Factory
--- | --- | ---
copyConstructor | | true
memberFactory | copy | true
staticFactory | copy | true
staticMethod | copy | false
memberCopyTo | copyTo | false
memberCopyFrom | copyFrom | false

You can define more than one copy members such as:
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
      "name" : "Person",
      "pojoCopyStyles" : [ "memberFactory", "copyConstructor", "staticMethod" ]
    }
  ]
}
````
Which result in this artifact code:
````java
package com.company.sample;



public class Person {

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
        copy(source,this);
    }

    public Person copy() {
        Person target = new Person();
        copy(this,target);
        return target;
    }

    public static Person copy(Person source,Person target) {
        target._firstName = source.getFirstName();
        target._lastName = source.getLastName();
        target._age = source.getAge();
        return target;
    }

}
````
The _"memberFactory"_ and _"staticMethod"_ both have the default method name "copy". If you would like to change the former to "clone" and the latter To "copyFields" it can be declared as:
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
      "name" : "Person",
      "pojoCopyStyles" : [
        { "style" : "memberFactory" , "methodName" : "clone" },
        "copyConstructor",
        { "style" : "staticMethod" , "methodName" : "copyFields" }
      ]
    }
  ]
}
```` 
The resulting artifacts:
````java
package com.company.sample;



public class Person {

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
        copyFields(source,this);
    }

    public Person clone() {
        Person target = new Person();
        copyFields(this,target);
        return target;
    }

    public static Person copyFields(Person source,Person target) {
        target._firstName = source.getFirstName();
        target._lastName = source.getLastName();
        target._age = source.getAge();
        return target;
    }

}
````
####Properties####
Name | Type | Description
--- | --- | ---
extend | String | Used if the resulting Pojo class should extend from another class. The value is the base class name.
implement | String Array | Used if the resulting Pojo class should implement one or more interfaces. The values are the interface names to implement.

####[[Options|Option Reference]]####
_indentString, propertyCapitalization, publicFieldCapitalization, encapsulateFields, getterPrefix, imports, privateFieldPrefix, setterPrefix, pojoCopyStyles_
