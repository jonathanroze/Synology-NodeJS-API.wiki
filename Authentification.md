After initializing the Synology object

## Connect

```javascript

syno.Auth.Connect().then(function(value) {
    console.log("I'm log!");

}, function(reason) {
    console.log("Error : " + reason.Message);

});

```

Return :

Name    | Type | Description
--------|------|-------------
Success | bool | True or False
Message | string | "Connected" or an error

