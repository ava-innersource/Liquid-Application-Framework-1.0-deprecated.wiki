| [Main](/About-Liquid) > [Using Liquid for building your application](/Using-Liquid-for-building-your-application) > Set up configuration per environment |
|----|

Liquid structures the way platform components and common (util) services are set up and parameterized for providing high level (abstract) common behavior.

| Take a look at related key concepts of Liquid | 
|:---|
| [Platform Abstraction Layer](/Key-Concepts/Platform-Abstraction-Layer) | 

Likewise, each project type has configuration files considering the following environments:
- **Development (default file)**: used for development and test on local machines (developer's);
- **Integration (.Integration file)**: used for doing automatic continuous integration (CI) and continuous testing (CT) on centralized machines with test data;
- **Quality Assurance (.Testing file)**: used for doing automated and exploratory system tests on centralized machines with test data;
- **Staging (.Staging file)**: used for doing automated smoke system tests and installation tests on centralized, production-like machines and data;
- **Production (.Production file)**: used for doing continuous delivery (CD) on centralized, production machines and data.

See how to configure each Liquid service and [specific platform components](/Using-Liquid-for-building-your-application/Choose-platform-components):

| Service | On Azure | On AWS* | On Google |
|---|:-:|:-:|:-:|
| [ApiWrapper](/Using-Liquid-for-building-your-application/Set-up-configurations-per-environment/ApiWrapper) | - | - |
| [Authentication](/Using-Liquid-for-building-your-application/Set-up-configurations-per-environment/Authentication) | - | - |
| [CORS](/Using-Liquid-for-building-your-application/Set-up-configurations-per-environment/Cors) | - | - |
| [LightApi](/Using-Liquid-for-building-your-application/Set-up-configurations-per-environment/LightApi) | - | - |
| MediaStorage | [AzureBlob](/Using-Liquid-for-building-your-application/Set-up-configurations-per-environment/Media-Storage) | S3 | [GoogleStorage](/Using-Liquid-for-building-your-application/Set-up-configurations-per-environment/Media-Storage)  |
| MessageBus | [ServiceBus](/Using-Liquid-for-building-your-application/Set-up-configurations-per-environment/ServiceBus) | SqsSns | [GooglePubSub](/Using-Liquid-for-building-your-application/Set-up-configurations-per-environment/Google-PubSub) |
| Repository | [CosmosDB](/Using-Liquid-for-building-your-application/Set-up-configurations-per-environment/CosmosDB) | DynamoDB | [GoogleFireStore](/Using-Liquid-for-building-your-application/Set-up-configurations-per-environment/Google-FireStore) |
| [Swagger (OpenAPI)](/Using-Liquid-for-building-your-application/Set-up-configurations-per-environment/Swagger-(OpenAPI)) | - | - |

**TO BE NOTED**: .NET Core configuration is stored in `appsettings*.json` files, Angular's in `environment*.ts` and React's in `environment*.js`.
<br>

| See how this is done in both [front-end]() and [back-end]() of Liquid Hotel360 sample application.|
|:---|

_(*) Currently only Azure services have Liquid cartridges released. See [Roadmap](/ROADMAP) for further information._
