# Installation Guide

## Necessary mods to run Legends

* [Legends](https://github.com/Battle-Brothers-Legends/Legends-public/releases) - you need both files to run the mod - `mod_legends-19.1.0.zip` and `mod_legends-assets-19.1.0.zip`
* [MSU](https://www.nexusmods.com/battlebrothers/mods/479)
* [Modern Hooks](https://www.nexusmods.com/battlebrothers/mods/685)

* [Mod Hooks](https://www.nexusmods.com/battlebrothers/mods/42) is integrated into Legends and you don't need it (**[Modern Hooks](https://www.nexusmods.com/battlebrothers/mods/685)** is still required).

## How to install

* Legends version 19.1 and beyond **ONLY** works with Vanilla 1.5.1 and above. We are not supporting old versions and make sure you're not on a beta channel before going forward.

![image](https://github.com/user-attachments/assets/f7a8208b-c3a2-4991-9d89-f872fe21bda8)

* Ensure the main Battle Brothers folder looks like below. Do **not** use it as a folder to place your unneeded mods. Mods placed here may still load with your regular mod list. This is how it's supposed to look like:

![image](https://github.com/user-attachments/assets/59ba1d7d-eded-44d2-80c0-2c30dbb91ea4)
* Do not use Vortex. Vortex is simply not a good tool to manage your Battle Brothers mods and can create issues down the line.
* Never unzip your mods. No mods for Battle Brothers are supposed to be unzipped.
* Place the required mods in your `Battle Brothers/data` folder as shown in the screenshot below:

![image](https://github.com/user-attachments/assets/37787382-d112-4c63-b82b-ef2f7d42b366)
* That's all. If you have followed the steps you're ready to play, but we would strongly suggest you check the additional information below.

## Updating Legends
* We strongly suggest you always update to latest legends versions unless you're playing submods which don't allow it, the next version is marked as not save compatible or you're wrapping up a run. Subsequent versions contain bug fixes which might save your run from the dreaded save corruption.
* Builds marked as `Save Compatible` at the top of the release description mean that you can update to them without needing to start a new run. We test these extensively so they don't lead to a corrupted save, but accidents may happen and we apologize in advance.
* As a general rule our versioning looks like X.Y.Z. X is a very big version and will always be save incompatible, Y is a major version and will usually be save incompatible and Z is a minor version which will be save compatible if not upgrading from a previous major version.
> In example: Legends 19.1.0 is a major version update from 19.0.27 and you will need to start a new run, but updating from 19.1.1 to 19.1.7 is perfectly fine since it's a minor version update and in fact encouraged.
* As of 19.1.0 Legends has what we call a split build. Assets and Code are in separate zip files which allows us to very rarely update the art where the bulk of the mod is. As a result you only need to download and replace the file that looks like `mod_legends-19.1.0.zip` unless the asset file is included in the release. 

## Basic Troubleshooting
* This list isn't a pick and choose (unless something doesn't apply to you). Go through it so you have a good experience.
* Make sure the game is whitelisted in your antivirus as suggested by Overhype.
* Remove Steam Save Autocloud as shown below:

![image](https://github.com/user-attachments/assets/dc4215da-6727-4bfc-ab6e-f4f62d707d25)
* Disable Microsoft One Drive, or at least make sure it's not active for Battle Brothers. This might prevent you from easily accessing your save games or your log which is necessary for us to debug. It might also lead to save game corruptions.
* Delete any old savegames that you're not currently using. There seems to be an issue with persistence between your Battle Brothers campaigns which leads to a variety of issues. You can also of course move them to a separate folder as backup.
* Find a memory extender. Battle Brothers is currently limited to use just 2GB of RAM which is barely enough for vanilla, but not enough for large mods like Legends. For GOG you can directly apply [The 4GB Patch](https://discord.gg/a9MmzEDhE8). For both Steam and GOG you can use [MSU Launcher](https://www.nexusmods.com/battlebrothers/mods/729).
* If you have a **Radeon Video Card** make sure to set up your settings like below:

![image](https://github.com/user-attachments/assets/b14a9732-3dff-4942-8b4b-42d1b8bb57ee)

## Compatibility

* Legends is a huge mod that changes just about every aspect of vanilla and you should build your mod list around it, rather than the other way around. We of course try to ensure it's highly compatible, but sometimes it doesn't work like that.
* I would suggest completely avoiding mods that have not been updated since or are older than **03.2022**. Mods which do **not** require Mod Hooks or Modern Hooks are almost always not compatible.
* [Legends Compat Check Mod](https://github.com/Battle-Brothers-Legends/Legends-compat-check/)
* [Legends Compatibility Document](https://docs.google.com/spreadsheets/d/1TVudYJBl65IvFnF8j8yMuU2Ij5OY9ig7kl8tYO3Waqo/edit?gid=0#gid=0)
* [Recommended Mods](https://github.com/Battle-Brothers-Legends/Legends-public/wiki/Recommended-Mods)