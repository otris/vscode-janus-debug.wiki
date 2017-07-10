## Getting Started
To use the debugger, you must first open the folder containing the project you want to work on.

The extension operates in two modes - it can launch a script on a JANUS-based server, or it can attach to an already running script. Just like when using the standard Node.js debugger, you configure these modes with a `.vscode/launch.json` file in the root directory of your project. You can [create this file manually](#launch.json), or VS Code will create one for you if you try to run your project, and it doesn't exist yet.

## Configuration

When your launch config is set up, you can debug your project! Pick a launch config from the dropdown on the Debug pane in VS Code. Press the green Play button or F5 to start.

### Launch

A launch config is an entry in `launch.json` with `"request": "launch"` and `"type": "janus"` set as properties. You must specify a file to launch on a JANUS-based server with the `"script"` property. This can be either an absolute path or a path using `${workspaceRoot}` (the folder open in VS Code).

### Attach

With a `"request": "attach"` property in your `launch.json` entry, you can attach VS Code to an already running script on a JANUS-based server. If you select this config and hit Play button or press F5 to start, you will be presented with a list of available scripts (those that are currently running, if any) to select from.

## launch.json
A typical launch.json for JANUS debugging looks like this:
```json
{
    "version": "0.0.8",
    "configurations": [
        {
            "name": "Launch Script on Server",
            "request": "launch",
            "type": "janus",
            "script": "${workspaceRoot}/someScript.js",
            "username": "dduck",
            "password": "",
            "principal": "duckburg",
            "host": "localhost",
            "applicationPort": 11000,
            "debuggerPort": 8089,
            "stopOnEntry": true,
            "log": {
                "fileName": "${workspaceRoot}/vscode-janus-debug-launch.log",
                "logLevel": {
                    "default": "Debug"
                }
            }
        },
        {
            "name": "Attach to Server",
            "request": "attach",
            "type": "janus",
            "host": "localhost",
            "debuggerPort": 8089,
            "log": {
                "fileName": "${workspaceRoot}/vscode-janus-debug-attach.log",
                "logLevel": {
                    "default": "Debug"
                }
            }
        }
    ]
}
```

The debugger extension communicates via two ports with a JANUS-based server application: The "applicationPort" and the "debuggerPort". Following picture illustrates this:

![Extension communicating with a server](https://github.com/otris/vscode-janus-debug/blob/master/img/debugger-ports-2.png)

The "applicationPort" is the same port used by the JANUS-server to communicate with its clients. Usually this is some port no. between `10000` and `10100` depending on the concrete application you are using. The "debuggerPort" is the port where the actual communication via the JS debug protocol is happening. By default this is `8089` but it can be configured to be any port you like.