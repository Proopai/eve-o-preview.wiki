## ATTENTION
A small subsection of Linux users are experiencing issues with not being able to switch windows or missing previews. We are aware of the issue and are working with others in the Discord to isolate these issues. Please come to the Discord and lets us know, we have had success in supporting users having issues. With many linux variants, sometimes a unique fix is required.

## Supported Runners
- `ge-proton` - Comes standard with Lutris
- `wine-10+ staging` - Must be downloaded and added to Lutris manually.

## Recommended Installer EVE Online & EVE-O Preview (Flatpak) - 
Thanks to @nmlynch94 this installer uses flatpak to package EVE Online and EVE-O Preview natively to your Linux OS and makes applications in your launcher. No need to use Steam or Lutris.

https://github.com/nmlynch94/com.eveonline.EveOnline
- `curl -fSsL https://raw.githubusercontent.com/nmlynch94/com.eveonline.EveOnline/refs/heads/main/install-eve-online-repo.sh | bash`

## Installing EVE Online (Lutris v0.5.18+)
- In Lutris hit the `+` sign to create a new game and select `Search the Lutris site for installers`
- Search `eve online` and select it
- Click the `install` button for `Dec 2023 Launcher`
- Define your install location and click `continue`
- Click install again to begin the install process
- When the EVE Launcher window appears, close it to complete the Lutris install.
- Go the the settings of your new created EVE game and in the `Runner options` tab select `ge-proton` as the `Wine version` and `save`
- Now you can start the EVE Laucher and begin the client download process and adding your accounts.

## Installing EVE-O-Preview
### Linux Dependencies
- `wmctrl`

EVE-O-Preview is a single file application. There is no install/update procedures. Simply download and place the EXE in your prefix and execute it on behalf of your prefix. Updating is just overwriting the old file with the new file.
- Download latest Linux release zip. https://github.com/Proopai/eve-o-preview/releases
- Unzip .EXE file and place inside your EVE Online Wine/Proton prefix.

## v8.0.2.0 Update Information
When updating EVE-O-Preview to .NET v8 we found that Wine v8 could no longer run EVE-O. With the release of v8.0.2.0 we have added support for Proton (Steam). Because of this we no longer need to manage wine versions inside Lutris and can run everything on the `ge-proton` runner inside Lutris. Below are the steps to switch over to Proton in Lutris.

## Updating EVE ONLINE in Lutris to Proton
**WARNING:** Changing the runner of your install inside Lutris will cause the EVE Launcher to forget your added accounts and Launch groups and will need to be re-added. Your saved profiles **WILL** persist and will be selectable in the Launcher.
- Right-Click your EVE Online game in your Lutris UI and select `configure`
- Go to the `Runner options` tab and in the `Wine version` drop down select `ge-proton`
- Hit `Save`

## Updating EVE-O-PREVIEW in your prefix
In v8.0.2.0 we made sure file names are uniformed. Because of this your `.json` config file name will be renamed to `EVE-O-Preview.json`. If you do not update the name of your existing config file, EVE-O will ignore it and generate a new one.
- Copy the new `.EXE` file to your prefix location.
- Rename the `.json` config file to `EVE-O-Preview.json`

## Install EVE-O-PREVIEW as a Lutris game
Doing this will allow you to easily make a task manager icon to click without having to open Lutris.

### SCRIPTED INSTALL
- Download script https://github.com/Proopai/eve-o-preview/blob/master/assets/Lutris-EVE-O-Preview.yaml
- In Lutris hit the `+` sign to create a new game and select `Install from a local install script`
- Select the downloaded script and click install
- Click install again
- Select the prefix folder you would like to use this instance of EVE-O-Preview for and hit continue.
- Click install again to finish the install and close the installer window when finished.
- Right click the new EVE-O-Preview game in your inventory and select configure
- In the `Runner options` tab select `ge-proton` as the `Wine version`

### MANUAL INSTALL
- Download ther latest Linux EXE https://github.com/Proopai/eve-o-preview/releases
- Unzip your EXE file and place it inside the prefix you want to use it with 
- In Lutris hit the `+` sign to create a new game and select `Add locally installed game`
- In the `Game info` tab select `Wine` as the runner.
- In the `Game options` tab browse your `EVE-O-Preview.exe` file inside the prefix you want to use it with.
- In the `Runner options` tab select `ge-proton` as the `Wine version`


