Currently, two forms of access are supported:
* [HTTP Basic Authentication](http://en.wikipedia.org/wiki/Basic_access_authentication)
* Anonymous

HTTP Basic Authentication uses a user agent's numeric identifier and password as credentials.
For anonymous access to work, maintainers of nodes offering a Web Connector to the LAS2peer network must provide a valid LAS2peer user agent's credentials in the WebConnector's configuration fields `defaultLoginUser` and `defaultLoginPassword` (cf. [sample Web Connector configuration file](https://github.com/rwth-acis/LAS2peer-WebConnector/blob/master/config/i5.las2peer.webConnector.WebConnector.properties))
