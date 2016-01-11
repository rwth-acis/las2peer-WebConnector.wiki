Currently, two forms of access are supported:
* [HTTP Basic Authentication](http://en.wikipedia.org/wiki/Basic_access_authentication)
* Anonymous
* OpenID Connect

HTTP Basic Authentication uses a user agent's numeric identifier and password as credentials.

For anonymous access to work, maintainers of nodes offering a Web Connector to the LAS2peer network must provide a valid LAS2peer user agent's credentials in the WebConnector's configuration fields `defaultLoginUser` and `defaultLoginPassword` (cf. [sample Web Connector configuration file](https://github.com/rwth-acis/LAS2peer-WebConnector/blob/master/etc/i5.las2peer.webConnector.WebConnector.properties))

When authenticating using OpenID Connect, the Implicit flow is supported. Preferably, the access token should be passed as HTTP-Header in `access_token`, the corresponding OIDC Provider URL in the `oidc_provider` header. Also, the access token can be passed in the `Authorization` header using the value `Bearer <access_token>`. If no OIDC provider is provided, the WebConnector's default provider (hardcoded to `https://api.learning-layers.eu/o/oauth2`) is used.
See https://github.com/learning-layers/openid-connect-button how to configure a new OIDC client.