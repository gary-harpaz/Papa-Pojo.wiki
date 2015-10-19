This option applies to all artifact types. It determines which import statements will be output at the top of the artifact _.java_ file. This is useful if your field types include classes that need to be imported. The value is specified using a JSON array with string members.  
For example in the following template:
````json
{
  "fields": {
    "firstName": "String",
    "lastName": "String",
    "age": "int",
    "phoneNumbers" : "List<String>"
  },
  "artifacts": [
    {
      "type" : "Pojo",
      "name" : "Person",
      "imports" : [ "java.util.List" ]
    }
  ]
}
````
The imports value is required in the output _.java_ file:
````java
package com.company.sample;

import java.util.List;


public class Person {

    private String _firstName;
    private String _lastName;
    private int _age;
    private List<String> _phoneNumbers;

    public String firstName() { return _firstName; }
    public void setFirstName(String firstName) { this._firstName = firstName; }
    public String lastName() { return _lastName; }
    public void setLastName(String lastName) { this._lastName = lastName; }
    public int age() { return _age; }
    public void setAge(int age) { this._age = age; }
    public List<String> phoneNumbers() { return _phoneNumbers; }
    public void setPhoneNumbers(List<String> phoneNumbers) { this._phoneNumbers = phoneNumbers; }

}
````
Without it the phoneNumbers field would not compile. Alternatively the fully qualified class name could have been used : "phoneNumbers" : "java.util.list.List<String>".