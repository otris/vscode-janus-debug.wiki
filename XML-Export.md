## XML Export

To generate the XML of portal scripts or file types, perform the following steps.
1. Press **F1**
2. Type **documents xml**
3. Select command **DOCUMENTS: Export XML**
4. Select the class name (**DlcFileType** or **PortalScript**)
5. You will see a list of all available names and additional the entries
    * **All in seperate files**
    * **All in one file**
    * **Get names from JSON** (See [example JSON file](example-json-file))
6. The generated file(s) will be written to the subfolder `fileTypes` or `portalScripts` of your workspace folder.

Limitations:
* Templates files in file types are not downloaded yet.

See [Issue 86](https://github.com/otris/vscode-janus-debug/issues/86).

## Example JSON File

Example for Filetypes, but it looks the same for PortalScripts.
```
{
  "myFiletypeList1": [
    "crmNote",
    "crmUser"
  ],
  "myFiletypeList2": [
    "crmContact",
    "crmTask",
    "crmUser"
  ]
}
```
