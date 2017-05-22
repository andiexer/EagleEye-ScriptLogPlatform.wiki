# Loggin.API Documentation

Here you can find the detailed documentation about the Logging.API

## Rest Endpoints
* [/api/scriptinstances/:id/logs](#Get-all-logs-by-scriptinstance) - List all logs which are related to a specific scriptinstance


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



