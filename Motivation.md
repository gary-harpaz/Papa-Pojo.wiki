#### Pojo Classes ####
Do you like coding in Java? Me too!! With Java you can produce __very reliable__ code. This is because java is a compiled type safe language. The compiler protects developers from making common coding mistakes early on in the development life cycle. Unit tests and excellent tooling help achieve easy refactorings and protect you from the dangers of introducing new changes.  
To benefit from all this and really get the most out of Java you should follow coding best practices and design patterns. For instance it is recommended to implement your "data objects" using Pojo classes. This is especially common when using an ORM. The Pojo class then quickly becomes the one "source of truth" regrading the database schema.
#### Caching Problem ####
A Pojo class however is useless when trying to apply it to other scenarios. What if you want to cache your data objects? The Pojo class should not be exposed to the caches client code because a developer might be tempted to alter the Pojo object like so:
````java
Person someGuy = PersonCache.getByid(1653);
someGuy.setAge(70); // This should not be allowed! Can the compiler prevent this?
````
 This in turn changes the cached value. Even worse, what if multiple threads access the same object instance and change it? The result is completely unpredictable.  
You could solve the problem by cloning the object before returning it to the client code. This however severely reduces throughput. Ninety nine percent of the time the query is read only so cloning is mostly redundant.  
Another solution is to create a read only interface and have the Pojo class implement it. The client code will then be exposed only to the read only interface.
````java
IPersonRO someGuy = PersonCache.getByid(1653);
someGuy.setAge(70); // This will not compile!!
((Person)someGuy).setAge(70); // This however will compile
````
It's not full proof because the client code can still cast the instance to the Pojo class but it's better then nothing.  
If you are familiar with using an ORM you know that at some point the schema will change and you will need to apply the change to the Pojo class. Of course you also need to re code your interface on __every schema change__ to match the new Pojo class. But why? The schema change was already applied to the Pojo class. Seems preety unnecessary.  
Another way to go is to use an immutable class wrapper around the Pojo object.
````java
ImmutablePerson someGuy = PersonCache.getByid(1653);
someGuy.setAge(70); // Does not compile. Read only safety at compile time. Problem solved.
````
This is almost completely write proof. Still this suffers from the same downside as the read only interface. The immutable class wrapper must be updated on __every schema change__.
#### Pojo Copying ####
A common requirement for data objects is to be able to copy or clone the data to a new instance. Usually a shallow copy will suffice, other times custom logic is used to create deep copies. You might think about implementing the `Cloneable` interface, but a quick google search about this will undoubtedly dissuade you. It seems there is a consensus that this is bad practice including Josh Bloch, author of some the core Java libraries, who recommends against implementing this interface.  
An alternative suggested by the community is to use external libraries which expose serialization API's to perform the copy. But what about performance? Under the hood serialization undoubtedly uses reflection. How can you be sure this won't cause a performance bottle neck in the future? What if you don't want or can't add a dependency to an external library? There can be many reasons for not wanting to add a dependency to your project (for the record Papa Pojo does not add a dependency to your project, you can stop using it whenever you want).  
Really the only option left is to implement a copy constructor in your Pojo class or some other copy method. For example:
````java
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

    public Person(Person source) {
        this._firstName = source.getFirstName();
        this._lastName = source.getLastName();
        this._age = source.getAge();
        //Difficult maintenance needs to change every time the Pojo class is updated
    }

    public Person() {
    }
}
````
Such copying methods are all similar. They will assign the source object fields to the target object fields line by line, field by field. __What about schema changes__? You guessed it, another error prone maintenance headache.  
#### Interfacing with generic API's ####
Often during development it is necessary to interact with other API's that are not type safe. These typically take the form of some key value store. It could be an HTTP query string, or a redis cache\ store etc. Often you need to read or write the data fields using Strings that are identical to the Pojo object field names. The Pojo class however provides no help in converting it's hard coded field names to Strings.  
When faced with this scenario developers split into two groups. The first group will hard code the field name as a literal String whenever the value needs to be accessed.
````java
public class PersonController extends HttpServlet {

  public void init() throws ServletException {
  }

  public void doGet(HttpServletRequest request,
                    HttpServletResponse response)
            throws ServletException, IOException {
      response.setContentType("text/html");
      //hard coded string literal, welcome back to 2001
      int personID=Integer.parseInt(request.getParameter("id"));      
      ImmutablePerson someGuy = PersonCache.getByid(personID);
      PrintWriter out = response.getWriter();
      out.println("<h1>Name = "+someGuy .firstName+" "+someGuy.lastName+"</h1>");
  }
  
  public void destroy() {
  }
}
````
The more industrious group will create an enum whose members are identical to the Pojo field names.
````java
public enum PersonFields {
    id,
    firstName,
    lastName,
    age
}
````
````java
public class PersonController extends HttpServlet {

  public void init() throws ServletException {
  }

  public void doGet(HttpServletRequest request,
                    HttpServletResponse response)
            throws ServletException, IOException {
      response.setContentType("text/html");
      int personID=Integer.parseInt(request.getParameter(PersonFields.id.toString()));      
      ImmutablePerson someGuy = PersonCache.getByid(personID);
      PrintWriter out = response.getWriter();
      out.println("<h1>Name = "+someGuy .firstName+" "+someGuy.lastName+"</h1>");
  }
  
  public void destroy() {
  }
}
````
Both solutions are poor maintenance choices and add to the coding overhead __whenever a schema change occurs__.  
More often then not the change will be applied only to the Pojo class leaving the enum or String literals outdated. This can result in bugs which will be detectable only at run time sometimes when already in production.
#### Fluent API ####
Fluent API's started making an appearance a few years back and have gained popularity ever since. It is claimed that they improve code readability. If you want to construct your Pojo objects using a fluent API you have to code a fluent builder class manually.  
The process is pretty repetitive and every Pojo field will correspond to a builder class method. This also adds yet another maintenance overhead on __every schema change__.  
#### So What's the point? ####
The point dear patient reader is that a Pojo class is a completely unsuitable candidate for schema definition purposes. It is currently used this way by default because there really isn't a better option. I believe that it's high time programming languages should support this internally and provide some sort of mechanism to define a type safe hard coded schema which is also reusable for multiple purposes. Alas until such times ...
### Enter Papa Pojo! ###