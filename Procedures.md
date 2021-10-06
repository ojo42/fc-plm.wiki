## Repository
### Get file from user SAVE
copy file from user to repository
### Get file from user CHECK IN
* move file from user to repository
* Database mark as checked in
### Serve file from repository
* watch only (_set to read only_)
* modify **CHECK OUT**
  * Add information to database who uses this file
### Release
## mark data as released
* write information to database
  * who
  * when
  * controlled by
  * controlled when
## Data comparison
### Calculate checksum
used to check if there are any changes made  
(_this has to be investigated, as it's not clear what happens if you change the viewpoint. With static files like
pictures or pdf this could be a method._)
### Write informations to database
_TBD_
### Test if a FreeCAD file has been changed
* unzip the file(s)
* use diff to copmpare
* check for changed geometry

(_again investigation how the changed geometry will be shown up in the file_)
### Control
