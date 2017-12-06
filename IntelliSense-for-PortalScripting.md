
## Table of contents
* [Get portalScripting typings and configure project](#get-portalscripting-typings-and-configure-project)
* [Improve IntelliSense by using JSDoc](#improve-intellisense-by-using-jsdoc)
* [TS-Check for JavaScript files](#ts-check-for-javascript-files)
* [About conflicts between lib.d.ts and portalScripting.d.ts](#about-conflicts-between-libdts-and-portalscriptingdts)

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

Add `//@ts-check` at the top of your JavaScript file to get optional JavaScript checking and `//@ts-ignore` to let single lines be ignored by the check.


## About conflicts between lib.d.ts and portalScripting.d.ts

In VS Code the declaration file `lib.d.ts` is loaded on default to get you IntelliSense for TypeScript and JavaScript. The disadvantage of the `lib.d.ts` is, that it contains variable declarations with corresponding interfaces that some people would like to overwrite in their projects with their own `d.ts` files. Unfortunately it's not possible to overwrite them. The interfaces can be extended. But the variable declarations, which contain the constructor, can neither be overwritten nor extended.

There are two variables in `lib.d.ts` that actually have to be overwritten by `portalScripting.d.ts`. The variable `File` and the variable `DOMParser`. There are classes with the same name in `portalScripting.d.ts`. But if you want to see the PortalScripting IntelleSense for this classes, you have to set `"noLib": true` in `compilerOptions` in the `jsconfig.json` (see the example below). But then you will lose IntelliSense for all other functions that are defined in `lib.d.ts` (e.g. `toString()`).

However, in `jsconfig.json` it's possible not to entirely exclude the `lib.d.ts` but to set the order of all `d.ts` files. 
Look at the example. The entry `"noLib": true` excludes the `lib.d.ts` from the project. After it's excluded, it can be included again. But it should be listed in `include` after the `portalScripting.d.ts`. That way all definitions in `portalScripting.d.ts` will be found at first and overwrite possible duplicate definitions in `lib.d.ts`.

**Example:**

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

Another possibility is, to change the classes `File` and `DOMParser` to interfaces. The constructor of `DOMParser` in `lib.d.ts` is the same as in `portalScripting.d.ts` so it would not really be noticed. The constructor of `File` in TypeScript is different than the constructor of `File` in PortalScripting. But maybe the constructor could be provided as a snippet.

 
