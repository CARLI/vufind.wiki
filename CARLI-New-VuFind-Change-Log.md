### "VuFind 3" is now "New VuFind" version 4.1!

Numbers represent Issues in https://github.com/CARLI/vufind/issues  

**20190905**  
* Fixed bug in which phrase searching with quotation marks and applying the "Hide eresources to which I don't have access" filter caused zero results #416  
* Updated menu links in WebVoyage to point to New VuFind instead of VuFind 0.6 #417 (related to #288)  

**20190904**  
* Syndetic Solutions subscriptions updated for FY20 #415  

**20190627**  
* MARC 362 data now displays in Description tab #410  
* MARC 382 subfields r, s, and t, no longer display in Description of Work field #408  
* Additional cellular carriers added to the "Text this" function #411  

**20190516**  
* New "Narrow Search" option to Exclude Government Publications #94  
* New "Results per Page" option allows user to choose 10, 20, 40, or 60 results per page on search results and course reserves #391  

**20190514**  
* 880 vernacular data display for Title, Main Author, Corporate Author, Other Author, Published, and Series  #308
* Author roles ($e) greatly expanded from the default functions to allow searching and display of more author data in 100/700/800 fields
* Labels and placement of 260/264 data now determined by indicator #368  
* Date sorting and searching now includes 008[07-10] date as well as all 260/264 $c dates #368  
* 880 vernacular data now searchable by Title and Author search types #340  
* 041$h removed from index for language #340  
* Other small index adjustments #340  
* 024$a UPC data indexed to facilitate Syndetic Solutions cover images displays #409  
* CARLI Custom Formats expanded to include DVD and Blu-Ray #390  
* Adjustments made to search specifications to try to facilitate "known item" searching and reduce excessive stemming (for example, results for "anime" in a search for "animals") #57, #382  

**20190415**  
* Automatic retrieval of author information from Wikipedia improved to reduce false hits #276  

**20190322**  
* Now display MFHD 852$t copy number when no Items attached #397  

**20190321**  
* Fixed bug where default library pick-up location was sometimes not being honored during UB requests #406

**20190228**  
* Display enhancements to MFHD data in the Holdings tab: #193, #355  
> * Captions now display with the enumeration data  
> * MFHD notes fields 506, 538, 541 (first indicator 1 only), 561, 562, 563, 583, 843, and 845 now display with custom labels  
> * Supplements and Indexes now display with labels  
> * 866 fields display with label "Library Has (Volumes)" and 853/863 fields display with label "Library Has (Summary)"  
> * 863$z data now display  
> * 863 second indicators 2 or 3 now suppress display of lines    
* Email addresses, Permanent addresses, and Temporary addresses within active date ranges now display in Your Account Profile #199  

**20190221**  
* "Description of Work" field moved from Description tab to single record page #403  
* "Most Recent Received Issues" section no longer display after the first Item in Holdings tab #405  
* I-Share logo in headers of I-Share catalog views now links to the choose-a-library splash page #404  

**20190213**  
* Credits field (MARC 508 field) added to local and uc catalogs #402  

**20190129**  
* All Bib 856 fields now display on the record page and have labels specific to their indicators #401  
* MFHD 856 fields in the Holdings tab now have labels specific to their indicators #401  

**20190116**  
* 245$np now display on the Results page #136  
* The qualifier information in 020$q now displays in the Description tab #400   

**20190115**  
* New "Description of Work" field containing MARC fields 344$abcedfgh, 345$ab3, and 346$ab3, and a new "Digital Characteristics" field with MARC field 347$abcedf were added #398  
* Local subjects in field 690 now display in local catalogs only #399  

**20190111**  
* Added several new MARC fields/subfields to display on the Description tab in Phase 1 of #265  

_Local and I-Share union catalog:_  
100$abcdefgjklnpqtu, 110$abcdefgklnpqru, 111$acdefgjklnpqtu, 130$adfghklmnoprst, 240$adfghklmnoprs, 255$abcedfg, 380$a3, 381$a, 382$abdenprstv3, 383$abcde3, 384$a3, 385$am3, 386$aim3, 440$n, 500$3, 502$abcdgo, 506$bcedf, 510$abc3, 511$a, 515$a, 518$adop3, 521$3, 538$3, 546$ab3, 550$a, 555$bcdu3, 581$a3, 586$3, 773$abdghikmnopqrstuxyz3, 830$n  

_Local only:_   
501$a, 524$a3, 525$a, 533$a, 540$abcdu3, 541$abcdefno3, 544$abcden3, 545$abu, 561$a3, 562$abcd3, 563$a3, 583$abcdefhijklnouz3, 585$a3, 590$a3, 591-599$a  

