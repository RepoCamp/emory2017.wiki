This guide assumes you are staring with a template generated instance of Hyrax. To create one, follow the [instructions on the Hyrax github page](https://github.com/projecthydra-labs/hyrax). Or, you can look at [one we created specifically for this guide](https://github.com/curationexperts/emory-camp/commit/0722dbd4fff2c8a0848aaa8d9cf57bb82fc5a740). This is the second part of the tutorial, and it assumes you've already added metadata fields to your model and form in part 1.

## Goals:

  * [Add the field to the show view]()
    * [Add a show spec](#generate-a-new-work-type)
    * [Add the new metadata field to your show spec]()
  * [Run a local test suite](#run-a-local-test-suite)
    * [Write a feature spec for adding an ETD](#write-a-feature-spec-for-adding-an-etd)
  * [Add a metadata field](#add-a-metadata-field)
    * [Add a new metadata field to our feature spec](#add-a-new-metadata-field-to-our-feature-spec)
    * [Add a new metadata field to our model](#add-a-new-metadata-field-to-our-model)
    * [Add a new metadata field to our form](#add-a-new-metadata-field-to-our-form)
  * [Pair exercise](#pair-exercise)

## Add the field to the show view
### Add a show spec

In part one of this tutorial, we started by writing a feature spec for making a new ETD. For part two, we're going to start by writing a feature spec for displaying an ETD.

  1. Copy [this `show_etd_spec.rb` file](https://github.com/curationexperts/emory-camp/blob/a75fb0f99eb2cd65f677c5b3cbd8854c0214d80f/spec/features/show_etd_spec.rb) to `spec/features`
  2. Run your test suite (`bundle exec rake ci`). Everything should pass.

### Add the new metadata field to your show spec

  1. Add your new metadata field to the show spec you just created. You'll need
  to add it in three places:
    * 1: As a let statement, where you define the value: `let(:degree) { ['Bachelor of Arts with Honors'] }`
    * 2: In the Etd.new block
    * 3: In the expectations
    * See this [diff on github](https://github.com/curationexperts/emory-camp/commit/5faee9ac54f3bee16c2b79e9b06898f20bf0eb80) for what it should look like when you're done.
  2. Run your test suite again (`bundle exec rake ci`). It should fail with the
  message `Failure/Error: expect(page).to have_content etd.degree.first`.

This tells us that our test setup ran successfully (an ETD was created with a degree
field) but the show page doesn't display that field yet.

### Make a custom presenter for our ETD class

A common pattern in Hydra and Blacklight is that the application will inherit some
default behavior and we have to override it in order to make local changes. In
this case, the show behavior we want to override is coming from [the default work_show_presenter in Hyrax](https://github.com/projecthydra-labs/hyrax/blob/master/app/presenters/hyrax/work_show_presenter.rb). In order to customize our show view, we have to copy that file to our local application and make the changes there.

#### Write a test for our custom presenter

Again, we want to write our test first.

  1. Copy the sample etd_presenter_spec.rb to `spec/presenters/etd_presenter_spec.rb`

We have to make a custom presenter for our ETD class
Write the test first:
[non_fg_feature_show_spec d916186] Add a test for the etd_presenter -- it will fail with uninitialized constant EtdPresenter
Define the class to use to control the show page
Display of the show page for a work is controlled by a presenter class specified in the controller. This is not automatically generated and set by the generator process. By default, Hyrax's work_show_presenter.rb class is used for show pages.
Create the following as a starting point for the custom presenter class.
# app/presenters/etd_presenter.rb
class EtdPresenter < Hyrax::WorkShowPresenter
end
Assign the presenter class in the generated controller. Edit app/controllers/hyrax/etd_controller.rb and add the following line under the curation_concern_type assignment.
 self.show_presenter = EtdPresenter
