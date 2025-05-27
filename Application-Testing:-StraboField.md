## Application Testing
  Testing the app is an important task to ensure the usability, functionality and design. Application testing should be preformed for new versioning before and after deployment to the App store (Apple) or Play Store (Google). If one or more checks fail then an issue must be started with specific descriptions of the failure and the steps taken to arrive at the failure. 

If any item fails the test please create an issue by clicking the `Issues` link above and provide as much detail about the failure, including the steps takes to come to the failure, as possible so we can attempt to recreate the failure and triage.

The main testing parameters will include:

  - Device Checks - Testing application functionality on different devices
  - Network Checks - Testing application functionality in various network connectivity settings
  - App Specific Checks - Testing application functions, both commonly used and discipline specific
  - User Interface Checks - Reviewing user interface (UI) appearance and intuitiveness

Please perform the checks in the following areas and submit an issue when needed. The checks don’t have to be executed in the order they are given.

If you have any questions or suggestions, please contact us at strabospot@gmail.com.

**If you find a problem with the app please click the `Issues` button above and fill out a ticket.**  

***
### Device Check [est. 3 min]
_**Follow the instructions below and report any issues, bugs, or unexpected actions while using StraboField. Use any and all devices you have available (apple, android, phone, tablet). **_
- [ ] Uninstall StraboField on your device
- [ ] Install StraboField on your device from the application store
- [ ] Open a project from device or server
- [ ] Use the app (options for 'use the app:' add spots, lines, polygons, take images, sketch and create image basemaps, collect samples, take measurements, add notes, create and add tags, change map baselayers, move around on the map, add rock types) 
- [ ] Have a friend or neighbor call or text you while using the app. Alternatively, text yourself from a different device
- [ ] Try using the device while you have timed notification delivery (social media applications, game invites)
- [ ] Add spots and use the app, turn off your GPS, keep using the app (add metadata, take measurements, add spots), turn GPS back on
- [ ] Click the home menu icon, close the home menu
- [ ] Click the notebook icon, close the notebook 
- [ ] Route to a grocery store with your phone map application, switch back to the StraboField app and continue use
- [ ] Play music or a video on your phone, switch back to StraboField and use the app 

Device Specifics: 
- [ ] Is functionality defined for all device buttons or keys when the app is in use?
- [ ] If the device has a “**back**” button, does the “back” button take user to the previous screen?
- [ ] Are all touch screen positions (buttons) working when a screen protector is used?
- [ ] Does the app interfere with other apps when in background/multitasking mode (using GPS, playing music, etc.)?

***
### Network Specific Check [est. 4 min]
_**Follow the instructions below and report any issues, bugs, or unexpected actions while using StraboField. Use any and all devices you have available (apple, android, phone, tablet). **_
- [ ] Open StraboField and use the app (options for 'use the app:' add spots, lines, polygons, take images, sketch and create image basemaps, collect samples, take measurements, add notes, create and add tags, change map baselayers, move around on the map, add rock types) 
- [ ] Turn on wifi, continue using StraboField
- [ ] Turn off wifi, continue using StraboField 
- [ ] Turn on airplane mode on device, continue using StraboField
- [ ] Turn off airplane mode on device, continue using StraboField
- [ ] Connect via bluetooth to a different device or use your device as a hotspot, continue using StraboField 
- [ ] Walk to a notorious service deadzone (if you have one), use StraboField

***
### Login [est. 1 min]
- [ ] Log out of your StraboField account on the application (Home Menu > Manage: My StraboSpot > Log out) 
- [ ] Log back into your StraboField account 

***
### Manage
#### My StraboSpot [est. 3 min] 
- [ ] Upload your current StraboField project to the server (Home > Manage: Upload and Backup) 
- [ ] Backup your current project to your device
- [ ] Start a new project (Home > Manage: My StraboSpot > Start a New Project). Add a few spots 
- [ ] Switch to a new project from server or device (Home > Manage: My StraboSpot) 
- [ ] Able to export/import project to device?
- [ ] Do all the buttons on Manage Project page function correctly?

