| [Main](/About-Liquid) > [Using Liquid for building your application](/Using-Liquid-for-building-your-application) > Calling third-party back-ends |
|----|

AWAW uses a Wrapper to call de Api. Through this class provide a simple way to consume rest services in a generic way. 

##appsettings.json
```
  "APIWrapper": {
    "USPS": {
      "Host": "http://localhost",
      "Port": "57065"
    }
```
##Calling external

On the service the Api is called
```
public DomainResponse Get()
        {
           
            Telemetry.TrackEvent("Get Basket");

            var ApiWrapper= new ApiWrapper("USPS");

            // Consume Get Method from extenal API
            // Get de basket with ID = 1
            var data = ApiWrapper.Get("1");

            return data;
        }
```

| See how this is done in [Liquid Hotel360]() sample application.|
|:---|
