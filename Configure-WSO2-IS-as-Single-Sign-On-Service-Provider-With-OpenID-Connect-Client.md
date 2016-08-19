## Setting Single Sign On Service Provider ##
----
1. Login to WSO2 IS management console https://{WSO2 IS Host}:{port}/carbon
`e.g. URL: https://ribbitupcoreos.southeastasia.cloudapp.azure.com:9445/carbon`
1. Under **Main** -> **Identity** -> **Service Provider** -> **Add**
1. Provide a Service Provider Name (e.g. Ribbitup), click **Register**
1. Expand the **Inbound Authentication Configuration**
1. Expand the **OAuth/OpenID Connect Configuration** sub section and click **Configure** link
    1. Select **2.0** for **OAuth Version**
    1. Enter the *Callback Url* value (This is the callback url where redirect will hit to Web application implementing the openID connect's authentication endpoint. e.g. http://{ribbitupweb}:9001/callback?client_name=Wso2OidcBasicProfileClient)
    1. Check at least the following for **Allowed Grant Types**
        * **Code** for authorization_code 
        * **Password** for form
    1. Click **Add**
    1. Note down the value for **OAuth Client Key** and **OAuth Client Secret**
1. We will configure the **Local & Outbound Authentication Configuration** section later.

## Adding Other OpenID Connect Identity Provider as Authenticator ##
----
### i) Setting up Google OpenID Connect Identity Provider ###
----

First create Google OAuth 2.0

1. Login to Google API Developers (e.g. https://console.developers.google.com/apis )
1. Click **Credentials** to load the Credentials page
1. Under the Credentials page, at the **Credentials** tab, Click on the **Create credentials** drop down and select **OAuth ClientID**
1. Click **Web Application** as application type
1. Provide a name for the Web Client (e.g. WSO2 IS Client)
1. Provide the redirect URI value at **Authorized redirect URIs** (this will be the WSO2 IS's common auth endpoint, e.g. https://ribbitupcoreos.southeastasia.cloudapp.azure.com:9445/commonauth )
1. Click Save.
1. Note down the google OAuth **Client ID** and **Client Secret** value

### ii) Configure the WSO2 IS google identity provider
----
1. Login to WSO2 IS management console 
e.g. URL: https://ribbitupcoreos.southeastasia.cloudapp.azure.com:9445/carbon
1. Under **Main** -> **Identity** -> **Identity Provider** -> **Add**
1. Provide a value **Identity Provider Name**, this will be shown in the login page as other login option (e.g. Google OpenID Connect or Google login)
1. Expand the **Federated Authenticators** section
1. Expand the **OAuth2/OpenID Connect Configuration** sub section
    1. Check the **Enable OAuth2/OpenIDConnect**
    1. Copy the Google's OAuth **Client ID** and enter into **Client Id** field
    1. Copy the Google's OAuth **Client Secret** and enter into the **Client Secret** field
    1. Use **https://accounts.google.com/o/oauth2/auth** as the **Authorization Endpoint URL**
    1. Use **https://accounts.google.com/o/oauth2/token** as the **Token Endpoint URL**
    1. Use **https://ribbitupcoreos.southeastasia.cloudapp.azure.com:9445/commonauth** as the Callback Url 
    1. Use **scope=openid email** as the **Additional Query Parameters** 
    1. Click **Update**

### iii) Adding the Google OAuth Identity Provider as the authenticator to SSO Service Provider
----
1. In the WSO2 IS management console
1. Under **Main** -> **Identity** -> **Service Provider** -> **List**
1. Expand the **Local & Outbound Authentication Configuration** section
    1. Check on **Advanced Configuration** option under **Authentication Type**
    1. Next click on the **Advanced Configuration** hyperlink to bring up **Advanced Authentication Configuration** details page
        1. Under the **Authentication Step Configuration** section, click on the **Add Authentication Step**, this will add **Step 1** sub section
        1. Under the **Local Authenticators** section, select **basic** and click **Add Autheticator** to add basic authenticator for local.
        1. Under the **Federated Authenticators** section, select the Google OAuth Identity Provider configure (e.g. Google OpenID Connect) and click the **Add Authenticator** to add the Google OAuth Identity Provider as the Federated Authenticator. Note. since only openidconnect is configured for the Google OAuth Identity Provider, the drop down only contain 1 option, keep it selected.
        1. Click **Update** to save the configuration