| [Main](/About-Liquid) > [Using Liquid for building your application](/Using-Liquid-for-building-your-application) > Secure the APIs |
|----|

Liquid encapsulates the activation and [bypass](/Using-Liquid-for-building-your-application/Mock-authentication) of authentication of the interfaces of a microservice.

By simply activating the workbench, OAuth authentication takes place [as previously configured](/Using-Liquid-for-building-your-application/Set-up-configurations-per-environment/Authentication).
```
Startup.cs
-------------------------------------------------------------------------------

public void ConfigureServices(IServiceCollection services)
{
   ...
   
    services.AddWorkBench(Configuration); // This automatically activates OAuth security
}

public void Configure(IApplicationBuilder app, IHostingEnvironment env)
{
   ....

    app.UseWorkBench(Configuration); // This automatically activates OAuth security;
}
```

#Synchronous calls (via REST)
Then controllers get secured in standard way.

```
[Authorize]
public class InvoiceController : LightController
{
   ...
}
```

| See how this is done in [Liquid Hotel360]() sample application.|
|:---|

#Asynchronous messages (via Message Bus)
And workers can also be secured.

    
```
[Authorize(Policy = "AtLeast21")] 
[Queue("invoices", 1)]
public void ProcessInvoice(InvoiceMessage msg)
{
   ...
}
```

| See how this is done in [Liquid Hotel360]() sample application.|
|:---|
