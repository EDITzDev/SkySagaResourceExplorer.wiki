# Setup
1. Download the [latest release here](https://github.com/EDITzDev/SkySagaResourceExplorer/releases).

2. Extract the tool and open it.

3. Open a SkySaga `Client\Data` folder.
> Archives of SkySaga can be found [here](https://etithespir.it/skysaga/).

![image](https://github.com/EDITzDev/SkySagaResourceExplorer/assets/7481152/5e460efa-4a24-4f0c-bf79-c20b29f15209)

![image](https://github.com/EDITzDev/SkySagaResourceExplorer/assets/7481152/fd3939d7-3f25-40ca-a5ec-d01ad2913d1f)

You can now view or export the supported resources.

# Features

### Menu
- View
  - Console Log - Opens a console window to see the tool message log.
  - Close All Tabs - Closes all open resource tabs.
  - Sort Files (Slow) - Toggles sorting on/off.
  - Hide Empty Packs - Hides resource packs with no files **based on the current filter**.#

- Export
  - Actors - Exports all loaded actors (which have mesh data) and related files (diffuse texture) to the chosen folder as `.obj`, `.mtl` and `.png`.
  - Textures - Exports all loaded textures to the chosen folder as `.png`.
  - String Tables - Exports all loaded string tables to the chosen folder as `.txt`.
  - Raw Files (Visible Only) - Exports the raw data of visible files to the chosen folder as `.dat`.

### Filter & Search

- Filtering by resource type.

![image](https://github.com/EDITzDev/SkySagaResourceExplorer/assets/7481152/9505b5e3-4924-4d53-bfc0-13e54edb4c71)

- Searching can be done by either hash or name.

![image](https://github.com/EDITzDev/SkySagaResourceExplorer/assets/7481152/2472115c-9228-4b05-8b72-bb76df4d2887)
![image](https://github.com/EDITzDev/SkySagaResourceExplorer/assets/7481152/88dd33be-7753-4533-9fc7-6ca4ce02581d)

### Pack & File List

- Hovering over the file will show you a tooltip with it's details.

![image](https://github.com/EDITzDev/SkySagaResourceExplorer/assets/7481152/fecc2b4c-72b2-4e43-b763-1a84045d75f7)

- Right-clicking the file lets you export or save the raw data of the file.

![image](https://github.com/EDITzDev/SkySagaResourceExplorer/assets/7481152/f06ae5bf-fcaa-4d66-b335-1fafe3e4fee4)

- You can double-click a file and it will open a tab to preview it.
> ⚠️ Only supported files will open, unsupported files will play an alert sound.