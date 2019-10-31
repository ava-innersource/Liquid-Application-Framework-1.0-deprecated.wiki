
| [Main](/About-Liquid) >[Using Liquid for building your application](/Using-Liquid-for-building-your-application)> [Using Liquid for building your application](/Using-Liquid-for-building-your-application) > [Configure CI, CD and CT with Mono-Repo](/Using-Liquid-for-building-your-application/Configure-CI,-CD-and-CT-with-Mono%2DRepo) > [Continuous Delivery](/Using-Liquid-for-building-your-application/Configure-CI,-CD-and-CT-with-Mono%2DRepo/Continuous-Delivery) > Configure Liquid Release to NPM Packages|
|----|

#Configure Release to NPM Packages

click in **+ New** Button and select the **Import pipeline** option.

 ![image.png](/.attachments/image-5d6f61d0-201d-41e3-a5ba-06312bc1609e.png)

Select the **Release_Liquid_NPM_Package.json** template file.

 ![image.png](/.attachments/image-731c251d-a6a5-4b68-8661-3039a3d57e7b.png)

After template imported, is necessary configure the pipeline.

You can change the pipeline name.  

 ![image.png](/.attachments/image-861d42c9-19e4-4fc9-a9e5-2ea3df3aa27f.png)


 ![image.png](/.attachments/image-8fb6909b-1030-454c-bcf2-158c341d1c34.png)


Select the approvals item, and include the approvers. 

 ![image.png](/.attachments/image-11969d51-f77f-4234-94a8-6696247b0ce7.png)

**Agent Pool** - the template is configured with **Hosted VS2017**.

 ![image.png](/.attachments/image-b89f1427-57e4-40d9-a9ff-c858ca53c676.png)

 ![image.png](/.attachments/image-85ee5b01-0ce8-49c3-900b-ed05e4e8ea5c.png)

**Move files to Default Working Directory** - This job move the file to source directory of Release. 

 ![image.png](/.attachments/image-b51fbb76-bde0-406b-86ce-c0fa18cbd2de.png)

 ![image.png](/.attachments/image-7485fdf2-c67d-45f5-bc6f-a54236ee3c2d.png)

**Extract files** - Extract the source code to next steps perform the NPM Install and Publish. 

 ![image.png](/.attachments/image-eb2d9a25-346a-4b79-8bf2-0782e24caa64.png)

 ![image.png](/.attachments/image-31318c6e-241c-4ceb-b17a-b3c319e3e0ca.png)

**npm install - Angular** - This task perform the analysis of Angular Packages, if show any error the process is aborted and the Developer need fix the source code. 

In **Use packages from this VSTS/TFS registry** is necessary fill with Package Management name. 

 ![image.png](/.attachments/image-66ec17f4-0827-4198-bab7-3b212a4b1801.png)



 ![image.png](/.attachments/image-b6224917-d8a9-48f8-8e02-2856e8714fab.png)

**npm publish - Angular** - This task perform the publish of Angular Packages, 

In **Use packages from this VSTS/TFS registry** is necessary fill with Package Management name. 


 ![image.png](/.attachments/image-1e3ce1a9-a17c-4b0c-815a-cb342a9ef669.png)




 ![image.png](/.attachments/image-edc5fdfa-1a07-43df-a09f-a3ccf2d6718a.png)

**npm install - AngularOnAzure** - This task perform the analysis of Angular Packages compatible with Microsoft Azure, if show any error the process is aborted and the Developer need fix the source code. 

In **Use packages from this VSTS/TFS registry** is necessary fill with Package Management name. 


 ![image.png](/.attachments/image-b6fc41b4-7d86-47ea-8fa2-05f601a62004.png)



 ![image.png](/.attachments/image-0e3171ba-3c9f-4d43-86f7-ea6ffa308399.png)

**npm publish - AngularOnAzure** - This task perform the publish of Angular Packages compatible with Microsoft Azure, 

In **Use packages from this VSTS/TFS registry** is necessary fill with Package Management name. 
 ![image.png](/.attachments/image-7e9bf7b8-6d4c-4dbe-9d79-07bfa41b148b.png)


 ![image.png](/.attachments/image-d27e3b57-a056-47cb-9d8a-95e81292dfaf.png)
**npm install - React** - This task perform the analysis of React Packages, if show any error the process is aborted and the Developer need fix the source code. 

In **Use packages from this VSTS/TFS registry** is necessary fill with Package Management name. 

 ![image.png](/.attachments/image-0c035b79-c906-4d99-a7a4-c695e0923d34.png)

 ![image.png](/.attachments/image-86b852b6-2380-438b-b7ab-32d4e7d76462.png)
**npm publish - React** - This task perform the publish of React Packages, 

In **Use packages from this VSTS/TFS registry** is necessary fill with Package Management name. 

 ![image.png](/.attachments/image-44d2e85e-71ac-4418-bb78-b9975577acca.png)

 ![image.png](/.attachments/image-6dffb76e-d982-498d-a31c-8a9d3659df4b.png)

**npm install - ReactOnAzure** - This task perform the analysis of React Packages compatible with Microsoft Azure, if show any error the process is aborted and the Developer need fix the source code. 

In **Use packages from this VSTS/TFS registry** is necessary fill with Package Management name. 

 ![image.png](/.attachments/image-42e3e847-1a90-4414-a3fb-558435baf9a5.png)

 ![image.png](/.attachments/image-0e5fb59b-5b44-458d-abf9-2e11ea191d57.png)

**npm publish - AngularOnAzure** - This task perform the publish of React Packages compatible with Microsoft Azure, 

In **Use packages from this VSTS/TFS registry** is necessary fill with Package Management name. 

 ![image.png](/.attachments/image-608b6bd0-5475-4d7a-8fa0-e355de7ef9ea.png)

 ![image.png](/.attachments/image-bc2a810f-5cdc-4a16-92bd-4cd1046676a4.png)

After all adjusts, click in **Save** Button.

 ![image.png](/.attachments/image-87c195c3-93b2-49ae-a236-a64892ee7f22.png)