**20181218**  
* When a MFHD has multiple 856 fields and multiple Items attached, the 856 fields now display once per MFHD rather than once per Item #395  

**20181212**  
* When there are multiple call numbers or multiple locations, the results list now shows text "Click for details" that is a link to the Holdings tab of the record #349  
* New Preference setting in the Profile section of Your Account allows users to select a Preferred Pick-Up Library and Location that is not their home library #284  
* Enabled linking to all items in Saved Lists, even when they are in different catalog views from the one you are currently in #378  

**20181205**  
* Display 520$c in Summary notes #243  

**20181126**  
* Enabled sorting on the Requested Items page by request status or title #393  
* Added "Results for" function with "Show local catalog results only" or "Show all Libraries" #326  

**20181119**  
* Note that content is provided by Syndetic Solutions added to Author Notes and Reviews #112  

**20181114**  
* The date information displayed for items on the Requested Items page are now accurate and labeled according to the stage the item is in #277  
* Unfilled call slips that are not yet promoted or archived no longer display the cancel checkbox #388  
* Summaries from Syndetic Solutions subscriptions now display in the Description tab #113  
* Table of Contents data from Syndetic Solutions subscriptions now display in the Table of Contents tab #114  
* Single sign-on users are now returned to the page they were on before logging in; additional pop-ups added to remind users to log in before checking for availability or Requesting an item #392  

**20181031**  
* In the "Cite This" pop up box, improved text warning users that the citations displays are guidelines only #159  
* Removed text "Ask at Circulation" from default wording about Reserves #191  

**20181030**  
* Course Reserves functionality improved now showing Department, Course, and Instructor in results lists (if applicable) and new search and facets capabilities #252  

**20181023**  
* The Checked Out Items page now displays all item statuses and highlights Items that are Overdue, Lost, or Recalled #337  

**20181022**  
* Cite/Text/Email/Export/Save options now appear under MFHDs without call numbers #379  
* Multiple holdings are sorted alphabetically by location name #232  

**20181016**  
* Made Title the default sort for Course Reserves search results #381  
* Fixed missing renewal check boxes on Checked Out Items page in mobile view #336  
* Reordered "Narrow Search" fields to put Format and Year of Publication at top of list #71, #219  

**20181012**  
* Added user's name to upper right hand corner when logged in so that it reads "Logged In As FirstName LastName" #117  
* Change setting for location of "Most Recent Received Issues" in Holdings tab so issues now display with the MFHD they are attached to #150  

**20181009**  
* In I-Share catalog, HathiTrust, CARLI eBooks, and Open Textbook Library holdings now prioritized in list above libraries user isn't affiliated with #385  

**20181008**  
* "Repeat search in I-Share catalog?" link added to No Results message in local catalogs #281  
* "Select Item" box displayed when multiple volumes are available for requesting is now resizable by user #377  
* Added Library Name for HathiTrust, CARLI eBooks, and Open Textbook Library holdings display #384  
* Checked-in issues with Display in OPAC=YES no longer display in holdings when MFHD is suppressed #369  
* AAA "On Hold" and "In Transit-On Hold" requests no longer able to be canceled by user #362  
* Requests in the "Request Item" pop up box cannot be placed until all fields in the box are populated (so PICKUP_LOCATION_ID of zero is no longer generated) #347  
* Improved Holdings tab display of $y, $z, and $3 data when there are multiple 856s in a single MFHD #341  
* Checked Out Items page now shows Location, Call Number, and serial Volume information of item #332  
* Link text of electronic resources from Bib 856 fields standardized to "Get it online" on the Results page of local catalogs #234  
* Only Bib 856 fields with first indicator 1, 4 or 7 AND second indicator 0 or 1 are included on the Results page of local catalogs #235  
* Improved formatting of Bib 505 data in Table of Contents tab #155  
* **Due Date:** label changed to **Due:** and time display changed from military to AM/PM on Checked Out Items page #283  

**20180925**  
* Item status "Charged" now displays as "Checked Out" #344  
* Items on the Checked Out Items page can now be sorted! #274  
* Adjusted hierarchy of Item statuses that display in the Holdings tab #172  

**20180919**  
* Added note to New Items page that only last 1000 items will display #380  

**20180918**  
* Removed SFX buttons for libraries that no longer have the service #359  

**20180913**
* Upgraded to version 4.1.3 #365  

**20180830**  
* Problem fixed in Internet Explorer browser that prevented "Request This Item" link from showing the Request pop-up box #375  
* Single Sign-On users now automatically prompted to profile account with Voyager barcode if logged in before requesting #372  
* Filters for Location and Institution now removed when switching between Local to I-Share catalog; checkbox "Retain Current Filters" now works correctly in Chrome browser #184  

