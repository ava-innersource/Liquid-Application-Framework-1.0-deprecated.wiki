| [Main](/About-Liquid) >[Using Liquid for building your application](/Using-Liquid-for-building-your-application)> [Using Liquid for building your application](/Using-Liquid-for-building-your-application) > [Configure CI, CD and CT with Mono-Repo](/Using-Liquid-for-building-your-application/Configure-CI,-CD-and-CT-with-Mono%2DRepo) > [Continuous Delivery](/Using-Liquid-for-building-your-application/Configure-CI,-CD-and-CT-with-Mono%2DRepo/Continuous-Delivery) > Configure Release for Liquid Smart Hotel|
|----|


#Configure Release to Liquid Smart Hotel

Click the **+ New** Button and select the **Import pipeline** option.

 ![image.png](/.attachments/image-decd4e52-6cc4-43fe-a97d-7a0fae0e281e.png)


Select the **Release_LiquidSmartHotel.json** template file.

![image.png](/.attachments/image-9df54d44-0a9d-4882-b2ea-8b43cea58cca.png)

After template imported, is requerid configure the pipeline.

You can change the pipeline name.  

![image.png](/.attachments/image-a1a5e2b1-af2c-44db-b199-67011a7ca339.png)

#Configure Pipeline with Docker Compose

This pipeline Is responsible to compile the Docker Images with settings of application and publish the images in Azure Container Registry, which will be used by Kubernetes.

In **Docker Compose,** Click the **"!"** Button to configure the approvers. 

![image.png](/.attachments/image-2ed0213a-0cd1-445c-8e3d-03e040a0db7e.png)

Select the **Approvers**. 

![image.png](/.attachments/image-91505b11-4b9b-4193-b417-f5f30151ae94.png)

In Agent Phase, select **Hosted VS2017** in Agent pool.

![image.png](/.attachments/image-ce770b6b-03e0-4a86-90e4-81a32243e4e1.png)

**Docker Compose-Build**: this step compile the docker compose file to generate the Docker Images, select this task and fill the fields below:

**Container Registry Type:**  Azure Container Registry
**Azure Subscription:** Inform your Azure Subscription previous configured in VSTS Endpoint. 
**Azure Container Registry:** Inform your ACR Name configure on Microsoft Azure within Azure Subscription. 
**Docker Compose File:** Choose you docker compose file with settings of Docker Images.


![image.png](/.attachments/image-3aa96b23-5509-4ac0-a494-99763043f594.png)


![image.png](/.attachments/image-0d116bd8-e2b7-4ca8-a9a8-ec6b87518c04.png)


**Docker Compose-Push**: if the task above has been completed with successfully, this step will push the Docker Images on Azure Container Registry, select this task and fill the fields below:

**Container Registry Type:**  Azure Container Registry
**Azure Subscription:** Inform your Azure Subscription previous configured in VSTS Endpoint. 
**Azure Container Registry:** Inform your ACR Name configure on Microsoft Azure within Azure Subscription. 
**Docker Compose File:** Choose you docker compose file with settings of Docker Images.

![image.png](/.attachments/image-63626e98-18d6-43d0-841a-604356d9354f.png)

![image.png](/.attachments/image-87bb3041-cbb7-4fff-8f49-d877c6d3608c.png)

#Configure pipeline with Kubernetes

This pipeline is responsible to apply the Docker Images on Kubernetes hosted in Microsoft Azure, in our example, we are using three environments: Integration, Quality and Production, the settings below must be aplied in each environment. 

In **Integration - k8s**, Click the **"!"** Button to configure the approvers. 


In **Quality- k8s**, Click the **"!"** Button to configure the approvers. 


In **Production- k8s**, Click the **"!"** Button to configure the approvers. 


![image.png](/.attachments/image-61a838bf-d136-48a5-aa72-f910dbd5827e.png)

Select the **Approvers**. 

![image.png](/.attachments/image-91505b11-4b9b-4193-b417-f5f30151ae94.png)

Select the task **kubectl apply** and configure the path of yaml file with Kubernetes settings.

![image.png](/.attachments/image-567d4348-98ad-4a0a-94b9-ca3a77a18f2b.png)

![image.png](/.attachments/image-ed9d87c3-ddb0-4573-b836-9e5c2f281c99.png)

#Configure pipeline with Api Management 

This pipeline is responsible to extract data with services active in Kubernetes and publish APIs with policy, in our example, we are using three environments: Integration, Quality and Production, the settings below must be aplied in each environment. 

In **Integration - API Management**, Click the **"!"** Button to configure the approvers. 


In **Quality - API Management**, Click the **"!"** Button to configure the approvers. 


In **Production - API Management**, Click the **"!"** Button to configure the approvers. 

![image.png](/.attachments/image-d3d6a11f-8f2d-4038-b5c8-d85b2e35dff8.png)

Select the **Approvers**. 

![image.png](/.attachments/image-91505b11-4b9b-4193-b417-f5f30151ae94.png)

In Agent Phase, select **Hosted VS2017** in Agent pool. 

![image.png](/.attachments/image-d4f47b9d-494c-4386-acb4-64e283f02e55.png)

Select the **Variables** tab and fill the fields below:

**apiMngtName:** Api Management Services name configured in Microsoft Azure. 
**ApiMngtGrp:** Azure Resource Group name configured in API Management. 
**Apipolicypath:** Path of XML file with content of API policy.
**apiprt:** Protocol used in prefix of URL. Eg.: HTTP or HTTPS.
**ApiSwgLoc:** Suffix of URL with path of Swagger.
**k8s_service:** this value is null because these variables is used by integration of tasks in Agent Release. 
**VSTSApi**: this value is null because these variables is used by integration of tasks in Agent Release. 
**VSTSIP:** this value is null because these variables is used by integration of tasks in Agent Release. 

![image.png](/.attachments/image-8fd4a19c-83a2-4b69-ad00-b48b4c4a0daa.png)

**kubectl get** -  this task is responsible to discovery the services active in Kubernetes and generate the informations within JSON file, the fields below is required to be filled. 

![image.png](/.attachments/image-93fae679-4590-450f-9100-049efb9c51e4.png)

**Display name:** Friendly task name
**Kubernetes service connection:** Azure Kubernetes Endpoint configured previous in VSTS Endpoint. 
**Namespace:**
**Commands \ Command:** Select **get** command.
**Commands \ Arguments:**  Type **services** in Arguments field.

![image.png](/.attachments/image-ca522fa7-36e7-40a4-8fea-2e8c2bf5176a.png)

**Prepare variables from kubectl JSON** - this task contain a powershell script with preparation of variables to call the script responsible to import de APIs with policy to Api Management hosted in Microsoft Azure. 

![image.png](/.attachments/image-c2a20afb-6a01-44c3-a201-a018814cf19a.png)

**Import APIs with policy** - this step import the APIs with policies extracted by kubernetes.

![image.png](/.attachments/image-cbca6ceb-3702-48ce-b82b-37960b86d139.png)

Cilck the **Save** Button to Finish the settings.

![image.png](/.attachments/image-03dce819-5f72-46d0-8310-26eb7846c239.png)
