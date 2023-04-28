System rights depend on the roles and claim types that you bring along in your access token from your Identity Provider. The following page explains the claim types that are required as well as what roles you need in order to be granted specific rights in the system. The roles mentioned are application roles which may differ from the super roles that you are granted in your IdP. In this case you must ask your system administrator to investigate what application roles that your super roles are transformed into before comparing with the information on this page.

Required Claim Types

| Type | Claim Type | Function |
| -- | -- | -- |
| Unique Account Key | [unique_name](http://schemas.xmlsoap.org/claims/uniqueAccountKey) | ? |
| Roles | [role](http://schemas.microsoft.com/ws/2008/06/identity/claims/role) | ? |
| CVR Number | [vat](dk:gov:saml:attribute/CvrNumberIdentifier) | ? |
| User Name | [name](urn:oid/0.9.2342.19200300.100.1.1) | ? |
| Mail | [email](urn:oid/0.9.2342.19200300.100.1.3) | ? |
