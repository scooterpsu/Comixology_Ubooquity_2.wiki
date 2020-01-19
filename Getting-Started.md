# Welcome to the Comixology Ubooquity v2 wiki!

### 1. Downloading
Get the latest release from [Releases](https://github.com/scooterpsu/Comixology_Ubooquity_2/releases/latest) (don't download zip of master)

![](https://github.com/scooterpsu/Comixology_Ubooquity_2/raw/master/docs/getting-started/1-downloading.png)

### 2. Extracting
Extract the containing "comixology2" folder into your "\ubooquity\themes\" folder.

![](https://github.com/scooterpsu/Comixology_Ubooquity_2/raw/master/docs/getting-started/2-extracting.png)

### 3. Changing Ubooquity Settings
Go to your Ubooquity Admin Page for example: http://127.0.0.1:2203/ubooquity/admin by default (port will be different).

Then change the Theme in the general tab.

![](https://github.com/scooterpsu/Comixology_Ubooquity_2/raw/master/docs/getting-started/3-applying.png)

Enable Folder Metadata Display in the Advance tab of the admin page.

![](https://github.com/scooterpsu/Comixology_Ubooquity_2/raw/master/docs/getting-started/4-enable-folder-metadata.png)

### 4. Make Story Arcs and Book Series folders if wanted.
Make a .StoryArcs folder or .BookSeries folders in your Comic or Book folder.
Place Example StoryArcs and Series folders from the release into these two folders.
Navigate to the Folders in question in Ubooquity and keep the url for the next step.

![](https://github.com/scooterpsu/Comixology_Ubooquity_2/raw/master/docs/getting-started/5-ids.png)

### 5. Configure "\themes\comixology2\settings.js"
Navigate to "\themes\comixology2\" and open the settings.js in [Notepad++](https://notepad-plus-plus.org/) or any other text editor.
Edit as you like with the true/false statements.

Then Edit the ID values for your own personal Ubooquity Server ID's, these will be set as null out of the box.
Just navigate to the page specific in Ubooquity as shown in step 4 and note the numbers in the URL.
Input the ID numbers from the URL, for example in an URL like "http://1270.0.1:2202/ubooquity/comics/1426405/folderCover"
Then the ID would be "1426405".

Fill in the ID's with:
* comicsBaseID (first comic page the publishers are hosted on).
* booksBaseID (first book page the authors are hosted on).
* storyArcID (the story arc folder as pointed too in Step 4).
* seriesID (the book series folder as pointed too in Step 4).

Every other setting is user choice and subjective. (Series and Arcs can also be left as "null" if you don't want the feature.

## Bonus Round! (Adding content metadata!)
### Ex1 Grab Metadata for Publishers and Series.
Grab Publisher and Series metadata from [this repo](https://github.com/CuddleBear92/Ubooquity-Themes).
Verify the folder names or drop the individual files for the publishers and series in your own folders.