
Sequence Diagram:
![Sequence Diagram](https://github.com/mkwong04/pac4jOpenIDConnectWSO2IS51/wiki/img/Pac4jOpenIDConnectWso2.jpeg)

## Samples:

### Step 17: Pac4j OpenId Connet Client (Wso2OicdBasicProfileClient) redirect to WSO2 for Authentication

`303 See Others`

`https://ribbitupcoreos.southeastasia.cloudapp.azure.com:9445/oauth2/authorize?response_type=code&client_id=Id4JR1QApcBfzp5jDJ2vTI7InYUa&redirect_uri=http%3A%2F%2Flocalhost%3A9001%2Fcallback%3Fclient_name%3DWso2OidcBasicProfileClient&scope=openid&state=w0suT1hpIAer7k7n-OXhmuyKrvscmAwFyosXqitidFs&nonce=siatdCIfZkzCq0zOftNhmysqC0ClrWM-6bQ22j805qI`

* WSO2 IS's endpoint : /oauth2/authorize

* using OAuth2 grant type "Authorization Code" (response_type=code)

* using registered oauth2 client id configured in WSO2 (client_id=Id4JR1QApcBfzp5jDJ2vTI7InYUa)

* providing the redirect url (this is the callback url and must match the callBack Url of application settings configured in WSO2 IS)

* specify authorizatiton scope using openId (scope=openid)

* generate and supply a state value (state=...)

* generate and supply a nouce value (nouce=...)

### Step 19: WSO2 IS response with a redirect request to WSO2 login page

`302 Found`

`https://ribbitupcoreos.southeastasia.cloudapp.azure.com:9445/authenticationendpoint/login.do?client_id=Id4JR1QApcBfzp5jDJ2vTI7InYUa&commonAuthCallerPath=%2Foauth2%2Fauthorize&forceAuth=false&nonce=siatdCIfZkzCq0zOftNhmysqC0ClrWM-6bQ22j805qI&passiveAuth=false&redirect_uri=http%3A%2F%2Flocalhost%3A9001%2Fcallback%3Fclient_name%3DWso2OidcBasicProfileClient&response_type=code&scope=openid&state=w0suT1hpIAer7k7n-OXhmuyKrvscmAwFyosXqitidFs&tenantDomain=carbon.super&sessionDataKey=f401d78a-55e7-4bd1-8b70-2e75f7c7c4ed&relyingParty=Id4JR1QApcBfzp5jDJ2vTI7InYUa&type=oidc&sp=ribbitup&isSaaSApp=false&authenticators=BasicAuthenticator:LOCAL`

* web browser will redirect to hit WSO2 authentication end point which will return a login page

### Step 24: WSO2 IS authentication endpoint return a redirect response back to oauth2 authorize endpoint

`302 Found`

`https://ribbitupcoreos.southeastasia.cloudapp.azure.com:9445/oauth2/authorize?sessionDataKey=a859bf7e-6629-46e3-b427-baf24c892920`

* Web browser redirect to WSO2 IS oauth2 authorize endpoint with sessionDataKey

### Step 26: WSO2 IS oauth2 endpoint response with redirect request to Relying party call back Url

`302 Found`

`http://localhost:9001/callback?client_name=Wso2OidcBasicProfileClient&code=363792c902c7bececee037c9e899de8c&state=w0suT1hpIAer7k7n-OXhmuyKrvscmAwFyosXqitidFs`

* Pac4j call back locate the client and invoke getCredentials and getUserProfiles based on the access code (code=363792c902c7bececee037c9e899de8c) returned

* the client make use of the access code, invoke WSO2 IS's /oauth2/token endpoint to obtain the token 

Example: POST https://{WSO2 IS}/oauth2/token?{query}
content-type: application/x-www-form-urlencoded

Sample query

`code=363792c902c7bececee037c9e899de8c&grant_type=authorization_code&client_secret=VSo5su1sBeVXQjWksbDOKexBTj4a&redirect_uri=http%3A%2F%2Flocalhost%3A9001%2Fcallback%3Fclient_name%3DWso2OidcBasicProfileClient&client_id=Id4JR1QApcBfzp5jDJ2vTI7InYUa`

* OAuth2 client secret, client id and the access code are used in the token request query 

### Step 46: Pac4j callback handling pass redirect to the requested restricted resource url (/dashboard)

`303 See Others`

`http://localhost:9001/dashboard`

* This time the profile is present and authorized, so forward to the requested resource.
