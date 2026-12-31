# HC3 plugin guide

Everything you need to add plugins to HC3, and to build your own.

*HC3 by Hell0W · contract 1.3 · for Version 4.0.0 of HC3 and newer*

**Using plugins**
- [Add, switch off or remove a plugin](#add-switch-off-or-remove-a-plugin)

**Building plugins**
1. [How a plugin works](#1-how-a-plugin-works)
2. [Set up, and run your first plugin](#2-set-up-and-run-your-first-plugin)
3. [plugin.json, field by field](#3-pluginjson-field-by-field)
4. [The entry point: IHc3Plugin](#4-the-entry-point-ihc3plugin)
5. [A complete example](#5-a-complete-example)
6. [What HC3 gives you: IPluginHost](#6-what-hc3-gives-you-ipluginhost)
7. [What you can add: host.Contributions](#7-what-you-can-add-hostcontributions)
8. [Looking like HC3](#8-looking-like-hc3)
9. [Package it: .dll or .zip](#9-package-it-dll-or-zip)
10. [Test, change, reload](#10-test-change-reload)
11. [Versions](#11-versions)
12. [Troubleshooting](#12-troubleshooting)
13. [Before you share it: a checklist](#13-before-you-share-it-a-checklist)

---

## Add, switch off or remove a plugin

**Add one**

1. In HC3, open **Settings › Plugins** and choose **Open Plugins folder**.
2. Put the plugin's file in that folder: its `.dll`, or its `.zip` just as you got it. Don't unpack it.
3. HC3 finds it by itself within a second or two, even while it's open, and shows **Enable [name]?** with the plugin's version, publisher and folder. (If nothing happens, press **Refresh**.)

| Your answer | What happens |
|---|---|
| **Enable** | The plugin starts now, and every time HC3 does. |
| **Not now** | It stays in the list, switched off. Its switch turns it on whenever you like. |
| **Remove** | It's deleted from the Plugins folder. |

None of a plugin's code runs before you choose **Enable**. HC3 remembers exactly which files you enabled. If one of them changes later, HC3 stops using the plugin and asks you again.

> [!WARNING]
> **A plugin is a program.** Once you enable it, it can do anything you can do on your PC. HC3 can't check what it does. Plugins are made by other people, aren't part of HC3, and have their own terms. Only enable plugins from people you trust.

**Manage it:** in **Settings › Plugins**, each plugin has a switch, a settings page if it has settings, and a bin to remove it. Everything takes effect at once, with no restart. Removing a plugin never touches your music, playlists or favourites.

**HC3 doesn't start properly?** Start it with `HC3.exe --no-plugins`: every plugin stays off that time. If HC3 closes unexpectedly while a plugin is starting, it leaves that plugin off the next time and asks you about it.

---

## 1. How a plugin works

A plugin is a **.NET 10 class library for Windows** (a DLL) with two things in it:

- **`plugin.json`**, a short description. HC3 reads it without running any of your code.
- **An entry class** that implements **`IHc3Plugin`**. HC3 creates it and hands it an **`IPluginHost`**: your way to everything in HC3.

What happens, in order:

| Step | When | What HC3 does |
|---|---|---|
| 1. Found | You put the file in the Plugins folder | Reads `plugin.json`, checks it, and moves the plugin into a folder of its own, named after its `id` |
| 2. Approved | The first time, and after any change to its files | Asks the user |
| 3. Started | Right after that, and then while HC3 starts | Checks the files again, creates your entry class, and calls `InitializeAsync` |
| 4. Running | | Shows the pages, buttons and settings you added |
| 5. Stopped | HC3 closes, or the plugin is switched off, replaced or removed | Takes away everything you added, then calls `DisposeAsync` |

Your plugin runs **inside HC3**, in the same process. There's no sandbox, so an error on a thread of your own can take HC3 down with it. [Section 13](#13-before-you-share-it-a-checklist) shows how to avoid that.

**Where things are**

| | |
|---|---|
| Plugins | `%APPDATA%\HC3\Plugins\<id>` |
| A plugin's own data | `%LOCALAPPDATA%\HC3\PluginData\<id>` |
| HC3's logs | `%LOCALAPPDATA%\HC3\Logs\Application\Active.log` (this run; `Latest.log` is the run before), and `Logs\API\Active.log` for connections (**Settings › About & legal › Open logs**) |

---

## 2. Set up, and run your first plugin

**You need**

- Windows 10 or 11 (64-bit) with HC3.
- The [**.NET 10 SDK**](https://dotnet.microsoft.com/download/dotnet/10.0) (the *SDK*, not only the *Runtime*). To check, run `dotnet --version` in a terminal: it must start with `10.`
- Any editor: Visual Studio, VS Code, Rider or Notepad.

**Steps**

1. In HC3, choose **Settings › Plugins › Create a plugin**. HC3 puts the **HC3 Plugin Kit** in your Documents and opens it:

   ```text
   HC3 Plugin Kit\
     README.txt                     where to start
     PLUGIN-GUIDE.md                this guide
     HC3.Plugin.Abstractions.dll    what you build against (never ship it: HC3 has it)
     MyPlugin\
       MyPlugin.csproj              the project
       plugin.json                  the description
       PluginEntry.cs               the code
   ```

2. Open a terminal in the `MyPlugin` folder and build it:

   ```text
   dotnet build -c Release
   ```

   This makes `bin\Release\MyPlugin.dll` and `bin\MyPlugin.zip`.

3. In HC3, choose **Open Plugins folder**, copy `bin\MyPlugin.zip` into it, and choose **Enable**.
4. Open **Media › My Plugin**. That's your plugin.

**Make it your own** before you change anything else:

- In `plugin.json`, change `id`, `name`, `publisher` and `description`.
- To give the DLL another name, change it in four places together: `AssemblyName` and `RootNamespace` in the `.csproj`, `entryAssembly` and `entryType` in `plugin.json`, and the `namespace` in your code. Then delete the `bin` and `obj` folders and build again.

> [!TIP]
> Copy the `MyPlugin` folder for each new plugin and keep it inside the kit's folder, because the project looks for `HC3.Plugin.Abstractions.dll` one folder up. **Create a plugin** never overwrites your own files. It only brings that DLL and the two guides up to date.

**The project file**

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net10.0-windows</TargetFramework>
    <OutputType>Library</OutputType>
    <UseWPF>true</UseWPF>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <AssemblyName>MyPlugin</AssemblyName>
    <RootNamespace>MyPlugin</RootNamespace>
    <Version>1.0.0</Version>
    <AppendTargetFrameworkToOutputPath>false</AppendTargetFrameworkToOutputPath>
    <!-- The DLLs of the NuGet packages you add land beside yours. -->
    <CopyLocalLockFileAssemblies>true</CopyLocalLockFileAssemblies>
  </PropertyGroup>

  <ItemGroup>
    <!-- HC3 brings this DLL itself: it isn't copied next to yours. -->
    <Reference Include="HC3.Plugin.Abstractions" HintPath="..\HC3.Plugin.Abstractions.dll" Private="false" />
    <!-- HC3 reads plugin.json out of the DLL. -->
    <EmbeddedResource Include="plugin.json" LogicalName="plugin.json" />
  </ItemGroup>

  <!-- A Release build also makes the .zip to share: the whole output folder. HC3 takes it as it is. -->
  <Target Name="MakePluginZip" AfterTargets="Build" Condition="'$(Configuration)' == 'Release'">
    <ZipDirectory SourceDirectory="$(OutDir)" DestinationFile="$(MSBuildProjectDirectory)\bin\$(AssemblyName).zip" Overwrite="true" />
    <Message Importance="high" Text="Plugin ready: bin\$(AssemblyName).zip" />
  </Target>

</Project>
```

| Line | Why it matters |
|---|---|
| `net10.0-windows`, `UseWPF` | HC3 is a .NET 10 WPF program. Another framework won't load. |
| `Private="false"` | Keeps HC3's own DLL out of your package. |
| `LogicalName="plugin.json"` | Without exactly this name, HC3 says *"It isn't an HC3 plugin."* |
| `CopyLocalLockFileAssemblies` | Without it, the libraries you use are missing from your package. |

---

## 3. plugin.json, field by field

```json
{
  "schema": 1,
  "id": "yourname.my-plugin",
  "name": "My Plugin",
  "version": "1.0.0",
  "publisher": "Your name",
  "description": "Adds a page to HC3.",
  "entryAssembly": "MyPlugin.dll",
  "entryType": "MyPlugin.PluginEntry",
  "contractVersion": "1.3",
  "minimumHostVersion": "4.0.0"
}
```

It's plain JSON: no comments, and no comma after the last field. The file can be up to 64 KB and each text up to 2,000 characters.

**Required**

| Field | What it controls | Rules |
|---|---|---|
| `schema` | The format of this file | Always the number `1`, without quotes |
| `id` | Who your plugin is. Its folder, its data and the user's approval all belong to this ID. | 1 to 80 characters: `a-z`, `0-9`, `.` and `-` only. Starts and ends with a letter or digit, no `..`. Use `yourname.plugin-name` so it's different from everyone else's. **Never change it after you've shared the plugin**: to HC3, a new ID is a new plugin. |
| `name` | The name shown everywhere | Any text. Keep it short. |
| `publisher` | Who made it, shown in the question the user answers | Any text: your name or your group's |
| `entryAssembly` | The DLL to start | The file name only, with `.dll`. The same as `AssemblyName` in the `.csproj`. |
| `entryType` | The class to start | The **full** name with its namespace: `MyPlugin.PluginEntry`. Capitals count. |
| `contractVersion` | The version of HC3's plugin interface you built against | Two numbers. The kit fills in the right one. Leave it as it is. |
| `minimumHostVersion` | The oldest HC3 your plugin runs on | `4.0.0`, or newer when you use something added later (see [Versions](#11-versions)) |

**Optional**

| Field | What it controls | Rules |
|---|---|---|
| `version` | The version shown in Settings | Two to four numbers: `1.0.0`. Words such as `1.0-beta` aren't allowed. Without it, HC3 uses the version of your DLL. |
| `description` | One sentence about what it does, shown in the question and in Settings | Any text |
| `notices` | A text file with the notices of the libraries you use. Adds a **Notices** button to your plugin. | A file name in your package. For a single `.dll`, embed the file like `plugin.json`, under its own name. |
| `license` | Your licence as a text file | The same |
| `files` | The list of files in the package | **Leave it out:** HC3 makes the list when the plugin is added. |
| `update` | Where newer versions come from, for publishers who run a signed update address of their own | **Leave it out** unless you have one. Users update by putting the new file in the Plugins folder. |

HC3 ignores fields it doesn't know.

---

## 4. The entry point: IHc3Plugin

```csharp
public interface IHc3Plugin : IAsyncDisposable
{
    Task InitializeAsync(IPluginHost host, IProgress<PluginProgress> progress, CancellationToken ct);
    // and from IAsyncDisposable:
    // ValueTask DisposeAsync();
}
```

Your entry class must be a `public` class with a public constructor that takes nothing. Keep that constructor empty and do your work in `InitializeAsync`.

### InitializeAsync

Called once each time the plugin starts, on a **background thread**. Prepare what you need, add your pages and buttons, and return. Your plugin counts as running from then on.

| You get | Use it to |
|---|---|
| `host` | Reach everything in HC3 ([section 6](#6-what-hc3-gives-you-ipluginhost)). Keep it for as long as the plugin runs. |
| `progress` | Say what you're doing: `progress.Report(new PluginProgress("Reading my files…", 0.4))`. It shows on the boot screen and on your card. The number (`Fraction`, from 0 to 1) is optional. |
| `ct` | Pass it to every slow call. It's cancelled when HC3 closes or the plugin is switched off. |

- **Be quick.** HC3 waits up to 15 seconds for plugins while it starts. After that it opens without yours, which appears when it's done. Start long jobs in the background instead of waiting for them here.
- **If it throws,** the plugin is off for this session, everything it had added goes, and the message is shown on its card. Throw `PluginUserException` for a message written for the user. It's shown word for word:

  ```csharp
  throw new PluginUserException("My Plugin needs the file words.txt. Put it in its data folder.");
  ```

### DisposeAsync

Called when HC3 closes, or when your plugin is switched off, replaced or removed. What you added is gone already. Stop your timers, close your connections and take off your event handlers. HC3 waits **5 seconds** at most.

Switching the plugin on again makes a **new** entry object in the same process. Static fields still hold their old values, so keep your state in the object.

### Threads

| Code | Runs on |
|---|---|
| `InitializeAsync`, `DisposeAsync` | A background thread |
| Every `Create` function, `Run` of a shortcut, drop handlers, routes of the web API | The window's thread: never do slow work there |
| Events of `host` | The window's thread |
| `host.Contributions`, `Settings`, `Log`, `Activity`, `Library` and `Dialogs.Toast` | Safe from any thread |
| `host.Player`, `Dialogs.Ask` and `Library.EditInfo` | Call them on the window's thread |

To get to the window's thread:

```csharp
await Application.Current.Dispatcher.InvokeAsync(() => host.Player.Play(files));
```

---

## 5. A complete example

This is `PluginEntry.cs` from the kit. It adds a page, settings that are saved, a keyboard shortcut and a page in *How to Use*, and it builds as it is.

```csharp
// File: PluginEntry.cs   |   HC3 plugin kit   |   Updated: December 30, 2026
// A complete small plugin: a page under Media, its own settings, a keyboard shortcut and a page in How to Use.

using System.IO;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Input;
using System.Windows.Media;
using HC3.Plugins;

namespace MyPlugin;

/// <summary>Where HC3 starts the plugin. "entryType" in plugin.json is this class's full name: MyPlugin.PluginEntry.</summary>
public sealed class PluginEntry : IHc3Plugin
{
    /// <summary>
    /// HC3 calls this once every time the plugin starts, on a background thread, so slow work here never freezes the window.
    /// Pass <paramref name="ct"/> along: it's cancelled when HC3 closes or the plugin is switched off.
    /// </summary>
    public async Task InitializeAsync(IPluginHost host, IProgress<PluginProgress> progress, CancellationToken ct)
    {
        // 1. Prepare. This text shows while HC3 starts.
        progress.Report(new PluginProgress("Getting ready…"));
        var greetings = await ReadGreetingsAsync(host.DataDirectory, ct);

        // 2. Add what the plugin has. Each part is on screen at once, and HC3 takes all of it away when the plugin stops.
        host.Contributions.AddTab(new TabContribution
        {
            Id = "my-page",
            Title = "My Plugin",
            Description = "What's playing, and a greeting",
            Icon = Geometry.Parse("M12,2 A10,10 0 1 0 12,22 A10,10 0 1 0 12,2 Z M10,8 L16,12 L10,16 Z"),
            Create = () => new MyPage(host, greetings) // HC3 calls this on the window's thread, the first time the page is opened
        });
        host.Contributions.AddSettingsPage(new SettingsPageContribution { Id = "settings", Title = "My Plugin", Create = () => new MySettings(host) });
        host.Contributions.AddShortcut(new ShortcutContribution
        {
            Id = "greet",
            Name = "My Plugin: say hello",
            DefaultInApp = new KeyGesture(Key.H, ModifierKeys.Control | ModifierKeys.Alt),
            Run = () => Greeter.Greet(host, greetings)
        });
        host.Contributions.AddHelpTopic(new HelpTopicContribution
        {
            Id = "help",
            Title = "My Plugin",
            Summary = "Shows what's playing and says hello.",
            Steps = new[] { "Open Media › My Plugin.", "Press Say hello, or Ctrl+Alt+H anywhere in HC3." },
            TabId = "my-page" // F1 on the page opens this
        });

        host.Log.Info($"Ready, with {greetings.Count} greetings.");
    }

    /// <summary>
    /// HC3 closes, or the plugin was switched off, replaced or removed. What it added is gone already; stop your own timers,
    /// connections and event handlers here. HC3 waits 5 seconds at most.
    /// </summary>
    public ValueTask DisposeAsync() => ValueTask.CompletedTask;

    /// <summary>The plugin's own file, in its own data folder. It's made the first time, so the user can change it.</summary>
    private static async Task<IReadOnlyList<string>> ReadGreetingsAsync(string folder, CancellationToken ct)
    {
        var file = Path.Combine(folder, "greetings.txt");
        if (!File.Exists(file)) await File.WriteAllLinesAsync(file, new[] { "Hello", "Good to see you", "Enjoy the music" }, ct);
        if (new FileInfo(file).Length > 1024 * 1024) return new List<string> { "Hello" }; // (a list of greetings is never that large)
        var lines = (await File.ReadAllLinesAsync(file, ct)).Where(line => line.Trim().Length > 0).ToList();
        return lines.Count > 0 ? lines : new List<string> { "Hello" };
    }
}

/// <summary>Says hello with a message at the bottom of HC3's window.</summary>
internal static class Greeter
{
    public static void Greet(IPluginHost host, IReadOnlyList<string> greetings)
    {
        var name = host.Settings.Get("name", "");
        var greeting = greetings[Random.Shared.Next(greetings.Count)];
        host.Dialogs.Toast(name.Length > 0 ? $"{greeting}, {name}!" : $"{greeting}!");
    }
}

/// <summary>The page. Styles and colors by name are HC3's own, so it looks like the rest of HC3.</summary>
public sealed class MyPage : UserControl
{
    private readonly IPluginHost _host;
    private readonly TextBlock _song = new() { Margin = new Thickness(0, 6, 0, 16) };

    public MyPage(IPluginHost host, IReadOnlyList<string> greetings)
    {
        _host = host;
        var title = new TextBlock { Text = "Now playing" };
        title.SetResourceReference(StyleProperty, "CardTitle");
        _song.SetResourceReference(StyleProperty, "HelpText");
        var hello = new Button { Content = "Say hello", HorizontalAlignment = HorizontalAlignment.Left };
        hello.SetResourceReference(StyleProperty, "PrimaryButton");
        hello.Click += (_, _) => Greeter.Greet(_host, greetings);

        var card = new Border
        {
            Width = 420, Padding = new Thickness(24), HorizontalAlignment = HorizontalAlignment.Center, VerticalAlignment = VerticalAlignment.Center,
            Child = new StackPanel { Children = { title, _song, hello } }
        };
        card.SetResourceReference(StyleProperty, "Panel");
        Content = card;

        // Listen only while the page is on screen. (Taken off first: Loaded can come more than once.)
        Loaded += (_, _) =>
        {
            _host.Player.CurrentChanged -= OnSongChanged;
            _host.Player.CurrentChanged += OnSongChanged;
            ShowSong();
        };
        Unloaded += (_, _) => _host.Player.CurrentChanged -= OnSongChanged;
    }

    private void OnSongChanged(object? sender, EventArgs e) => ShowSong(); // (HC3 raises its events on the window's thread)

    private void ShowSong() => _song.Text = _host.Player.Current is { } song ? $"{song.Artist} - {song.Title}" : "Nothing is playing.";
}

/// <summary>The plugin's settings: shown when the user opens the plugin in Settings › Plugins.</summary>
public sealed class MySettings : UserControl
{
    public MySettings(IPluginHost host)
    {
        var label = new TextBlock { Text = "Your name", Margin = new Thickness(0, 0, 0, 6) };
        label.SetResourceReference(StyleProperty, "HelpText");
        var name = new TextBox { Text = host.Settings.Get("name", ""), Width = 260, HorizontalAlignment = HorizontalAlignment.Left };
        name.SetResourceReference(StyleProperty, "InputBox");
        name.TextChanged += (_, _) => host.Settings.Set("name", name.Text.Trim()); // HC3 saves it a moment later
        Content = new StackPanel { Children = { label, name } };
    }
}
```

---

## 6. What HC3 gives you: IPluginHost

| Member | What it is |
|---|---|
| `Events` | HC3's event bus: see *host.Events* below |
| `HostVersion`, `ContractVersion` | The versions of this HC3 and of its plugin interface (`Hc3Contract.Version` is the one you built against) |
| `PluginDirectory` | Your plugin's own folder. **Read only:** its files are checked at every start, so a changed file means the user is asked again. |
| `DataDirectory` | Your private folder for everything you save. It stays when the plugin is updated. |
| `TempDirectory` | Working files. HC3 empties it. |
| `Contributions` | Adds things to HC3 ([section 7](#7-what-you-can-add-hostcontributions)) |
| `Library`, `Player`, `Catalog`, `Activity`, `Dialogs`, `Settings`, `Log` | See below |
| `IsOnline`, `OnlineChanged` | Whether the internet can be reached, and when that changes |
| `IsBooting` | HC3 is still on its boot screen |

> [!NOTE]
> Find your own files with `host.PluginDirectory`. `Assembly.Location` is empty, because HC3 loads your DLL from memory.

### host.Settings: values that are saved

*`IPluginSettings`*

| Member | What it does |
|---|---|
| `T Get<T>(string key, T fallback)` | A saved value, or `fallback` when there's none or it can't be read as that type |
| `void Set<T>(string key, T value)` | Saves it, a moment later and off the window's thread. Anything `System.Text.Json` can write works: texts, numbers, lists, your own records. |
| `string? PreviousHostSettingsFile` | A copy of the settings file of an older HC3 (before Version 4.0.0), or `null`. Only for plugins that take over something that HC3 did. |

### host.Player: the media player

*`IHostPlayer`*

| Member | What it does |
|---|---|
| `MediaItem? Current` | What's playing, or `null` |
| `bool IsPlaying` | It's playing now (not paused) |
| `event CurrentChanged` | Something else plays, or nothing does |
| `void Play(IReadOnlyList<string> paths, int startIndex = 0)` | Plays files. The rest follow in *Up next*. |
| `int AddToUpNext(IReadOnlyList<string> paths)` | Adds files to the end of *Up next* and returns how many were added |
| `void Release(IReadOnlyList<string> paths)` | Lets go of files so you can change or delete them |

### host.Library: the user's music

*`IHostLibrary`*

| Member | What it does |
|---|---|
| `string Folder` | The library folder |
| `int SongCount` | How many songs there are |
| `event Changed`, `event FilesDeleted` | Songs came or went; files were deleted (with their paths) |
| `string PathFor(MediaItem song, string typeFolder, string extension, LibraryLayout? layout = null)` | Where a song belongs, following the user's own folders and file names: `PathFor(song, "MP3", ".mp3")`. Nothing is created. |
| `string? Find(string artist, string title, string extension, double seconds)` | A song that's there already, with this file type and about this length |
| `bool Owns(IEnumerable<string> artists, string title)` | Whether the library has the song in any file type |
| `void FileSaved(string path, bool isNew)` | Tell HC3 you added or changed a file: it shows straight away |
| `Task<IReadOnlyList<string>> RecycleAsync(IReadOnlyList<string> paths)` | Moves files to the Recycle Bin and returns the ones that went |
| `MediaItem? EditInfo(IReadOnlyList<string> paths)` | Opens HC3's *Edit info* window. Returns the new details, or `null` when it was cancelled. |
| `FileQuality? Quality(string path)` | A file's quality: its `Label` ("High Quality"), `Bitrate` and `Color` |

`LibraryLayout` is `TypeOnly`, `Artist` or `ArtistAlbum`.

### host.Dialogs: messages and questions

*`IHostDialogs`*

| Member | What it does |
|---|---|
| `void Toast(string text)` | A short message at the bottom of the window |
| `string? Ask(PluginQuestion question)` | Asks something and waits. Returns the ID of the button, or `null` when it was closed. |
| `Task<string?> AskWhenReadyAsync(PluginQuestion question)` | The same, as soon as HC3 is open and nothing else is being asked. **Use this one while your plugin starts.** |

```csharp
var answer = await host.Dialogs.AskWhenReadyAsync(new PluginQuestion
{
    Title = "Tidy up your playlists?",
    Body = "## What happens\n• Songs that are in a list twice are taken out once\n• Your files stay as they are",
    Buttons = new[] { new PluginButton("Not now", "no"), new PluginButton("Tidy up", "yes", IsPrimary: true) }
});
if (answer == "yes") { /* … */ }
```

| `PluginQuestion` | |
|---|---|
| `Title` | Required |
| `Kicker` | The small line above the title (your plugin's name when you leave it out) |
| `Body` | The text. A line that starts with `• ` is a bullet, one with `## ` a heading. |
| `Buttons` | `PluginButton(Text, Id, IsPrimary, IsDanger, NeedsAgreement)`. An **OK** button when you leave them out. |
| `Agreement` | A sentence to tick before a button with `NeedsAgreement` works |
| `Note` | A quiet line beside the buttons |
| `Links` | Links under the text (`https://` pages) |
| `Parts` | A card for each thing the question is about. `PluginQuestionPart` has a `Title`, `Tag`, `Description`, `Facts`, `Links`, and `IsChosen`: a switch that holds the user's choice afterwards. |

### host.Activity: the head unit, its lights and the taskbar

*`IHostActivity`*

| Member | What it does |
|---|---|
| `void Report(PluginActivity? activity)` | What you're doing now. Send a new one when it changes, a few times a second at most, and `null` when you're done. |
| `void Succeeded(string? displayText = null)` | The SUCCESS light, and a short text on the display |
| `void Skipped()` | The WARNING light for a moment |
| `void Flash(string text)` | A short text on the display |

```csharp
host.Activity.Report(new PluginActivity { IsBusy = true, Progress = 0.4, Remaining = 12, Summary = "Checking 12 songs" });
```

| `PluginActivity` | |
|---|---|
| `IsBusy` | You're working: the BUSY lights are on, and HC3 asks before it closes |
| `IsPaused`, `HasFailed`, `NeedsAttention` | There's work but it's paused; something failed; something waits for the user |
| `Progress` | All of the work, from 0 to 1, or `null` when you don't know |
| `Remaining`, `Active` | How many things are left, and how many you're working on at once |
| `InputRate`, `OutputRate` | Bytes a second coming in and going out. The backgrounds move with them. |
| `Summary` | One line for the status bar |
| `DisplayTexts` | Texts the display takes turns showing |

### host.Catalog: song details

*`IHostCatalog`*

| Member | What it does |
|---|---|
| `bool CanRead(string link)` | Whether HC3 reads this link by itself (Apple Music, Deezer, Spotify) |
| `Task<IReadOnlyList<MediaItem>> ReadAsync(string link, CancellationToken ct)` | The songs a link points to, with their details |

### host.Log: telling HC3 that something went wrong

*`IPluginLog`*: `Info(message)`, `Warn(message, error)` and `Error(message, error)`.

HC3's own logs hold only HC3's fixed lines, so the text you pass is not written anywhere. `Warn` is recorded as the code `WRN-PLG-001` and `Error` as `ERR-PLG-001`, with the time and how often it happened; `Info` is not recorded. If you need a log of your own while you build a plugin, write one into your plugin's data folder (`%LOCALAPPDATA%\HC3\PluginData\<id>`). Never write passwords or keys.

### host.Events: HC3's event bus

*Since contract 1.3.* Everything that happens in HC3 outside the interface travels as a small message on one bus. A plugin can listen for HC3's messages and publish messages of its own.

```csharp
// Listen. The listener runs on the interface thread, once for each message, while a frame empties the bus.
var listening = host.Events.Subscribe<SongChanged>(song => _title = song.Title);

// Publish, from any thread. It never waits and never throws.
host.Events.Publish(new VolumeChanged(0.5));

// Stop listening (HC3 also does this for you when your plugin stops).
listening.Dispose();
```

| `IEventBus` | Does |
|---|---|
| `Publish` | Puts a message on the bus. False when the row for that kind of message was full and the message was refused |
| `Subscribe` | Listens for one kind of message. Returns an `IDisposable` that stops it |

**Rules for a listener.** It must be quick and must not wait for anything: it runs inside HC3's frame. HC3 gives the bus 1 ms of every frame; what doesn't fit waits for the next one. A listener that throws, or takes longer than 4 ms three times, is switched off, and HC3 says so with a `ModuleFault` message and a line in its log. The other listeners go on.

**A message** is a small `readonly record struct` that implements `IBusMessage`. It states three things about its kind:

| `IBusMessage` | Means |
|---|---|
| `Name` | The name it is known by, such as `player:song`. Names never change; a new shape gets a new name |
| `Delivery` | `Delivery.LatestWins`: only the newest counts, a newer one takes the place of one that waits (a volume, a position). `Delivery.EveryOne`: each one counts and waits in a row |
| `Capacity` | How many may wait. When the row is full, the next message is refused |

**HC3's own messages**

| Message | Name | Delivery | Carries |
|---|---|---|---|
| `SongChanged` | `player:song` | Every one | `Title`, `Artist`, `Seconds` of the song that is the current one now (an empty title: none) |
| `PlayerStateChanged` | `player:state` | Latest wins | `IsPlaying` |
| `VolumeChanged` | `player:volume` | Latest wins | `Volume`, 0 to 1 |
| `LibraryChanged` | `library:changed` | Latest wins | `Songs`: how many the library has now |
| `ThemeChanged` | `theme:changed` | Latest wins | `Id` of the theme that is active now |
| `PlanChanged` | `plan:changed` | Latest wins | `Number`: goes up by one each time HC3 works out anew what it draws |
| `PackInstalled` | `pack:installed` | Every one | `Id`, `Name`, `Version` of a pack in the user's folder that was checked and can be used |
| `PackRemoved` | `pack:removed` | Every one | `Id` of a pack whose file is gone |
| `PackError` | `pack:error` | Every one | `File` and `Reason`: a file in the user's folder that is not a pack HC3 can use |
| `ModuleFault` | `module:fault` | Every one | `Module` and `Reason`: a module, a script or a listener that was switched off |
| `ScriptMessage` | `script:message` | Every one | `Script`, `Kind` and `Json`: what a script said to HC3 |

Your own message is made the same way. Give it a name that begins with your plugin's ID:

```csharp
public readonly record struct BeatDetected(double Strength) : IBusMessage
{
    public static string Name => "com.example.myplugin:beat";
    public static Delivery Delivery => Delivery.LatestWins;
    public static int Capacity => 1;
}
```

### MediaItem: a song or video

Every part except `Title` is optional.

| | |
|---|---|
| `Title`, `Artists`, `Artist` | Its name, its artists as a list, and all of them as one text |
| `Album`, `AlbumArtist`, `Genre`, `Year`, `TrackNumber`, `TrackCount`, `DiscNumber`, `Isrc` | Its details |
| `Duration` | Its length in seconds |
| `ArtworkUrl` | Its cover |
| `FilePath` | The file, when it's on this PC |
| `SourceId` | Where it comes from: `library`, `file`, or the `Id` of a search source |
| `PageUrl`, `Link` | Its page on the web, and the link to the song itself |
| `PreviewUrl` | A short official sample |
| `IsVideo`, `IsPlayablePage` | It's a video; its page can be played |
| `Detail` | One more line for its card |

---

## 7. What you can add: host.Contributions

*`IContributions`.* Call these in `InitializeAsync`, or any time later. What you add shows at once. Each call returns an `IDisposable`: dispose it to take that one thing away again. When your plugin stops, HC3 takes away the rest by itself.

| Method | What it adds |
|---|---|
| `AddTab(TabContribution)` | A page under **Media** |
| `AddSettingsPage(SettingsPageContribution)` | Your settings, shown when the user opens your plugin in **Settings › Plugins** |
| `AddView(slot, ViewContribution)` | A button or section in one of HC3's own pages |
| `AddShortcut(ShortcutContribution)` | An action with a key, in **Settings › Shortcuts** |
| `AddHelpTopic(HelpTopicContribution)` | A page in **How to Use** |
| `AddDropHandler(IDropHandler)` | Takes what the user drops on your page |
| `AddSearchSource(ISearchSource)` | A site to search in the **Browser** |
| `AddLinkSource(ILinkSource)` | Reads links HC3 doesn't know |
| `AddPlaybackSource(IPlaybackSource)` | Makes something found on the web playable |
| `AddApiExtension(IApiExtension)` | Addresses in HC3's web API |
| `AddCommandLineExtension(ICommandLineExtension)` | Options for `HC3.exe`, and `hc3://` links |
| `AddScriptRuntime(IScriptRuntime)` | Runs the scripts of custom connectors |
| `AddUpdateSource(IUpdateSource)` | Lists what your plugin keeps up to date, in **Settings › Updates** |
| `AddTheme(themeJson)` | A theme: a whole look as data, in **Settings › Visuals › Theme** |
| `AddParticles(ParticleContribution)` | A kind of particle a theme's presets can name |

### Pages, settings, help and shortcuts

| Type | Required | Optional |
|---|---|---|
| `TabContribution` | `Id`, `Title`, `Create` | `Description` (its tooltip), `Icon`, `NeedsInternet` (greyed out when offline), `HidesSearchCard` (your page has a search field of its own), `Badge` (the number beside the title) |
| `SettingsPageContribution` | `Id`, `Title`, `Create` | `Description`, `Icon` |
| `HelpTopicContribution` | `Id`, `Title`, `Summary` | `Icon`, `Steps`, `Tips`, `TabId` (F1 on that page opens it) |
| `ShortcutContribution` | `Id`, `Name`, `Run` | `DefaultInApp` (the key inside HC3), `DefaultGlobal` (the key from any program). The user can change both. |

- `Create` makes the page as a WPF element. HC3 calls it on the window's thread, once, the first time the page is opened.
- `Id` is a short name in lower case that's different from your others.
- `Icon` is a WPF `Geometry` drawn on a 24 × 24 square.
- **A badge:** keep one `PluginBadge` and set its `Count`. 0 hides it. Set it on the window's thread.

### Buttons and sections in HC3's own pages

```csharp
host.Contributions.AddView(PluginSlots.LibraryCardAction, new ViewContribution(item =>
{
    if (item is not MediaItem { FilePath: { } file }) return null; // nothing for this one
    var button = new Button { Content = "Copy its path" };
    button.SetResourceReference(FrameworkElement.StyleProperty, "GhostButton");
    button.Click += (_, _) => Clipboard.SetText(file);
    return button;
}));
```

| `PluginSlots` | Where | `item` is |
|---|---|---|
| `LibraryCardAction` | Each song in the Library | the song |
| `PlayerAction` | Beside the Media Player's buttons, and full-screen video's | what's playing |
| `BrowserCardAction` | Each result in the Browser | the result |
| `BrowserDetailAction` | Under the details of the result that's open | the result |
| `BrowserSelectionAction` | The bar for ticked results | a list of `MediaItem` |
| `BrowserToolbar` | The Browser's toolbar | `null` |
| `RequestAction` | Each viewer request | the requested song |
| `StatusSection` | A section of the Status tab | `null` |
| `OverlaySection` | A section of the overlay window | `null` |

`ViewContribution` also takes an `Order`: lower numbers come first. The function runs again for every item, so keep it light, and return `null` to show nothing.

### Files and links dropped on your page

```csharp
sealed class MyDrops : IDropHandler
{
    public int Order => 100; // lower numbers are asked first
    public bool Handle(DroppedContent content)
    {
        if (content.Files.Count == 0) return false; // not for me
        // … start working with content.Files, content.Links or content.Songs
        return true;
    }
}
```

### Music from other places

| Interface | You write |
|---|---|
| `ISearchSource` | `Id`, `Name`, `Color` (`#RRGGBB`), `Description`, `Order` (lower comes first; HC3's own start at 100), and `SearchAsync(query, offset, count, ct)`, which returns results `offset + 1` to `offset + count` |
| `ILinkSource` | `SiteNames`, `CanRead(link)`, which must answer at once, and `ReadAsync(link, ct)`, which returns the songs in order |
| `IPlaybackSource` | `CanPlay(item)`, which must answer at once, and `OpenAsync(item, video, preferFile, ct)`, which returns a `PlayableMedia`: its `Location` (an `https://` address or a file path), `AudioOnly`, and, if you like, a `SourceLabel` for the player and a `Fallback` that's asked once for another location. `preferFile` means that streams keep failing on this PC. |

```csharp
sealed class ExampleRadio : ISearchSource
{
    private static readonly HttpClient Web = new() { Timeout = TimeSpan.FromSeconds(15) };

    public string Id => "example-radio"; // it's saved in the user's settings: never change it
    public string Name => "Example Radio";
    public string Color => "#3FA7FF";
    public string Description => "Songs from example.com";
    public int Order => 200;

    public async Task<IReadOnlyList<MediaItem>> SearchAsync(string query, int offset, int count, CancellationToken ct)
    {
        var address = $"https://example.com/search?q={Uri.EscapeDataString(query)}&skip={offset}&take={count}";
        var found = await Web.GetFromJsonAsync<Song[]>(address, ct) ?? Array.Empty<Song>(); // using System.Net.Http.Json;
        return found.Select(s => new MediaItem { Title = s.Title, Artists = new[] { s.Artist }, SourceId = Id, PageUrl = s.Page, Link = s.Page }).ToList();
    }

    private sealed record Song(string Title, string Artist, string Page);
}
```

Only add sources you're allowed to use, and follow each site's terms.

### The web API, the command line and scripts

| Interface | You write |
|---|---|
| `IApiExtension` | `Routes`: a list of `ApiRoute(Method, Path, Summary, Parameters, Handle)`. The path `example/status` is reached at `/api/example/status`. HC3 checks the access key before it calls you. `Handle` gets an `ApiCall` (`Parameter("name")`, `Cancelled`) and returns an `ApiReply(Status, Body)`, sent as JSON. Describe each parameter with an `ApiParameter(Name, Description, Required, Example)`. |
| `ICommandLineExtension` | `Options` (shown by `HC3.exe --help`), `LinkActions`, and `HandleAsync(arguments, ct)`, which returns a `CommandLineReply(ExitCode, Output)`, or `null` when the arguments aren't for you |
| `IScriptRuntime` | `Name`, `FileTypes`, and `RunAsync(scriptPath, input, ct)`, which returns a `ScriptResult(ExitCode, Output, Error)`. The script must not be able to reach the PC or the network. |

```csharp
sealed class MyRoutes(IPluginHost host) : IApiExtension
{
    // GET /api/my-plugin/song
    public IReadOnlyList<ApiRoute> Routes => new[]
    {
        new ApiRoute("GET", "my-plugin/song", "The song that's playing.", Array.Empty<ApiParameter>(),
            call => Task.FromResult(new ApiReply(200, new { title = host.Player.Current?.Title ?? "" })))
    };
}
```

> [!IMPORTANT]
> An `hc3://` link can come from **any web page**, and a call to the web API from another program. Check everything you're given, and never delete, pay for or send anything without asking the user.

### Themes and particles: a look as data

A theme is a JSON text (`theme.json`). It names a background, says whether HC3's panels are glass, and lists what the user may set. HC3 builds **Settings › Visuals** from it: a card for the background's controls, one for **Particles** and one for **Effects**. A theme never runs code. The same text works as a file in the user's `User-Packs\Themes` folder; `AddTheme` is for a plugin that brings its own.

```csharp
host.Contributions.AddParticles(new ParticleContribution("myplugin.dust",
    """{ "name": "myplugin.dust", "gravity": 0.0, "size": 0.3 }"""));
host.Contributions.AddTheme(DustyTheme); // the text of example 1 below, kept in your code as a string
```

**Example 1, declared particles (Static Dust).** A theme with HC3's chart background, glass panels, and two kinds of particles: dust of its own that lies still (HC3 itself offers Raindrops, Embers and Diamond Dust; Static Dust is this example, declared as data), and raindrops. Each has its Spawn count; a preset has no other kind of control.

```json
{
  "schema": 1, "id": "myplugin.dusty", "name": "Dusty",
  "background": { "scene": "chart", "controls": [] },
  "surface": "glass",
  "modules": {
    "particles": { "default": "dust", "presets": [
      { "id": "dust", "name": "Static Dust", "simulation": "myplugin.dust", "mask": "height",
        "physics": { "gravity": 0.0, "size": 0.3 },
        "controls": [
          { "id": "amount", "label": "Spawn count", "type": "percent", "default": 60, "drives": "sim.amount", "from": 0, "to": 1 } ] },
      { "id": "raindrops", "name": "Raindrops", "simulation": "drops", "mask": "height",
        "physics": { "gravity": 1.0 },
        "controls": [
          { "id": "amount", "label": "Spawn count", "type": "percent", "default": 100, "drives": "sim.amount", "from": 0, "to": 1 } ] } ] },
    "effects": { "default": "crystal", "profiles": [
      { "id": "crystal", "name": "Crystal Glass", "shader": "glass-pane", "reads": ["height"],
        "controls": [
          { "id": "blur", "label": "Glass Blur %", "type": "range", "min": 0, "max": 12, "step": 1, "unit": "%", "default": 8, "drives": "shader.blur" } ] } ] }
  }
}
```

**Example 2, a shader module (Heat Haze).** A profile may name a shader that isn't HC3's own, and controls for the inputs that shader declares:

```json
"effects": { "default": "heat-haze", "profiles": [
  { "id": "heat-haze", "name": "Heat Haze", "shader": "heat-haze", "reads": [],
    "controls": [
      { "id": "shimmer", "label": "Shimmer", "type": "percent", "default": 40, "drives": "shader.shimmer", "from": 0, "to": 1 } ] } ] }
```

This version of HC3 has one shader, `glass-pane`, and takes no shader from a plugin or a pack yet. A theme that names another one loads without an error, is listed as *Needs "heat-haze"*, and can't be chosen. The same goes for a scene or a simulation that isn't there. Nothing breaks, and the theme becomes available by itself once what it needs is.

**What HC3 has.** Scenes: `smoke` (input `scene.color`), `eqdeck`, `rip`, `chart`. Simulations: `drops`, `fireflies` (what HC3 calls Embers), `diamond-dust`, and what `AddParticles` adds. Shaders: `glass-pane` (inputs `shader.thickness` 5 to 300, `shader.blur` 0 to 12, `shader.tint` a color, `shader.veil` 0 to 1; reads the `height` mask).

| Type | What it is |
|---|---|
| `ThemeManifest` | The whole theme: `Schema` (1), `Id` (lower case letters, digits, `.` and `-`), `Name`, `Background`, `Surface`, `Modules` |
| `BackgroundSpec` | `Scene`: the name of the background. `Controls`: what the user may set of it |
| `SurfaceKind` | `Glass`, or `None`: no glass, and so no Particles and no Effects |
| `ModuleSet` | `Particles` and `Effects`; either may be missing |
| `ParticlesSpec` | `Default`: the ID of the preset the theme comes with. `Presets`: the kinds it allows |
| `ParticlePreset` | `Id`, `Name`, `Simulation`, `Mask` (`height`), `Physics` (fixed numbers such as `gravity` and `size`; no control can change them), `Controls` |
| `EffectsSpec` | `Default`, and `Profiles`: the kinds of surface it allows |
| `EffectProfile` | `Id`, `Name`, `Shader`, `Reads` (the masks its shader uses), `Controls` |
| `ControlSpec` | One control: `Id`, `Label`, `Type`, `Drives`, `Default`, and for a slider `Min`, `Max`, `Step`, `Unit`. `From` and `To` are what the ends of a percent mean to the module. `Choices` are the entries of a drop-down. `Clamp(value)` gives the nearest value the control can have, `Map(value)` what the module is handed |
| `ControlType` | `Toggle` (a switch), `Percent` and `Range` (sliders), `Choice` (a drop-down), `Color` (`#RRGGBB`) |
| `ChoiceSpec` | One entry of a drop-down: `Id`, `Name`, and the `Value` the module gets when it is chosen |
| `ThemeChoices` | What the user chose in one theme, as HC3 saves it: `ParticlesOn`, `ParticlePreset`, `EffectsOn`, `EffectProfile`, and `Values` by control. `Value(key, control)` reads one, clamped, or the control's default |
| `ShaderInput` | An input a scene or shader declares: `Name`, `Min`, `Max`, `Default` |
| `ParticleContribution` | `Name`: what a preset's `simulation` names. `Definition`: JSON with its numbers (`gravity`, `size`, `flowVelocity`, `drift`). HC3's own simulator runs it |

**Rules HC3 enforces.** A control drives exactly one thing. In a preset that is `sim.amount`; in a profile or a background, an input its shader or scene declares. A control that names anything else (a physics value, an input nobody declares) is dropped with a warning in the log, and the rest of the theme still loads. A theme has at most 8 controls per section, 16 presets, 16 profiles and 32 entries per drop-down, and its text is at most 1 MB. A saved value that is out of range is clamped; one for a control that no longer exists is ignored.

**When the theme or a choice changes**, HC3 publishes `ThemeChanged` and `PlanChanged` on `host.Events`.

### Things your plugin keeps up to date

Does your plugin use data files or programs that get newer versions? `IUpdateSource` lists them in **Settings › Updates**, under *Plugins / Other*: `Items`, `Changed` (raise it when `Items` changed), `LooksByItself`, `CheckAsync(ct)`, `UpdateAsync(ids, ct)` and `SetAutomatic(id, on)`.

| `UpdateItem` | |
|---|---|
| `Id`, `Name`, `Description` | What it is |
| `Installed`, `Latest` | The version that's there and the newest one, or `null` |
| `State` | An `UpdateItemState`: `Unknown`, `Checking`, `UpToDate`, `Available`, `Updating`, `Failed` or `NotInstalled` |
| `IsAutomatic` | Its updates install by themselves, or `null` when that can't be chosen |
| `Website`, `SourceCode` | Its pages (`https://`) |
| `Progress` | What's happening to it now, in a few words |

Only download after the user agreed, only over `https://`, and check what arrived before you use it.

---

## 8. Looking like HC3

Use HC3's own styles and colors by name, and your page follows its look:

```xml
<Border Style="{DynamicResource Panel}" Padding="20">
    <StackPanel>
        <TextBlock Style="{DynamicResource CardTitle}" Text="My page" />
        <TextBlock Style="{DynamicResource HelpText}" Text="What it's for." Margin="0,4,0,12" />
        <Button Style="{DynamicResource PrimaryButton}" Content="Start" HorizontalAlignment="Left" />
    </StackPanel>
</Border>
```

In code: `button.SetResourceReference(FrameworkElement.StyleProperty, "PrimaryButton");`

| For | Names |
|---|---|
| Cards (`Border`) | `Panel` `SettingsCard` `StatTile` `CategoryCard` `CountBadge` |
| Buttons | `PrimaryButton` `GhostButton` `DangerButton` `IconButton` `LinkButton` |
| Text (`TextBlock`) | `CardTitle` `HelpText` `StatLabel` |
| Fields and switches | `InputBox` (`TextBox`), `ToggleSwitch` (`CheckBox`), `Segment` and `Pill` (`RadioButton`), `SlimProgress` (`ProgressBar`) |
| Colors | `TextBrush` `MutedBrush` `FaintBrush` `AccentBrush` `AccentBrightBrush` `LineBrush` `BgBrush` `RaisedBrush` `FieldBrush` `SuccessBrush` `WarnBrush` `DangerBrush` |
| Fonts | `UiFont` `DisplayFont` |
| An icon | A `ContentControl` with the style `Icon` and a 24 × 24 `Geometry` as its content |
| Converters (`StaticResource`) | `BoolToVis` `InverseBoolToVis` `AnyToVis` `ZeroToVis` `NullToVis` `Eq` `UrlToImage` |

- XAML works as usual: add a WPF *User Control* to your project and return it from `Create`.
- Prefer `DynamicResource` to `StaticResource` for styles and colors: a name that isn't there leaves the plain look instead of an error.
- Leave your page's own background empty, so HC3's live background shows through.
- HC3 can be scaled, and moves between screens. Let your page size itself; don't fix its height.

---

## 9. Package it: .dll or .zip

`dotnet build -c Release` makes both. Which one do you share?

| Your plugin | Share |
|---|---|
| Uses only .NET and HC3 | `bin\Release\MyPlugin.dll` on its own, or the `.zip`. Both work. |
| Uses NuGet packages or other DLLs, or brings files of its own | `bin\MyPlugin.zip`. **The DLL on its own would be missing its libraries.** |

**The `.zip` is simply your output folder.** HC3 takes everything in it and makes the list of files by itself, so there's nothing to write by hand. A folder inside the `.zip` is fine too. HC3 leaves out debug symbols (`.pdb`) and its own DLL.

- **Add a file** (a picture, a word list): put it in the project and set *Copy to Output Directory* to *Copy if newer*. At run time it's in `host.PluginDirectory`.

  ```xml
  <ItemGroup>
    <None Include="words.txt" CopyToOutputDirectory="PreserveNewest" />
  </ItemGroup>
  ```

- **Limits:** 200 files, and 512 MB unpacked.
- **Libraries HC3 has already** (TagLibSharp 2.3.0, NAudio.Wasapi 2.2.1, Microsoft.Web.WebView2 1.0.4402.50): your plugin gets HC3's copy, whatever you ship. Build against those versions.
- **A library another plugin uses too:** the first copy that was loaded is shared. Prefer common, stable versions.
- **Native DLLs** aren't found by themselves. Load them with their full path: `NativeLibrary.Load(Path.Combine(host.PluginDirectory, "example.dll"))`.
- **Don't** put your source code (`.csproj`) in the `.zip`, or two plugins in one `.zip`.

---

## 10. Test, change, reload

HC3 never locks your files, and you never need to restart it to try a new build.

1. Change the code and run `dotnet build -c Release`.
2. Copy the new `.zip` (or `.dll`) into the Plugins folder, over the old one if it asks.
3. HC3 stops the running copy, puts the new one in its place, and asks **Enable?** again because the files changed.

To save a step, build and copy in one line (PowerShell):

```powershell
dotnet build -c Release; Copy-Item bin\MyPlugin.zip "$env:APPDATA\HC3\Plugins\"
```

- **Read the log while you test:** `Get-Content "$env:LOCALAPPDATA\HC3\Logs\Active.log" -Wait -Tail 20`. Your lines are marked `[your.id]`.
- **Use the debugger:** build with `dotnet build` (Debug), put `bin\Debug\MyPlugin.dll` in the Plugins folder, and attach your editor to `HC3.exe`. Visual Studio may need the `.pdb` pointed out to it, because HC3 loads your DLL from memory.
- **Start clean:** remove the plugin in **Settings › Plugins** and tick *Delete its data too*.
- **Still seeing an old page?** HC3 keeps every copy it loaded in memory until it closes. Restart HC3 once, mostly after changing `.xaml` files.

**Try these before you share it:** switch it off and on again, remove it, close HC3 while it's working, start HC3 without internet, and start it with an empty library.

---

## 11. Versions

| | Means | You change it |
|---|---|---|
| `version` | Your plugin's own version | Every time you share a new one. Keep it the same as `<Version>` in the `.csproj`. |
| `contractVersion` | The plugin interface you built against | Only when you take a new `HC3.Plugin.Abstractions.dll` from a newer kit |
| `minimumHostVersion` | The oldest HC3 it runs on | When you use something that's only in a newer HC3 |

**When does a plugin still work?** When the first number of `contractVersion` is the same as HC3's, and the second isn't higher. A plugin made for 1.0 runs on 1.3. One made for 1.3 doesn't run on 1.2. The second number goes up when something is added; the first only when something that exists changes.

| Contract | Added |
|---|---|
| 1.0 | The first one (Version 4.0.0 of HC3) |
| 1.1 | `AddUpdateSource` |
| 1.2 | `AskWhenReadyAsync`, `PluginQuestion.Parts`, and `SourceCode` and `Progress` of `UpdateItem` |
| 1.3 | `host.Events` (HC3's event bus) and its messages; `AddTheme`, `AddParticles` and the theme types |

**A new HC3 came out?** Choose **Create a plugin** again. It brings the kit's DLL and guides up to date and leaves your files alone. Then build your plugin again and test it.

---

## 12. Troubleshooting

**Settings › Plugins** says why a plugin isn't running, and the log has the details.

### HC3 doesn't take the file

| It says | Why, and what to do |
|---|---|
| *It isn't an HC3 plugin.* | There's no `plugin.json` inside the DLL. Check the `EmbeddedResource` line in the `.csproj`, with `LogicalName="plugin.json"`. |
| *There's no HC3 plugin in it.* | The `.zip` or folder has no plugin DLL at its top level or one folder further in |
| *It's a plugin's source code. Build it first, then add the DLL that makes.* | You added the project. Build it and add `bin\MyPlugin.zip`. |
| *Its plugin.json isn't valid (look at line [n]).* | A typing mistake there or just above it: a missing quote or comma, a comma too many, a comment, or the same field twice |
| *Its plugin.json has no [field].* | A required field is missing or empty |
| *Its plugin.json has no valid [field].* | A version must be numbers with dots, and `entryAssembly` a file name without a folder |
| *Its plugin.json has a value that is too long ([field]).*, *Its plugin.json is too large.* | Over 2,000 characters, or over 64 KB |
| *Its plugin.json is made for another version of HC3.* | `schema` must be the number `1` |
| *Its ID isn't valid.* | See the rules for `id` in [section 3](#3-pluginjson-field-by-field) |
| *Its folder must be named [id].* | You made the folder by hand. Name it exactly like the `id`, or add the `.zip` instead. |
| *Its entry file isn't a DLL.*, *Its entry file isn't in its list of files.* | `entryAssembly` isn't the name of the DLL you built |
| *Its plugin.json doesn't list its files. Add the plugin's DLL instead.* | A `plugin.json` without the built DLL beside it. Add the `.dll` or `.zip`. |
| *[file] is missing.*, *[file] isn't the file its plugin.json describes.* | The package has a `files` list that doesn't match any more. Leave `files` out and build again. |
| *[file] is a link to somewhere else.*, *Its plugin.json names a file outside its own folder.* | Only real files inside the plugin's own folder are allowed |
| *It has too many files.*, *It is too large.* | Over 200 files or 512 MB |
| *It needs a newer HC3.*, *It needs version [x] of HC3 or newer.* | Update HC3, or lower `minimumHostVersion` if your plugin really runs on an older one |
| *It was made for an older HC3 and needs an update.* | Build it again with the current kit |
| *The file is damaged.*, *The file can't be read. Another program may be using it.* | Copy it again, and close programs that have it open |

### It's in the list but doesn't run

| It says | Why, and what to do |
|---|---|
| *Not enabled yet* | HC3 hasn't had your answer. Turn on its switch. |
| *Its files changed since you enabled it* | Normal after a new build. Enable it again. If your plugin writes into its own folder, use `DataDirectory` instead. |
| *It has no [type].* | `entryType` doesn't match your code. It needs the namespace too, and capitals count. |
| *Its entry type isn't an HC3 plugin.* | The class doesn't implement `IHc3Plugin`, or you shipped your own copy of `HC3.Plugin.Abstractions.dll` under another name |
| *It doesn't work with this version of HC3. Check for an update to it.* | Something it needs isn't there. Usually a library is missing: share the `.zip`, not the DLL. Otherwise the entry class has no public constructor without parameters, or the plugin was built with another kit. The log names what's missing. |
| *It couldn't start: [message]* | Your `InitializeAsync` threw this error. The log has the whole stack. |
| *It was stopped while it was starting.* | `ct` was cancelled |
| *Off for now: HC3 didn't close properly while starting it* | HC3 went down while the plugin was starting. Look for an endless loop, a crash in a native DLL, or an error on a thread of your own. |
| *Running, but it reported a problem: [message]* | An event handler or a view threw. The plugin still runs. Fix the error in the log. |

### Other things

| What you see | Why, and what to do |
|---|---|
| HC3 freezes for a moment | Slow work on the window's thread. Use `await` and `Task.Run`. |
| *"The calling thread cannot access this object because a different thread owns it"* | You touched a page from another thread. Use the `Dispatcher` ([section 4](#4-the-entry-point-ihc3plugin)). |
| *"This plugin's tab couldn't be shown"*, *"This plugin's settings couldn't be shown"* | Your `Create` threw. The log says why. |
| Settings are gone after a restart | You used another `key`, or changed the `id` |
| My shortcut does nothing | Another action has that key. Change it in **Settings › Shortcuts**. |

---

## 13. Before you share it: a checklist

**So it never takes HC3 down**

- [ ] Slow work (files, network, large lists) uses `await` or `Task.Run`, never the window's thread.
- [ ] Every `async void` event handler, timer and thread of your own has a `try`/`catch` around **all** of its code. An error there has nowhere else to go.
- [ ] Every timer, connection and event handler is stopped in `DisposeAsync`.
- [ ] `ct` is passed to every slow call, and everything from the internet has a time limit.
- [ ] No `.Result`, `.Wait()` or `Thread.Sleep` on the window's thread.
- [ ] It runs without internet and with an empty library.

**So it's safe to use**

- [ ] Everything it saves is in `DataDirectory`, and working files are in `TempDirectory`.
- [ ] Names from websites, tags and users are never used as file names unchecked (`Path.GetFileName`, `Path.GetInvalidFileNameChars`).
- [ ] Web addresses are `https://`, and downloads are checked before they're opened.
- [ ] It asks before it deletes, sends or downloads anything.
- [ ] No passwords or keys in the code, the package or the log.

**So people can rely on it**

- [ ] `id` is final, and `version` is higher than the last one.
- [ ] `description` says in one sentence what it does.
- [ ] The notices of the libraries you use are in the package (`notices`).
- [ ] You tried the exact `.zip` you share, in a fresh HC3.

---

**Your plugin is yours.** You may use the kit and the code in this guide to make plugins for HC3, and share the plugins you make under your own terms. A plugin is its maker's own work and responsibility. It isn't part of HC3, and Hell0W isn't responsible for it. HC3 itself stays under its own license and terms (**Settings › About & legal**).
