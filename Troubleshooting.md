## General Troubleshooting
If you're encountering issues, ensure your `config.env` file is configured properly and open `build.bat` or run `npm run build`.<br/>
If issues are persistent and you're unsure how to resolve them, contact AntAptive on Discord or open an issue.

## Syncify is frozen
Check if Syncify's Command Prompt window is in **QuickEdit mode**.<br>
If Syncify's window title starts with "**Select**" (as shown in the image below), **press ESC with the window selected to exit QuickEdit mode**.<br><br>

![SyncifyInSelectMode](https://github.com/user-attachments/assets/b61f8e4a-29c3-49ed-bfd7-a0ee0091b63d)<br><br>

### To disable QuickEdit Mode
**NOTE:** QuickEdit mode is a part of Command Prompt, not Syncify. Though disabling it will only affect the window you disabled it in.<br>
You will also lose the ability to drag-select text.
1. **Right-click the window's title bar** and select **Properties**.
2. Under the **Options** tab, untick **QuickEdit mode**. (See image below)<br><br>

![cmdProperties](https://github.com/user-attachments/assets/a6a7c2da-48af-4c25-99a1-cdf8dd4bcbba)

## Syncify isn't loading the right theme
Remember to rebuild Syncify by opening `build.bat` or running `npm run build`.<br>
**TIP:** If your versbosity is set to 3 or higher, Syncify will output what theme is in `config.env` at server start. If the themes are mismatched, build Syncify again.

## Syncify stopped working after I set everything up
Syncify's server must be running in order for song info to be displayed. Syncify cannot currently run in the background.

Open `start.bat` to restart Syncify.

Don't worry about Syncify slowing down your PC. It uses on average ~40-50 MB of RAM. If it's consistently using more or causing performance issues, please [open an issue](https://github.com/AntAptive/Syncify/issues/new) so we can look into it.
