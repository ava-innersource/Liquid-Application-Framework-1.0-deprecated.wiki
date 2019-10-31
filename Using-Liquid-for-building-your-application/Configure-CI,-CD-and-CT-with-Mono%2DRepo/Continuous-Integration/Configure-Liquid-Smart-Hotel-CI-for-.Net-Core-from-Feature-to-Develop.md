| [Main](/About-Liquid) >[Using Liquid for building your application](/Using-Liquid-for-building-your-application)> [Using Liquid for building your application](/Using-Liquid-for-building-your-application) > [Configure CI, CD and CT with Mono-Repo](/Using-Liquid-for-building-your-application/Configure-CI,-CD-and-CT-with-Mono%2DRepo) > [Continuous Integration](/Using-Liquid-for-building-your-application/Configure-CI,-CD-and-CT-with-Mono%2DRepo/Continuous-Integration) > Configure Liquid Smart Hotel CI for .Net Core from Feature to Develop |
|----|


This topic explain the procedures to configure the Continuous Integration through build task for .Net Core components.

# Configure a Pipeline Task

The first step is to create a build task by importing the Json file or template into VSTS.


# Importing JSON File

Click the**+Import** Button e choose your template file with JSON Format.

 ![image.png](/.attachments/image-20db2b78-64b2-49f2-af17-b4f439cbc89d.png)

After selecting the JSON file, click the **Import** button

![image.png](/.attachments/image-2c465b35-71cf-48fd-b14d-f3c15df6eb8d.png)



# Create a Pipeline Build Task From VSTS Template


Another option is to create the build task by using a VSTS Template.

Click the **+New** button.

![image.png](/.attachments/image-01814d86-c914-4484-a945-897d83c0e4c8.png)


# Configuring Build Task to .Net Core components

Modify the pipeline name to **LiquidSmartHotel_Build_PullRequest_FeatureOnDevelop** or other name of your choice. 

Choose the Repository with Liquid Smart Application.

![image.png](/.attachments/image-0e8364f5-6eee-48c5-8411-ccb9210cd145.png)


![image.png](/.attachments/image-c91ce08f-74ad-4d94-8521-c5fa64efe8d3.png)

Allow the option **Allow scripts to access the OAuth token**  this feature is responsible to integrate VSTS with powershell functions. 

![image.png](/.attachments/image-6fbd963c-2d25-4828-9377-c38b574f7930.png)

**Use NuGet 4.3.0** - this task allow the integration between VSTS Agent with Nuget package dependencies. 

![image.png](/.attachments/image-f1954abe-09d4-4636-a90f-e1050a721577.png)

**NuGet restore** - this task perform the restore of all solutions mapped in Repository. 

In **Feed to use**, select the option **Feed(s) I select here**

Allow the option **Use packages from NuGet.org**

![image.png](/.attachments/image-e867b899-172f-4d8f-810e-3d33bd48369a.png)

 

To configure Code Analysis is necessary fill the fields in **Prepare analysis on SonarCloud**, 

**SonarCloud Service Endpoint:** Endpoint created in VSTS with access in Sonar Cloud.  
**Organization:** Organization provisioned on SonarCloud during configuration of Endpoint. 
**Project Key:** Project identificator of SonarCloud with storage metrics. 
**Project Name:** Friendly name of Project Key


![image.png](/.attachments/image-321cf703-e411-4bcd-80ee-7d1d8737f0fd.png)

This task below realize the discovery delta code based in Monorepo concept, the feature branch is compared with develop.

In **Script Path** is necessary fill the field with script **DiscoverChangedFiles.ps1**.

![image.png](/.attachments/image-ed07ac5f-c635-4491-aaf6-cb13b1281817.png)

After discover delta code, the next task will execute the clean process of solutions.

![image.png](/.attachments/image-fb4d39dc-03b6-4228-bc0f-2fd8e702ff7d.png)

This task perform the Build Process based in Monorepo concept,  the binary files is stored in Artifactory Staging Directory. 

![image.png](/.attachments/image-91c5b145-3003-4b31-8a09-ffd036ba3b1e.png)


**Run Code Analysis** -  After build of Solutions, this task will analyze the source code based in rules and profiles of Sonar Cloud.  


![image.png](/.attachments/image-8d6e4841-bd3b-4b25-afa4-4e355e868888.png)

**Publish Quality Gate Result** - this step publish the metrics on Sonar Cloud which can be accessed by Sonar Cloud with link on build definition. 

![image.png](/.attachments/image-bc7692d6-455d-49ce-ac0b-6e80015a4b2c.png)

**Unit Tests** - this task is responsible to Unit Tests for Liquid Smart Hotel Application, after execution the results will be published in build definition. 

![image.png](/.attachments/image-c3cf872b-ba89-45db-b811-e9bbf8c2e83a.png)

**Build Services** - This task perform the docker compose of containers of applications. 

![image.png](/.attachments/image-666698b2-1355-4148-9168-1960abab3956.png)

![image.png](/.attachments/image-5145ccc0-5364-4298-9289-0348da4b0b60.png)

