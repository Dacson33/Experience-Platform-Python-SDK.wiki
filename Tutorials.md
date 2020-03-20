## First Steps
Before you use any of these tutorials, follow the instructions in **Configuration** to set up the project.

In each of the tutorials below, we will assume you have a config.json file, in addition to any other requirements. The values in parentheses after each listed requirement is the value for that requirement used in the code snippet attached. 

## Upload File to Adobe Experience Platform
### Requirements:
* The json file to upload     (test.json)
* A dataset ID     (1234)
```
api = API('config.json')
api.upload(['test.json'], '1234')
```

## Generate Access Token
### Requirements:
None
```
api = API('config.json')
authentication = api.access()
token = authentication.getToken()
```

## Get Dataset List
### Requirements:
None
```
api = API('config.json')
datasets = api.dataId()
```

## Use a New Config File with an Old API Object
### Requirements:
* A new config.json file     (new_config.json)
```
api = API('config.json')
api.initConfig('new_config.json')
```

## Report Batch Status
### Requirements:
* A batch ID     (5678)
```
api = API('config.json')
api.report('5678')
```

## Validate that Dataset is in Account
### Requirements:
* A dataset ID     (1234)
```
api = API('config.json')
api.validate('1234')
```