# Build Management

## Open the Build management view

Expand the Guild Wars menu section and open the Manage builds view  
![image](assets/open-build-management.png)

## Delete an existing build

1. Open the [Build management view](#open-the-build-management-view)
2. Find the desired build
3. Click on the bin button to delete the build

## Create a new build

1. Open the [Build management view](#open-the-build-management-view)
2. Click on the add button in left of the titlebar  
![image](assets/create-build.png)

## Manage the build list

1. Open the [Build management view](#open-the-build-management-view)
2. Clicking on any build in the list will open the selected build
3. [Search for build](#search-for-a-build)
4. [Delete any build](#delete-an-existing-build)

## Search for a build

Search for build by typing in the Search text box  
![image](assets/search-builds.png)

## Edit a build

1. Open the [Build management view](#open-the-build-management-view)
2. Click on the desired build. This opens the build edit view  
![image](assets/edit-single-build.png)
3. Adjust the build properties
    - Adjust the name by writing in the name text box. Prepend '[Folder Name]\' to add folders to the build path
    - Adjust the build code by writing in the build code text box. This code can also be pasted in Guild Wars
    - Adjust the professions by expanding the profession selection and clicking on the desired profession
    - Adjust the attribute points by pressing the plus and minus buttons on the attribute section. Attribute points are subtracted from the total allocated build points
    - Clicking on an skill slot will open a skill list with available skills (filtered by the selected profession). Click on any skill from the skill list to add it to the build
    - To remove a skill from the build, click on the remove button in the top right corner of the skill slot
    - Save the build by clicking on the save button  
    ![image](assets/save-single-build.png)

### Adjusting team builds/party loadouts

![image](assets/edit-team-build.png)

## Integration with GWToolbox builds

Daybreak supports GWToolbox builds. It can load and save builds managed by GWToolbox as well as export vanilla Guild Wars builds into GWToolbox configuration.

## Build synchronization

Daybreak supports template synchronization through OneDrive accounts.

### Accessing build synchronization view

1. Open the [Build management view](#open-the-build-management-view)
2. Click on the sync button in the top left side of the titlebar  
![image](assets/open-build-sync.png)
3. Perform the OAuth flow with your Microsoft account
4. Access build sync view  
![image](assets/build-sync-view.png)

#### Download all remote builds

To download all remote builds, click on the download button on the titlebar  
![image](assets/download-remote-builds.png)

#### Upload all local builds

To upload all local builds, click on the upload button on the titlebar.  
*Note: If you upload all local builds, the remote will be updated completely to mirror the local builds, losing any other changes that the remote had*  
![image](assets/upload-local-builds.png)

#### Download a build

Click on any build from the remote builds to download it locally

#### Upload a build

Click on any build from the local builds to upload it to the remote