#### Active Project [4 min.]
- [ ] Edit the active project name (Home > Manage: Active Project > Active Project: > Basic Info: Project Name)
- [ ] Create a new dataset (Home > Manage: Active Project > Project Datasets > + Button)
- [ ] Delete new dataset (Home > Manage: Active Project > Project Datasets > Pencil Button)
- [ ] Add new daily note (Home > Manage: Active Project > Active Project: > Daily Notes > Add New Daily Note)
- [ ] Delete new daily note
- [ ] Add new technical details (Instruments, GPS datum, magnetic declination)? (Home > Manage: Active Project > Active Project: > Technical Details)
- [ ] Add general details (ORCID, other team members, area of interest, purpose of study, grant ID, funding agency)?
- [ ] Make project public using toggle in Privacy Settings section
- [ ] Make project private using toggle in Privacy Settings section
- [ ] Any UI or functional concerns?

#### Preferences [est. 1 min]
- [ ] Home Menu > Preferences > Shortcuts > Able to toggle page controls?  
- [ ] Home Menu > Preferences > Naming Conventions > Able to enter naming conventions for spots? For image basemaps/strat section spots? For samples? 
- [ ] Preferences > Miscellaneous > Able to toggle Testing Mode on/off? 
- [ ] Help > Documentation > Able to open and close files? 

***
### Maps [est. 3 min]
- [ ] Do all the buttons on Main Map page function correctly? 
- [ ] Open/Close the home menu
- [ ] Open/Close the notebook panel
- [ ] Add a spot to the map
- [ ] Add a line to the map
- [ ] Add a polygon to the map
- [ ] Add a spot within your polygon spot (To view spot nesting: open the notebook panel, select your spot within your polygon spot, click the 3 dot button in the top right of your notebook panel, choose Show Nesting. Verify the new spot is nested within the polygon spot)
- [ ] Edit your line spots to change the orientation/shape of the line (or a polygon)
- [ ] Click the 3 dot Map Actions button, choose an action to test (or test all 6!)
- [ ] In the 3 dot Map Action menu, add a tag to a spot. If no tags are defined, please create a new testing tag
- [ ] Click the star Map Symbols button, turn on and off features, labels, only 1st measurements, and tag colors 
- [ ] Click the layer Map Layers button
- [ ] Move around on the map, do additional tiles load?

- Baselayers (Mapbox Style, Classic, Topo, Satellite, and OpenLayers) [est. 3 min]
  - [ ] If online, click the layer Map Layer button and select a new baselayer
  - [ ] Open Home Menu > MAPS > Manage Offline Maps > Download tiles of current map
  - [ ] Change your basemap using the layer Map Layers button on the main map view. Download tiles for offline use again (previous step)
  - [ ] Navigate to Manage Offline Maps section and verify you have 2 different basemap tiles saved for offline use. (Home Menu > MAPS > Manage Offline Maps)
  - [ ] If you have custom maps in your StraboSpot Account > My Maps: are you able to overlay the custom maps and vary the transparency?

- Main Map [est. 1 min]
  - [ ] Open the application and close home menu and notebook panel, is the main map visible?
  - [ ] Click the navigation button in the lower left corner, does the map move to your current location? 
  - [ ] Zoom in and out of map with + and - buttons and/or pinching-in/pinch-out fingers on screen

- Image Basemaps
  - [ ] Do photos selected as image basemaps appear in list?
  - [ ] Able to select and see image as a basemap?
  - [ ] Able to place spots, lines, and polygons on image?
  - [ ] Able to edit lines and polygons?
  - [ ] Able to calculate image width?

- Other Basemaps
  - [ ] Able to add other basemaps from Mapbox Classic, Mapbox Styles, Map Warper, or StraboSpot MyMaps?
  - [ ] Able to delete other basemaps?

- Offline Basemaps
  - [ ] Able to navigate to map by selecting map icon?
  - [ ] Able to delete offline basemaps (one or all)?
  - [ ] When offline (in airplane mode for testing), able to open maps previously saved?  

- Strat Sections
  - [ ] Able to see any Strat sections in the dataset? 

