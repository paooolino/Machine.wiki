# How do I add a page?

    $machine->addPage("/", function() {
        return [
            "template" => "page.php",
            "data" => [
                "content" => "Hello world!"
            ]
        ];
     });


# How do I set a theme template?

    $machine->setTemplate("templatename");



