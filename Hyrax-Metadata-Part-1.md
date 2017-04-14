# Hyrax Metadata Part 1

This guide assumes you are staring with a template generated instance of Hyrax. To create one, follow the [instructions on the Hyrax github page](https://github.com/projecthydra-labs/hyrax). Or, you can look at [one we created specifically for this guide](https://github.com/curationexperts/emory-camp/commit/0722dbd4fff2c8a0848aaa8d9cf57bb82fc5a740). 

Goals: 

1. Generate a new work type
2. Run a local test suite
3. Add a metadata field to our work type
4. Be able to create a new object that uses our new metadata field

### Generate a new work type

To generate a new work type, we follow the instructions on the Hyrax github page. In this case, our work type will be Etd (an acronym that stands for "Electronic Theses and Dissertations). 

`rails generate hyrax:work Etd`

You can see the results in [the generate_etd_work branch on github](https://github.com/curationexperts/emory-camp/compare/generate_etd_work).

9:00am Run your test suite - what tests are being run (provide RSpec setup) 
TODO: Prep exact setup - provide ci rake task that will spin up fedora and solr
Cue for Bess & Mark - mention CI & Travis - links in resources
9:15am “Let’s add a new metadata field”
Feature test: 
Make a feature test for how the “Add a new ETD” feature works now
We will provide the code for this (capybara walk through of submitting a thesis) + fixture object (https://github.com/curationexperts/laevigata/blob/584186d446773e03b640cd3c7ac94cca8f780e7c/spec/features/create_etd_spec.rb )
Make sure it’s green 
Add our same metadata field to the feature spec
Watch it fail
Add “school” to the model
Unit test: How do we write our first test? - see Adam Wead’s cheat sheet
Run the model spec by itself (should be green)
Add a unit test for the field we are about to add (should be red)
Add that field to the model (test should now be green again) 
Run feature test again: it will still fail 
Add it to the “Add New Etd” screen
Run the etd_form_spec, make sure it’s green
Add the field:
https://github.com/curationexperts/laevigata/blob/584186d446773e03b640cd3c7ac94cca8f780e7c/spec/forms/hyrax/etd_form_spec.rb
Watch it fail
Add the field to etd_form.rb:
(https://github.com/curationexperts/laevigata/blob/584186d446773e03b640cd3c7ac94cca8f780e7c/app/forms/hyrax/etd_form.rb)
Now etd form spec should pass
Now feature test should pass  
10:00 Stretch break
10:30 Pairing Exercise - Add your own field - department, school, degree - or pick your own - pick something that can be a simple string 