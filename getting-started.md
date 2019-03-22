# Basic setup
See [installation](installation) for detailed configuration information

1.  find your server's base URL.\
An easy way to do it is starting any UI5/BSP/webdynpro application. I will use **SOAMANAGER**![image](https://user-images.githubusercontent.com/2453277/54811125-c0294b00-4c7f-11e9-9d06-59bf79606ba2.png)
In my case the URL is https://vhcalnplci:44300/sap/bc/webdynpro/sap/appl_soap_management, and the bit required for the configuration is **https://vhcalnplci:44300** . Note that chrome marked the URL as not secure, so I will need to set option **"allowSelfSigned": true**
2. in transaction **SICF**, make sure that node **/default_host/sap/bc/adt** is active
3. Go to in your visual studio code settings, select abap-fs configuration and press **Edit in settings.json**![image](https://user-images.githubusercontent.com/2453277/54811640-1480fa80-4c81-11e9-9c3c-f42ac9a34404.png)
You will end up in an editor showing settings.json, and will need at least one entry for **abapfs.remote**\
A basic configuration will look like this: \
```
{
  "abapfs.remote":{
    "NPL": {
      "url": "http://vhcalnplci.bti.local:8000",
      "username": "developer",
      "password": "whatever"
    }
  }
}
```
In my case will have to add **"allowSelfSigned": true** because I'm using a self signed certificate

4. connect to your ABAP server
   1. start the command palette by pressing **Ctrl+Shift+P**
   2. run command ![image](https://user-images.githubusercontent.com/2453277/54812474-18158100-4c83-11e9-87f1-9c3f3401b565.png)
   3. select your connection ![image](https://user-images.githubusercontent.com/2453277/54812588-56ab3b80-4c83-11e9-87fb-6da94eae606e.png) Ignore the hotkey, it's my personal setting
   4. after a few seconds you should get an error or success message, and you will see your ABAP system in the explorer pane, which you'll navigate as if it was a folder on your hard drive: ![image](https://user-images.githubusercontent.com/2453277/54812816-f49f0600-4c83-11e9-85f1-70fe800d8804.png)

# SAPGUI integration
To connect with a SAPGUI the configuration above would need to be extended.
If this is my configuration entry in SAPLOGON: ![image](https://user-images.githubusercontent.com/2453277/54813070-9888b180-4c84-11e9-8a02-d1deb05b8fd2.png) 
```
{
  "abapfs.remote":{
    "NPL": {
      "url": "http://vhcalnplci.bti.local:8000",
      "username": "developer",
      "password": "whatever",
      "client": "001",
      "sapGui": {
        "server": "172.18.0.3",
        "systemNumber": "00"
      }
    }
  }
}
```
Note that if vhcalnplci.bti.local maps to 172.18.0.3 adding the client would be enough\
Also note you might need different settings for load balancing configurations
