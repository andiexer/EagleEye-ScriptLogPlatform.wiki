# Logging.API Documentation

Here you can find the detailed documentation about the Logging.API

## Rest Endpoints
* `GET` - [/api/Logs/latest/:amount](#Get-latest-logs) - gets a list of the latest log entries
* `GET` - [/api/ScriptInstances](#Get-all-scriptinstances) - gets a list of all scriptinstances
* `POST` - [/api/ScriptInstances](#Create-new-scriptinstance) - creates a new scriptinstance
* `DELETE` - [/api/ScriptInstances/:id](#Delete-scriptinstance) - delete a specific scriptinstance and all related data (included log entries)
* `GET` - [/api/ScriptInstances/:id](#Get-scriptinstance) - get single scriptinstance by id
* `GET` - [/api/ScriptInstances/:id/logs](#Get-all-logs-by-scriptinstance) - get all logs from specific scriptinstance
* `POST` - [/api/ScriptInstances/:id/logs](#Add-log-to-scriptinstance) - add a new log to scriptinstance
* `PUT` - [/api/ScriptInstances/:id/status](#Change-status-of-scriptinstance) - changes the status of a scriptinstance
* `GET` - [/api/ScriptInstances/latest/:amount](#Get-latest-scriptinstances) - gets a list of the latest scriptinstance entries

### Get latest logs
> `GET` /api/Logs/latest/:amount

#### Description 
returns a list of the latest log entries

#### Parameters
| Type | Name | Description | Schema | Default |
| :--- | :--- | :---------  | :----- | :-----  |
| int | amount | amount of log entries |  |  |

#### Responses
| Http Status | Description | Schema | 
| :-----------| :----------- | :------- |
| **200** | returns list of logs  | \<[[Logs|ViewModels Logging.Api#Logs)]]\> array  |
| **400** | if something went really wrong | No Content |





### Get all logs by scriptinstance
> `GET` /api/scriptinstances/:id/logs

#### Description 
returns all logs which are related to a specific script instance

#### Parameters
| Type | Name | Description | Schema | Default |
| :--- | :--- | :---------  | :----- | :-----  |
|    |   |   |  |  |

#### Responses
| Http Status | Description | Schema  | 
| :-----------| :----------- | :------- |
| **200** | returns list of logs  | \<[[Logs|ViewModels Logging.Api#Logs)]]\> array  |
| **404** | if scriptinstance with id was not found | No Content |
| **400** | if something went really wrong | No Content |



