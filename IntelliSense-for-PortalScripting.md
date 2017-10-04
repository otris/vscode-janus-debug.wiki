
## Table of contents
* [Get portalScripting typings and configure project](#get-portalscripting-typings-and-configure-project)
* [Improve IntelliSense by using JSDoc](#improve-intellisense-by-using-jsdoc)
* [TS-Check for JavaScript files](#ts-check-for-javascript-files)
* [lib.d.ts](#libdts)

## Get PortalScripting typings and configure project

For now the extension doesn't provide automatic IntelliSense for Documents Scripting. But you can enable it on your own:

1. Get the typings definition from here: https://github.com/otris/vscode-janus-debug/tree/master/portalscript/typings
2. Paste it to a folder called `typings` in your Visual Studio Code _project folder_.
3. If your project root folder does not contain the file `jsconfig.json`, **create it**.
4. Add this to your `jsconfig.json`:


```
{
    "include": [
        "src/**/*",
	"typings/**/*"
    ]
}
```

### Final project structure
```
Project folder
.
├── Project folder
├── jsconfig.ts
├── src
│   └── ...all your PortalScripting files
└── typings
    └── portalScripting.d.ts
```

### Hints for jsconfig.json
* If you use a different folder structure than the one shown here you need to change the include paths accordingly.
* See **[this](https://code.visualstudio.com/docs/languages/jsconfig)** article, which explains what `jsconfig.json` does!


## Improve IntelliSense by using JSDoc

If you created the `fileTypes.d.ts` by executing **Get fileTypes.d.ts**, you can get IntelliSense for the file types just by using the `context.createFile` function. 

```
var docFile = context.createFile('FileType1');
```

After using this function `docFile` will be of type `FileType1` and the field names will be suggested.


If you insert the parameter for `createFile` you may have to type `Ctrl + Space` to get the suggestions of valid file type names.

![Ctrl + Space](img/contextCreateFile.png)


Another way to get IntelliSense for a DocFile object is adding JSDoc comments to your DocFile objects. You will need this, if you get the file type object by using `context.file`.

```
/**
 * @type {FileType1}
 */
var docFile = context.file;
```

If you write a function with parameter from type DocFile, you should also add a JSDoc comment to the function. Then you will get IntelliSense for the file type inside the function.

```
/**
 * @param {Filetype1} docFile 
 */
function myFunction(docFile);
```

## TS-Check for JavaScript files

Add `//@ts-check` at the top of your JavaScript file to get optional JavaScript checking.


## lib.d.ts

In VS Code on default the declaration file `lib.d.ts` is loaded to get you IntelliSense for TypeScript and JavaScript on default. The disadvantage of the `lib.d.ts` is, that it contains _variable_ declarations and _interfaces_ that some people would like to overwrite in their projects with their own `d.ts` files. Unfortunately it's not possible to overwrite them in a `d.ts` file, they only can be extended.

One variable in ```lib.d.ts``` that should be overwritten by ```portalScripting.d.ts``` is the variable ```File```. This variable is declared in ```lib.d.ts```, but there another constructor is used than in class `File` in portalScrpting.

Extending the interface and merging the variable will give us IntelliSense for both `File` variables. We cannot overwrite the members of the `File` variable in `lib.d.ts` even though we cannot use them. However, in `jsconfig.json` it's possible to set the order of the loaded `d.ts` files.

The entry `"noLib": true` excludes the default library (`lib.d.ts`) from the project. After it's excluded, it is possible to include it after the `portalScripting.d.ts`.


```
    "compilerOptions": {
        "noLib": true
    },
    "include": [
	"typings/portalScripting.d.ts",
        "path/to/lib.d.ts",
        // ...
    ]
```



