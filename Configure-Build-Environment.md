# Setting up Assets
The GitHub repository does not contain assets (models, textures and other big files). The game will search for the files in the path specified in `global.props`. It's recommended to create `user.props`, which overrides values from `global.props`. `user.props` is ignored by git, so you won't accidentally commit it.

Example `user.props`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<Project ToolsVersion="4.0" xmlns="http://schemas.microsoft.com/developer/msbuild/2003">
  <ImportGroup Label="PropertySheets"/>
  <PropertyGroup Label="UserMacros"/>
  <PropertyGroup>
    <ContentPath>d:\SteamLibrary\SpaceEngineers\Content</ContentPath>
    <EffectsFromSources>true</EffectsFromSources>
    <DataFromSources>true</DataFromSources>
  </PropertyGroup>
  <ItemDefinitionGroup/>
  <ItemGroup/>
</Project>
```
Data definitions and effects are included in the repository and you can choose whether you want to use them from repository or from Steam content. `EffectsFromSources` and `DataFromSources` are two elements in `global.props` which influences that; repository is used by default.

The GitHub repository can be slightly ahead of content in Steam folder, because it's updated more often than the game. This can cause some minor issues, most of them can be resolved by using Data definitions from Steam content folder by setting 

`<DataFromSources>false</DataFromSources>` 

in your **user.props**.

# Setting up x64 builds
For legal reasons, we cannot distribute some libraries with the source code.  In order to permit x64 builds, you will need to copy these files from your Space Engineers installation.

To do so, run `python prep.py` from the root directory of the repository (where README.md is).  This will set up the repository with the necessary libraries.

You can also make it easier to run by creating the following batch file (`prep.bat`):
```batch
python prep.py C:\Path\To\SpaceEngineers
@pause
```

You can then run `prep.py` by double-clicking on `prep.bat`.

# Issues when downloading sources as ZIP
When you download the sources as ZIP and extract it, all files will be marked as 'potentially dangerous' which can cause some issues (for example with SGen which generates serialization assemblies).

Before extracting the ZIP file, go to it's properties and click **unblock** button.