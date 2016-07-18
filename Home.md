
Sequence Diagram:
![Sequence Diagram](https://github.com/mkwong04/pac4jOpenIDConnectWSO2IS51/wiki/img/Pac4jOpenIDConnectWso2.jpeg)

## Samples:

### Step 17:

303 See Others

https://ribbitupcoreos.southeastasia.cloudapp.azure.com:9445/oauth2/authorize?response_type=code&client_id=Id4JR1QApcBfzp5jDJ2vTI7InYUa&redirect_uri=http%3A%2F%2Flocalhost%3A9001%2Fcallback%3Fclient_name%3DWso2OidcBasicProfileClient&scope=openid&state=w0suT1hpIAer7k7n-OXhmuyKrvscmAwFyosXqitidFs&nonce=siatdCIfZkzCq0zOftNhmysqC0ClrWM-6bQ22j805qI

### Step 19:

302 Found

https://ribbitupcoreos.southeastasia.cloudapp.azure.com:9445/authenticationendpoint/login.do?client_id=Id4JR1QApcBfzp5jDJ2vTI7InYUa&commonAuthCallerPath=%2Foauth2%2Fauthorize&forceAuth=false&nonce=siatdCIfZkzCq0zOftNhmysqC0ClrWM-6bQ22j805qI&passiveAuth=false&redirect_uri=http%3A%2F%2Flocalhost%3A9001%2Fcallback%3Fclient_name%3DWso2OidcBasicProfileClient&response_type=code&scope=openid&state=w0suT1hpIAer7k7n-OXhmuyKrvscmAwFyosXqitidFs&tenantDomain=carbon.super&sessionDataKey=f401d78a-55e7-4bd1-8b70-2e75f7c7c4ed&relyingParty=Id4JR1QApcBfzp5jDJ2vTI7InYUa&type=oidc&sp=ribbitup&isSaaSApp=false&authenticators=BasicAuthenticator:LOCAL

### Step 24:

302 Found

https://ribbitupcoreos.southeastasia.cloudapp.azure.com:9445/oauth2/authorize?sessionDataKey=a859bf7e-6629-46e3-b427-baf24c892920

### Step 26:

302 Found

http://localhost:9001/callback?client_name=Wso2OidcBasicProfileClient&code=363792c902c7bececee037c9e899de8c&state=w0suT1hpIAer7k7n-OXhmuyKrvscmAwFyosXqitidFs

### Step 28:

303 See Others

http://localhost:9001/dashboard
