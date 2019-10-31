| [Main](/About-Liquid) >[Using Liquid for building your application](/Using-Liquid-for-building-your-application)> [Using Liquid for building your application](/Using-Liquid-for-building-your-application) > [Configure CI, CD and CT with Mono-Repo](/Using-Liquid-for-building-your-application/Configure-CI,-CD-and-CT-with-Mono%2DRepo) > [Continuous Integration](/Using-Liquid-for-building-your-application/Configure-CI,-CD-and-CT-with-Mono%2DRepo/Continuous-Integration) > Configure Liquid CI for Angular and React application from Release to Master|
|----|




# Configure Build Pipeline

1. The first step consist in create a build task importing JSON File or template in VSTS.


# Importing JSON File

Click on **+Import** Button e choose your template file with JSON Format.

 

 ![image.png](/.attachments/image-dc9c5f0a-73ab-4227-916c-d234435dedd5.png)

After select the JSON File, click on import button


 ![image.png](/.attachments/image-1930c12d-3fa5-4439-a38c-e9061a9461cd.png)

# Create a Build Pipeline From VSTS Template

Another option is the creation build task through a VSTS Template. 

Click on **+New** button.

 ![image.png](/.attachments/image-7434f9f1-3412-465f-88b4-ca382f0c8148.png)

Choose a template **Liquid_NPM_Install_PR_ReleaseOnMaster**

# Configuring Build Pipeline to .Net Core components

1.  Modify the pipeline name to **Liquid_NPM_Install_PR_ReleaseOnMaster** or other name of your preference. 
1. Choose the Repository with Liquid.


 ![image.png](/.attachments/image-ce429253-256b-4bfd-95d4-a4fe20e82cf8.png)

 ![image.png](/.attachments/image-44c6ffb2-2b00-4034-8328-e91ed4776a60.png)

In **Agent Pool,** select the option **<inherit from pipeline>**

In **Additional Options**, enable the option **Allow scripts to access the OAuth token**. This option allow the Powershell perform tasks integrated with Git and VSTS.

 ![image.png](/.attachments/image-eef9c3c9-3043-4cc4-b646-2f60bdd68060.png)

 ![image.png](/.attachments/image-28bd52cb-3bbe-475d-89cd-efdc44845f3f.png)

 **Nuget Extension** -  is responsible to import function from Package Management. 

 ![image.png](/.attachments/image-ca38f649-266f-41bd-96ba-10ee62311ee5.png)

 **[Git Fetch](https://git-scm.com/docs/git-fetch)** - Get source code from remote repository. 

 ![image.png](/.attachments/image-b0f9b7ac-39f2-4490-8219-2e149042ec55.png)

**Git Checkout** - Perform checkout of Source Code in local branch on VSTS. 

 ![image.png](/.attachments/image-6adefc2b-58c3-4627-b3b9-68fe093a3083.png)

**Change Version Csproj - Git Tag** - This task get the version in Git Tag and change all **Package.Json** Files, this resource allow the same standard version.

 ![image.png](/.attachments/image-5319a6fe-19e9-49e1-a566-5423c700e38b.png)

**npm install - Angular** - This task perform the analysis of Angular Packages, if show any error the process is aborted and the Developer need fix the source code. 

In **Use packages from this VSTS/TFS registry** is necessary fill with Package Management name. 

 ![image.png](/.attachments/image-b3c207e3-5fb5-4cfa-8dc6-612a4e8bb583.png)

**npm install - AngularOnAzure** - This task perform the analysis of Angular Packages compatible with Microsoft Azure, if show any error the process is aborted and the Developer need fix the source code. 

In **Use packages from this VSTS/TFS registry** is necessary fill with Package Management name. 


 ![image.png](/.attachments/image-5fb7965b-81d7-4bf6-907b-9900f30381f5.png)

**npm install - React** - This task perform the analysis of React Packages, if show any error the process is aborted and the Developer need fix the source code. 

In **Use packages from this VSTS/TFS registry** is necessary fill with Package Management name. 


 ![image.png](/.attachments/image-b80737b4-886d-4eab-afd3-ce5c24b0f47b.png)

**npm install - ReactOnAzure** - This task perform the analysis of React Packages compatible with Microsoft Azure, if show any error the process is aborted and the Developer need fix the source code. 

In **Use packages from this VSTS/TFS registry** is necessary fill with Package Management name. 


 ![image.png](/.attachments/image-f4f6c0d0-1b73-44f7-b255-9dcd4e7c80fc.png)

**Git Add** - After success execution of Packages with Git Version, this process Add the files and commit in Git repository.  

 ![image.png](/.attachments/image-6ebd18e9-d95b-4521-a5d7-cd76d6b54e34.png)

**Git Push** - This step perform Git Push on Git repository.

 ![image.png](/.attachments/image-e2db5833-485d-47b9-9f13-bfb839436a0f.png)

**Artifact - FrontEnd Code to Release** - this step compact the source code to Release process.  

 ![image.png](/.attachments/image-2144ebac-1fe0-4cf9-93db-3b6b1fb2f0f9.png)

**Publish Artifact: drop** - this step publish the file with extension .ZIP to artifact of build definition.

 ![image.png](/.attachments/image-86d600bf-b9ba-4769-b18f-5cb38b1c165d.png)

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



