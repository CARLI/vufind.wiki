Numbers represent Issues in https://github.com/CARLI/vufind/issues  

**20170712**
* Change email address in "System Under Maintenance" message #181  
* call number option in "Browse Alphabetically" is mislabeled with (LC) #166  
* Change error message when record cannot be displayed #158  
* 035 field display links in I-Share results list are confusing #41  
* UB items cannot be renewed #206  

**20170705**  
Removed 049 $u nouc records from I-Share union catalog #153

**20170630**  
Corrected critical bug in solrmarc; reran complete exports from Voyager; reindexed all local catalogs so that all records are now in local catalogs #188

**20170620**  
CARLI eBooks now display with holdings in the I-Share union catalog and all local catalogs #174

**20170531**
* Updated to VuFind 3 version 3.1.3 #180  
* Added "All I-Share Libraries" to the start page drop-down list #176  
* Implemented the VoyagerRestful driver to provide complete UB functionality and better data display handling.  
* Customization of local catalog banners and colors (based on existing VuFind 0.6 customizations).
* Implemented Alphabrowse for Topic, Author, Title, and Call Number in local catalogs.
* Indexed Authority records to provide references.
* Indexed MFHD Call Number data to enable call number searching and browsing #108  
* Indexed MFHD Location data to enable location name display and facet #108  
* Implemented CARLI's custom Format configurations already in use in VuFind 0.6 #111  
* Added new Format options for Braille and Large Print #147  
* Changed name of Format "Film" to "Reel-to-Reel" #148  
* Removed "Languages" dropdown #133 
* Created I-Share-branded view for general searching and ILLINET Libraries #32  
* Reconfigured "Email this" option #139  
* Configured "Multiple Call Numbers" display in results #140  
* Disabled comments tab #141  
* Hid the three prominent "Browse by" options on the main search page #142  
* Randomized display of holdings list in I-Share (was formerly alphabetical) #171  
* Local Items listed first in I-Share display when user is logged in #68  
* Call number added to the search results display list in local catalogs #52  
* Location added to the search results display list in local catalogs #64  
* UB Fines/Fees not showing in Your Account Fines section #168  
* Turned on Shibboleth authentication in place of Last Name/Barcode for UIC, UIS, UIU, and MIL  
* Local view showing UC content in Alphabrowse #185, Alphabrowse does not work #53  
* Corrected problem with malformed bound-withs #143

**20160721**  
Added three new I-Share libraries BHC, MLS, SSC #125  

**20160701**  
Removed default call number search and sort functions because they use call numbers in bibliographic records, not in MFHDs #56  
Enabled Syndetics subscriptions for cover images, author notes, first chapters (excerpts), and reviews #61  
Added Advanced search page choice of local or I-Share #63  

**20160629**  
Enabled extra Alphabetical Heading Browse so that "Browse Alphabetically" and "Browse by X" functions now work  #53  

**20160608**  
Changed default dropdown from "I-Share" to "local catalog" on https://vufind3.carli.illinois.edu/vf-xxx pages #40  

**20160602**  
Configured and implemented the default "Text this" function #35  

**20160601**  
Configured and implemented the default "Email this" function #36  

**20160526**  
Changed Login text for all libraries from Username: to Library Borrower ID: and from Password: to Last Name: #34  

**20160505**  
Changed default green background color to white #3  

**20160426**  
Shielded the characters entered in the Last Name box #33  