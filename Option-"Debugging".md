Papa Pojos option system was discussed in [[Value Hierarchy]]. If you create a complicated hierarchy it could potentially become difficult to track the origin of an option value. To understand what level declares the value use the _debugOptions_ property.
For example: 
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
      "debugOptions" : true
    }
  ]
}
````
When Papa Pojo executes any artifact marked with "debugOptions" : true it will output to the shell window all values that affected it and their origins.