#### Option Value Hierarchy ####
In Papa Pojo templates there are three levels of option values:
* Default Options Level - Affects all template files within the same folder or child folders of the default options template. A default options template can not define schemes, sub schemes or artifacts. Only options. 
* Template Options Level - Affects all artifacts that are defined in the template file. Override options defined by the default options template.
* Artifact Level - Affect only the specific artifact in which the option is defined. Overrides options at the template level and default options template levels.  

For an example how to apply options at each level see [[Key Concepts]].