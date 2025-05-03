## Preview Label Font Size and Color
```
"OverlayLabelColor": "Yellow",
"OverlayLabelSize": 10,
```

## Application Icon Customization
You can change the style of your EVE-O application icon.

`Available Options:` `IconOriginal, IconDefault, IconAmber, IconBlue, IconCherry, IconDal, IconDark, IconMint, IconPurple, IconUrns`

`"IconName": "IconDal",`

## Enable Preview Highlight, Color and Thickness
Allows you to make the highlight border around the active preview window thicker.
```
"EnableActiveClientHighlight": true,
"ActiveClientHighlightColor": "White",
"ActiveClientHighlightThickness": 1,
```

## Login Thumbnail Location
This setting allows you to position the login screen preview. Due to clients having the same window name before login, all login clients previews will be stacked. Set a dedicated cycle group for "EVE" so you can cycle between them.

`"LoginThumbnailLocation": "5, 5",`


## Per Client Layout
Placeholder
```
"PerClientLayout": {

},
```

## Preview Position
In this section you can hard code the location of you previews on your monitors.

`"0, 0" = Very top left pixel of your left most monitor`
```
"FlatLayout": {
    "EVE - Toon1": "100, 30",
    "EVE - Toon2": "400, 30",
    "EVE - Toon3": "700, 30"
},
```
## Client Layout
In this section you can hardcode the window position, window size and maximization.
```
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
```
"ClientHotkey": {
    "EVE - Toon1": "F1",
    "EVE - Toon2": "F2",
    "EVE - Toon3": "F3"
},
```
## Disable Thumbnail
In this section you can hard disable previews based on EVE character names.
```
"DisableThumbnail": {
    "EVE - Toon1": false,
    "EVE - Toon2": true,
    "EVE - Toon3": false
},
```
## Executables To Preview (Beta Feature)
This config set will allow you to preview any window defined by its process in your task manager. This function only works in linux if the other applications are running in the same prefix as EVE-O Preview.
```
"ExecutablesToPreview": [
    "exefile",
    "processname2",
    "processname3"
]
```