***
### Spots Page
- [ ] Able to open Spots Page from home menu?
- [ ] Able to add a spot and does the form to add information open correctly?
- [ ] Able to rename a spot?
- [ ] Do all the buttons in the Spot's page work correctly (i.e. does the maps button take you to a map or camera open the camera)?
- [ ] Able to open and add pages from "More" button? (may need to turn on "Testing Mode" form Miscellaneous Menu for some pages)
- [ ] Do additional pages (i.e. Orientations, Images, Nesting, etc.) open from Spot's Page and function correctly?
- [ ] Does the input information save when navigating to different pages and back?
- [ ] Does a list of Spots appear in main Spots page?
- [ ] Able to filter spots (pressing the first icon on the top right)?
- [ ] Able to delete or copy a Spot? 
- [ ] Able to add a spot by touching the `+` button?
- [ ] Does the Camera button open the camera on device?
- [ ] Able to set location to your location?
- [ ] Able to delete a spot?
  

***
### Images
- [ ] Able to add an image from a file?
- [ ] Able to add an image from Camera?
- [ ] Able to add image description for each image through image properties button (i)?
- [ ] Able to sketch on image?
- [ ] Able to set an image as a basemap?
- [ ] All buttons on Images Page function correctly?
- [ ] Able to link and un-link images through Images page in the menu?
- [ ] Able to delete/save an image through the image properties button (i)?
 - Images Page (from home menu)
   - [ ] Do photos taken or uploaded in spot appear here?
   - [ ] Able to select image and go to corresponding spot?
      - [ ] Able to add additional images (Take new image or select from file)
   - [ ] Able to filter images based on type (i.g. Photo, Sketch, Thin Section, etc.)

***
### Primary Features
**High priority**, _In testing mode_

- **Geologic Units**
   - [ ] Able to view geologic units? Edit and delete? 
   - [ ] Home Menu > Geologic Units > Able to see all associated spots? 
   - [ ] Home Menu > Geologic Units > Able to change unit colors? 
 - **Notes**
   - [ ] Able to add notes to spots? Able to edit and delete?
   - [ ] Able to create note templates? Able to edit and delete? 
 - **Measurements**
   - [ ] Linear Measurement: add, edit, delete? Input manually or measure on device? 
   - [ ] Planar Measurement: add, edit, delete? Input manually or measure on device? 
   - [ ] Linear and Planar Measurement: add, edit, delete? Input manually or measure on device? 
   - [ ] Ability to create measurement templates? Edit and delete? 
 - **Samples (Home Menu)**
   - [ ] Do samples collected within Spots display?
   - [ ] Does selecting a sample go to the corresponding spot?
   - [ ] Does deleting the sample remove it?
 - **Samples (within Spot)**
   - [ ] Ability to add new sample?
   - [ ] Ability to edit sample metadata?
   - [ ] Ability to delete sample? 
 - **Tags (Home Menu)**
   - [ ] Ability to add tags? Edit and delete tags? 
 - [ ] **3D Structures (add, edit, delete)**
 - [ ] **Other Features (add, edit, delete)**
 - [ ] **Data (add, edit, delete)** 
 - [ ] Site Safety Summary (add, edit, delete)
 - [ ] _Tephra Layers (add, edit, delete)_
 - [ ] _Earthquakes (add, edit, delete)_

 - [ ] Alteration, Ore Rocks (add, edit, delete)
 - [ ] Fault and Shear Zone Rocks (add, edit, delete)
 - [ ] **Igneous Rocks (add, edit, delete)**
 - [ ] **Sedimentary Rocks (add, edit, delete)**
 - [ ] **Metamorphic Rocks (add, edit, delete)**
 - [ ] Minerals (add, edit, delete)
 - [ ] _Reaction Textures (add, edit, delete)_
 - [ ] _Ternary (add, edit, delete)_

 - [ ] **Strat Section (add, edit, delete)**
 - [ ] Lithologies (add, edit, delete)
 - [ ] Bedding (add, edit, delete)
 - [ ] Structures (add, edit, delete)
 - [ ] Diagenesis (add, edit, delete)
 - [ ] Fossils (add, edit, delete)




 
