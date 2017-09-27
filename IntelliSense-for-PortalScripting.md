For now the extension doesn't provide automatic IntelliSense for Documents Scripting. But you can enable it on your own:

1. Get the typings definition from here: https://github.com/otris/vscode-janus-debug/tree/master/portalscript/typings
2. Paste it to a folder called `typings` in your Visual Studio Code _project folder_.
3. If your project root folder does not contain the file `jsconfig.json`, **create it**.
4. Add this to your `jsconfig.json`:

### jsconfig.json
```
{
    "compilerOptions": {
        "noLib": true
    },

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
* If you use a different folder structure than the one shown below you need to change the include paths accordingly.
* The entry `"noLib": true` excludes the default library (`lib.d.ts`) from the project. This is important because e.g. `class File` exists in `portalScripting.d.ts` and in `lib.d.ts`.

### Appendix
I recommend reading **[this](https://code.visualstudio.com/docs/languages/jsconfig)** article, which explains what `jsconfig.json` does!