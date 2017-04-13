
TUESDAY AFTERNOON
Tests for search & display
Write a feature spec for ETD show page (see https://github.com/curationexperts/laevigata/commit/e7fb7c87f8a2d2d1a88cba6bd0eb23a46d6e633c)
Add degree field to that spec and watch it fail
How do we add the field to the show page? 
Common pattern: there is a default we are inheriting and we have to override it. In this case, the show behavior is coming from https://github.com/projecthydra-labs/hyrax/blob/master/app/presenters/hyrax/work_show_presenter.rb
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

