To use the Papa Pojo command line interface enter the papa-pojo batch or shell scripts with appropriate options. They can be found in the bin folder included in the [binary distribution](../releases).
To output a short reference of available options enter:
````
papa-pojo -help
````  
####Search Option####
In [[Using The CLI]] the simplest use case was explained, which involves a single _-sources_ option along with a folder parameter paramter:
````
papa-pojo -sources path-to-src-folder
````
It is worth noting that all path parameters passed to the CLI can be relative paths including ones in other advanced options. For a more in depth understanding of this command the _-search_ option needs to be explained.
The _-search_ option is a directive interpreted by papa pojo which tells it how to locate template files. It is specified as:
````
-search r|nr folder[/pattern]
````
It has two parameters. The second folder parameter specifies in which folder to look for template files. The first parameter declares if the search should include sub folders as well (recursive r) or limited to the folder itself only (non recursive nr). Finally an optional pattern can be suffixed to the folder determining which template files will be matched by the search.  
The simple use case above is equivalent to the following more explicit command:
````
papa-pojo -sources path-to-src-folder -search r path-to-src-folder/*.pppj
````
By default when no other options are passed besides the _-source_ option the path parameter will be recursively searched for template files with _.pppj_ extension.  
Both the sources and the search options can be specified more than once. For instance if your sources are contained in two sibling folders and both of them can have templates use the execute the following command:
````
papa-pojo -sources folder-src1 -search r folder-src1 -sources folder-src2 -search r folder-src2
````
####Template Option####
If you would rather pass to the command line the exact templates files to match as parameters it can be done using the _-template_ option. For instance if you have two template files only with paths: tmp-path1 and tmp-path2 you can execute the command as:
````
papa-pojo -sources path-to-src-folder -template tmp-path1 -template tmp-path2
````
