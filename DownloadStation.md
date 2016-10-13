### First step
First of all your need to create an Synology Object and login to your Synology Server, to process -> [Go here](https://github.com/Clowning/Synology-NodeJS-API/wiki/Initialization) 


#Methods: 

## getTasks

Description : getTasks return all your tasks in DownloadStation

Parameters : 

Name  | Require | Default | Type | Description
----- |---------|---------|------|-------------
offset| No      | 0       | int  | Define the offset


Return :

If ok

Name  | Type | Description
----- |------|-------------
Total | int  | Total of tasks get
Success | bool  | If all is ok, is true
Tasks | Array<Task>  | Array of your task
Offset |int  | Offset return by your NAS


If **not** ok

Name  | Type | Description
----- |------|-------------
Success | bool  | If all isn't ok, is false
Message | string  | Description of error



Task Object

```javascript
{
	"additional": {
		"detail": {
			"completed_time": 1467021216,
			"connected_leechers": 0,
			"connected_peers": 0,
			"connected_seeders": 0,
			"create_time": 1467021085,
			"destination": "path/to/folder",
			"seedelapsed": 0,
			"started_time": 1467021089,
			"total_peers": 0,
			"total_pieces": 0,
			"unzip_password": "",
			"uri": "http://myfile.com/file",
			"waiting_seconds": 0
		},
		"transfer": {
			"downloaded_pieces": 0,
			"size_downloaded": 1432079673,
			"size_uploaded": 0,
			"speed_download": 0,
			"speed_upload": 0
		}
	},
	"id": "dbid_881",
	"size": 1432079673,
	"status": "finished",
	"title": "Myfile.mkv",
	"type": "http",
	"username": "admin"
}
```

***

## getConfiguration

Description : getConfiguration return your current configuration about your DownloadStation system

Parameters : No

Return :

If ok

Name  | Type | Description
----- |------|-------------
Data | array  | Your can get 'is_manager', 'version' and 'version_string'
Success | bool  | If all is ok, is true


If **not** ok

Name  | Type | Description
----- |------|-------------
success | bool  | If all isn't ok, is false
message | string  | Description of error


Task Object

```javascript
{
  "data": {
    "is_manager": true,
    "version": 3409,
    "version_string": "3.7-3409"
  },
  "success": true
}
```

***

