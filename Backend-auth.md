## How to get authorized to use restricted endpoints

Best way to test endpoint is to use [Postman](https://www.postman.com/) and following swagger doc that provides example data.  
  
Before You can test backend API it is needed to create database.  
You can do so by executing following command in LocStatsBackendApi directory:  
`dotnet ef database update` (if missing tools do `dotnet tool install --global dotnet-ef`)

### Steps
1. Either:
    - Register new user by sending data in body to `/api/Auth/Register` endpoint  
    or
    - Login existing user by sending data in body to `/api/Auth/Login` endpoint  

    Those endpoints accept only body data, so in postman send POST request with body raw data set to JSON
2. From step 1 You will either get token or a list of errors.  
   Now You can send this token with request to restricted endpoint to have access to it.  
   In order to do so You add `Authorization` key to header with value containing: `Bearer <Your Token Here>`

Token claims can be viewed here: https://jwt.io/  
And can be verified with secret `DevelopmentKeyChangeInProduction` (only in development, cloud has its own)

### Refresh token

Along with token backend also sends refresh token, which is used to generate new token after expiration of previous one.  
To refresh expired token send token and refresh token to `/api/Auth/RefreshToken` endpoint.  
To know whether token has expired, check its "exp" value in claim.