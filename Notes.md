The software:  
 * should provide connections for additional modules to be part of an ERP system
 * should be able to handle the different steps of design and development
   * provide templates for documenting these steps
   * keep this data safe and ensure that these data are not modified after release
 * will be designed to run on LINUX machines (keep the other OSs in mind).
 * will be designed to run on a local network.
 * will be written in Python 3*  
 
Data will be stored in a file-based system.  
Informations will be stored in a database.  
The user has no permission to access data directly.

Writing Code:  
the goal is to have a software which is usable and maintainable and easy to read/well documented source code.  
It should not be _"fancy"_ but easy to use -> _keyboard before mouse_.  (_See PEP8 as guide_)
Whenever possible the use of third party products, like frameworks, should be avoided.

As a graphical interface (while developing) to PostgreSQL use [Barkeeper](https://www.beekeeperstudio.io/) ??
