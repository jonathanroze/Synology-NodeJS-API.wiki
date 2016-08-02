### First step
First of all your need to create an Synology Object and login to your Synology Server, to process -> [Go here](http://ff.fr) 


#Methods: 

**getTasks**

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
Total | int  | Total of tasks get
Success | bool  | If all is ok, is true
Tasks | Array<Task>  | Array of your task
Offset |int  | Offset return by your NAS


***




