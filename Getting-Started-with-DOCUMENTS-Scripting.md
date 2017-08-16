## Installation
1. Open VS Code and select the Extensions icon in the **Activity Bar** on the left side.
2. Clear the Search box and type 'otris'.
3. Click the **Install** button and after istall the **Reload** button.
4. For detailed information see [Browse and install extensions](https://code.visualstudio.com/docs/editor/extension-gallery#_browse-and-install-extensions)


![](img/InstallExtension.png)


## First Steps
1. Open VS Code and select **File > Open Folder...** to open your project folder where you want to store your scripts.
2. If your project is empty, there are two ways for downloading all scripts from the DOCUMENTS server.
    - Create a new subfolder, right click on that subfolder and select **Download Scripts To Folder**.
    - Select **View > Command Palette...**, type 'DOCUMENTS' into the Selection box and select **Download Scripts To Folder**.
3. Now you can **Upload**, **Download**, **Run** and **Compare** **scripts** by selecting the corresponding entry in the context menu of a script.

- The first time the Extension connects to the server, a dialogue will appear and ask for all required login credentials. When typing a username except 'admin', it must be followed by a dot and the principal, like 'username.principal'.
- If you change a `.js` file and save the file, VS Code will ask you to upload the file. You can switch this off, by selecting the last entry 'Never upload automatically'.
- If you want the extension to check on every upload, if the script has been changed on the server, you can insert the name of the script (without `.js`) into the `conflictMode` list in `settings.json`.
