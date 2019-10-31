
| [Main](/About-Liquid) >[Using Liquid for building your application](/Using-Liquid-for-building-your-application)> [Using Liquid for building your application](/Using-Liquid-for-building-your-application) > [Configure CI, CD and CT with Mono-Repo](/Using-Liquid-for-building-your-application/Configure-CI,-CD-and-CT-with-Mono%2DRepo) > [Continuous Delivery](/Using-Liquid-for-building-your-application/Configure-CI,-CD-and-CT-with-Mono%2DRepo/Continuous-Delivery) > Configure Liquid Release to Nuget Package|
|----|



#Configure Release to Nuget Package

click in **+ New** Button and select the **Import pipeline** option.

 ![image.png](/.attachments/image-decd4e52-6cc4-43fe-a97d-7a0fae0e281e.png)

Select the **Release_Liquid_Nuget_Push.json** template file.

 ![image.png](/.attachments/image-1a240c07-32ec-48ef-b5fa-17be142584bc.png)


After template imported, is necessary configure the pipeline.

You can change the pipeline name. 


 ![image.png](/.attachments/image-557f6f2d-7b25-419b-86c1-85a0e2f1e1fa.png)



 ![image.png](/.attachments/image-f48ba06b-5ef9-4523-9224-7629ba934caa.png)

Select the approvals item, and include the approvers.


 ![image.png](/.attachments/image-b2ada264-3c99-452f-9a28-8d9548eba8bd.png)

In **Target Feed** is necessary fill with Package Management name. 

 ![image.png](/.attachments/image-b2619528-787d-420e-b408-4a4a0e88087c.png)


 ![image.png](/.attachments/image-1c262b02-8590-48c0-987b-a62ab0f82aa0.png)

**Agent Pool** - the template is configured with **Hosted VS2017**.


 ![image.png](/.attachments/image-a469b1af-35f5-482e-a276-e05af76555de.png)

After all adjusts, click in **Save** Button.

 ![image.png](/.attachments/image-4f20c2e5-6f29-4885-95c6-61e40aadfbcf.png)
