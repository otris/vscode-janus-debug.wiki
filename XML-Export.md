## Export XML (general)

To generate the XML of portal scripts or file types, perform the following steps.
1. Press **F1**
2. Type **doc xml**
3. Select command **DOCUMENTS: Export XML**
4. Select the class name (**DlcFileType** or **PortalScript**)
5. You will see a list of **all available names** and additional the following entries
    * **All in seperate files**
    * **All in one file**
    * **Get names from JSON**
6. If you selected **Get names from JSON**
    * your file must look like [this example](https://github.com/otris/vscode-janus-debug/wiki/XML-Export#example-json-file)
    * you must copy the path tho the JSON file from **insede VS Code**
    * if your JSON file contains more than one array, you can select one of them in next step (in example ths is `ftList1` and `ftList2`)
7. The generated file(s) will be written to the subfolder `fileTypes` or `portalScripts` of your workspace folder.

## Upload and Export active script

Ehe current active file in VS Code can be uploaded and exported at once by executing the following steps.

1. Press **F1**
2. Type **doc xml**
3. Select command **DOCUMENTS: Upload Script and Export XML**
4. The current active script in VS Code will be uploaded and the XML export wil be written to subfolder `portalScripts`.


## Issues
See [Issue 86](https://github.com/otris/vscode-janus-debug/issues/86).

## Example JSON File

Example for Filetypes, but it looks the same for PortalScripts.
```
{
  "ftList1": [
    "crmNote",
    "crmUser"
  ],
  "ftList2": [
    "crmContact",
    "crmTask",
    "crmUser"
  ]
}
```
