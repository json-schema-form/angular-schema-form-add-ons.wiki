When the add-on is done and ready for the world to see, it need to be registered in the main packages repositories.

##Bower

..todo: Add bower publishing instructions

## NPM

..todo: Add NPM publishing instructions


## schemaform.io 

The add-on list on schemaform.io is periodically and automatically compiled from bower registrations, so a bower registration is a requirement.

Any bower package with a name starting with angular-schema-form- or that has the keyword angular-schema-form-add-on in its bower.json is included. The list is cached, so there can be a delay of a day or so. 

The name of the entry is taken from the package name, and the descriptive text is the description of the project in github.