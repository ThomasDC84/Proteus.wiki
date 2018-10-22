## callSubModule
This function is used inside a module to call a submodule, it is generally used if a module must have different behavior if an URL parameter change. It accept one optional parameter that specify the name of the submodule, if not given the name of the submodule is retrieved by the URL path, i.e.: mydomain.com/module/johnny/whatever, johnny will be considered the name of the submodule to load

## call ERS in the code

Use PROTEUS\reporter::getReport('reportID')->addContents(0, 'report your message');
0 is the error level you gave to the message