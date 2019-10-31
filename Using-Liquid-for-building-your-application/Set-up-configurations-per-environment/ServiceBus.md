| [Main](/About-Liquid) > [Using Liquid for building your application](/Using-Liquid-for-building-your-application) > [Set up configuration per environment](/Using-Liquid-for-building-your-application/Set-up-configurations-per-environment) > ServiceBus |
|----|

Configure each ServiceBus account used as Message Bus as the example bellow:

```
  "ServiceBus_FOO": {
    "ConnectionString": "Endpoint=sb://foo.servicebus.windows.net/;SharedAccessKeyName=RootManageSharedAccessKey;SharedAccessKey=yn3efRbOxNsqJ/HU=;"
  },
  "ServiceBus_LEGACY": {
    "ConnectionString": "Endpoint=sb://legacy_foo.servicebus.windows.net/;SharedAccessKeyName=RootManageSharedAccessKey;SharedAccessKey=yn3efRbOxNsqJ/HU=;"
  }, 

```
Where:
- **[ServiceBusAccount]**:  is the nickname for the ServiceBus account. Use a suffix for each separate account used inside microservice for both [receiving](/Using-Liquid-for-building-your-application/Define-the-APIs) and [sending](/Using-Liquid-for-building-your-application/Call-other-microservices) messages.
