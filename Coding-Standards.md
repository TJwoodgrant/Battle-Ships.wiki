## Coding Standards

Variables, classes, constructors, properties, delegate, enumerations, arguments in methods, methods, constants, and fields will all use the pascal case.

When declaring private variables, an "_" will be used. i.e "_variable". Public variables will use normal pascal case. i.e "VariableOne". 

Object Initializers will be used:

NOT: Class Variable = new Class();
     
Variable.Name = "Name";

YES: Class Variable = new Class
     {

         Name = "Name";

     }