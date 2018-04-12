If you always download all Scripts from server in your workspace, you probably won't need this command.

But if you work in a project that contains only a set of all scripts on the server, you might want to only download this set of scripts. So you can call **Reload Scripts** on your project folder. The command then finds all script names in your folder and subfolders and only downloads these scripts again without changing the locations in the file system.

### Example
If you call **Reload Scripts** on folder `src` in the following example. The scripts `portalScript1.js`, `portalScript2.js` and `portalScript3.js` will be downloaded.
<br>

<img src="https://raw.githubusercontent.com/wiki/otris/vscode-janus-debug/img/reload-scripts.png" width="500">

