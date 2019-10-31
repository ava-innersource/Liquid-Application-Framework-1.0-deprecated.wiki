| [Main](/About-Liquid) >[Using Liquid for building your application](/Using-Liquid-for-building-your-application)> [Using Liquid for building your application](/Using-Liquid-for-building-your-application) > [Configure CI, CD and CT with Mono-Repo](/Using-Liquid-for-building-your-application/Configure-CI,-CD-and-CT-with-Mono%2DRepo) > Continuous Integration|
|----|

This topic explain the concepts to configure the continuous integration process through build tasks based in Git Flow model.

#Basic Concepts to configure build tasks and release in VSTS

This [documentation](https://docs.microsoft.com/en-us/vsts/pipelines/get-started-designer?view=vsts&tabs=new-nav) explains how to configure a simple build and release in vsts.

# Prepare Continuous Integration
1. [Configure Continuous Integration for .Net Core application from Feature to Develop](/Using-Liquid-for-building-your-application/Configure-CI,-CD-and-CT-with-Mono%2DRepo/Continuous-Integration/Configure-Liquid-CI-for-.Net-Core-from-Feature-to-Develop)  
1. [Configure Continuous Integration for Angular and React application from Feature to Develop](/Using-Liquid-for-building-your-application/Configure-CI,-CD-and-CT-with-Mono%2DRepo/Continuous-Integration/Configure-Liquid-CI-for-Angular-and-React-application-from-Feature-to-Develop)
1. [Configure Continuous Integration for .Net Core application from Release to Master](/Using-Liquid-for-building-your-application/Configure-CI,-CD-and-CT-with-Mono%2DRepo/Continuous-Integration/Configure-Liquid-CI-for-.Net-Core-application-from-Release-to-Master)  
1. [Configure Continuous Integration for Angular and React application from Release to Master](/Using-Liquid-for-building-your-application/Configure-CI,-CD-and-CT-with-Mono%2DRepo/Continuous-Integration/Configure-Liquid-CI-for-Angular-and-React-application-from-Release-to-Master)
1. [Configure automatic Pull Request from Master to Develop](/Using-Liquid-for-building-your-application/Configure-CI,-CD-and-CT-with-Mono%2DRepo/Continuous-Integration/Configure-Liquid-automatic-Pull-Request-from-Master-to-Develop)


#Monorepo

The Liquid Smart Hotel application uses the [Monorepo](https://gomonorepo.org/) concept that simplifies the organization of the microservices, the continuous integration process compiles only the delta changes of Developer, without the need to compile the entire application.




