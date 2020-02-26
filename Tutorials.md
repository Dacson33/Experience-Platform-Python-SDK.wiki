## Upload File to Adobe Experience Platform
Start by follow the instructions in **Configuration** to set up the project.

```
api = API('config.json')
api.upload(['test.json'], '1234')
```


## Generate Access Token for Adobe Experience Platform
Start by follow the instructions in **Configuration** to set up the project.

```
api = API('config.json')
authentication = api.access()
token = authentication.getToken()
```

