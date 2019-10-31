| [Main](/About-Liquid) > [Using Liquid for building your application](/Using-Liquid-for-building-your-application) > Calling the back-end |
|----|


##appsettings.json
```
"lightAPI": {
      "hotels": {
        "Host": "http://localhost",
        "Port": "59017",
        "Suffix": "api/v1/Hotels",
        "Stub": true
      }
},
```
| See how this is done in [Liquid Hotel360]() sample application.|
|:---|

##Calling Internal
Create the api to make internal calls

```
constructor(){
this.Hotels = new WorkBench().CreateLightAPI("hotels");
}

...

const apiService = new ApiService(); 
let fetchTask = apiService.Hotels.get(url) 
.then(data => { 
dispatch({ type: 'RECEIVE_ROOM_ACTION', room: data });
});
```

##React Component:

Making the back-end call with react.

```
addTask(fetchTask); // Ensure server-side prerendering waits for this to complete
dispatch({ type: 'REQUEST_ROOM_ACTION' }); 
```

| See how this is done in [Liquid Hotel360]() sample application.|
|:---|
