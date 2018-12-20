# Welcome to the File_MasterXP wiki!

## Our Product Vision Statement
For developers who need quick and easy access to call-home files,  File_MasterXP is a file browser that allows developers to query for and download particular files of interest through a simple interface.

## Meet The Team
**Manager:** Nick Rose

**Members:** Nischal Mehul Dave, Nicholas Georgian, Zhixiang Huo, Mukul Kudlugi, Chengzhe Li, Sahil Mishra, Katrina Muratov, Sidharth Reji Kumar, Nicholas Staples, Alexander Tang

## Summary of Product
File_MasterXP is built for developers at Hewlett-Packard Enterprise in order to access call-home files so that they can further assist customers that encounter certain problems. This product is aimed to make the lives of these support experts easier by providing an interface to browse these systems rather than manually retrieving them for each case. These files are also periodically updated with new data dumps. Users will be able to:
* browse a list of systems with basic information on each one
* search for files that fit criteria inputted by the user
* download raw files to see the nitty-gritty
* quickly understand which systems have low capacity
* view details of the raw call-home file within our interface

## Testing
Our Test Plans/Results/Documentation can be found in our team's Google Drive folder.
Anyone at UMass can click this link and view the document: <https://docs.google.com/document/d/18kuF5tvcdItaAaE59sLl7mjlIzONf3Bp6IW4Nd4TmLk/edit?usp=sharing>

## Bug Tracking
### Current Issues
* Graceful data update using script to load in more data to Mongo. Needs to be checked that this data would be accessible to the live app through a reload of the page. Need to move script into codebase from old Django-based code.
* Search pagination - when next page clicked, search results wiped

### Resolved Issues
* select all/download selected - Resolved
* Pagination Issue on Frontend - Resolved
* CORS Issue - Resolved
