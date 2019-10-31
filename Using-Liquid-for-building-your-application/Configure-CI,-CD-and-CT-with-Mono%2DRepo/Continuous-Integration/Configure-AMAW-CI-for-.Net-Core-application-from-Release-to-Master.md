| [Main](/About-Liquid) >[Using Liquid for building your application](/Using-Liquid-for-building-your-application)> [Using Liquid for building your application](/Using-Liquid-for-building-your-application) > [Configure CI, CD and CT with Mono-Repo](/Using-Liquid-for-building-your-application/Configure-CI,-CD-and-CT-with-Mono%2DRepo) > [Continuous Integration](/Using-Liquid-for-building-your-application/Configure-CI,-CD-and-CT-with-Mono%2DRepo/Continuous-Integration) > Configure Liquid CI for .Net Core application from Release to Master|
|----|


# Configure Build Pipeline

The first step consist in create a build task importing JSON File or template in VSTS.


# Importing JSON File

Click the **+Import** Button e choose your template file with JSON Format.

 ![image.png](/.attachments/image-b8647d4b-39e2-4343-b462-e449897b3b40.png)

After selecting the JSON file, click the **Import** button


 ![image.png](/.attachments/image-dcb457cb-a813-444a-9bcd-af77154d1c51.png)

# Create a Build Pipeline From VSTS Template

Another option is the creation build task through a VSTS Template. 

Click the **+New** button.

![image.png](/.attachments/image-d5b2b8cf-209b-4a36-986b-b2e67242c28d.png)

Choose a template **Liquid_Build_.Net_Core-Nuget_PR_ReleaseOnMaster**

 ![image.png](/.attachments/image-c3f4d837-f7b0-45cd-8812-441d53d4a84e.png)

# Configuring Build Pipeline to .Net Core components

Modify the pipeline name to **Liquid_Build_.Net_Core-Nuget_PR_ReleaseOnMaster** or other name of your choice. 
Choose the Repository with Liquid.


 ![image.png](/.attachments/image-bee52fc3-52ac-447c-9844-ada8eb72f0c7.png)

In **Agent Pool,** select the option **<inherit from pipeline>**


 ![image.png](/.attachments/image-36358a92-a503-45c9-aff2-09c38c4ebde3.png)

 **Nuget Extension** -  is responsible to import function from Package Management. 

 ![image.png](/.attachments/image-7dfd2a01-efb4-4e1e-b456-c2876030d9f7.png)

**Restore** - Restore all solutions from Liquid

 ![image.png](/.attachments/image-7be98cc1-b6cb-4d84-962c-c6b8610753cd.png)

 **[Git Fetch](https://git-scm.com/docs/git-fetch)** - Get source code from remote repository. 

 ![image.png](/.attachments/image-fbb03b2e-ac3e-498d-8ac1-c8ade8c432df.png)

**Git Checkout** - Perform checkout of Source Code in local branch on VSTS. 

 ![image.png](/.attachments/image-02a0abb5-933e-4a05-a223-f8b9c781bd33.png)

**Change Version Csproj - Git Tag** - This task get the version in Git Tag and change all **Package.Json** Files, this resource allow the same standard version.

 ![image.png](/.attachments/image-3fe8b814-1d50-4274-8844-40f93b06581f.png)

**Build** - Build all solutions from Liquid

 ![image.png](/.attachments/image-d8d6cae3-4c91-4540-8ffd-f3a3ec9db314.png)


**Git Add** - After success execution of Packages with Git Version, this process Add the files and commit in Git repository.  

 ![image.png](/.attachments/image-4b338ab2-b74f-48a6-8ec7-9a056ee6d2b6.png)

Nuget Pack - this step create a Nuget Pack and prepare de artifacty to Release process

 ![image.png](/.attachments/image-18c9185d-2708-4b38-a30e-2a1fb23099a2.png)

**Git Push** - This step perform Git Push on Git repository.

 ![image.png](/.attachments/image-a77aadce-9a44-40ee-8db9-01bf66b75847.png)

**Publish Artifact: drop** - this step publish the file with extension .ZIP to artifact of build definition.

 ![image.png](/.attachments/image-b9d23b40-9b85-4ebd-a62e-5131f198bfa3.png)

# Configure Branch Policies

Configure this Build Definition in **master** Git repository in [Branch Policies](https://docs.microsoft.com/en-us/vsts/repos/git/branch-policies?view=vsts) on session **Build Validation**.

Select the **master** repository

![image.png](/.attachments/image-5f99634a-12d8-49a7-8a85-57ebf1003da5.png)

Choose **branch policies** option

![image.png](/.attachments/image-3c6becc6-a569-44e3-8b61-9a967ec455de.png)

Select **Build pipeline** and **Manual** Trigger 

![image.png](/.attachments/image-e6c59bca-b0db-4725-b295-f846f02dd170.png)

![image.png](/.attachments/image-95dc0e98-672b-408e-9d05-facac3060391.png)

Allow **Enabled** option

![image.png](/.attachments/image-a2611ae5-b1e8-4570-91fe-b3a25b9031c9.png)



