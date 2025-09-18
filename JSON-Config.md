## Hotkey Cycle Groups
EVE-O comes with 5 different cycle groups. This means you can group different toons into cycle groups with different hotkeys assigned. In the json config you will see 5 different sections like exampled below where the `GroupX` number changes from 1-5.

Hotkeys must match .NET formatting and is case sensitive. If the hotkey isn't formatted properly, the app will crash at start. View [this link](https://docs.microsoft.com/en-us/dotnet/api/system.windows.forms.keys) to see the key you can choose from. F13-F24 can be used but they must be bound to gamer keys on your keyboard or mouse.
```json
  "CycleGroup1ForwardHotkeys": [
    "Oemtilde",
    "Control+Oemtilde"
  ],
  "CycleGroup1BackwardHotkeys": [
    "Alt+Oemtilde",
  ],
  "CycleGroup1ClientsOrder": {
    "EVE - Example Logi Toon 1": 1,
    "EVE - Example Scout Toon 2": 2,
    "EVE - Example Tackle Toon 3": 3
  },
```
Its important to note, for the best experience try to use the Control modifier. In the default example `~` is used to cycle to the next client, but if pressed mid locking a target (Control + Clicking) then the client will not cycle. By registering Control+`~` as an additional hotkey, the client will cycle.

You can also have multiple toons in the same cycle position. For example, if you want all the toons on a specific account to be in the same cycle position, just list all toons on that account and list them all as `: 1,` for the first cycle position.

## Universal Hotkey Cycle
Since v8.0.2.1 EVE-O has the ability to hotkey cycle without specifying the toons in the client order. If you use the config from above, we just need to remove the client order config.
```json
  "CycleGroup1ForwardHotkeys": [
    "Oemtilde",
    "Control+Oemtilde"
  ],
  "CycleGroup1BackwardHotkeys": [
    "Alt+Oemtilde",
  ],
  "CycleGroup1ClientsOrder": {},
```

## Preview Label Font Size and Color
```json
"OverlayLabelColor": "Yellow",
"OverlayLabelSize": 10,
```

## Application Icon Customization
You can change the style of your EVE-O application icon.

`Available Options:` `IconOriginal, IconDefault, IconAmber, IconBlue, IconCherry, IconDal, IconDark, IconMint, IconPurple, IconUrns`
```json
"IconName": "IconDal",
```
## Enable Preview Highlight, Color and Thickness
Allows you to make the highlight border around the active preview window thicker.
```json
"EnableActiveClientHighlight": true,
"ActiveClientHighlightColor": "White",
"ActiveClientHighlightThickness": 1,
```

## Login Thumbnail Location
This setting allows you to position the login screen preview. Due to clients having the same window name before login, all login clients previews will be stacked. Set a dedicated cycle group for "EVE" so you can cycle between them.
```json
"LoginThumbnailLocation": "5, 5",
```

## Per Client Layout
Placeholder
```json
"PerClientLayout": {

},
```

## Preview Position
In this section you can hard code the location of you previews on your monitors.

`"0, 0" = Very top left pixel of your left most monitor`
```json
"FlatLayout": {
    "EVE - Toon1": "100, 30",
    "EVE - Toon2": "400, 30",
    "EVE - Toon3": "700, 30"
},
```
## Client Layout
In this section you can hardcode the window position, window size and maximization.
```json
"ClientLayout": {
    "EVE - Toon1": {
      "X": -4,
      "Y": 5,
      "Width": 1928,
      "Height": 1199,
      "IsMaximized": true
    },
    "EVE - Toon2": {
      "X": -4,
      "Y": 5,
      "Width": 1928,
      "Height": 1199,
      "IsMaximized": false
    },
    "EVE - Toon3": {
      "X": -4,
      "Y": 5,
      "Width": 1928,
      "Height": 1199,
      "IsMaximized": true
    }
},
```
## Client Hotkeys
In this section you can hardcode specfic keys to specific EVE Characters
```json
"ClientHotkey": {
    "EVE - Toon1": "F1",
    "EVE - Toon2": "F2",
    "EVE - Toon3": "F3"
},
```
## Disable Thumbnail
In this section you can hard disable previews based on EVE character names.
```json
"DisableThumbnail": {
    "EVE - Toon1": false,
    "EVE - Toon2": true,
    "EVE - Toon3": false
},
```
## Executables To Preview (Beta Feature)
This config set will allow you to preview any window defined by its process in your task manager. This function only works in linux if the other applications are running in the same prefix as EVE-O Preview.
```json
"ExecutablesToPreview": [
    "exefile",
    "processname2",
    "processname3"
]
```

## Prevent Preview Per Client
This config set will allow you to disable the animated preview of you client. It will set a static, customizable background color. Default value is false.
```json
  "PerClientPreventPreviews": {
    "EVE - Toon1": true,
    "EVE - Toon2": true
  },
```

## Prevent Preview Default Color
This config set will assign the default background color of the preview box when the animated preview is disabled. This setting is also configurable in the UI
```json
  "PreventPreviewColor": "Black",
```

## Prevent Preview Per Client Color
```json
  "PerClientPreventPreviewColor": {
    "EVE - Toon1": "Green",
    "EVE - Toon2": "172, 173, 168"
  },
```
