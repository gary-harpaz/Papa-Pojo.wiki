Papa Pojo is a command line tool intended for use by java developers. It auto generates .java code files containing classes, interfaces and enums which implements common design patterns. The "source" used to generate this code are simple JSON formatted template files. They define the fields and field types that should appear in the output and options necessary to configure it.
#### Which patterns are supported by Papa Pojo? ####
* Pojo Object
* Pojo Shallow Copy
* Read Write Interface
* Read Only Interface
* Immutable Class
* Fluent Builder Class
* Field Enum  

#### What happens if I want to customize the code output with my own methods, then I'm stuck right? ####
Not really. You can use Papa Pojo to create base classes and extend them with your own functionality. Also by overriding the base class methods you can completely customize the generated code to do whatever you need it to do.
#### I'm still not convinced ####
Well maybe you should take a look at a simple template [[Example]], or perhaps you just require some [[Motivation]]?