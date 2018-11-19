**See also the [debugger features](https://github.com/otris/vscode-janus-debug#debugger) in README.**

<br>

## Getting Started

The debugger operates in two modes, it can [launch](#launch) a script or [attach](#attach) to a script.

### Configuration

You configure the modes with a [`.vscode/launch.json`](#launchjson) file in the root directory of your project. 
* You can [create this file manually](#launchjson), or
* VS Code will create one, if it doesn't exist (see [VS Code User Guide](https://code.visualstudio.com/docs/editor/debugging#_launch-configurations) and [JANUS Debugger FAQ](https://github.com/otris/vscode-janus-debug/wiki/FAQ#i-cannot-create-a-launchjson-for-janus--documents)).


### Launch

Simply execute the command **Upload and Debug Script** on an open script in editor.

### Attach

#### With debugger statement

Set the following statement somewhere in the script that you want to debug:
```
debugger;
```
Then upload and run the script using the [commands of the extension](https://github.com/otris/vscode-janus-debug/blob/master/README.md#commands). The script will be started and then it will be paused at the `debugger;` statement. Now you can choose **Attach to Server** in the drop down menu to the right of the green **Start Debugging** button ([see here](https://code.visualstudio.com/docs/editor/debugging)). The debugger will attach and the script is still paused at the `debugger;` statement.

#### Without debugger statement

You can attach to arbitrary scripts that are running on your server.
* If **breakOnAttach** is set to `true` in the attach configuration of your `launch.json`, the debugger will pause a script immediately after attaching to it.
* You also can simply set a breakpoint after or before attaching to it.
* The **pause** button doesn't work after attaching to a script. This is very likely a problem in VS Code.

### Terminating scripts

See the [terminating scripts](https://github.com/otris/vscode-janus-debug/wiki/Terminating-scripts) page.

<br>

## Current state of the debugger

### Do not attach to a script that was started by using 'Upload and Debug Script'

The source mapping will not work in this case.

If you are not sure, if there are scripts running on your server, simply execute **Attach** and then **Conitinue** until the debugger tells you that `no context found to attach to`! If you get this message, there is no running script and you can start debugging using the mode of your choice.

This will be fixed (see [issue](https://github.com/otris/vscode-janus-debug/issues/184)).

### Script Parameters

You can see the values of script parameters if you add them to the **WATCH** section of the VS Code Debug View (see [Readme](https://github.com/otris/vscode-janus-debug#debugger)).

### Require

Is tested for simple cases. Only using **Step In / Step Over** on the line that contains the `require` statement does not work. You must use **Breakpoints** and **Continue** for this line.

### Encrypted scripts

* **Upload and Debug Script** with encrypted scripts only works with DOCUMENTS version 5.0d HF2 and with vscode-janus-debug version 1.0.24.
* **Attach** works with encrypted scripts.


### Commands

Successfully tested:
* **Step-Over** (for most cases)
* **Step-In** (for most cases)
* **Continue**
* **Breakpoints**

Not working for now:
* **Step-Out**: behaves like **Continue** at the moment.
* **Step-In** does not work with arrow functions. To step into an arrow function set a **Breakpoint** into the arrow function.
* **Step-Over** does not work for lines that contain the `require` statement. Set a **Breakpoint** after the `require` statement and execute **Continue** at this line.

### Columns

Columns are not supported by the remote debugger. The remote debugger executes one line in one step.

### Step through try/if blocks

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

### Additional Hints

* Always upload your script if you changed it in filesystem, or download it, if you changed it in DOCUMENTS Manager.
* When sources don't match, try using **Breakpoints** and **Continue**.
* The command **Show Server File** can be used to view the file, that is executed on server when using the **Attach** mode. (For viewing the file that is used in **Launch** mode, the `debugger;` statement must be added in first line before calling **Show Server File**).
* See also [Debugger Issues](https://github.com/otris/vscode-janus-debug/labels/debugger).
* We welcome your feedback about your experiences with the debugger.

<br>

## Additional Information

### launch.json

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



### Communication Ports

The debugger extension communicates via two ports with the DOCUMENTS server: The "applicationPort" and the "debuggerPort". Following picture illustrates this:

![Extension communicating with a server](https://github.com/otris/vscode-janus-debug/blob/master/img/debugger-ports-2.png)

The "applicationPort" is the same port used by a JANUS-server to communicate with its clients. Usually this is some port number between `10000` and `10100` depending on the concrete application you are using. The "debuggerPort" is the port where the actual communication via the JS debug protocol is happening. By default this is `8089` but it can be configured to be any port you like.