Identity server is a separate web app responsible for handling authentication and authorization.
1. Authorization is managed by OpenId Connect library **OpenIddict**
2. Authentication  is managed by **.net core Identity** a library built into .net 6 sdk

Clients use PKCE flow for authorization

![image](https://user-images.githubusercontent.com/34967702/223191276-9c4f2d92-b3ad-49f9-bff3-089e1bc1e863.png)

