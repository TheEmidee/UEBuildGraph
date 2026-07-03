# UE BuildGraph

This repository contains modified versions of the buildgraph XML files that are in the unreal engine repository, in the folder `Engine/Build/Graph/Tasks`.

The source files are from UE 5.7.

## List of modifications

* BuildAndTestProject.xml
    * Option `SkipPublishStage` : By default the buildgraph tasks will archive the files produced by the Stage step, as well as the final package. If you are interested in only keeping the final package, you can set keep option to `True`.
    * Option `ZipPackages` : By default the buildgraph tasks will archive the final package folder to the network location. You can set this option to `True` to archive the package to a local folder in the project folder, then copy the zip to the network output directory.
* PathSettings.xml
    * Option `AppendBuildInfoToNetworkOutputDirectory`: Set to `True` to construct the network output directory path with the P4 branch and the changelist number (This is the default behavior in the original engine files). If kept to `False`, the network output directory will be used as is.
* SharedProperties.xml
    * Allow to reference a `SharedPropertiesFile` from the project directory, or using an absolute path, in addition to the default behavior of looking into the engine directory

## How to use

You first must add these files in your project by copying them, or adding this repository as a submodule. The folder `Scripts/Build/BuildGraph/Engine` is a good candidate.

Next you need to create a `BuildGraph.xml` file in `Scripts/Build/BuildGraph/`.

A basic structure would be like this:

```xml
<?xml version='1.0' ?>
<BuildGraph xmlns="http://www.epicgames.com/BuildGraph" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.epicgames.com/BuildGraph ../../../../Engine/Build/Graph/Schema.xsd">
    <!-- Default settings before including BuildAndTestProject -->
    <Property Name="DefaultEditorPlatforms" Value="Win64" />
    <Property Name="DefaultTargetPlatforms" Value="Win64" />
    <Property Name="DefaultTargetConfigurations" Value="Development" />
    <Property Name="DontUseTestAgent" Value="True" />

    <!-- Adapt the path according to where you put the files from this repository -->
    <Include Script="Engine/BuildAndTestProject.xml" />

    <!-- Adapt the path according to where you put the files from this repository -->
    <Property Name="BuildAndTestExtendedRequirements" Value="BuildAndTest $(ProjectName)" />

    <!-- Declare new agents and nodes that do things AFTER the nodes from BuildAndTestProject -->

    <Agent Name="Test" Type="Win64">
        <Node Name="Do Something">
            <Command />
        </Node>
    </Agent>

    <Property Name="BuildAndTestExtendedRequirements" Value="$(BuildAndTestExtendedRequirements);Do Something"/>

    <Aggregate Name="BuildAndTestExtended $(ProjectName)" Requires="$(BuildAndTestExtendedRequirements)" />

</BuildGraph>
```

You can then call your buildgraph file with a command like `call .\Engine\Build\BatchFiles\RunUAT.bat BuildGraph -Project=Path/To/Your/UPROJECT/FILE -Script=Path/To/Your/XML/FILE -Target="BuildAndTestExtended YourProjectName"`

You can look at the file `LyraTests.xml` of the Lyra sample game for a live example.

## Settings

`BuildAndTestProject.xml` allows you to define various XML files which contain properties that you want to customize, baed on your project or your organization:

* SharedProperties : you can reference your own file by using the option `SharedPropertiesFile`. You can use a relative path to your project root directory. 

    For example: `-set:SharedPropertiesFile="Scripts\Build\BuildGraph\SharedProperties.xml"`. 
    
    You can also define a property `SharedPropertiesFile` in your buildgraph file before importing BuildAndTestProject.xml : 
    
    `<Property Name="SharedPropertiesFile" Value="Scripts\Build\BuildGraph\SharedProperties.xml" />`
* PathSettings : you can reference your own file by using the option `PathSettingsFile`.
* GauntletSettingsFile: you can use the option `GauntletSettingsFile`.

## Extension points

You are not committed to only append tasks in the graph. There are various entry points in the buildgraph file to inject tasks after specific nodes.

For example if you want to add data validation nodes before packaging the project, so that you can fail early and not package the whole game with assets that generate warnings or errors, you can inject those validation nodes just after the editor is compiled, and before your game is packaged.

For this specific case, you first need to define a property `PostEditorTestsExtendFile` with the path to another buildgraph XML file which contains your validation tests:

```xml
<Property Name="PostEditorTestsExtendFile" Value="$(ProjectPath)/Scripts/Build/Buildgraph/PostEditorTests.xml" />
```

Then in `PostEditorTests.xml` you will need to add a node `<Extend Name="PostEditorPlatformStep">`, and inside that node add your validation nodes:

```xml
<?xml version='1.0' ?>
<BuildGraph xmlns="http://www.epicgames.com/BuildGraph" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.epicgames.com/BuildGraph ../../../../Engine/Build/Graph/Schema.xsd">

<Option Name="Skip_Validation_All" DefaultValue="False" Restrict="True|False" Description="Skip all validation checks?" />	
<Option Name="Skip_Validation_CheckNoRedirectors" Restrict="True|False" DefaultValue="False" Description="Skip the Check No Redirectors validation?" />

<Property Name="CommandletErrorLevel" Value="1" />
<Property Name="CommandletErrorLevel" Value="4" If="$(IsBuildMachine)"/>
<Property Name="CommandletCommonArguments" Value="-SCCProvider=None -log -nopause -unattended -nosplash -nofastbuildcontroller" />

<Extend Name="PostEditorPlatformStep">
    <Agent Name="Check No Redirectors" Type="$(TestAgentType)">
        <Node Name="Check No Redirectors" Requires="$(GeneratedToolNodes)">
            <Commandlet Name="CheckNoRedirectors" ErrorLevel="$(CommandletErrorLevel)" Project="$(ProjectFile)" Arguments="$(CommandletCommonArguments) -log -log=CheckNoRedirectors.log" />
        </Node>
    </Agent>

    <Do If="!$(Skip_Validation_All)">
        <Property Name="GeneratedCookedEditorTestNodes" Value="$(GeneratedCookedEditorTestNodes);$(ProjectName) Compile Editor Win64" />
        <Property Name="GeneratedCookedEditorTestNodes" Value="$(GeneratedCookedEditorTestNodes);Check No Redirectors" If="!$(Skip_Validation_CheckNoRedirectors)" />
    </Do>
</Extend>

</BuildGraph>
```

If you now run the task `BuildAndTestExtended YourProjectName` with the `-ListOnly` argument you should see the node `Check No Redirectors` after the editor related nodes but before the game nodes.

## TODO

* PGO 
* AutomatedPerfTestProjectSettings