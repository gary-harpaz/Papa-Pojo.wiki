Interface artifacts declare getter and setter abstract methods according to their schema. If an interface is read only it will have only getter methods. You can get a Pojo artifact to implement an interface artifact using  its _implement_ property.
This is demonstrated by the following example template:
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
      "implement" : [ "IPerson", "IPersonRO" ]
    },
    {
      "type" : "Interface",
      "name" : "IPerson",
      "isReadOnly" : false
    },
    {
      "type" : "Interface",
      "name" : "IPersonRO",
      "isReadOnly" : true
    }
  ]
}
````
_Person.java_:
````java
package com.company.sample;



public class Person implements IPerson, IPersonRO {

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
_IPerson.java_:
````java
package com.company.sample;



public interface IPerson {

    String getFirstName();
    void setFirstName(String firstName);
    String getLastName();
    void setLastName(String lastName);
    int getAge();
    void setAge(int age);

}
````
_IPersonRO.java_:
````java
package com.company.sample;



public interface IPersonRO {

    String getFirstName();
    String getLastName();
    int getAge();

}
````
####Properties####
Name | Type | Description
--- | --- | ---
isReadOnly | Boolean | When false the interface will have both getter and setter methods, otherwise only getters. Default value is false.
extend | String | Used if the resulting interface should extend from another interface . The value is the base interface name.

####[[Options|Option Reference]]####
_indentString, propertyCapitalization, getterPrefix, imports, setterPrefix_