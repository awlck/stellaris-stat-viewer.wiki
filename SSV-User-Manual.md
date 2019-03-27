So you've decided to give this thing a try. Great! Here's how you do it.

# Installing
On **Windows** (64-bit), you can get the latest release from the [Releases page](https://github.com/ArdiMaster/stellaris-stat-viewer/releases). Either download and run the installer, or download and extract the `.zip` file.

On **Windows** (64-bit) and **Ubuntu 18.04**, you also have the option to get "nightly" CI builds from [AppVeyor](https://ci.appveyor.com/project/ArdiMaster/stellaris-stat-viewer). Choose the appropriate build configuration, then switch to the "Artifacts" tab, download the `.zip` file and extract it somewhere.

On **macOS** and **other Linux distributions**, you are currently out of luck and will have to [[build from source|Building SSV from Source]]. Sorry about that. (In fact, I have a Mac, but something isn't working properly and I cannot currently create a proper self-contained `.app` bundle. Argh.)

# Getting a Save File
Stellaris's [save format](https://stellaris.paradoxwikis.com/Save-game_editing#Format) is pretty simple: it's just compressed text files. However, dealing with `.zip` files in C++ is hard, and I haven't yet figured out a way to extract them (at least not without introducing a bunch of external dependencies). So for the time being, you will have to do that yourself. But it's not too hard, I promise.

* Find the save file you want to analyze. They usually reside in `<Documents>/Paradox Interactive/Stellaris/save games/<empire name>_<id>/<date>.sav`. So, on Windows, that might be `C:\Users\You\Documents\Paradox Interactive\Stellaris\save games\myawesomeempire_12345678\2248.11.26.sav` for the save with *My Awesome Empire* from 2248.11.26.
* Copy that file to somewhere safe, like a new directory inside your Documents folder.
* Change the extension from `.sav` to `.zip`. To stick with our example, we'd rename the file to `2248.11.26.zip`.
* Extract the file with the program of your choice (7-Zip, WinZip, Windows's built-in unarchiver, macOS's archive utility, the `unzip` command line utility, ... so many possibilities!).
* Make sure you now have a file named `gamestate`. It might sit inside a new folder depending on your unzipping choices.

### A Note on Compatibility
While developing, I've used save files from Stellaris v2.2 "Le Guin". Other versions *might* work too, but don't count on it. Also, I haven't tested Stellaris Stat Viewer in all possible constellations (heck, I don't even own all the Stellaris DLCs), but since it currently only looks at a few basic bits of information and essentially ignore everything else, it *should* work. As always, if you have a save that doesn't, feel free to open an issue and attach that save file for me to investigate.

# Using Stellaris Stat Viewer
Here comes the interesting part...

* Launch Stellaris Stat Viewer. You followed these instructions in order and already downloaded that, right? *Right*?
* Click *File*, then choose *Open Save File*.
* Navigate to the location at which you extracted your save file in the previous section, and choose the `gamestate` file.
* Wait a few seconds while SSV takes a good hard look at your save file. I would say "go grab a coffee", but it doesn't take *that* long.
* If all went well, the program should now be displaying a bunch of numbers.

## The Three Tabs in the Main Window
Currently, Stellaris Stat Viewer can display data from three categories: *Overview*, *Fleets*, and *Economy*.

### The Overview Tab
... lists the *Military*, *Economy*, and *Technology* power ratings. These are the numbers the game uses as a basis for the "Equivalent", "Superior", etc. ratings on the Contacts screen. The Overview tab also lists the number of *Systems owned* by every empire.

### The Fleets Tab
... lists the *Total Fleet Power* of all empires, as well as the number of ships of each class that an empire currently possesses. The total fleet power is calculated by simply adding up the "Military Power" values that are displayed in-game for every fleet and station.

Note: I've tried to limit the information displayed to what (I hope) will be most useful for most players. As such, the three or so classes of ships that Fallen Empires use have all been amalgamated into the *# FE ships* column, and the "ships" of ancient mining drones, void clouds, and other space-borns (which all have their own classes again) are left out entirely.

### The Economy Tab
... lists the previous month's basic resource **income** for all empires. Specifically, it shows Energy, Minerals, Food, Influence, Unity, Alloys, and Consumer Goods.