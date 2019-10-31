| [Main](/About-Liquid) > [Using Liquid for building your application](/Using-Liquid-for-building-your-application) > [Set up configuration per environment](/Using-Liquid-for-building-your-application/Set-up-configurations-per-environment) > Cache|
|----|
 
Configure the Cross-origin resource sharing to use:

##On the back-end:

```
"AzureRedis": {
    "Configuration": "smarthotel.redis.cache.XXXX,password=XXXXXXXXXXXXXX,ssl=True,abortConnect=False",
    "InstanceName": "XXXXXX",
    "SlidingExpirationSeconds": 5,
    "AbsoluteExpirationRelativeToNowSeconds": 10
  }
```

Where:
- **[AzureRedis.Configuration]**: The string of connection on AzureRedis
- **[AzureRedis.InstanceName]**: The name of instance of AzureRedis
- **[AzureRedis.SlidingExpirationSeconds]**:  Time on seconds from SlidingExpiration
- **[AzureRedis.AbsoluteExpirationRelativeToNowSeconds]**:  Time on seconds from AbsoluteExpirationRelativeToNow