# Intro
Focus View is a feature of Daybreak that replaces the Game Companion view when Guild Wars is running

Focus View collects information about the current running Guild Wars instance and displays it to the user

Please see [Comparison to GwToolboxpp](#comparison-to-gwtoolboxpp) for a comparison between the two tools

![image](https://github.com/user-attachments/assets/d89caded-9b74-4c64-9e57-f6a4e0d990de)

# Focus View settings
1. Expand the Settings menu section and open the Focus View settings

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/59889fc4-77e5-463b-aeef-aef98b9d7a38)

# Enabling Focus View
1. Open the [Focus View settings](#focus-view-settings)

2. Flip the Enabled switch

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/8bcbd2fe-fe7d-4fac-9ac7-8b90054f06ca)

3. Modifying the Memory Reader Frequency will change how often does Focus View collect information from the Guild Wars process

# Switching characters
1. Click on the down arrow to show a list of available characters for your current account

![image](https://github.com/user-attachments/assets/01ffc470-f569-4d36-8ba2-aaf25f7f254e)

2. Click on the name of the character you want to switch to

![image](https://github.com/user-attachments/assets/9d0f65f8-1b9b-4ba2-bc67-e793f7010270)

# Load the current build into Daybreak
1. Click on Edit Build in the top left section of the Focus View

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/bff0fd7a-2058-4898-b189-62b77b5ec1c5)

2. Edit the build following [these steps](https://github.com/AlexMacocian/Daybreak/wiki/Build-Management#edit-a-build)

# Quick link to builds for the current character professions
1. Click on Meta Builds in the top left section of the Focus View

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/6334b1f2-42cf-44d8-86e2-505e286b71ad)

2. The embedded browser is redirected to display all builds for the current profession

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/87256a41-3535-4efc-b0fa-05cff9610c9c)

# Loading builds from the embedded browser
1. Navigate to a page that contains a build template code

2. Select the build template code and right click

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/7bb5d5f5-19cc-4b91-92ec-02e23ac3f91d)

3. Click on the Load build template button

4. Edit the build following [these steps](https://github.com/AlexMacocian/Daybreak/wiki/Build-Management#edit-a-build)

# Context hyperlinks
1. Click on each profession to redirect the embedded browser to the wiki page of the profession

2. Click on the Title Track to redirect the embedded browser to the wiki page of the Title Track

3. Click on the current Title Tier to redirect the embedded browser to the wiki page of the current Tier

4. Click on the current map name to redirect the embedded browser to the wiki page of the current map

5. Click on the current quest to redirect the embedded browser to the wiki page of the current quest

6. Click on any quest section in the Quest Log to redirect the embedded browser to the wiki page of the source location of the quest

7. Click on any quest in the Quest Log to redirect the embedded browser to the wiki page of the quest

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/bea5b0e4-70c8-4c1a-83e1-1d0d6d067893)

# Character Info Section

The bottom section of the Focus View shows information about the current character, such as experience, faction points, rank progress, health points, energy points and vanquishing details in the form of resource bars.

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/504177c4-0697-4bc4-b016-09261b6adda0)

## Adjusting the display of the resource bars

Clicking on any of the resource bars will cycle through the possible display modes

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/37657209-4384-4c01-bd91-26609e77d38c)
![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/671f1c86-5635-443e-81c1-0575d015ecdb)
![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/e49537a7-aa0b-495b-b9c8-432822163820)
![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/db7968e1-eae0-4acb-8c32-b482e44ff34d)

## Vanquishing mode

When Daybreak detects that the character is in hard mode on a map, it enables the vanquishing resource bar. This bar displays information regarding the vanquishing progress of the current instance

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/0e07a922-9a2a-4768-9fd1-d3b760d2c917)

# Comparison to GWToolboxpp
Focus View is not meant as a replacement to GWToolboxpp. Instead, it provides some functionality QOL functionality that is meant to compliment GWToolboxpp.

Daybreak scans the memory of Guild Wars (in a similar way as CheatEngine) to obtain its information.
GWToolbox injects a module in the Guild Wars process in order to extend functionality.

Focus View currently runs exclusively in read mode. That means, it won't facilitate the automation of any action on the running guild wars process. Any information extracted from guild wars can only be displayed to the user, but it can't be changed.