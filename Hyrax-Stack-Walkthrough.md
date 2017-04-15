PREP
1. Restore snapshot `vagrant snapshot go demo-ready`
2. Start console, solr, fedora, and rails server windows
3. Check UI, Solr, Fedora

DEMO
Setup: Generate/install a vanilla version of Sufia 7.2.0 and start Solr, Fedora, Webserver, and console
https://github.com/projecthydra/sufia#creating-a-sufia-based-app
1. Empty repository - you may never see this in the real world - UI, Fedora, console
    a. Work.count
    b. Collection.count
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