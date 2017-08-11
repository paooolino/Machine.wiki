# addPage(string $name, function  $cb) : string

Add a page to the machine. The function will return an array with the following keys

- **template**: string The template file name

- **data**: array An array of variables to be used in the template

# setTemplate(string  $template_name) : void

Set the template directory. Defaults to: "default".

