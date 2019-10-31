| [Main](/About-Liquid) > [Key Concepts](/Key-Concepts) > Leveling up Platform Providers |
|----|

Besides [abstracting technology components](/Key-Concepts/Platform-Abstraction-Layer), Liquid also tries to get the best from all providers thus setting the service primitives (to upper application components) at the highest functionality level of them.

To follow this strategy yet being [able to interchange platform components](/Introduction#guiding-principles), Liquid adds some complementary code on top of the "cartridge" for a poorer featured provider so as to bring it up to the general high level of functionality.

 ![Complementation.png](/.attachments/Complementation-994ff924-4418-4c03-b64d-f616511bafb8.png =600x) 

#Example: Leveling up the abstraction of repositories

For instance of a higher functionality level that Liquid provides thanks to this strategy is the generalization of the concept of [**"attachments"** (of documents/records) provided by Azure Cosmos DB](https://docs.microsoft.com/en-us/azure/cosmos-db/sql-api-resources#attachments-and-media).

 ![CosmosDB Attachaments.png](/.attachments/CosmosDB%20Attachaments-8f40e586-0c6a-4285-941c-a96ff6f3d757.png =600x) 

Such concept allows the easy management of binary files (such as pictures, videos and documents) as objects of an aggregate root (entity). And they usually are indeed.

So Liquid encapsulates this standard abstraction of Cosmos DB as bellow:


```
//Injects the Repository cartridge for Azure Cosmos DB
WorkBench.UseRepository<CosmosDB>();
...

//Repository has the concept of named binary files attached to an entity
var clientPicture = await Repository.GetAttachmentAsync(clientId, "profile.jpg");
```

However, if one wants to use another<sup>*</sup> repository that does not provide the Attachment primitive, Liquid cartridge is complemented so as to level it up to that higher abstraction:
```
//Injects the Repository cartridge for AWS Dynamo DB Repository
WorkBench.UseRepository<DynamoDB>();
...

//Repository STILL has the concept of named binary files attached to an entity
var clientPicture = await Repository.GetAttachmentAsync(clientId, "profile.jpg");
```

Additionally, due to major [storage limitations of CosmosDB for attachments](https://docs.microsoft.com/en-us/azure/cosmos-db/sql-api-resources#attachments-and-media), Liquid also complements CosmosDB transparently with, for instance, Azure Blob Storage:
```
WorkBench.UseRepository<CosmosDB>();

//Injects an external Media Storage into the Azure Cosmos DB Repository
WorkBench.UseMediaStorage<AzureBlob>();
...

//It works the SAME WAY
var clientPicture = await Repository.GetAttachmentAsync(clientId, "profile.jpg");
```

Finally, it is possible to work with both AWS Dynamo DB<sup>*</sup> and Azure Blob Storage as if they were a single service
```
WorkBench.UseRepository<DynamoDB>();

//Injects an external Media Storage into the AWS Dynamo DB Repository
WorkBench.UseMediaStorage<AzureBlob>();
...

//It works the SAME WAY
var clientPicture = await Repository.GetAttachmentAsync(clientId, "profile.jpg");
```

_(*) Currently only CosmosDB Repository and AzureBlob MediaStorage cartridges are released. See [Liquid's Roadmap](/ROADMAP) for further information._
