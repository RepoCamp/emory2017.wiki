This guide assumes you are staring with a template generated instance of Hyrax. To create one, follow the [instructions on the Hyrax github page](https://github.com/projecthydra-labs/hyrax#creating-a-hyrax-based-app). Or, you can look at [one we created specifically for this guide](https://github.com/curationexperts/emory-camp/commit/0722dbd4fff2c8a0848aaa8d9cf57bb82fc5a740).

## Goals:

* Understand the way an item in Hyrax
  * is displayed in the **User Interface**, 
  * is represented in the application **Code** 
  * is stored in **Fedora** Commons
  * is indexed in **Solr**

### Prerequisites 
* Install and configure Hyrax with at least one work type
* Set background jobs to run inline or start background workers
* Start Solr, Fedora, and Rails web server `HOST='0.0.0.0' rails hydra:server`

## Steps
1. Inspect an empty repository  
You rarely see this in the real world...
    * **User Interface:** go to [http://localhost:3000](http://localhost:3000), click on the search icon  
        *you should see a message like "No results found for your search"*  
    * **Rails console:** in a new window, `rails console`, then enter `Etd.count`, then `Collection.count`  
        *both should return 0*  
    * **Fedora:** go to [http://localhost:8984/rest/](http://localhost:8984/rest/)  
        *check the number of children*  
    * **Solr:** go to [http://localhost:8983/solr/#/hydra-development](http://localhost:8983/solr/#/hydra-development)  
        *note the document counts under "Statistics"*
1. Set up a user and create a work using the **User Interface**
    1. Go to go to [http://localhost:3000](http://localhost:3000), click on the
       [Login](http://localhost:3000/users/sign_in?locale=en) link in the upper right hand corner
    1. If you haven't created a user yet, click the [Sign up](http://localhost:3000/users/sign_up?locale=en) 
       link just below the login button
    1. Enter your chosen e-mail and password
    1. If you're not already there, click on the [Dashboard](http://localhost:3000/dashboard?locale=en)
       link to go to your user dashboard
    1. Click on the [Create Work](http://localhost:3000/concern/etds/new?locale=en) link
       to add a new item to the repository  
       *Notice the Requirements section in the* **SAVE WORK** *panel*
    1. Fill out the fields marked with blue `required` labels  
       *Notice the Requirements section in the* **SAVE WORK** *panel*
    1. Click on the [Files](http://localhost:3000/concern/etds/new?locale=en#files) tab
    1. Click on the **+ Add Files** button and select a file to upload  
       *NOTE: there are sample files to use in your `tutorial/samples` folder*  
       *Notice the Requirements section in the* **SAVE WORK** *panel*
    1. Click the checkbox for the deposit agreement and click the **SAVE** button
    1. Wait a second and take a look at your new ETD!
1. Now that you have something in your repository, let's take a look at it
    * **User Interface:** go to [http://localhost:3000](http://localhost:3000), click on the search icon  
        *you should see your new item listed in the results along with a facet list to the left*  
    * **Rails console:** check `Etd.count`, then `Collection.count` again  
        *you now have 1 Etd and no collections*  
    * **Fedora:** go to [http://localhost:8984/rest/](http://localhost:8984/rest/) and you'll see a new child container.  
        Click on the link to [http://localhost:8984/rest/dev](http://localhost:8984/rest/dev) and take a look  
        *note the number of children in this container*  
    * **Solr:** go to [http://localhost:8983/solr/#/hydra-development](http://localhost:8983/solr/#/hydra-development)  
        *check whether the document counts under "Statistics" has changed*
   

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