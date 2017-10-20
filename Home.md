# Installing

    composer require paooolino/machine:dev-master

# Usage

1. Create a templates/deafult/page.php file containing:

         <h1>{{content}}</h1>

2. Create an index.php file:

       require("vendor/autoload.php");

       $machine = new \Machine\Machine();

       $machine->addPage("/", function() {
           return [
               template => "page.php",
               data => [
                   "content" => "Hello, world!"
               ]
           ];
       });

       $machine->run();

3. Launch the php built-in server:

       php -S locahost:8000

