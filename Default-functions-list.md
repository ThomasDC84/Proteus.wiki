
## callSubModule
This function is used inside a module to call a submodule, it is generally used if a module must have different behavior if an URL parameter change. It accept one optional parameter that specify the name of the submodule, if not given the name of the submodule is retrieved by the URL path, i.e.: mydomain.com/module/johnny/whatever, johnny will be considered the name of the submodule to load

## call ERS in the code

Use PROTEUS\reporter::getReport('reportID')->addContents(0, 'report your message');
0 is the error level you gave to the message

## get_template

This function needs two parameters, the first is the tag used to delimitate the text/html template that you want to manipulate, the second parameter can be either a file or a string containing text or html contents. It will return the string contained between the tags, i.e.:
`$string =
<html>
  <head>
    <title>some title</title>
  </head>
  <body>
    <div>
      <!--foo-->  //start tag
        The %{template}% to modify
      <!--/foo--> //end tag
    </div>
  </body>
</html>
$output = get_template('foo', $string);
echo $output;`

This will show the following output:

`The %{template}% to modify`


