#### Capitalization Types ####
There are several options that determine the capitalization style for artifact members. They can be assigned with the following possible capitalization types values:

* camelCase - Lowercase first letter uppercase letter at the start of each word
* PascalCase - Uppercase letter at the start of each word
* ALL_CAPS - All uppercase letters. Words are separated by an underscore
* None - No special capitalization applied

The options are:
* propertyCapitalization - Affects getter and setter formatting for artifact types : [[Pojo]], [[Interface]], [[Immutable Class]] and [[Fluent Builder]]. Default value is "camelCase".  
* publicFieldCapitalization - Affects only [[Pojo]] artifcats. When the option encapsulateFields is set to false a Pojo will contain only public fields with no getters or setters. They are formatted according to this option. Default value is "camelCase".
* enumCapitalization - Affects only [[Field Enum]] artifactd. Sets the enum member capitalization. Default value is "camelCase".

#### Member Prefixes ####
Other conventions involve fixed prefix for getters setters and private fields. These are set using the options:
* getterPrefix - Default value is "get".
* setterPrefix - Default value is "set".
* privateFieldPrefix - Default value is "_".

The options apply to several artifact types. See the table in [[Option Reference]] for details.