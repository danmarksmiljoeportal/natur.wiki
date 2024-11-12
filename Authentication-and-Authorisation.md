The Nature REST API is user specific, i.e. the scope of commands and queries are determined by the user's organization specified in the attached access token.

## Security and Authorization 
The Nature REST API is secured using Danmarks Miljøportal's identity provider, that requires a set of client credentials. Please contact Danmarks Mlijøportal's support at support@miljoeportal.dk to get a client id and client secret for authorization.

In order to communicate with the api, the code has to use the OAUTH codeflow against the endpoint. That means you have to contact DMP for registration on the DMP useradm for both test and production.

You will need the roles in order to access the endpoint. To read more on each role and what specific rights they grant you, please review the [Roles WIKI page](https://github.com/danmarksmiljoeportal/natur/wiki/Roles-and-Claim-Types#required-claim-types).

Please contact Danmarks Miljøportal's support at support@miljoeportal.dk to get a client id and client secret for authorization.

## Authorization

Danmarks Miljøportal's identity provider supports OpenID Connect, a simple identity layer on top of the OAuth 2.0 protocol, which allows computing clients to verify the identity of an end-user based on the authentication performed by an authorization server, as well as to obtain basic profile information about the end-user in an interoperable and REST-like manner. In technical terms, OpenID Connect specifies a RESTful HTTP API, using JSON as a data format.

OpenID Connect allows a range of clients, including Web-based, mobile, and JavaScript clients, to request and receive information about authenticated sessions and end-users. The specification suite is extensible, supporting optional features such as encryption of identity data, discovery of OpenID Providers, and session management.

OpenID Connect defines a discovery mechanism, called OpenID Connect Discovery, where an OpenID server publishes its metadata at a well-known URL. The discovery documents are available on the following URL's for the test and production environment respectively.

[https://log-in.test.miljoeportal.dk/runtime/oauth2/.well-known/openid-configuration](https://log-in.test.miljoeportal.dk/runtime/oauth2/.well-known/openid-configuration)

[https://log-in.miljoeportal.dk/runtime/oauth2/.well-known/openid-configuration](https://log-in.miljoeportal.dk/runtime/oauth2/.well-known/openid-configuration)

The identity provider supports the OAuth 2.0 / OpenID Connect flow Authorization code. The Authorization Code grant type is used by confidential and public clients to exchange an authorization code for an access token.

When the user returns to the client via the redirect URL, the application will get the authorization code from the URL that can be used to request an access token (and refresh token if needed).

# Claims

Some claims are required and some are optional in the token user gets access with.

## Required Claims

| Claim type | Description |
|-|-|
|sub| Sub of user, which is used to identity user in Natur system |
|vat| This is the CVR number, which identifies the user's organisation |
|name| Name of user, which is used to identity user in Natur system|

## Optional Claims

| Claim type | Description |
|-|-|
|role| This claim contains the email of user|
|name| This claim contains the email of user|
|unique_name| This claim contains the email of user|

|http://schemas.xmlsoap.org/ws/2005/05/identity/claims/x500distinguishedname| Id when user is logged in by MitID|
|urn:oid/2.5.4.3| Used to detect users who are logged in by MitID |