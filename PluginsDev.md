# HowTo: Create a SIMULTAN Plugin

## Setup

1. Download the SIMULTAN SDK from the update server. Since SIMULTAN isn't publicly released yet, please ask your contact for details.
2. Unpack the downloaded zip archive
3. Execute the `setup.bat` file located in the root of the archive. This will create a environment variable `SIMULTAN_SDK_DIR`.\
   Note, that you have to execute the setup again if you move the SIMULTAN SDK.
4. Install Project Template Extension from `%SIMULTAN_SDK_DIR%\Installer\SimultanPluginInstaller.vsix`

## Creating a plugin project

1. Open Visual Studio and create a new Solution
    - Project Template: `Simultan Plugin` (In `C# > Windows > Other`)

## Adapt project

1. Open `Plugin.cs` (this entry point of the plugin)
2. Fill in the following attributes
    ```
    [SimPluginDisplayName("$safeprojectname$")] //Display name of the project
    [SimPluginAuthor("")] //Name of the author
    [SimPluginDescription("")] //Descriptive text for the plugin
    [SimPluginXamlIcon("")] //Language key to a xaml icon file
    ``` 
    All of them support either direct string values or a key in the language file (preferred). They may not contain an empty string.
3. Implement your plugin :)
   - Hook yourself into the `Initialize` method of the Plugin to add your own code

## Releasing Plugins

Releasing Plugins via Update Server is work in progress.