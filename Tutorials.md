## First Steps
Before you use any of these tutorials, follow the instructions in **Configuration** to set up the project.

## Upload File to Adobe Experience Platform
```
api = API('config.json')
api.upload(['test.json'], '1234')
```

## Generate Access Token
```
api = API('config.json')
authentication = api.access()
token = authentication.getToken()
```

## Get Dataset List
```
api = API('config.json')
datasets = api.dataId()
```

## Use a New Config File with an Old API Object
```
api = API('config.json')
api.initConfig('new_config.json')
```

## Report Batch Status
```
api = API('config.json')
api.report('1234')
```

## Validate that Dataset is in Account
```
api = API('config.json')
api.validate('1234')
```