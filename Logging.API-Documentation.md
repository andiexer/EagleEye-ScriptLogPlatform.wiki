# Logging.API v1 Documentation
Here you can find the detailed documentation about the Logging.API
## Rest Endpoints
* `get` - [/api/Logs/latest/{amount}](#gets-a-list-of-the-latest-log-entries) - gets a list of the latest log entries
* `get` - [/api/ScriptInstances](#gets-a-list-of-all-scriptinstances) - gets a list of all scriptinstances
* `post` - [/api/ScriptInstances](#creates-a-new-scriptinstance) - creates a new scriptinstance
* `get` - [/api/ScriptInstances/latest/{amount}](#gets-a-list-of-the-latest-scriptinstance-entries) - gets a list of the latest scriptinstance entries
* `delete` - [/api/ScriptInstances/{id}](#delete-a-specific-scriptinstance-and-all-related-data-(included-log-entries)) - delete a specific scriptinstance and all related data (included log entries)
* `get` - [/api/ScriptInstances/{id}](#get-single-scriptinstance-by-id) - get single scriptinstance by id
* `get` - [/api/ScriptInstances/{id}/logs](#get-all-logs-from-specific-scriptinstance) - get all logs from specific scriptinstance
* `post` - [/api/ScriptInstances/{id}/logs](#add-a-new-log-to-scriptinstance) - add a new log to scriptinstance
* `put` - [/api/ScriptInstances/{id}/status](#changes-the-status-of-a-scriptinstance) - changes the status of a scriptinstance
### gets a list of the latest log entries
> `get` /api/Logs/latest/{amount}
#### URL Parameters
| Name | Description | Required | Type |
| :--- | :--- | :--- | :--- |
| amount | amount of log entries | True | integer |
#### Data Parameters
| Name | Description | Required | Schema |
| :--- | :--- | :--- | :--- |
#### Responses
| Http Status | Description | Schema |
| :--- | :--- | :--- |
| 200 | returns a list of the latest log entries | @{type=array; items=} |
| 400 | if something went really wrong | @{type=object} |
### gets a list of all scriptinstances
> `get` /api/ScriptInstances
#### URL Parameters
| Name | Description | Required | Type |
| :--- | :--- | :--- | :--- |
#### Data Parameters
| Name | Description | Required | Schema |
| :--- | :--- | :--- | :--- |
#### Responses
| Http Status | Description | Schema |
| :--- | :--- | :--- |
| 200 | returns a list of scriptinstances | @{type=array; items=} |
| 400 | if something went really wrong | @{type=object} |
| 404 | if nothing found | @{type=object} |
### creates a new scriptinstance
> `post` /api/ScriptInstances
#### URL Parameters
| Name | Description | Required | Type |
| :--- | :--- | :--- | :--- |
#### Data Parameters
| Name | Description | Required | Schema |
| :--- | :--- | :--- | :--- |
| scriptInstance |  | False | @{$ref=#/definitions/ScriptInstanceAddModel} |
#### Responses
| Http Status | Description | Schema |
| :--- | :--- | :--- |
| 200 | Success |  |
| 201 | scriptinstance successfully created |  |
| 400 | if something went really wrong |  |
### gets a list of the latest scriptinstance entries
> `get` /api/ScriptInstances/latest/{amount}
#### URL Parameters
| Name | Description | Required | Type |
| :--- | :--- | :--- | :--- |
| amount | amount of scriptinstance entries | True | integer |
#### Data Parameters
| Name | Description | Required | Schema |
| :--- | :--- | :--- | :--- |
#### Responses
| Http Status | Description | Schema |
| :--- | :--- | :--- |
| 200 | returns a list of the latest scriptinstance entries | @{$ref=#/definitions/ScriptInstanceViewModel} |
| 400 | if something went really wrong | @{type=object} |
### delete a specific scriptinstance and all related data (included log entries)
> `delete` /api/ScriptInstances/{id}
#### URL Parameters
| Name | Description | Required | Type |
| :--- | :--- | :--- | :--- |
| id | id of the scriptinstance | True | integer |
#### Data Parameters
| Name | Description | Required | Schema |
| :--- | :--- | :--- | :--- |
#### Responses
| Http Status | Description | Schema |
| :--- | :--- | :--- |
| 200 | Success |  |
| 204 | scriptinstance successfully deleted |  |
| 400 | if something went really wrong |  |
| 404 | scriptinstance not found |  |
### get single scriptinstance by id
> `get` /api/ScriptInstances/{id}
#### URL Parameters
| Name | Description | Required | Type |
| :--- | :--- | :--- | :--- |
| id | id of the scriptinstance | True | integer |
#### Data Parameters
| Name | Description | Required | Schema |
| :--- | :--- | :--- | :--- |
#### Responses
| Http Status | Description | Schema |
| :--- | :--- | :--- |
| 200 | returns scriptinstance if found | @{$ref=#/definitions/ScriptInstanceViewModel} |
| 400 | if something went really wrong | @{type=object} |
| 404 | if scriptinstance was not found | @{type=object} |
### get all logs from specific scriptinstance
> `get` /api/ScriptInstances/{id}/logs
#### URL Parameters
| Name | Description | Required | Type |
| :--- | :--- | :--- | :--- |
| id | id of the scriptinstance | True | integer |
#### Data Parameters
| Name | Description | Required | Schema |
| :--- | :--- | :--- | :--- |
#### Responses
| Http Status | Description | Schema |
| :--- | :--- | :--- |
| 200 | returns list of logs from specific scriptinstance | @{type=array; items=} |
| 400 | if something went really wrong | @{type=object} |
| 404 | if scriptinstance was not found | @{type=object} |
### add a new log to scriptinstance
> `post` /api/ScriptInstances/{id}/logs
#### URL Parameters
| Name | Description | Required | Type |
| :--- | :--- | :--- | :--- |
| id | id of the scriptinstance | True | integer |
#### Data Parameters
| Name | Description | Required | Schema |
| :--- | :--- | :--- | :--- |
| logData | logdata | False | @{$ref=#/definitions/LogAddModel} |
#### Responses
| Http Status | Description | Schema |
| :--- | :--- | :--- |
| 200 | Success |  |
| 201 | if log successfully created |  |
| 400 | if something went really wrong |  |
| 404 | if scriptinstance was not found |  |
### changes the status of a scriptinstance
> `put` /api/ScriptInstances/{id}/status
#### URL Parameters
| Name | Description | Required | Type |
| :--- | :--- | :--- | :--- |
| id | id of the scriptinstance | True | integer |
#### Data Parameters
| Name | Description | Required | Schema |
| :--- | :--- | :--- | :--- |
| scriptInstanceStatus | new status of the scriptinstance | False | @{$ref=#/definitions/UpdateInstanceStatusViewModel} |
#### Responses
| Http Status | Description | Schema |
| :--- | :--- | :--- |
| 200 | successfully updated scriptinstance status |  |
| 400 | if something went really wrong |  |

