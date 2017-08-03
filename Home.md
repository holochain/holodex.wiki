# Welcome to the holodex wiki!

Holodex is an indexing application(Holochain helper application) that is used by other HC applications for creating index and for performing searches.

To utilize the indexing services of holodex, the consumer application has to include specifications:

 * What would be provided to the application from holodex ?
   1. A zome named "holodex" will be added to the DNA along with the corresponding file holodex.js.
 * What the consumer application needs to include to use the holodex zome ?
   Provide input to variable volunteerNode to specify whether the current nodes wants to serve as an index node or not.
   * For index nodes : volunteerNode = true
   * For non index nodes : volunteerNode = false
   Call the index and search functions where required. 

