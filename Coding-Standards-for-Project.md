## Coding Standards for projects

Variables, classes, constructors, properties, delegate, enumerations, arguments in methods, methods, constants, and fields will all use the pascal case.


When declaring private variables, an "_" will be used. i.e "_variable". Public variables will use normal pascal case. i.e "Variable".


Curly brackets will be vertically aligned. 


Avoid using abbreviations within variables names. i.e "UserGroup" instead of "usrGrp"

Use predefined type names instead of system type names like Int16, Single, UInt64, etc
eg. string firstName;
int lastIndex;
not: 
String firstname;
int16 lastIndex;


Declare all member variables at the start of a class. 


organize namespaces with a clearly defined structure
eg. 
namespace Company.Product.Module.SubModule
