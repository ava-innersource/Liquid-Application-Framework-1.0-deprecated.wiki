| [Main](/About-Liquid) > [Using Liquid for building your application](/Using-Liquid-for-building-your-application) > [Set up configuration per environment](/Using-Liquid-for-building-your-application/Set-up-configurations-per-environment) > ApiWrapper |
|----|

Configure each `ApiWrapper` [entry name to be called](/Using-Liquid-for-building-your-application/Call-third%2Dparty-APIs) as the example bellow:

```
ApiWrapper: {
        "ApiName1": {
            "Host": "http://localhost",
            "Port": "1071",
            "Telemetry": true
        },
        "ApiName2": {
            "Host": "http://localhost",
            "Port": "1072"
        }
    },
```
Where:
- **[ApiName]**:  is the name of API to be direct called in code (see [calling APIs directly](/Key-Concepts/REST-API-as-(formal)-Object-Model));
- **[ApiName].Host**:  IP number or DNS name of the remote server;
- **[ApiName].Port**:  the port number the remote server is listening;
- **[ApiName].Telemetry**:  indicates whether Liquid should or should not automatically gather telemetry from the calls to this API.
