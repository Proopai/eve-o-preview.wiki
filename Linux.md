### ATTENTION LINUX USERS
A small subsection of non-deb linux users are experiencing issues with not being able to switch windows after switching to proton. This seems to be an issue with `wmctrl` path being different than on Debian derivatives. We are aware of the issue and are working on a patch to correct it. These people have also seen positive results switching to steam and using steam tinker to launch EVE-O. If nothing works for you, please rollback to v8.0.0.0 while we work through the issue.

# Installing EVE Online (Lutris v0.5.18+)
- In Lutris hit the `+` sign to create a new game and select `Search the Lutris site for installers`
- Search `eve online` and select it
- Click the `install` button for `Dec 2023 Launcher`
- Define your install location and click `continue`
- Click install again to begin the install process
- When the EVE Launcher window appears, close it to complete the Lutris install.
- Go the the settings of your new created EVE game and in the `Runner options` tab select `ge-proton` as the `Wine version` and `save`
- Now you can start the EVE Laucher and begin the client download process and adding your accounts.


# Installing EVE-O-Preview
### Linux Dependencies
- `wmctrl`

EVE-O-Preview is a single file application. There is no install/update procedures. Simply download and place the EXE in your prefix and execute it. Updating is just overwriting the old file with the new file.
- Download latest Linux release zip. https://github.com/Proopai/eve-o-preview/releases
- Unzip .EXE file and place inside your EVE Online Wine/Proton prefix.

# v8.0.2.0 Update Information
When updating EVE-O-Preview to .NET v8 we found that Wine v8 could no longer run EVE-O. We updated the runner in Lutris to Wine 10 Staging and it began functioning again. After this update we found that EVE Online does not function in Lutris above Wine v8. We reached out to the Lutris developers about this issue, and was told "Just use `ge-proton` as the runner."

With the release of v8.0.2.0 we have added support for Proton (Steam). Because of this we no longer need to manage wine versions inside Lutris and can run everything on the `ge-proton` runner inside Lutris. Below are the steps to switch over to Proton in Lutris.

## Updating EVE ONLINE in Lutris to Proton
**WARNING:** Changing the runner of your install inside Lutris will cause the EVE Launcher to forget your added accounts and Launch groups and will need to be re-added. Your saved profiles **WILL** persist and will be selectable in the Launcher.
- Right-Click your EVE Online game in your Lutris UI and select `configure`
- Go to the `Runner options` tab and in the `Wine version` drop down select `ge-proton`
- Hit `Save`

## Updating EVE-O-PREVIEW in your prefix
In v8.0.2.0 we made sure file names are uniformed. Because of this your `.json` config file name will be renamed to `EVE-O-Preview.json`. If you do not update the name of your existing config file, EVE-O will ignore it and generate a new one.
- Copy the new `.EXE` file to your prefix location.
- Rename the `.json` config file to `EVE-O-Preview.json`

# Install EVE-O-PREVIEW as a Lutris game
Doing this will allow you to easily make a task manager icon to click without having to open Lutris.

#### SCRIPTED INSTALL
- Download script https://github.com/Proopai/eve-o-preview/blob/master/assets/Lutris-EVE-O-Preview.yaml
- In Lutris hit the `+` sign to create a new game and select `Install from a local install script`
- Select the downloaded script and click install
- Click install again
- Select the prefix folder you would like to use this instance of EVE-O-Preview for and hit continue.
- Click install again to finish the install and close the installer window when finished.
- Right click the new EVE-O-Preview game in your inventory and select configure
- In the `Runner options` tab select `ge-proton` as the `Wine version`

#### MANUAL INSTALL
- Download ther latest Linux EXE https://github.com/Proopai/eve-o-preview/releases
- Unzip your EXE file and place it inside the prefix you want to use it with 
- In Lutris hit the `+` sign to create a new game and select `Add locally installed game`
- In the `Game info` tab select `Wine` as the runner.
- In the `Game options` tab browse your `EVE-O-Preview.exe` file inside the prefix you want to use it with.
- In the `Runner options` tab select `ge-proton` as the `Wine version`


