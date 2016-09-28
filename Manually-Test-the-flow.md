With all the OpenID connect setup, below are the steps to manually test

Require REST client

1. Simulate the request initiation by invoking the WSO2's oauth authorize end point using a REST client

    `https://ribbitupcoreos.southeastasia.cloudapp.azure.com:9445/oauth2/authorize?response_type=code&client_id=Id4JR1QApcBfzp5jDJ2vTI7InYUa&redirect_uri=http%3A%2F%2Flocalhost%3A9001%2Fcallback%3Fclient_name%3DWso2OidcBasicProfileClient&scope=openid&state=w0suT1hpIAer7k7n-OXhmuyKrvscmAwFyosXqitidFs&nonce=siatdCIfZkzCq0zOftNhmysqC0ClrWM-6bQ22j805qI`
    * response_type=code -> authorization_code OAuth2 mode
    * client id -> the SSO openID connect's client id setup in WSO2 IS
    * redirect_uri -> match the call back uri setup in WSO2 IS's SSO openID connect
    * scope = openid -> required by openId connect spec to indicate its openID connect authentication with OAuth2
    * state -> a random state value
    * nouce -> a random nounce value
1. This will lead to WSO2 IS prompt the login page same url with temporary move returned to caller

    `https://ribbitupcoreos.southeastasia.cloudapp.azure.com:9445/authenticationendpoint/login.do?client_id=Id4JR1QApcBfzp5jDJ2vTI7InYUa&commonAuthCallerPath=%2Foauth2%2Fauthorize&forceAuth=false&nonce=siatdCIfZkzCq0zOftNhmysqC0ClrWM-6bQ22j805qI&passiveAuth=false&redirect_uri=http%3A%2F%2Flocalhost%3A9001%2Fcallback%3Fclient_name%3DWso2OidcBasicProfileClient&response_type=code&scope=openid&state=w0suT1hpIAer7k7n-OXhmuyKrvscmAwFyosXqitidFs&tenantDomain=carbon.super&sessionDataKey=4992a1f4-7b1d-4720-b1e8-f3f47e403942&relyingParty=Id4JR1QApcBfzp5jDJ2vTI7InYUa&type=oidc&sp=ribbitup&isSaaSApp=false&authenticators=OpenIDConnectAuthenticator%3AGoogle+OpenID+Connect%3BBasicAuthenticator%3ALOCAL`
1. paste this url to web browser to display the login page, login using the google login
1. due to the call back url is invalid, the browser will show blank page with the call back url.

    `http://localhost:9001/callback?client_name=Wso2OidcBasicProfileClient&code=67483c618aca88612eeefb672b3b847d&state=w0suT1hpIAer7k7n-OXhmuyKrvscmAwFyosXqitidFs`
1. extract out the *code* value from the url and used to trigger the WSO2 IS OAuth2 token end point /oauth2/token with content-type = 'application/x-www-form-urlencoded'

    `POST https://ribbitupcoreos.southeastasia.cloudapp.azure.com:9445/oauth2/token?code=0446aab5cd0ae8595418409f9c983377&state=w0suT1hpIAer7k7n-OXhmuyKrvscmAwFyosXqitidFs&grant_type=authorization_code&client_secret=VSo5su1sBeVXQjWksbDOKexBTj4a&redirect_uri=http%3A%2F%2Flocalhost%3A9001%2Fcallback%3Fclient_name%3DWso2OidcBasicProfileClient&client_id=Id4JR1QApcBfzp5jDJ2vTI7InYUa`
   * use the same state, client_id, redirect_uri and client_secret
   * use grant_type = authorization_code
1. WSO2 IS will response with bearer token info

    `{
  "access_token": "7cd2923ed9a84a0005c36ad182afd771",
  "refresh_token": "213a4b04cf3600e69bdd918387f73b88",
  "scope": "openid",
  "id_token": "eyJhbGciOiJSUzI1NiJ9.eyJhdF9oYXNoIjoiM3REZG9wVlFNZ3AxZy02VXpMMFpQZyIsInN1YiI6IjExMDk4MjMyNDM2MzM2NjcyODUzNUBjYXJib24uc3VwZXIiLCJhdWQiOlsiSWQ0SlIxUUFwY0JmenA1akRKMnZUSTdJbllVYSJdLCJhenAiOiJJZDRKUjFRQXBjQmZ6cDVqREoydlRJN0luWVVhIiwiYXV0aF90aW1lIjoxNDcwMzgyNTc1LCJpc3MiOiJodHRwczpcL1wvcmliYml0dXBjb3Jlb3Muc291dGhlYXN0YXNpYS5jbG91ZGFwcC5henVyZS5jb206OTQ0NVwvb2F1dGgyXC90b2tlbiIsImV4cCI6MTQ3MDM4NjE3NSwibm9uY2UiOiJzaWF0ZENJZlprekNxMHpPZnROaG15c3FDMENscldNLTZiUTIyajgwNXFJIiwiaWF0IjoxNDcwMzgyNTc1fQ.qNwFIemcq-G9mKkzOhLhCKLJcsQd6PJwwYMqELgBwwmbwk_7qz1r9l71qHIljdejmFDR5qkekzLRFjHSFG2b36ENQPPdJYP0Sg9qYboE7-WiSsTj-BSRI_rRsCz9pJa6ZDddI497wM7eyuDH17geW5SuCOiWSGPCjs-jXtjwnkGD9Vew0QLhkBmGKzGHXEa7kZTtg7c_eKnoDRS6s4yzCivz1ZT026_iP3PGiqyvudNT-QZCQrjbDNx7luyJXWFLOH8r672Ub5ZpJXBPw-ocsXGIJOfnYtz2CbWmGm8KgYIoFBYdDB289c56SO5RsNJM0Yu_DZvNastV39kETokn5A",
  "token_type": "Bearer",
  "expires_in": 3600
}`
1. The **access_token** is the bearer token
1. Invoke WSO2 IS userinfo endpoint to retrieve the user info using the bearer token
    
    `GET https://ribbitupcoreos.southeastasia.cloudapp.azure.com:9445/oauth2/userinfo?schema=openid`
 
    `header: Authorization: Bearer 7cd2923ed9a84a0005c36ad182afd771`