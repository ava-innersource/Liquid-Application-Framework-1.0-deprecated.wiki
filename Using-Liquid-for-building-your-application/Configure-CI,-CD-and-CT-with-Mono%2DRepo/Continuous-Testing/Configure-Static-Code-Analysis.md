| [Main](/About-Liquid) >[Using Liquid for building your application](/Using-Liquid-for-building-your-application)> [Using Liquid for building your application](/Using-Liquid-for-building-your-application) > [Configure CI, CD and CT with Mono-Repo](/Using-Liquid-for-building-your-application/Configure-CI,-CD-and-CT-with-Mono%2DRepo) > [Continuous Testing](/Using-Liquid-for-building-your-application/Configure-CI,-CD-and-CT-with-Mono%2DRepo/Continuous-Testing) > Configure Static Code Analysis|
|----|


#Overview

The Liquid was configured with Sonar Cloud, this tool perform Code Analysis through rules e profiles predefined.

#Prerequesites

## Integrate Visual Studio Team Services with SonarCloud

This [documentation](https://docs.microsoft.com/en-us/labs/devops/sonarcloudlab/) explain procedures to configure the Sonar Cloud to provide metrics of Code Analisys Static during Pull Request and Build tasks. 
 
#Configure Build Pipeline with Sonar Cloud

Note: Before configure de Pipeline, the procedures of prerequisites would is realized, because this configuration depends of Endpoint created.

Note: This task must be configured before task build.   

**SonarCloud Service Endpoint:** Endpoint created in VSTS with access in Sonar Cloud.  
**Organization:** Organization provisioned on SonarCloud during configuration of Endpoint. 
**Project Key:** Project identificator of SonarCloud with storage metrics. 
**Project Name:** Friendly name of Project Key

 ![image.png](/.attachments/image-d8cf03de-a5f8-4d23-adc5-0b52411c196d.png)

 ![image.png](/.attachments/image-ad78a1d2-539a-4aa9-905c-224f249977d8.png)

**Run Code Analysis** -  After build of Solutions, this task will analyze the source code based in rules and profiles of Sonar Cloud.  

 ![image.png](/.attachments/image-b07c4234-0f97-46b8-8434-efadad2ba280.png)

**Publish Quality Gate Result** - this step publish the metrics on Sonar Cloud which can be accessed by Sonar Cloud with link on build definition. 

 ![image.png](/.attachments/image-1efcf617-85da-45cb-827b-71f656eb27f0.png)

