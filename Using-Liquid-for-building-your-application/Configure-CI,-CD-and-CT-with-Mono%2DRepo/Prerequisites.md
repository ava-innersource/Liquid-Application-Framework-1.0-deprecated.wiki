| [Main](/About-Liquid) >[Using Liquid for building your application](/Using-Liquid-for-building-your-application)> [Using Liquid for building your application](/Using-Liquid-for-building-your-application) > [Configure CI, CD and CT with Mono-Repo](/Using-Liquid-for-building-your-application/Configure-CI,-CD-and-CT-with-Mono%2DRepo) > Prerequisites |
|----|

This topic approaches the prerequisites concepts to configure Liquid DevOps.

# Configure Permissions in VSTS 

You must configure the Project Collection Build Service (Liquid) service account for Allow contributor, more information in [documentation](https://docs.microsoft.com/en-us/vsts/repos/git/branch-permissions?view=vsts). 

# Install Extensions from Market Place

[Microsoft Package Management](https://marketplace.visualstudio.com/items?itemName=ms.feed) - The package management is responsible to storage binary packages of Liquid and provide comunications with External Packages.

[Sonar Cloud](https://marketplace.visualstudio.com/items?itemName=SonarSource.sonarcloud&targetId=a1c1b615-817a-4ed9-a874-c13aabea3319&utm_source=vstsproduct&utm_medium=ExtHubManageList) - This extension provide integration between VSTS and Sonar Cloud and allow run Code analysis static through pull request and build tasks.

[Microsoft Pull Request Merge Conflict Extension](https://marketplace.visualstudio.com/items?itemName=ms-devlabs.conflicts-tab&targetId=a1c1b615-817a-4ed9-a874-c13aabea3319&utm_source=vstsproduct&utm_medium=ExtHubManageList) - This extension allow solve conflicts in code (source or destination) with easily way.  

# Install and license Package Management

This [documentation](https://docs.microsoft.com/en-us/vsts/package/install?view=vsts) explains the procedures necessary to install and configure Package Management on VSTS.
 
# Integrate Visual Studio Team Services with Microsoft Azure

This [documentation](https://docs.microsoft.com/en-us/vsts/pipelines/library/service-endpoints?view=vsts) explains procedures to configure Endpoint between VSTS and Microsoft Azure, through this resource you can access the Microsoft Features eg.: Docker, Kubernetes, API Management, etc.   

# Integrate Visual Studio Team Services with SonarCloud

This [documentation](https://docs.microsoft.com/en-us/labs/devops/sonarcloudlab/) explain procedures to configure the Sonar Cloud to provide metrics of Code Analisys Static during Pull Request and Build tasks. 

#Upload Powershell Scripts

Upload de scripts files in Git Repository Branch. 

#Microsoft Azure


Azure Kubernetes Service (AKS) - This [documentation](https://docs.microsoft.com/en-us/azure/aks/) explain the install and settings to Kubernetes. 

API Management  - This [documentation](https://docs.microsoft.com/en-us/azure/api-management/) explain the settings required to configure API Management on Microsoft Azure.  
