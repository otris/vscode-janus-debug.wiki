Any script in state stop can be terminated by the debugger.

## Terminating all stopped scripts
If there are more than one script running on your server and you choose **Attach to Server** ([see here](https://github.com/otris/vscode-janus-debug/wiki/Launching-the-Debugger#attach)), you will get a list of all running scripts. Additional you will find the entry **\<terminate all paused scripts\>**. Simply choose this entry to terminate all scripts in state pause.

## Terminating attached script
* Set `terminateOnDisconnect: true` in the launch configuration of your `launch.json`.
* Start a script and attach to it ([like here](https://github.com/otris/vscode-janus-debug/wiki/Launching-the-Debugger#attach))
* When you press the **disconnect** button in debugger and the script is in pause state, the script will be terminated.

## Terminating arbitrary scripts
You can use the debugger to terminate an arbitrary runnig scrpt on your server by combining the flags [breakOnAttach](https://github.com/otris/vscode-janus-debug/wiki/Launching-the-Debugger#without-debugger-statement) with [terminateOnDisconnect](https://github.com/otris/vscode-janus-debug/wiki/Terminating-scripts#terminating-attached-script).
