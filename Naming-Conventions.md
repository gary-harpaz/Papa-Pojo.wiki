#### Capitalization Types ####
Papa Pojo supports several options which determine the capitalization style of various artifact members. These can be assigned with the following possible capitalization types values:

* camelCase - Lowercase first letter uppercase letter at the start of each word
* PascalCase - Uppercase letter at the start of each word
* ALL_CAPS - All uppercase letters. Separates words with underscore
* None - No special capitalization is applied

The capitalization options are:
* propertyCapitalization - Affects getter an setter formatting in artifact types : [[Pojo]], [[Interface]], [[Immutable Class]] and [[Fluent Builder]]. Default value is "camelCase".  
* publicFieldCapitalization - Affects only [[Pojo]] artifcats. When the option encapsulateFields is set to false the Pojo will contain only public fields without getters and setters capitalized according to this option. Default value is "camelCase".
* enumCapitalization - Affects only [[Field Enum]] artifact types. Determines the enum member capitalization. Default value is "camelCase".

#### Member Prefixes ####