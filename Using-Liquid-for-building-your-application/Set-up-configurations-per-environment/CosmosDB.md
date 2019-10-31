| [Main](/About-Liquid) > [Using Liquid for building your application](/Using-Liquid-for-building-your-application) > [Set up configuration per environment](/Using-Liquid-for-building-your-application/Set-up-configurations-per-environment) > CosmosDB |
|----|

Configure each CosmosDB collection used as repository as the example bellow:

```
   "CosmosDB": {
    "Endpoint": "https://localhost:8081",
    "AuthKey": "C2y6yDjf5/R+ob0N8A7Cgv30VRDJIWEHLM+4QDU5DE2nQ9nDuVTqobD4b8mGGyPMbIZnqyMsEcaGQy67XIw/Jw==",
    "DatabaseId": "mydb",
    "CollectionName": "aggregate1"
    },
   "CosmosDB_Repo2": {
    "Endpoint": "https://localhost:8081",
    "AuthKey": "C2y6yDjf5/R+ob0N8A7Cgv30VRDJIWEHLM+4QDU5DE2nQ9nDuVTqobD4b8mGGyPMbIZnqyMsEcaGQy67XIw/Jw==",
    "DatabaseId": "mydb",
    "CollectionName": "aggregate2"
    },
```
Where:
- **[CosmosDBRepository]**:  is the nickname for the CosmosDB Server/Database/Collection entry in the configuration. Use a suffix for [collections used as additional repositories](/Key-Concepts/Microservice-Sizing).
