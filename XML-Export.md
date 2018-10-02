To generate the XML of portal scripts or file types, perform the following steps.
1. Press **F1**
2. Type **documents xml**
3. Select command **DOCUMENTS: Export XML**
4. Select the class name (**DlcFileType** or **PortalScript**)
5. You will see a list of names of all file types or portal scripts:
    * Select a name or choose **All in seperate files** or **All in one file**
6. The generated file(s) will be written to the subfolder `fileTypes` or `portalScripts` of your workspace folder.

Limitations:
* Templates files in file types are not downloaded yet.
* Only one or all files can be generated.

See [Issue 86](https://github.com/otris/vscode-janus-debug/issues/86).
