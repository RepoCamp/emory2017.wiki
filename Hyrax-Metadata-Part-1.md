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

### Run a local test suite

In this workshop, we're going to follow the practices recommended by [Test Driven Development](https://en.wikipedia.org/wiki/Test-driven_development). That means we're going to be writing automated tests for each new feature we develop. In order to do that, we first need to set up an automated test suite.

Hydra software uses [rspec](http://rspec.info/) for testing. When we generated a new Hyrax work type, we also auto-generated some rspec tests for that new work type. However, we need to do some setup before those tests will run.

1. Add rspec required gems to your Gemfile, in one of the `group :development, :test` blocks:
```
group :development, :test do
  # Call 'byebug' anywhere in the code to stop execution and get a debugger console
  gem 'byebug', platform: :mri
  gem 'capybara'
  gem 'database_cleaner'
  gem 'rspec', "~> 3.5"
  gem 'rspec-rails', "~> 3.5"
  gem 'shoulda-matchers'
end
```
2. Run `bundle install` to make sure those gems are installed
3. Add [this `rails_helper.rb` file](https://github.com/curationexperts/emory-camp/blob/test_suite_setup/spec/rails_helper.rb) to the `spec` folder
4. Add [this `spec_helper.rb` file](https://github.com/curationexperts/emory-camp/blob/test_suite_setup/spec/spec_helper.rb) to the `spec folder
5. Add [this `ci.rake` file](https://github.com/curationexperts/emory-camp/blob/test_suite_setup/lib/tasks/ci.rake) to `lib/tasks`
6. Run `bundle exec rake ci`. You should see your test suite run. It will have one failing test. 

Note: You can see the outcome of these steps in [the test_suite_setup branch](https://github.com/curationexperts/emory-camp/tree/test_suite_setup).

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