**20180829**  
* Problem fixed in Internet Explorer browser that caused individual item requestability checks to be stuck in "Checking..." #373  

**20180827**  
* [Phase 2 of Request functionality enhancements](https://www.carli.illinois.edu/improved-request-functionality-phase-2-new-vufind-catalog) #43, #323  

**20180823**  
* New Items list increased from 200 to 1000 items #321  

**20180815**  
* Parsing and display problems in MFHD holdings data corrected #247  
* E-Item links from Course Reserves now display in holdings #167  
* Banners with image maps now scale properly in native responsive design of site #271  

**20180813**  
* Ampersands display correctly in pick-up library list again #292  
* Chronology data from Voyager Item record now displaying in holdings again #313  
* Item lists in the Holdings tab truncated to display the first 5 with "View More Items" link #233  
* SFX button now only displays when title is active in SFX instead of whenever an ISSN is present #335 
* [Phase 1 of Request functionality enhancements](https://www.carli.illinois.edu/improved-request-functionality-new-vufind-catalog) #43  

**20180810**  
* Green accents left over from default out-of-the-box color scheme removed #297  

**20180809**
* Anonymized OPAC logs posted on CARLI website and are being deleted after 60 days #261  

**201800725**
* Removed remaining gray box former "Live Status Unavailable" notification on Results page #357  

**20180723**  
* The status "Live Status Unavailable" was hidden from results page display #161  
* Syndetics subscriptions for FY19 updated #360  

**20180706**  
* Now single sign-on libraries can customize the "Library Catalog Profile" page #305  

**20180620**  
* Default pick-up location for library was not being honored #333  
* Removes the Cite-Text-Email-Export-Save functions at the top of the record in the union catalog views #322  
* Added more export options to My List #306  
* Enabled ability to select multiple search results for same action #300  
* Presence of bib 856 field no longer suppresses Available/Checked Out indicator in results list #207. 

**20180619**  
* Items at libraries that don't allow local requests now say "Available" instead of "Not Charged" #298  
* Improved the "Saved Searches" label in Your Account to say "Recent and Saved Searches" #316  

**20180612**  
* RETURNDATE not providing useful information in Holdings tab display SQL #334  
* Strip punctuation from ends of *_facet fields in I-Share union catalog #319  

**20180607**  
* Punctuation stripped from ends of Narrow Search facet fields #319  
* Default pick-up location for library was not being honored #333  
* Item barcode no longer required to display MFHD data in Holdings tab #242  

**20180531**  
* "Browse Alphabetically" index regenerated to provide improved consolidation of headings due to the removal of trailing punctuation, author searches now display titles associated with them, and dashes have been added between levels of headings in subject heading displays #287  
* Location Limit Groups in the "Narrow Search" sidebar now sort alphabetically instead of randomly #327  

**20180521**  
* Implemented a separate method for call slip requests; no longer uses UB method for all requests #318  
* The section of the Holdings tab formerly labeled "Internet" no longer displays Bib 856 data #317  
* "Internet" label of the Holdings tab removed from display #314  
* Chronology data from Voyager Item record now displaying in holdings #313  

**20180517**  
* Updated number of libraries on splash page to 90 #315  

**20180504**  
* Updated number of libraries in footer to 90 #310  

**20180420**  
* Added filter/limit to exclude Electronic and/or Microfilm from results to Results page and Advanced Search page #80  
* Removed inactive Course Reserves lists #258  
* Incorrect wording "Add to Favorites" changed to "Save to List" #301  
* Changed wording in additional places to remove phrase "Interlibrary Loan" #309  

**20180412**  
* New customization option to customize "Local Catalog Only" drop-down menu text in Search box area now available #270  

**20180411**  
* Alternative login method for user without single sign-on credentials #214  
* New customization form available for libraries using single sign-on to customize more text  
* Staff at single sign-on-enabled libraries can use alternative login method to troubleshoot user accounts #296  

**20180404**  
* Voyager Location Limit Groups implemented in local catalogs #42  
* “Hide eResources to which I don’t have access” option implemented in I-Share catalog views #81  
* Call Number option in "Browse the Catalog" removed from I-Share catalog views #163  
* Multiple MFHDs are no longer grouping together in display if in the same location; each MFHD displays independently now #246  
* Parsing problems of MFHD holdings data bug fixed #247  
* Suppressed Course Reserves bibs no longer display in general search results #302  

**20180323**  
* Adjusted Copy number displaying in Holdings tab to be copy number as found in the MFHD 852 $t instead of Voyager Item Record #299  
* Set default location of Preferred (pick-up) Library in Your Account to be the default as found Voyager SysAdmin until it is changed by the user. #294  

**20180228**  
* Results page for "Browse Alphabetically by call number" no longer says LC in heading #250  
* Call number option in "Browse the Catalog" redirects to "Browse Alphabetically" By Call Number option #163  

**20180227**  
* Turned off the "Author Results" above the search results list #78  
* Renamed "Date Descending" to "Newest First" and renamed "Date Ascending" to "Oldest First" #77  

**20180223**  
* A library's custom Login text now displays in /all/vf-xxx/ #295  
* Added a line of explanatory usage text to the New Items page #289  
* Removed New Items link from I-Share union catalog #255  
* Removed Course Reserves link from I-Share union catalog #254  

**20180222**  
* the /all/vf-xxx catalogs now use 'carli' theme instead of the institution's theme  

**20180220**  
* Added option to exclude HathiTrust records from results for I-Share libraries that have included the collection in their local catalog #95  
* Added "Journal Title" to drop down list of search options #268  
* Removed "Suggested Topics" from top of results list #76  
* Removed LC call number limit from Advanced Search page #164  
* Adjusted Copy number displaying in Holdings tab to be copy number as found in the Voyager Item Record #169  
* Removed blank cover images from Requested Items list #260  

**20180202**  
* Visually differentiated the Institution name and Location text in Holdings tab #208 
* Improved truncation in 'text me' function to avoid cutting off the URL #154  
* Changed wording of 'Cancel selected requests' page to remove phrase 'Interlibrary Loan' #156  
* Added informative note to Holdings tab area when there are no holdings to display #239  

**20180130**  
* Space added below page content and above CARLI footer #290  

**20180125**  
* Institution names with & in I-Share Narrow Search list now display correctly #170  

**20180116**  
* Built-in API available for local and I-Share union catalogs in TEST #272  

**20171221**  
* SFX "Get full text" links again showing on record page #279  
* Item statuses "Discharged", "Cataloging Review", and "Circulation Review" display as "Available" and can be requested #240  
* Item pickup location during request now defaults to the user's home institution #89  
* "Preferred Library" location at your home library selected in Your Account now honored #89  
* "Holds and Recalls" section removed from Your Account #259  
* The reply-to email address for emailed and texted records is now noreply@ carli.illinois.edu #266  
* Changed "Interlibrary Loan" wording from display when no requests in Your Account #157  
* "Request Item" link now appears even when user is not logged in #215
* Custom SFX buttons now appear instead of "Get full text" link #146  

**20171212**  
* Version 4.1 PRODUCTION server launched at [https://i-share.carli.illinois.edu](https://i-share.carli.illinois.edu)  
* CD-ROM format facet added #244  
* New CARLI custom index definitions that are more in line with our traditional VuFind 0.6 indexes  
* "All Fields" expanded to search 010-999 MARC fields instead of 100-900 #226  
* OCLC numbers can be searched with "All Fields" or type=oclc_num #138  
* Open Textbook Library records available in I-Share union catalog and all local catalogs  

**20121208**  
* Version 4.1 TEST server launched at [https://i-share-test.carli.illinois.edu](https://i-share-test.carli.illinois.edu)  

**20170901**
* Author-related search redirects from record page don't work #256  

**20170824**  
* Turned off search box autocomplete feature #209  
* Added new "Narrow Search" facet Topic #200  
* In Results list, changed red "Checked Out" indicator wording to "Not Available" #173  
* Corrected typo to display Index data in MFHD 868 fields #151  

**20170810** 
* Calls to SFX not using ISSN in search #205  
* Block/Suspension messages  show to which library they were applied #230  
* Suspension at non-home library does not prevent transactions at all libraries #213  
* SFX "Get full text" links no longer appear in I-Share /all/vf/ Results List where they do not work #198  
* More export options added #197  
* Location translation files automated #241  
* Syndetic Subscriptions updated for FY18 #228  
* SFX Library subscriptions update for FY18 #229  
* Replaced "No Image Available" gif with blank image #103  
* Call Number search results sort by call number rather than relevance #190  
* 856 fields no longer display links in the results list in I-Share view /all/vf* #54  
* Request Item link suppressed for libraries that do not support local call slip requests #59  
* SFX (OpenURL) links display in holdings data #152  
* Improved 856 field display to use $3 $y and $z properly #192  
* One MFHD with holdings displays twice as if two MFHDs #203  

**20170801**  
Upgraded to latest version of VuFind 3: 3.1.4 #237

**20170712**
* Change email address in "System Under Maintenance" message #181  
* call number option in "Browse Alphabetically" is mislabeled with (LC) #166  
* Change error message when record cannot be displayed #158  
* Removed 035 field display links in I-Share results list #41  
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