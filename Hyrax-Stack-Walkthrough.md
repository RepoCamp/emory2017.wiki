This guide assumes you are staring with a template generated instance of Hyrax. To create one, follow the [instructions on the Hyrax github page](https://github.com/projecthydra-labs/hyrax#creating-a-hyrax-based-app). Or, you can look at [one we created specifically for this guide](https://github.com/curationexperts/emory-camp/commit/0722dbd4fff2c8a0848aaa8d9cf57bb82fc5a740).

## Goals:

* Understand the way an item in Hyrax
  * is displayed in the User Interface, 
  * is represented in ruby 
  * is stored in Fedora Commons
  * is indexed in Solr

### Prerequisites 
* Install and configure Hyrax with at least one work type
* Set background jobs to run inline or start background workers
* Start Solr, Fedora, and Rails web server `HOST='0.0.0.0' rails hydra:server`

## Steps
1. Inspect an empty repository  
You rarely see this in the real world...  
    **User Interface:** go to [http://localhost:3000](http://localhost:3000), click on the search icon  
    *you should see a message like "No results found for your search"*  
    **Rails console:** in a new window, `rails c`, then enter `Etd.count`, then `Collection.count`  
    *both should return 0*  
    **Fedora:** go to [http://localhost:8984/rest/](http://localhost:8984/rest/)  
    *check the number of children*  
    **Solr:** go to [http://localhost:8983/solr/#/hydra-development](http://localhost:8983/solr/#/hydra-development)  
    *note the document counts under "Statistics"*

2. Go to Dashboard - create new work
3. Add metadata - note checkmark for required metadata
4. Add a file, note checkmark for Add files
5. Set visibility, accept deposit agreement, don't save yet...
6. Refresh fedora, Work.count
7. Save new work
8. Note processes - characterization, derivative(s), assign access (default most restrictive)
9. Refresh
10. Open file in new tab - note technical metadata
11. Download file (in new tab)
12. Refresh Fedora
    a. Created a /dev container
    b. 6 children
13. Find work in Fedora by noid - compare metadata
    a. note types - Object & Work
14. Find work in console by noid - compare metadata
    a. w.depositor
    b. w.creator
    c. w.rights (compare to UI)
    d. show predicate mappings inherited from CC
    https://github.com/projecthydra/curation_concerns/blob/master/app/models/concerns/curation_concerns/basic_metadata.rb
15. Follow access controls in Fedora 
    a. depositor vs. world
    b. expressed as linked data
16. Follow has related image (cc thumbnail vs. cc representative)
    a. Model of next level item = fileSet
    b. Wave hands at next level object (ActiveFedora::DirectContainer)
    c. File object with technical metadata and non-rdf resource (download content)
17. Follw members in console w.members[0].files[0]
    a. file_name
    b. width, height, color_space, profile_name, size, mime_type, fits_version
    c. content
    d. show predicate mappings inherited from Hydra::Works::Characterization::ImageSchema
    https://github.com/projecthydra/hydra-works/blob/master/lib/hydra/works/characterization/schema/image_schema.rb
18. Create Collection - private
19. View empty collection
    a. members
    b. access controls
20. Add work to collection
21. Follow collection to item - note types



OPTIONAL
1. Show change of visibility on attached file
2. Show multiple files
3. Show versioning 
4. Walk through members & proxies