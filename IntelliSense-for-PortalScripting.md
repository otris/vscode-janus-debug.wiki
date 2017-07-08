For now the extension doesn't provide automatic IntelliSense for Documents Scripting. But you can enable it on your own:

1. Get the typings definition from here: https://github.com/otris/vscode-janus-debug/tree/master/portalscript/typings
2. Paste it to a folder called `typings` in your Visual Studio Code _project folder_.
3. If your project root folder does not contain the file jsconfig.json`, **create it**.
4. Add this to your `jsconfig.json` _(Hint: If you use a different folder structure than the one shown below you need to change the include paths accordingly)_:

### jsconfig.json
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

### Appendix
I recommend reading **[this](https://code.visualstudio.com/docs/languages/jsconfig)** article, which explains what `jsconfig.json` does!