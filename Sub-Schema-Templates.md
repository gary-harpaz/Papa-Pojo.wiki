In development we sometimes encounter a situation where a representative data object must be used instead of a full large data object. The sub data object needs only a small subset of fields exposed by the large data object. This is common when implementing a master details pattern. The details view uses all the fields exposed by the data object but the master view might use only the title and id.  
The master view is typically a list or a tree and features some searching functionality. The user will enter a query which is executed against a data store. If the query results are returned as the larger object, i.e. details object, this causes a lot of wasted traffic and degraded query performance. Sometimes the data object is serialized all the way back to the client wasting even more traffic.  
Using a _sub schema template_ might help you to implement master details correctly. Declare your details schema in a regular _schema source template_ and your masters schema in a _sub schema template_. Consider the following details template _Person.pppj_:
````json
{
  "fields": {
    "id": "String",
    "firstName": "String",
    "lastName": "String",
    "age": "int",
    "address": "String",
    "birthDate": "Date",
    "deathDate": "Date",
    "email": "String",
    "gender": "String",
    "height": "double",
    "weight": "double",
    "fatherName": "String",
    "motherName": "String",
    "nationality": "String"
  },
  "artifacts": [
    {
      "type" : "Pojo",
      "name" : "Person",
      "imports": [ "java.util.Date" ]
    }
  ]
}
````
A _sub schema template_ can link to this template and declare only the small sub set of field names required by the masters view. For instance in _PersonHeader.pppj_:
````json
{
  "subTemplateFields" : [
    "id",
    "firstName",
    "lastName",
    "email"
  ],
  "linkTo" : "Person.pppj",
  "artifacts": [
    {
      "type": "Pojo",
      "name": "PersonHeader"
    }
  ]
}
````
This expresses an important relationship between the details and the master that is only implied when using standard coding methods. Firstly the field types are identical in both views. With standard coding the types would have been declared twice and could change independently. If for instance the "id" type were to change from String to int only the _schema source template_ needs to change. All sub template artifacts will be affected automatically.  
Secondly the sub template provides protection against schema changes in the schema source. A field name declared in the sub template must also be declared in the schema source and Papa Pojo validates that this it the case. Otherwise the sub template can not be parsed.  
The _linkTo_ parameter value connects between a _sub schema template_ and a _schema source template_. It is most conveniently expressed at the relative path between the sub template folder to the source template file. In this example both templates reside in the same folder. Papa Pojo will validate the link when executed and alert if there is an error.
