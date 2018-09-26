See also the [debugger features](https://github.com/otris/vscode-janus-debug#debugger) in README.

## Getting Started

The debugger operates in two modes, it can [launch](#launch) a script or [attach](#attach) to a script. You configure these modes with a `.vscode/launch.json` file in the root directory of your project.  You can [create this file manually](#launch-json), or VS Code will create one for you if it doesn't exist yet ([see here](https://code.visualstudio.com/docs/editor/debugging#_launch-configurations)).


### Launch

Simply execute the command **Upload and Debug Script** on an open script in editor.

### Attach

Set the following statement somewhere in the script that you want to debug:
```
debugger;
```
Then upload and run the script using the [commands of the extension](https://github.com/otris/vscode-janus-debug/blob/master/README.md#commands). The script will be started and then it will be stopped at the `debugger;` statement. Now you can choose **Attach to Server** in the drop down menu to the right of the green **Start Debugging** button [see here](https://code.visualstudio.com/docs/editor/debugging). The debugger will attach and the script is still stopped at the `debugger;` statement.

## launch.json

A typical launch.json for JANUS debugging looks like this:
```json
{
  "version": "0.0.42",
  "configurations": [
    {
      "name": "Launch Script on Server",
      "request": "launch",
      "type": "janus",
      "script": "",
      "username": "admin",
      "password": "",
      "principal": "relations",
      "host": "localhost",
      "applicationPort": 11000,
      "debuggerPort": 8089,
      "currentConfiguration": true,
      "stopOnEntry": true,
      "log": {
      "fileName": "${workspaceRoot}/vscode-janus-debug-launch.log",
      "logLevel": {
        "default": "Debug"
      }
    },
    "timeout": 6000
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
      },
      "timeout": 6000
    }
  ]
}
```

## Do not mix attach and launch when scripts are running

If you are not sure, if scripts are still running on your server, simply execute **Attach** and then **Conitinue** until the debugger tells you that `no context found to attach to`! If you get this message, there is no running script and you can start debugging using the mode of your choice.

This will be fixed (see [issue](https://github.com/otris/vscode-janus-debug/issues/184)).

## Encrypted scripts

If you want to launch a script, the script must be decrypted on server. Imported scripts can be encrypted, as long as you don't want to step into them.

If you used **Upload and Debug Script** for an encrypted script, you will probably have to restart VS Code (but not the server). This will be fixed soon.

So it is recommended to simply set this flag in your settings for now:
```
"vscode-janus-debug.encryptionOnUpload": "never"
```

Attach should work for encrypted scripts.

## Commands

Successfully tested:
* **Next**
* **Step-In** (except arrow functions)
* **Continue**
* **Breakpoints**

Not working:
* **Step-Out** behaves like **Continue** at the moment.
* **Step-In** arrow functions

## require('portalScript')

For now the debugger tells you that it cant't find the sources when you try to debug a script that is loaded using the `require(...)` statement in portal scripting. This will be resolved.

## Step through try/if blocks

try/if-example:
```
try {
  ...
  ...
  if(false) {
    ...
    ...
    var lastLine = 0; // last line of if block AND last line of try block
  }
} ...
```

When you step with the debugger through the try/if-example, the if-block should not be executed because the condition is false. But the debugger jumps to the last line of the try block
```
var lastLine = 0 // ...
```
for one step and then it continues the expected way. However, this last line is not really executed in that case. It just looks like that. So don't be confused. This will be fixed.

## Hints

* Always upload your script if you changed it in filesystem, or download it, if you changed it in DOCUMENTS Manager.
* The command **Show Server File** can be used to view the file, that is executed on server when using the **Attach** mode. (For viewing the file that is used in **Launch** mode, the `debugger;` statement must be added in first line before calling **Show Server File**).

## Communication Ports

The debugger extension communicates via two ports with the DOCUMENTS server: The "applicationPort" and the "debuggerPort". Following picture illustrates this:

![Extension communicating with a server](https://github.com/otris/vscode-janus-debug/blob/master/img/debugger-ports-2.png)

The "applicationPort" is the same port used by a JANUS-server to communicate with its clients. Usually this is some port number between `10000` and `10100` depending on the concrete application you are using. The "debuggerPort" is the port where the actual communication via the JS debug protocol is happening. By default this is `8089` but it can be configured to be any port you like.