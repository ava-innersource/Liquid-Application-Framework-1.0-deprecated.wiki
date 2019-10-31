| [Main](/About-Liquid) > [Using Liquid for building your application](/Using-Liquid-for-building-your-application) > Seeding test data |
|----|

Data seeding allows to provide initial data to populate a database. 

It's necessary create a .json file in a specific location to fill the database and collection previously created case it doesn't exists.

```
{
  "hotelId": 1,
  "userId": "Liquid@Liquid.com",
  "from": "2018-08-09T20:26:31.566Z",
  "to": "2018-08-09T20:26:31.566Z",
  "adults": 2,
  "kids": 3,
  "babies": 1,
  "roomType": 1,
  "price": 100
}

```
To call the reseed process, it will be necessary to call the URL is /reseed.
```
       http://localhost:5248/reseed
```

| See how this is done in [Liquid Hotel360]() sample application.|
|:---|

