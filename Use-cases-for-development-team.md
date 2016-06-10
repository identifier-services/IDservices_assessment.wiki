These will allow us to complete step 6 in the [SOP for contributor use cases] (https://github.com/identifier-services/IDservices_assessment/wiki/SOP-for-analyzing-contributor-use-cases).


## Use Case 1

User wants to register a project on Identifier Services

Selects the investigation type – Genomics investigation


At any point the user can enter Specimen information or post a link to the metadata for the specimen if that is already described in an authoritative source (need to think if we can export that metadata through agave – for future reference).  If the user has not entered that info by the time they request a DOI, then the system will ask them to do so before providing a DOI. 

User Indicates the locations of the repository in which the files are  and enters the authentication mechanisms (password and username) for it. He inputs all the paths to the directory in which the files that he wants to register are ( just like you saw for the maize data on Corral and on SRA) and selects the entity to which the files belong.

A user may have files corresponding to the same entity in more than one repository, some being the same data on each location or a slightly different format. The system has to clearly indicate that these files or groups of files belong to the same entity, they are comparable and are located in different places (and the user has to enter their location or URI or DOI if some of them are already public and available without restriction so AGAVE can grab them).

System indicates that repository/ies can be accessed and displays the files/directory contents that the user has pointed to per location. Files on SRA xxx Files on Corral xxx (for this demo we can just get to the files on Corral). 

Then the user has to select the files that he wants to register, which may be in different repositories . So per location he/she will select one or more files and  mark them as any of the data model options that we provide – here we say that the 5 fastq files on corral correspond to the sequencing grouping. (t should be clear though to the system that  while belonging to a same project the files on Corral are located in a different place from other similar files like the fasta files on SRA, as they will be compared in the future, or may not be assigned a same DOI) 

Then the user wants to complete an action such as : verify that the files are in their location, or calculate a checksum for each file. Results need to be displayed  checksums for example need to be displayed and stored in our Agave metadata store, as the first verification for authenticity. In the future we can compare the checksums obtained for the same files or for the supposedly identical files that are in the different repositories. So actions can be – verify file location    - calculate checksum (for the first time) - check checksum   . We can also have actions to verify file size, in reality we need to keep that metadata, but I am afraid that may not mean much by itself, specially in files like Weijia is looking at that are the “same” but have different checksums and different sizes. 

# Simple user scenarios

## Scenario 1

## Scenario 2