# Project rundown

Daybreak is a custom launcher for the popular online RPG [Guild Wars](https://www.guildwars.com/en/).

# Getting Started

Follow this link to the [Getting Started page](https://github.com/AlexMacocian/Daybreak/wiki/Getting-Started)

# Features
- [Guild Wars REST API](https://github.com/gwdevhub/Daybreak/wiki/Daybreak-API)
    Can inject a REST API into Guild Wars that exposes some Guild Wars information such as builds and character stats over http. Useful for automating some of the features of Daybreak (eg. Character Switching or displaying Faction stats)

- [Build template management](https://github.com/AlexMacocian/Daybreak/wiki/Build-Management#open-the-build-management-view)

    Can manage the local build templates, create/edit/delete build templates, search and import build templates from the internet. Daybreak support both single build templates as well as team build templates

- [Build template synchronization](https://github.com/AlexMacocian/Daybreak/wiki/Build-Management#build-synchronization)

    Can backup/restore build templates from a linked OneDrive account, show differences between local and remote builds and allows individual uploads/downloads

- [Build template detection](https://github.com/AlexMacocian/Daybreak/wiki/Build-Management#build-template-code-detection)

    Can detect build templates when using the embedded browser by either selecting the template code and right-clicking it, or starting a download of a text file with a valid template code. Daybreak will detect, parse the build and open the build management view to allow the user to modify and save the build

- [Build template sourcing](https://github.com/AlexMacocian/Daybreak/wiki/Build-Management#edit-a-build)

    Daybreak can store the source of a build as a property of the build. When using the embedded browser to retrieve a build, the source is automatically set to the Url of the page from where the build has been retrieved. The build editor allows the user to open the source page

- [Integration with GWToolbox builds](https://github.com/gwdevhub/Daybreak/wiki/Build-Management#integration-with-gwtoolbox-builds)

    Daybreak integrates with GWToolbox builds. Daybreak can load, edit and save builds from GWToolbox config as well as export vanilla builds to GWToolbox config

- [Manage user credentials](https://github.com/AlexMacocian/Daybreak/wiki/Credential-Management)

    Can manage multiple user credentials, allows the user to switch between them with the click of a button, stores the credentials encrypted locally and protects them using Windows APIs

- [Download Guild Wars](https://github.com/AlexMacocian/Daybreak/wiki/Download-Guild-Wars)

    Can download the Guild Wars installer and launch it

- [Executable Management](https://github.com/AlexMacocian/Daybreak/wiki/Executable-Management)

    Can manage multiple Guild Wars executables, allows the user to switch between them with the click of a button. Maintains the executable versions and checks for updates. Daybreak will also verify executables and prompt the user to fix them if it detects any issues

- [Multiple Launch Configurations](https://github.com/AlexMacocian/Daybreak/wiki/Launch-configurations)

    Can manage multiple launch configurations with combinations of credentials and executables. Can attach to configurations once they're launched. Launch configurations support passing arguments to Guild Wars when launching

- [Multi-Box/Multi-Launch Support](https://github.com/AlexMacocian/Daybreak/wiki/Multi-Launch)

    Can manage and launch multiple instances of Guild Wars concurrently

- [Guild Wars Live Integration](https://github.com/AlexMacocian/Daybreak/wiki/Focus-View)

    Can collect information from the current running executable and shows it in a centralized view with links and shortcuts to useful information. Links current quest to the quest wiki page, current map to the map wiki page, build pages, loads builds from the embedded browser and more features

- [uMod Integration](https://github.com/AlexMacocian/Daybreak/wiki/Mods#umod-support)

    Can install and manage uMod. Can automatically launch uMod dll when launching Guild Wars. Can download and manage tpf files for uMod

- [GwToolboxpp Integration](https://github.com/AlexMacocian/Daybreak/wiki/Mods#gwtoolboxpp-support)

    Can install and manage GwToolboxpp. Can automatically launch GwToolboxpp when launching Guild Wars

- [DSOAL Integration](https://github.com/AlexMacocian/Daybreak/wiki/Mods#dsoal-support)

    Can install and manage DSOAL. Can automatically launch DSOAL when launching Guild Wars

- [DirectSong Integration](https://github.com/AlexMacocian/Daybreak/wiki/Mods#directsong-support)

    Can install and manage DirectSong. Can automatically launch DirectSong when launching Guild Wars

- [ReShade Integration](https://github.com/AlexMacocian/Daybreak/wiki/Mods#reshade-support)

    Can install and manage ReShade. Can automatically launch ReShade when launching Guild Wars. Can download and manage ReShade shader packs and deploys them on startup

- [DXVK Integration](https://github.com/gwdevhub/Daybreak/wiki/Mods#dxvk-support)

    Can install and manage DXVK. Can automatically setup DXVK when launching Guild Wars.

- [Runtime mod injection](https://github.com/gwdevhub/Daybreak/wiki/Mods#reapplying-mods)
    
    Can re-inject modules if they're detected to be missing. Eg. Daybreak can detect that toolbox is not running and will prompt the user to re-inject

- [Screen Auto-Placement](https://github.com/AlexMacocian/Daybreak/wiki/Screen-Affinity)

    Can auto-place the Guild Wars window on the desired screen and location at launch

- [Auto-Update](https://github.com/AlexMacocian/Daybreak/wiki/Version-Management)

    Can monitor for new Daybreak versions and automatically download and install new versions when they are available. Can roll-back to previous versions from the version management view

- [Trade Chats](https://github.com/AlexMacocian/Daybreak/wiki/Trade-Chat)

    Integrates with [Kamadan](https://kamadan.gwtoolbox.com/)/[Ascalon](https://ascalon.gwtoolbox.com/) Trade Chat to provide access to live trade requests, query for trade requests. Thanks to the folks at [Kamadan-Trade-Chat](https://github.com/3vcloud/kamadan-trade-chat) for providing the functionality and allowing me to integrate it into Daybreak

- [Trader Quotes](https://github.com/AlexMacocian/Daybreak/wiki/Trader-Quotes)

    Integrates with [Kamadan](https://kamadan.gwtoolbox.com/) to provide material prices and price trends. Provides a view for visualizing the history of prices

- [Notifications](https://github.com/AlexMacocian/Daybreak/wiki/Notifications)

    Implements a notification service that can display notifications and perform actions based on them

- [Trade Alerts](https://github.com/AlexMacocian/Daybreak/wiki/Trade-Alerts)

    Leverages the [Kamadan](https://kamadan.gwtoolbox.com/)/[Ascalon](https://ascalon.gwtoolbox.com/) Trade Chat integration to set up trade alerts based on rules. Will trigger [notifications](https://github.com/AlexMacocian/Daybreak/wiki/Notifications) when a trade message is found based on the configured rules. Daybreak supports alerts for [Trader Quotes](https://github.com/AlexMacocian/Daybreak/wiki/Trader-Quotes), with alerts when the price is higher or lower than an upper or a lower target

- [Create Guild Wars Copies](https://github.com/AlexMacocian/Daybreak/wiki/Copy-Guild-Wars-Executable)

    Can create new Guild Wars executables from existing ones, to be used with features such as [Multi-Launch](https://github.com/AlexMacocian/Daybreak/wiki/Multi-Launch). These copies will be automatically onboarded into Daybreak to be managed as all the other executables

- [Seasonal Events Support](https://github.com/AlexMacocian/Daybreak/wiki/Seasonal-Events)

    Daybreak detects when seasonal events are supposed to be active and notifies the user. Daybreak present the user with a Calendar view that shows each event and the days it takes place across days, months and years

- [Plugin Support](https://github.com/AlexMacocian/Daybreak/wiki/Plugins)

    Daybreak supports plugins written for the .net runtime. Daybreak can also enable/disable plugins. Please check the [wiki](https://github.com/AlexMacocian/Daybreak/wiki/Plugins) for details about plugin functionality and for a quickstart guide on writing your own plugins

- [Setting Synchronization](https://github.com/AlexMacocian/Daybreak/wiki/Settings-Synchronization)
    
    Daybreak can back up and restore the launcher settings to a OneDrive account. These settings can be shared across devices by logging into OneDrive through the Daybreak launcher

- [Command Line Arguments](https://github.com/gwdevhub/Daybreak/wiki/Daybreak-Command-Line-Arguments)

    Daybreak supports command line arguments when launching. Please check [Command Line Arguments Page](https://github.com/gwdevhub/Daybreak/wiki/Daybreak-Command-Line-Arguments) for supported arguments