Using Greyhound is very simple, depending on the asset type, you'll either need to load the game or load a file, the table below indicates what assets are supported In-Game or from the game's files. To load assets from In-Game, you'll need to run the game then press **Load Game**, this will list all supported assets that are loaded in the current level. To load assets from a file, identify the file you want to load, and click **Load File** or drag and drop the file.

## Searching
Greyhound has a built in smart search feature that will allow you to easily filter assets loaded. Using commas, you can search for multiple keywords in the loaded assets. If you start a search query with ! instead it will exclude those assets.
```
// Only Show Viewmodels and Worldmodels
vm_,npc_
// Don't Show Viewmodels and Worldmodels
!vm_,npc_
```
## Game Support

| Game                      | XModels | XAnims  | XImages                      | XEffects | Raw Files | Sounds          |
|---------------------------|---------|---------|------------------------------|----------|-----------|-----------------|
| World at War              | In-Game | In-Game | IWD Files                    | No       | No        | No              |
| Black Ops 1               | In-Game | In-Game | IWD Files                    | In-Game  | No        | No              |
| Black Ops 2               | In-Game | In-Game | IPAK Files                   | In-Game  | In-Game   | SAB Files (S/L) |
| Black Ops 3               | In-Game | In-Game | XPAK Files (S) / In-Game (L) | In-Game  | In-Game   | SAB Files (S/L) |
| Black Ops 4               | In-Game | In-Game | XPAK Files (S) / In-Game (L) | No       | No        | SAB Files (S/L) |
| Modern Warfare            | In-Game | In-Game | IWD Files                    | No       | No        | No              |
| Modern Warfare 2          | In-Game | In-Game | IWD Files                    | No       | No        | No              |
| Modern Warfare 3          | In-Game | In-Game | IWD Files                    | No       | No        | No              |
| Ghosts                    | In-Game | In-Game | In-Game (S)                  | No       | No        | In-Game (L)     |
| Advanced Warfare          | In-Game | In-Game | In-Game (S)                  | No       | No        | In-Game (L)     |
| Infinite Warfare          | In-Game | In-Game | In-Game (S)                  | No       | No        | SAB Files (S/L) |
| Modern Warfare Remastered | In-Game | In-Game | In-Game (S)                  | No       | No        | In-Game (L)     |
| World War II              | In-Game | In-Game | In-Game (S)                  | No       | No        | In-Game (S/L)   |

* S / L = Streamed and Loaded - Some assets are streamed from Disk, some are loaded.

> When using Greyhound In-Game, in some cases the models must be fully loaded in order to export them. Some titles make heavy use of placeholder models and while they are listed, are not actually loaded, and are only fully loaded when needed. In some cases menu previews can result in the game loading the model and allowing you to export it