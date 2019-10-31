
| [Main](/About-Liquid) > [Using Liquid for building your application](/Using-Liquid-for-building-your-application) > Persist and query data |
|----|

Liquid adopts the [Repository Pattern](https://social.technet.microsoft.com/wiki/contents/articles/4099.linq-the-repository-pattern.aspx) as a way to boost productivity, leverage JSON-native capabilities of NoSQL databases and [avoid vendor lock-in](/Key-Concepts/Platform-Abstraction-Layer).

| Take a look at related key concepts of Liquid | 
|:---|
| [Leveling up Platform Providers](/Key-Concepts/Leveling-up-Platform-Providers) |
| [Encapsulated Domain Logic](/Key-Concepts/Encapsulated-Domain-Logic) |
| [Microservice Sizing](/Key-Concepts/Microservice-Sizing) |

Thus persisting data with Liquid is very straightforward. 

Each microservice has [one instance of Repository ](/Key-Concepts/Microservice-Sizing) that is prepared with what was [previously configured for it](/Using-Liquid-for-building-your-application/Set-up-configurations-per-environment).
```
//Every microservice has at least one instance of Repository
Repository.DeleteAsync(clientId); 
```
| See how this is done in [Liquid Hotel360]() sample application.|
|:---|

##Storing binary data as attachments

Liquid also provides the Attachment concept for storing binary data (_e.g._ pictures) as attachments to structured data (_e.g._ client account); 

```
ILightAttachment data = await Repository.GetAttachmentAsync(clientId, "profile.jpg");

byte[] picture = data.MediaStream.ReadAllBytes();
```
| See how this is done in [Liquid Hotel360]() sample application.|
|:---|
##Working with additional repositories

If for [some reason](/Key-Concepts/Microservice-Sizing) a microservice needs to work with more than one repository, Liquid makes it possible and simple.

```
static ILightRepository otherRepo = new CosmosDB("OTHER");

...

var res = otherRepo.AddOrUpdateAsync(otherEntity);
```
| See how this is done in [Liquid Hotel360]() sample application.|
|:---|
