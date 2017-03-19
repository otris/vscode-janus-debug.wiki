## launch.json
A typical launch.json for JANUS debugging looks like this:
```json
{
    "configurations": [
        {
            "name": "Launch Script on Server",
            "request": "launch",
            "type": "janus",
            "script": "${workspaceRoot}/main.js",
            "username": "admin",
            "password": "${command.extension.vscode-janus-debug.askForPassword}",
            "principal": "",
            "host": "127.0.0.1",
            "applicationPort": 10019,
            "debuggerPort": 8089,
            "stopOnEntry": true,
        },
        {
            "name": "Attach to Server",
            "request": "attach",
            "type": "janus",
            "host": "127.0.0.1",
            "debuggerPort": 8089,
        }
    ]
}
```

The debugger extension communicates via two ports with a JANUS-based server application: The "applicationPort" and the "debuggerPort". Following picture illustrates this:

![Extension communicating with a server](https://github.com/otris/vscode-janus-debug/blob/master/img/debugger-ports-2.png)

The "applicationPort" is the same port used by the JANUS-server to communicate with its clients. Usually this is some port no. between `10000` and `10100` depending on the concrete application you are using. The "debuggerPort" is the port where the actual communication via the JS debug protocol is happening. By default this is `8089` but it can be configured to be any port you like.