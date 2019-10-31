| [Main](/About-Liquid) >[Using Liquid for building your application](/Using-Liquid-for-building-your-application)> [Using Liquid for building your application](/Using-Liquid-for-building-your-application) > [Configure CI, CD and CT with Mono-Repo](/Using-Liquid-for-building-your-application/Configure-CI,-CD-and-CT-with-Mono%2DRepo) > [Continuous Integration](/Using-Liquid-for-building-your-application/Configure-CI,-CD-and-CT-with-Mono%2DRepo/Continuous-Integration) > Configure Liquid CI for .Net Core from Feature to Develop|
|----|


This topic explain the procedures to configure the Continuous Integration through build task for .Net Core components.

# Configure a Pipeline Task

The first step is to create a build task by importing the Json file or template into VSTS.


# Importing JSON File

Click the**+Import** Button e choose your template file with JSON Format.

 ![image.png](/.attachments/image-20db2b78-64b2-49f2-af17-b4f439cbc89d.png)

After selecting the JSON file, click the **Import** button

 ![image.png](/.attachments/image-df64ed7d-30a0-43db-b40d-b148dd3908fd.png)



# Create a Build Task From VSTS Template
 
Another option is to create the build task by using a VSTS Template.

Click the **+New** button.

 ![image.png](/.attachments/image-20db2b78-64b2-49f2-af17-b4f439cbc89d.png)

Choose a template. 

 ![image.png](/.attachments/image-00eeec3e-ad9e-49a3-8d33-2f7931261a41.png)

# Configuring Build Task to .Net Core components

Modify the pipeline name to **Liquid_Build_.Net_Core_PR_FeatureOnDevelop** or other name of your choice. 

Choose the Repository with Liquid.

 ![image.png](/.attachments/image-0491207d-d8c2-4a10-999c-04d2549576cc.png)

In **Agent Pool,** select the option **<inherit from pipeline>**

![image.png](/.attachments/image-2c4b45fa-2800-4e32-b44f-698dad70e6a2.png)

Click the **Save** button to finalize the settings.

# Configure the Branch Policies

Configure this Build Definition in **Develop** Git repository in [Branch Policies](https://docs.microsoft.com/en-us/vsts/repos/git/branch-policies?view=vsts) on session **Build Validation**.

Select the **develop** repository.

![image.png](/.attachments/image-89e19941-22e0-498b-a893-4312c715c7d6.png)

Choose **branch policies** option.

![image.png](/.attachments/image-3c6becc6-a569-44e3-8b61-9a967ec455de.png)

Select **Build pipeline** and **Automatic** Trigger 

![image.png](/.attachments/image-e6c59bca-b0db-4725-b295-f846f02dd170.png)

![image.png](/.attachments/image-95dc0e98-672b-408e-9d05-facac3060391.png)

Allow **Enabled** option

![image.png](/.attachments/image-a2611ae5-b1e8-4570-91fe-b3a25b9031c9.png)