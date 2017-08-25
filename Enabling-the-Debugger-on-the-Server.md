**Disclaimer: To be able to use the debugger you must use at least DOCUMENTS 5.0c**

## Configuration
To enable the debugger on the server, add this line to your .ini-file:  
`JSDebugger yes`  
And optionally add:  
`JSDebuggerPort 8089`  

Make sure that the firewall has the TCP port opened and then restart the server.

### Example for Ubuntu
First, change to root:  
```
$ sudo -i
```  
Then, add the two lines to your documents.ini:  
```
# echo 'JSDebugger yes' >> /etc/documents5/documents.ini && \
  echo 'JSDebuggerPort 8089' >> /etc/documents5/documents.ini
```  
Check which ports are open:  
```
# ufw status verbose
```  
If the debugger port is not listed, add it to the config:  
```
# ufw allow 8089/tcp
```  
Confirm it by using `ufw status verbose` again  
If it shows up, restart the server  
```
# service documents5 restart
```
