The following snippet does this shows the default options
```json
"AppSettings": {
  "DisableAcrylic": false,
  "BackgroundRGB": [51, 51, 51],
  "LaunchUnderMouse": false,
  "UseWhiteBorder": true,
  "BackgroundType": "mica"
},
```

## Note
- `DisableAcrylic` is deprecated option and will be removed soon. Use newer `BackgroundType`
- `BackgroundRGB` is temporaryily wont work and only limited to default color as of v0.7.0

## Other Options
- `LaunchUnderMouse` defaulted to false, can be used to launch the hurl window under the mouse when enabled
- `UseWhiteBorder` set true or false to enable or disable the white border around the window. (Would recommend disabling it in 22H2 since it looks good)
- `BackgroundType` supports `mica`, `acrylic`, `none`
  - win11 22H2 or above supports all options
  - win11 build 22000 only mica
  - win10 is defaulted to `none` irrespective of option
