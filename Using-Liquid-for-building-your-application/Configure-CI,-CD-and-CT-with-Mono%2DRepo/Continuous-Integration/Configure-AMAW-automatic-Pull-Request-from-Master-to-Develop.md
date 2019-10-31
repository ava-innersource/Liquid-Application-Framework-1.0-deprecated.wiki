| [Main](/About-Liquid) >[Using Liquid for building your application](/Using-Liquid-for-building-your-application)> [Using Liquid for building your application](/Using-Liquid-for-building-your-application) > [Configure CI, CD and CT with Mono-Repo](/Using-Liquid-for-building-your-application/Configure-CI,-CD-and-CT-with-Mono%2DRepo) > [Continuous Integration](/Using-Liquid-for-building-your-application/Configure-CI,-CD-and-CT-with-Mono%2DRepo/Continuous-Integration) > Configure Liquid automatic Pull Request from Master to Develop|
|----|


# Configure Build Pipeline

1. The first step consist in create a build task importing JSON File or template in VSTS.


# Importing JSON File

Click on **+Import** Button e choose your template file with JSON Format.

 ![image.png](/.attachments/image-03599d35-4737-4ce8-bbd6-c04428100d55.png)

After select the JSON File, click on import button

 ![image.png](/.attachments/image-a2ce9bf6-0f03-4989-adb3-7a1acd7d4e36.png)

# Create a Build Pipeline From VSTS Template

Another option is the creation build task through a VSTS Template. 

Click on **+New** button.

 ![image.png](/.attachments/image-36ad14ca-2a9b-4f95-9dc2-76a464b90b99.png)

Choose a template **Liquid_PullRequest_MasterOnDevelop**

 ![image.png](/.attachments/image-b3e6217c-da8e-4560-8a22-f61367201461.png)


1.  Modify the pipeline name to **Liquid_PullRequest_MasterOnDevelop** or other name of your preference. 
1. Choose the Repository with Liquid.


 ![image.png](/.attachments/image-83eb4ef3-0272-4f5a-9e34-737ddec75f78.png)

In **Agent Pool,** select the option **<inherit from pipeline>**

In **Additional Options**, enable the option **Allow scripts to access the OAuth token**. This option allow the Powershell perform tasks integrated with Git and VSTS.


 ![image.png](/.attachments/image-16616fb7-0846-4cd8-92c6-f64590ca0d84.png)

 ![image.png](/.attachments/image-8dfa6e85-51e8-4a17-8e7a-8fa270f2eeab.png)

Access the session **Pipeline Variables** and change the variable **branchtarget**,  this variable receive the name branch target which is responsible to receive the automatic pull request from master.


 ![image.png](/.attachments/image-d7d63f5b-859b-426a-952e-67b16221454b.png)

Allow **Enable Continuous Integration**.

![image.png](/.attachments/image-6e28c149-4d26-4466-a18c-6046028f172b.png)