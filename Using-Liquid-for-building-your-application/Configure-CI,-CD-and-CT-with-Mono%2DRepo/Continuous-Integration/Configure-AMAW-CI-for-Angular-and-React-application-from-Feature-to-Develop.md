| [Main](/About-Liquid) >[Using Liquid for building your application](/Using-Liquid-for-building-your-application)> [Using Liquid for building your application](/Using-Liquid-for-building-your-application) > [Configure CI, CD and CT with Mono-Repo](/Using-Liquid-for-building-your-application/Configure-CI,-CD-and-CT-with-Mono%2DRepo) > [Continuous Integration](/Using-Liquid-for-building-your-application/Configure-CI,-CD-and-CT-with-Mono%2DRepo/Continuous-Integration) > Configure Liquid CI for Angular and React application from Feature to Develop|
|----|




This topic explain the procedures to configure the Continuous Integration through build task for .Net Core components.

# Configure a Build Task

The first step is to create a build task by importing the Json file or template into VSTS.


# Importing JSON File

Click the **+Import** Button e choose your template file with JSON Format.

 ![image.png](/.attachments/image-20db2b78-64b2-49f2-af17-b4f439cbc89d.png)


After selecting the JSON file, click the **Import** button.

![image.png](/.attachments/image-e6831e34-0235-44f4-8308-4e9c2cc7f3e6.png)


# Create a Build Task From VSTS Template

Another option is to create the build task by using a VSTS Template.

Click the **+New** button.

 ![image.png](/.attachments/image-20db2b78-64b2-49f2-af17-b4f439cbc89d.png)

Choose a template **Liquid_NPM_Install_PR_FeatureOnDevelop**.

![image.png](/.attachments/image-07055aad-020e-42f2-b573-4a023337e342.png)

# Configuring a Build Task to .Net Core components

1.  Modify the pipeline name to **Liquid_NPM_Install_PR_FeatureOnDevelop** or other name of your choice. 
1. Choose the Repository with Liquid.

![image.png](/.attachments/image-b62cbffe-74e9-4523-a2c3-cae2b9759a09.png)

In **Agent Pool,** select the option **<inherit from pipeline>**

![image.png](/.attachments/image-215d9cff-4fd5-4985-9ee6-04c1d7d0c24b.png)
**npm install - Angular** - This task perform the analysis of Angular Packages, if show any error the process is aborted and the Developer need fix the source code. 

In **Use packages from this VSTS/TFS registry** is necessary fill with Package Management name. 

![image.png](/.attachments/image-417e343c-3ce1-4f94-bc00-63261d765ded.png)


**npm install - AngularOnAzure** - This task perform the analysis of Angular Packages compatible with Microsoft Azure, if show any error the process is aborted and the Developer need fix the source code. 

In **Use packages from this VSTS/TFS registry** is necessary fill with Package Management name. 


![image.png](/.attachments/image-2a5b1b0f-1ca7-4804-acb5-d784492f5d6e.png)

**npm install - React** - This task perform the analysis of React Packages, if show any error the process is aborted and the Developer need fix the source code. 

In **Use packages from this VSTS/TFS registry** is necessary fill with Package Management name. 


![image.png](/.attachments/image-49fac4af-6778-405f-ad10-cd875de7beb3.png)

**npm install - ReactOnAzure** - This task perform the analysis of React Packages compatible with Microsoft Azure, if show any error the process is aborted and the Developer need fix the source code. 

In **Use packages from this VSTS/TFS registry** is necessary fill with Package Management name. 


![image.png](/.attachments/image-1c209ee3-d67c-4feb-8149-a68f853de9d2.png)

Click the **Save** button to finish the settings.

# Configure Branch Policies

Configure this Build Definition in **Develop** Git repository in [Branch Policies](https://docs.microsoft.com/en-us/vsts/repos/git/branch-policies?view=vsts) on session **Build Validation**.

Select the **develop** repository

![image.png](/.attachments/image-89e19941-22e0-498b-a893-4312c715c7d6.png)

Choose **branch policies** option

![image.png](/.attachments/image-3c6becc6-a569-44e3-8b61-9a967ec455de.png)

Select **Build pipeline** and **Automatic** Trigger 

![image.png](/.attachments/image-e6c59bca-b0db-4725-b295-f846f02dd170.png)

![image.png](/.attachments/image-95dc0e98-672b-408e-9d05-facac3060391.png)

Allow **Enabled** option

![image.png](/.attachments/image-a2611ae5-b1e8-4570-91fe-b3a25b9031c9.png)