## First Steps
Before you use any of these tutorials, follow the instructions in **Configuration** to set up the project.

In each of the tutorials below, we will assume you have a config.json file, in addition to any other requirements. The values in parentheses after each listed requirement is the value for that requirement used in the code snippet attached. 

## Upload File to Adobe Experience Platform
### Requirements
* A json file name    (test.json)
* A dataset ID     (1234)
### Description
1. Instantiate an API object
2. Call upload on the API object, with the json file name as the first parameter, and the dataset ID as the second.
### Notes
* You may send multiple files through in the files parameter. Just pass through a list with each file name.
* There is a third parameter, which is Boolean representing whether or not the upload should block until the batch is finished loading. Use this if you wish to start many batches at once, or if you don't have time to wait for the reporting.
### Debugging
* If you get an upload failed when you upload to a valid dataset, check to make sure you have proper authorization to access that dataset in your config.json file.
* To get more information on a failed batch, check out the tutorial labelled Report Batch Status.
### Example
```
from aep_sdk.API import API
api = API('config.json')
api.upload(['test.json'], '1234')
```

## Generate Access Token
### Requirements:
None
### Description
1. Instantiate an API object
2. Call access on the API object to create an AuthToken object.
3. Call get_token on the AuthToken object to get the actual authorization string.
### Notes
* This is done automatically in the API initialization, so this use case only applies to generating a new access token.
* The other members of AuthToken are expiration, a number of milliseconds before it expires from the time it was created, and expiration_date, a date-time of when the AuthToken will expire.
### Debugging
* If this method is failing, check your client_secret, client_id, and jwt token in config.json. They may be outdated or inaccurate.
### Example
```
from aep_sdk.API import API
api = API('config.json')
authentication = api.access()
token = authentication.get_token()
```

## Get Dataset List
### Requirements:
* A number of datasets to get (5)
### Description
1. Instantiate an API object
2. Call get_datasets on the API object with the number of datasets to get as the first parameter.
### Notes
* The datasets gotten are the most recent datasets, and this function only returns the id, and does not give identifying information. If you wish to find a specific dataset, using the tools on the Adobe Experience Platform GUI will be more effective.
### Debugging
* The datasets returned by this function may have varying schemas, and will not allow arbitrary files to be uploaded to them. If you are getting errors with a dataset ID, check the schema before using it.
### Example
```
from aep_sdk.API import API
api = API('config.json')
datasets = api.get_datasets(5)
```

## Use a New Config File with an Old API Object
### Requirements:
* A config.json file name    (new_config.json)
### Description
1. Instantiate an API object
2. Call init_config on the API object, with the new config.json file name as the first parameter.
### Notes
* This will overwrite all the existing variables instantiated from config.json. It will not work if you only add changed fields to the new file. 
* The function will return a Boolean on whether it was successful, for easier use inside if statements.
### Debugging
* Even if the function succeeds, it does not guarantee that the values inside are valid values. 
* However, if the function fails, it guarantees that at least one of the required fields is either non-existent or the empty string, and thus is invalid.
### Example
```
from aep_sdk.API import API
api = API('config.json')
api.init_config('new_config.json')
```

## Report Batch Status
### Requirements:
* A batch ID     (5678)
### Description
1. Instantiate an API object
2. Call report on the API object with the batch ID as the first parameter.
### Notes
* This function will block until the selected batch has finished loading, and is in a success or failed state.
* There is a second parameter, which is a Boolean of whether to print out the full json response from the batch status.
### Debugging
* Use a True value as the second parameter to help debug why a batch failed. The full json response is much more helpful than a value of "Failed".
### Example
```
from aep_sdk.API import API
api = API('config.json')
api.report('5678')
```

## Validate that Dataset is in Account
### Requirements:
* A dataset ID     (1234)
### Description
1. Instantiate an API object
2. Call validate on the API object with a first value of the dataset ID.
### Notes
* This lets you know whether a dataset exists for the current account, but does not give any other identifying information about the Schema or the name. If you wish to learn more about a specific dataset, using the tools on the Adobe Experience Platform GUI will be more effective.
### Debugging
* This function will check to make sure a dataset ID is tied to the account given by the config.json file. If you are sure you have a valid dataset ID, but this function isn't working, check the values in the config.json file and make sure they are accurate.
### Example
```
from aep_sdk.API import API
api = API('config.json')
api.validate('1234')
```