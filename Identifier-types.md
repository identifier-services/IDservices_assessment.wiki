#Identifier types in use in this project

##UUIDs
**Within Agave:**

**Within iPlant:** The UUID of an object is its identifier inside the data store.   It is invariant under all operations on that object. This means, for example if you have an CSV file in the data store, and you edit that file, it keeps the same UUID.  This can be a problem though. If you overwrite that csv file with an mp3 file, it is assumed to be the same object, but with different contents, keeping its original UUID. 

##ARK

##DOI

##URL/URI

##BioProject 

##BioSample

##SRA
Any sequence registered in NCBI's Sequence Read Archive will have an SRA identifier.

##Local identifier
This is any string supplied by a user that they have used to identify an entity in their own lab. Local identifiers are not globally unique and not resolvable. Often, they encode information about the organism or experiment related to the entity. 

# Related information
Comment from @mbjones: The [GeoLink](http://www.geolink.org) and [DataONE](http://www.dataone.org) projects have been compiling a [list of well-known identifier types](https://github.com/ec-geolink/design/blob/master/data/dataone/canonical-identifiers.md), along with how to canonically represent those.  This list may inform this project. Contributions to this list are welcome.
