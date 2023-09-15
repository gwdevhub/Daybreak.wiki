# Daybreak Plugins
This page will contain a breakdown of what are Daybreak plugins, how to enable/disable plugins in Daybreak as well as to how to write a custom plugin.

# Introduction
Daybreak plugins are executables that are loaded into the AppDomain of the running Daybreak launcher. They can contain any type of C# code as well as can import their own dependencies and libraries.
Ultimately they can do anything that a C# dotnet application can do.

*Note - Plugin dependency support is still pretty spotty. Future releases will eventually solve the plugin dependency importing*

# Plugins in Daybreak

## Open Plugin Management View

Expand the Menu section and click on the Plugins subsection

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/b26aadda-324b-4fe6-9f6e-48103a39a5e8)

## Enable and disable a plugin

1. [Open the Plugin Management View](#open-plugin-management-view)
2. Switch the toggle of the desired plugin

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/6b010fce-9501-4b91-9796-ed6dce749a36)

3. Save the changes

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/75db436c-5af5-476c-a598-11c8eba709a5)

4. Restart Daybreak

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/51606b46-9034-4c64-85a3-722c4fd25d90)

## Plugin details

Each entry in the [Plugin Management View](#open-plugin-management-view) shows details about the detected plugin.
1. The first line shows the name of the plugin
2. The second line shows the full path of the plugin
3. The ToggleSwitch shows the state of the plugin ([enabled/disabled](#enable-and-disable-a-plugin))

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/eacd5828-12be-489b-8a66-5e5a1e1f2f57)

4. The open file button opens the File Explorer at the path of the plugin

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/e064f679-5563-46ae-99c1-bfbba6e6df04)

# Coding your own plugin

*This section contains details about the functionality of the Daybreak code and expects the reader to have some basic understanding of programming, OOP principles, dependency injection, inheritance as well as some basic level of C# and .net knowledge*

## Framework basics

Daybreak is written in [WPF](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/overview/?view=netdesktop-7.0) with some extensions to introduce a [Dependency Injection](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection) engine and application lifetime hooks.

## Quickstart Guide

As an example, check out [SimplePlugin](https://github.com/AlexMacocian/Daybreak/tree/master/Examples/Plugins/SimplePlugin)

*The following guide is written for Visual Studio 2022. You can use any other text editor/IDE, but your steps will differ slightly*

To create a new plugin:
1. Clone the Daybreak repository (https://github.com/AlexMacocian/Daybreak.git)
2. Create a new .net (preferably core or .net5+) library in Visual Studio anywhere on your PC
3. Import Daybreak.csproj into your new Solution
4. In your new .csproj, add a Project Reference to the Daybreak.csproj (*Note: Don't copy the exact path you see in this picture. Modify it to match the path from your .csproj to Daybreak.csproj*)

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/52d45569-a742-479b-9304-5ea4519e62b5)

If successful, in Visual Studio, you should see Daybreak show up in the Dependencies tab

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/56158073-f567-464b-870c-6ea4fb7327fc)

5. Create a new class and inherit from PluginConfigurationBase (from Daybreak.Models.Plugins namespace)
```C#
public sealed class PluginConfiguration : PluginConfigurationBase
{
}
```

6. Build the project
7. Go to the output directory (usually it is in [Project path]/bin/[Debug|Release]/[Chosen .net version]/
8. Copy your .dll(s) into Daybreak/Plugins/[Your plugin name]/
9. Launch Daybreak

## Configuring a plugin / Building the PluginConfigurationBase class

Plugins get access to almost the same setup as the main Daybreak binary.
Since this code is still in alpha, please check [PluginConfigurationBase.cs](https://github.com/AlexMacocian/Daybreak/blob/master/Daybreak/Models/Plugins/PluginConfigurationBase.cs) for the latest functionality.

### Configuration overrides

Plugins get to pick which configuration steps to override. As of writing this document, the following overrides are exposed
- RegisterResolvers
- RegisterServices
- RegisterViews
- RegisterStartupActions
- RegisterPostUpdateActions
- RegisterDrawingModules
- RegisterOptions
- RegisterNotificationHandlers
- RegisterMods

Plugins also get to use the following methods
- RegisterLiteCollection
- SetupLoggingAndMetrics
- SetupDaybreakUserAgent
- SetupChromeImpersonationUserAgent

### Configuration overrides cont.

1. `RegisterResolvers` provides a [IServiceManager](https://github.com/AlexMacocian/Slim) parameter. In this override, a plugin can do advanced operations such as setting up dependency resolvers (used in DI). Please check the [ProjectConfiguration.cs](https://github.com/AlexMacocian/Daybreak/blob/master/Daybreak/Configuration/ProjectConfiguration.cs) for an example as to what you can do.
2. `RegisterServices` provides a [IServiceCollection](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.dependencyinjection.iservicecollection?view=dotnet-plat-ext-7.0) parameter. This is the standard service collection used by most .net projects that implement DI. Here, a plugin can register its services and setup lifetimes for the services.
3. `RegisterViews` provides a [IViewProducer](https://github.com/AlexMacocian/Daybreak/blob/master/Daybreak/Services/Navigation/IViewProducer.cs) parameter. Here a plugin can register their own views (as a UserControl). Using [IViewManager](https://github.com/AlexMacocian/Daybreak/blob/master/Daybreak/Services/Navigation/IViewManager.cs), the plugin can then later navigate to those views by calling `viewManager.ShowView<TRegisteredViewType>()`
4. `RegisterStartupActions` provides a [IStartupActionsProducer](https://github.com/AlexMacocian/Daybreak/blob/master/Daybreak/Services/Startup/IStartupActionProducer.cs) parameter. Here, the plugin can register a [StartupActionBase](https://github.com/AlexMacocian/Daybreak/blob/master/Daybreak/Services/Startup/Actions/StartupActionBase.cs) that gets executed by Daybreak on startup.
5. `RegisterPostUpdateActions` provides a [IPostUpdateActionsProducer](https://github.com/AlexMacocian/Daybreak/blob/master/Daybreak/Services/Updater/PostUpdate/IPostUpdateActionProducer.cs) parameter. Here, the plugin can register a [PostUpdateActionBase](https://github.com/AlexMacocian/Daybreak/blob/master/Daybreak/Services/Updater/PostUpdate/PostUpdateActionBase.cs) that gets executed by Daybreak after an update.
6. `RegisterDrawingModules` provides a [IDrawingModuleProducer](https://github.com/AlexMacocian/Daybreak/blob/master/Daybreak/Services/Drawing/IDrawingModuleProducer.cs) parameter. Here, the plugin can register a [DrawingModuleBase](https://github.com/AlexMacocian/Daybreak/blob/master/Daybreak/Services/Drawing/Modules/DrawingModuleBase.cs). The drawing module is used when drawing the minimap in [FocusView](https://github.com/AlexMacocian/Daybreak/wiki/Focus-View).
7. `RegisterOptions` provides an [IOptionsProducer](https://github.com/AlexMacocian/Daybreak/blob/master/Daybreak/Services/Options/IOptionsProducer.cs) parameter. Here, the plugin can register options models that can later be retrieved using DI by requesting `IOptions<TOption>`, `ILiveOptions<TOption>`, `IUpdateableOptions<TOption>`, `ILiveUpdateableOptions<TOption>`.
`IOptions` is a readonly value of the option that gets initialized once, meaning that if the options change during runtime, the value will not change unless requested again through DI.
`ILiveOptions` requests the options value every time it is used in code, meaning that if the options change, the code will use the latest option.
`IUpdateableOptions` provides a way for your code to update the options, but it won't always retrieve the latest value of the options.
`ILiveUpdateableOptions` allows to update the options and will also always retrieve the latest value of the options.
8. `RegisterNotificationHandlers` provides a [INotificationHandlerProducer](https://github.com/AlexMacocian/Daybreak/blob/master/Daybreak/Services/Notifications/INotificationHandlerProducer.cs) parameter. Here, the plugin can register a [INotificationHandler](https://github.com/AlexMacocian/Daybreak/blob/master/Daybreak/Models/Notifications/Handling/INotificationHandler.cs). This handler will get called when a notification associated with this handler is being opened. Check [INotificationService.NotifyInformation/NotifyError<TNotificationHandler>](https://github.com/AlexMacocian/Daybreak/blob/master/Daybreak/Services/Notifications/INotificationService.cs) for details.
9. `RegisterMods` provides a [IModsManager](https://github.com/AlexMacocian/Daybreak/blob/master/Daybreak/Services/Mods/IModsManager.cs) parameter. Here, the plugin can register a [IModService](https://github.com/AlexMacocian/Daybreak/blob/master/Daybreak/Services/Mods/IModService.cs).