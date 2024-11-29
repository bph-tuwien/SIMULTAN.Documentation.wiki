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

## Plugin dependencies

Adding plugin dependencies requires two separate actions: Adding the reference to the build process and configuring the plugin for packing.

Dependency references can either be added as a project reference (when acccess to the dependencies *.csproj is available), as a nuget package or as a reference to the plugins dll directly.

### Project References

The method only works when access to the plugins source code is available. Add the projects with "Add Project references". In the properties of the reference set "Copy Local" to False, set "Copy Local Satellite Assemblies" to False, add "runtime" to "Exclude Assets". The result in the project file should be similar to

```
<ProjectReference Include="[Path to dependency plugin]">
  <Private>False</Private>
  <CopyLocalSatelliteAssemblies>False</CopyLocalSatelliteAssemblies>
  <ExcludeAssets>runtime</ExcludeAssets>
</ProjectReference>
```

### Nuget Package

If the dependency plugin provides a nuget package, it can be added as usual. Add the folder in which the nuget package is stored to the package stores, then install the nuget package. Then add "runtime" to "Exclude Assets" in the properties. The result in the project file should be similar to

```
<PackageReference Include="[Plugin Id]" Version="[Plugin Version]">
  <ExcludeAssets>runtime</ExcludeAssets>
</PackageReference>
```

### Assembly reference

This is the way to go when nothing else than the DLLs of the dependency plugin are available. Add the plugins DLL to the project, then set "Copy Local" to False. The result in the project file should be similar to

```
<Reference Include="[Plugin Id]">
  <HintPath>[Path to plugin DLL]</HintPath>
  <Private>False</Private>
</Reference>
```

### Configuring the Packer

The plugin dependency needs to be added to the "pluginConfig.xml" in the "Properties" folder. Add the following block to the `<PluginReferences>` section:

```
<PluginReference Id="[DependencyPluginId]" />
```

where `[DependencyPluginId]` is the name of the dependency plugin on the Update Server.

## Releasing Plugins

Each plugin generates a `*.simplugin` file in the output folder. You can upload this file without any modifications needed to the update system through the webpage at https://proserv1.bph.tuwien.ac.at/SimultanManagementV2