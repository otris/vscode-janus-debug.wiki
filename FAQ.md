# Frequently Answered Questions

## Table of contents
* [Debugger does not connect to the server: Can't switch to SSL](#debugger-does-not-connect-to-the-server-cant-switch-to-ssl)
* [Why is there no IntelliSense support?](#why-is-there-no-intellisense-support)
* [I cannot create a launch.json for JANUS / DOCUMENTS](#i-cannot-create-a-launchjson-for-janus--documents)
* [How can I determine the DOCUMENTS version I installed?](#how-can-i-determine-the-documents-version-i-installed)

## Debugger does not connect to the server: Can't switch to SSL

When your debugger does not connect to the server and you see following lines in the server logs:

```
SSL Error: SSL Library error: error:1408F10B:SSL routines:SSL3_GET_RECORD:wrong version number
Can't switch to SSL:
Illegal client refused (Meta client) from
```

you need to change you server's SSL settings and turn off TLS when connecting.


First, open the server's SSL config file in an editor. For instance,

```
$ sudo vim /etc/privacyguard/privacyguard.ssl
```

```
[server:datenschutz]
acl	ACL

[acl:ACL]
::ffff:127.0.0.1 lev0
::1 lev0
::/0	levA

[sec:levA]
ssllevel	a
dhparams	datenschutz.dhp

[sec:lev0]
ssllevel	0

```

To disable TLS altogether for any client IP address change line

    ::/0 levA

to

    ::/0 lev0

or better add a rule above that line for the particular IP address range you connect from. Remember that this change makes any client communicate with this server without any transport layer security. You should not do this in a production environment.

Some more background on this topic in this issue: https://github.com/otris/node-sds/issues/11.

## Why is there no IntelliSense support?
There is. Code completion (also known as IntelliSense) support currently has to be configured manually for each project. (Don't worry. This is easy :smile:). See [this article](https://github.com/otris/vscode-janus-debug/wiki/IntelliSense-for-PortalScripting) for more info.

## I cannot create a launch.json for JANUS / DOCUMENTS
You have the extension installed and hit F5 or toggle the little gear icon in the Debug pane but you still won't get a `launch.json` that contains the `"type": "janus"` property? This is intended by the VS Code authors. Try to close all open text documents (especially for JavaScript files) and try again. This time it should work.

## How can I determine the DOCUMENTS version I installed?

### On Windows
Navigate with explorer.exe to the DOCUMENTS installation path, usually `%ProgramFiles%\Documents5\server`, and search for the server executable `DOCUMENTSServer.exe`. Right click it and navigate to the "Details" pane. It shows you the exact version number under "Product version".

![Windows Explorer Details pane showing DOCUMENTS version](img/documents-version-windows.png)

### On Ubuntu
Open a terminal and type
```
$ dpkg -s documents5-mysql | grep Version
```

### On CentOS 7

Open a terminal and type
```
$ yum info documents5-mysql
```
