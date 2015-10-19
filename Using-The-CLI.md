This section will cover the most common use case of the CLI.  
Consider the following java project structure:
````
src
 |
 com
  |
  company
   |
   Main.java
   DefaultOptions.pppj
   data
    |
    Customer.pppj
    Orders.pppj
    .
    .
    .    
````
To generate the source code execute the following command:
````
papa-pojo -sources path-to-src-folder
````
This tells Papa Pojo that src is a root source folder. This information is used when determining the artifact package name. If a Customer artifact was defined in 'Customer.pppj' then the package name for Customer will be the relative path between Customer and src with the path separator replaced by a _'.'_. In this case the package name is : "com.company.data".
The source folder path can also be specified relatively to the current working directory.  
With no other parameter specified Papa Pojo will scan the src folder and sub folders recursively searching for template files with _'.pppj'_ extension and parse them.  
Another useful command is '-clean'. It works the same way except that instead of generating schema artifacts it will match existing schema artifact files and delete them. Execute it using the following command:
````
papa-pojo -sources path-to-src-folder -clean
````
For further details about the CLI see [[Advanced CLI Usage]].
