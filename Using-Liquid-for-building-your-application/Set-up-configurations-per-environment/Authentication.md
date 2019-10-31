| [Main](/About-Liquid) > [Using Liquid for building your application](/Using-Liquid-for-building-your-application) > [Set up configuration per environment](/Using-Liquid-for-building-your-application/Set-up-configurations-per-environment) > Authentication |
|----|

Configure the authentication server to use:

##On the back-end:

```
  "Auth": {
    "Authority": "https://login.microsoftonline.com/tfp/tenant/policy/v2.0/"
  },

```
Where:
- **[Auth.Authority]**: The address of the JWT issuer for using in double check by the microservice.

##On the front-end:

```
   Auth: {
      Host: 'https://login.microsoftonline.com/foo/oauth2'
   }
```
Where:
- **[Auth.Host]**:  The address of the OAuth2 authorization host.

