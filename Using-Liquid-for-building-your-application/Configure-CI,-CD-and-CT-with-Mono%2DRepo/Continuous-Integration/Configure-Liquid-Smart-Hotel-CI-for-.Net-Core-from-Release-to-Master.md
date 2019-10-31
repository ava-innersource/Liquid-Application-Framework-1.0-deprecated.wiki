| [Main](/About-Liquid) >[Using Liquid for building your application](/Using-Liquid-for-building-your-application)> [Using Liquid for building your application](/Using-Liquid-for-building-your-application) > [Configure CI, CD and CT with Mono-Repo](/Using-Liquid-for-building-your-application/Configure-CI,-CD-and-CT-with-Mono%2DRepo) > [Continuous Integration](/Using-Liquid-for-building-your-application/Configure-CI,-CD-and-CT-with-Mono%2DRepo/Continuous-Integration) > Configure Liquid Smart Hotel CI for .Net Core from Release to Master |
|----|


This topic explain the procedures to configure the Continuous Integration through build task for .Net Core components.

# Configure a Pipeline Task

The first step is to create a build task by importing the Json file or template into VSTS.


# Importing JSON File

Click the**+Import** Button e choose your template file with JSON Format.

 ![image.png](/.attachments/image-20db2b78-64b2-49f2-af17-b4f439cbc89d.png)

After selecting the JSON file, click the **Import** button

![image.png](/.attachments/image-3b49d2ee-7243-4223-ab0f-c59ce71b5063.png)



# Create a Pipeline Build Task From VSTS Template


Another option is to create the build task by using a VSTS Template.

Click the **+New** button.
![image.png](/.attachments/image-72e9f80b-df2d-41ac-af7e-869231118c91.png)


# Configuring Build Task to .Net Core components

Modify the pipeline name to **LiquidSmartHotel_Build_PullRequest_ReleaseOnMaster** or other name of your choice. 

Choose the Repository with Liquid Smart Application.

![image.png](/.attachments/image-6975a031-b79c-4eae-b9b7-5095dd4a0f53.png)


![image.png](/.attachments/image-76981541-3c3b-47c1-b791-59b30f20c1a9.png)

Allow the option **Allow scripts to access the OAuth token**  this feature is responsible to integrate VSTS with powershell functions. 

![image.png](/.attachments/image-e1dee203-e110-4a17-993a-7e7e95a87e20.png)

**Use NuGet 4.3.0** - this task allow the integration between VSTS Agent with Nuget package dependencies. 


![image.png](/.attachments/image-518bb001-14bc-4820-beef-f080b0d4edfe.png)

**NuGet restore** - this task perform the restore of all solutions mapped in Repository. 

In **Feed to use**, select the option **Feed(s) I select here**

Allow the option **Use packages from NuGet.org**


![image.png](/.attachments/image-e673640f-562d-4969-bfb7-104fd5d4be2e.png)


To configure Code Analysis is necessary fill the fields in **Prepare analysis on SonarCloud**, 

**SonarCloud Service Endpoint:** Endpoint created in VSTS with access in Sonar Cloud.  
**Organization:** Organization provisioned on SonarCloud during configuration of Endpoint. 
**Project Key:** Project identificator of SonarCloud with storage metrics. 
**Project Name:** Friendly name of Project Key


![image.png](/.attachments/image-be9d5ff0-4f4a-4b93-9f2f-a2c7e5630b21.png)

This task below realize the discovery delta code based in Monorepo concept, the feature branch is compared with develop.

In **Script Path** is necessary fill the field with script **DiscoverChangedFiles.ps1**.

![image.png](/.attachments/image-cddd8631-e1c0-43e2-a092-8eefc02b18c9.png)

After discover delta code, the next task will execute the clean process of solutions.

![image.png](/.attachments/image-0e0c22e8-f2ca-4bec-aee5-829c4d271921.png)

This task perform the Build Process based in Monorepo concept,  the binary files is stored in Artifactory Staging Directory. 

![image.png](/.attachments/image-e13993f6-204d-4c21-92a2-1993e5f9b562.png)

**Run Code Analysis** -  After build of Solutions, this task will analyze the source code based in rules and profiles of Sonar Cloud.  

![image.png](/.attachments/image-68727c5d-231e-40b7-b81f-3a00645f86f0.png)

**Publish Quality Gate Result** - this step publish the metrics on Sonar Cloud which can be accessed by Sonar Cloud with link on build definition. 

![image.png](/.attachments/image-71af6a39-6eb6-4624-9bd5-9a5833605309.png)

**Unit Tests** - this task is responsible to Unit Tests for Liquid Smart Hotel Application, after execution the results will be published in build definition. 

![image.png](/.attachments/image-1b07d732-4bbc-458a-9f7f-912e6398540e.png)

**Build Services** - This task perform the docker compose of containers of applications. 

![image.png](/.attachments/image-0f1cf87d-7d83-43d4-b057-84362f5c738e.png)

![image.png](/.attachments/image-c701bebd-fe42-492b-b990-de2d4fad392a.png)








