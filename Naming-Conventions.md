# Naming convention and code formatting

***

Please follow the naming conventions strictly. This is a collaborative project involving many individuals so this would avoid confusion and will help avoid introducing unintended issues to the code.

## Code Formatting

 Use 2 spaces for all indentation which is mostly the accepted Ruby convention for formatting.
## Model Naming convention:

Table: orgs  
Class: Org  
File: /app/models/org.rb  
Primary Key: id  
Foreign Key:   
Link Tables:   

Example command :  rails generate model milestone org_code:string client_code:string key:string

## Controller Naming Convention

Class: OrgsController  
File: /app/controllers/orgs_controller.rb  
Layout: /app/layouts/orgs.html.erb

Example command : rails generate controller milestones

## View Naming Convention

Helper: /app/helpers/orgs_helper.rb  
Helper Module: OrgsHelper  
Views: /app/views/orgs/… (list.html.erb for example)  

## Tests Naming Convention

Unit: /test/unit/org_test.rb  
Functional: /test/functional/orgs_controller_test.rb  
Fixtures: /test/fixtures/orgs.yml