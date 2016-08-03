# Initialization


**First step :**

You need to download this repo and linked with your application like this : 

```javascript

var Syno = require("./yourpath/synologyAPI");

```

**Second step :**

Create a Synology object 

```javascript
var syno = new Syno(
    protocol = "HTTP",
    address = "192.168.0.20",
    port = "5000",
    username = "username",
    password = "password",
    debug = true);
```

Name  | Require | Default | Type | Description
----- |---------|---------|------|-------------
protocol| No    | HTTP  | string  | HTTP or HTTPS
address | Yes   | No    | string  | IP
port    | No    | 5000  | string  | 
username | Yes  | No  | string  | Your Synology username
password | Yes  | No  | string  | Your Synology password
debug | No  | No  | bool  | To write data in the console


Now, you can login to your Synology server like

```javascript
syno.Auth.Connect().then(function(value) {

    console.log("I'm log!");


}, function(reason) {
    console.log("Error : " + reason.Message);

});
```

To see how to login to your Synology Server -> [Go here](https://github.com/Clowning/Synology-NodeJS-API/wiki/Authentification)