# Database layout

All tables in a database begin with an autoincrement, unique integer.

These are to be used in lookup tables.

The main tables should be
* PART
  * Documents belonging to parts
  * Material 
  * Standards
  * Treatment to part like hardening, coating
  * Datasheets - if the part is bought or other information necessary to describe the part 
  * Version
  * User information
  * Active or obsolete
  * Product-flag
* Product (_a product is handled as a part, except that it is the organisational header of a BOM_)  

* Users
  * Name
  * Function
  * Rights
    * Read only
    * Read and write
    * Release
    * Withdraw
    * Delete _(No data will be really deleted, but marked as deleted)_
* Quality related data
  * Measurement
  * Directions
* Business data
  * Price of Material
  * Price for Manufacturing (_It could be necessary to have a set of information about human and machine resources which is actually out of scope of this Project_)
  * Delivery time / Time to manufacture