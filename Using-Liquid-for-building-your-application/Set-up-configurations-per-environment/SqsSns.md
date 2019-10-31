| [Main](/About-Liquid) > [Using Liquid for building your application](/Using-Liquid-for-building-your-application) > [Set up configuration per environment](/Using-Liquid-for-building-your-application/Set-up-configurations-per-environment) > SqsSns|
|----|

Configure each SqsSns account used as Message Bus as the example bellow:

```
  "SqsSns": {
    "AwsAccessKeyId": " "
    "AwsSecretAccessKey": " "
  },
  "SqsSns_LEGACY": {
     "AwsAccessKeyId": " "
    "AwsSecretAccessKey": " "
  }, 

```
Where:
- **[SqsSnsAccount]**:  is the nickname for the SqsSns account. Use a suffix for each separate account used inside microservice for both [receiving](/Using-Liquid-for-building-your-application/Define-the-APIs) and [sending](/Using-Liquid-for-building-your-application/Call-other-microservices) messages.
