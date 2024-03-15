# Making Mods

Much of this is adapted from the BepInEx plugin creation tutorial, you can find that here https://docs.bepinex.dev/articles/dev_guide/plugin_tutorial/1_setup.html

Foreword: This guide primarily concerns windows, as its the os that i use. You can cross reference things

## .NET SDK
You need to download the version of the `.NET 6 SDK` appropriate for your system, download links can be found here https://dotnet.microsoft.com/en-us/download/dotnet. The latest version of .NET 6 available at the time of posting (and probably for ever) is 6.0.417. 

The BepInEx site claims that versions above it will work too, but the `.NET 8 SDK` didn't work for me or Shad0w when we tried. `dotnet` commands will assume you want to use the latest version you have, but if you absolutely need the later versions for some other project we can work around that later, just make sure you have a version of the .net 6 sdk

Once you have the appropriate installer, run it and follow the instructions it shows. Sometimes you may need to restart your computer to complete the installation

After that is done, you can check if it's been installed correctly by opening a command line, like command prompt for windows (Accessible by typing `cmd` into the search bar), and typing in this command
```
dotnet --list-sdks
```
On my computer this will output this
```
6.0.417 [C:\Program Files\dotnet\sdk]
8.0.100 [C:\Program Files\dotnet\sdk]
```

## Picking an IDE

A list of some editors that are known to be usable for BepInEx plugin development

- [Visual Studio Community](https://visualstudio.microsoft.com/) -- free, code completion, project management, debugging support
- [JetBrains Rider](https://www.jetbrains.com/rider/) -- paid, great code completion, code style suggestions, C# decompiler, crossplatform (Windows, macOS, Linux)
- [Visual Studio Code](https://code.visualstudio.com/) -- free and lightweight, crossplatform (Windows, macOS, Linux), supports .NET and C# via plugins

Technically you can use whatever you want, even something like notepad++ or even just base notepad, but using a proper IDE is heavily reccomended to streamline the development process

### Visual Studio

To make mods with C# and .NET you will require the `.NET desktop development` package, which you can choose when installing Visual Studio

You probably need things for the other IDE's mentioned too, but I don't know what lol.

## Installing BepInEx

There is an in-depth guide on the [BepInEx website](https://docs.bepinex.dev/articles/user_guide/installation/index.html), but if you can't be bothered a rundown is as follows

1. Download the latest version of BepInEx 5, specifically the x64 version, since bopl is a x64 game
2. Extract the contents of the downloaded file into Bopl's install directory, by default located at `C:\Program Files (x86)\Steam\steamapps\common\Bopl Battle`
3. Launch the game, this will generate config files, and an inital log file in the extracted BepInEx folder
4. Change the configuration to fit your needs. We will be changing the `Enabled` option to true under `[Logging.Console]`

## Installing BepInEx Plugin Templates

Here's where out guide starts to differ from the bepinex one, although only minorly.

There are some templates that BepInEx provides to get new plugins/mods started quicker, you can install these by opening a command prompt and running

```
dotnet new -i BepInEx.Templates --nuget-source https://nuget.bepinex.dev/v3/index.json
```

If the command runs correctly you will see an output of this: (may not look right on the mobile client)

```
Templates                                     Short Name            Language    Tags
--------------------------------------------  --------------------  ----------  --------------------------------------
BepInEx 5 Plugin Template                     bepinex5plugin        [C#]        BepInEx/BepInEx 5/Plugin
BepInEx 6 .NET Launcher Plugin Template       bep6plugin_netfx      [C#]        BepInEx/BepInEx 6/Plugin/.NET Launcher
BepInEx 6 Il2Cpp Plugin Template              bep6plugin_il2cpp     [C#]        BepInEx/BepInEx 6/Plugin/Il2Cpp
BepInEx 6 Unity Mono Plugin Template          bep6plugin_unitymono  [C#]        BepInEx/BepInEx 6/Plugin/Unity Mono
```

If this didn't work, skip to the next step and come back once told to.


## Initializing a Plugin Project

Create a new folder for you project. I personally recommend putting all your plugins in a new folder inside the `BepInEx` folder, mine is called `PluginDev`. 

Having this central folder means that we can do something handy __if you have a .net sdk newer than 6.__  \
Create a new file in this folder and call it `global.json`  \
Type or copy this into that file, where `6.0.417` is the .net sdk you want to target, and save it.
```
{
    "sdk": {
      "version": "6.0.417"
    }
}
```

What this does is tell any `dotnet` commands what sdk version you want to use when running in this folder, or any child folders.  \
<br/>

Open a command line in this folder, or move an existing one to it. You can do this via 
```
cd (Path to your folder here)
```

Normally you would need to find the TFM (Target Framework) and the unity version the game uses, but we've done that for you. You can find more details in the BepInEx guide if you wish.  \
TFM = net46  |  Unity version = 2019.4.40 (previously 2019.4.5)

Run this command to generate a plugin project, you can replace `MyFirstPlugin` with whatever name you wish to use 
```
dotnet new bepinex5plugin -n MyFirstPlugin -T net46 -U 2019.4.40
```

This will create a folder with your chosen name, which will house three files:
- `Plugin.cs`: The main file for the plugin. More `.cs` files can be added as needed
- `[PluginName].csproj`: The project file for your plugin, if you have an idea of what you want to do already you can open this file and more or less just start.
- `NuGet.Config`: Configuration file for NuGet package manager

If these files aren't present it means that dotnet has used the wrong sdk, and you need a global.json file to tell it which version to target

## Plugin structure

TODO: make a dependancy example, preferably with some sort of library

## Adding Assembly References

Your IDE should be able to add assembly references for you, in Visual Studio Community you Right Click the .csproj in the solution view, and click add assembly reference. For modding bopl you will almost certainly need to reference it's `Assembly-CSharp.dll`, which can be found in `[Install Folder]\BoplBattle_Data\Managed`

Whatever you do **DO NOT** reference any of the following .dll files (unless you know what you're doing, in which case you probably wouldn't be reading this guide)
- `mscorlib.dll`
- `netstandard.dll`
- Anything that starts with `System.`

## Building

TODO: mention post build scripts and changing the debug button functionality