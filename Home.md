# Purpose and Reading Guide

Natur (a.k.a. "Naturdatabasen") collects and distributes information about nature observations and occurrences in Denmark. The information is retrieved from a variety of stakeholders including Miljøstyrelsen, the municipalities, private companies, and many others. Besides a REST service endpoint and a Geoserver, Naturdatabasen also offers a web site where users can analyze the collected data. [Click here](https://naturdata.miljoeportal.dk/) to try it out.

The REST API has predictable resource-oriented URLs, accepts form-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes, authentication, and verbs.

You can learn more about using the REST service via Swagger or OpenAPI. You can find links to these below.
| Environment | Type | Endpoint | 
| ----------- | ---------------- |----| 
| UDV | Url | https://naturdata.udv.miljoeportal.dk/ |
| UDV | Swagger | https://nature-api.udv.miljoeportal.dk/swagger/index.html |
| UDV | API Document | https://nature-api.udv.miljoeportal.dk/openapi/ |
| UDV | Report | https://naturereport.udv.miljoeportal.dk/ |
| UDV | Geoserver WMS | https://naturarealdatageo.udv.miljoeportal.dk/geoserver/ows?  |
| TEST | Url | https://naturdata.test.miljoeportal.dk/ |
| TEST | Swagger | https://nature-api.test.miljoeportal.dk/swagger/index.html |
| TEST | API Document | https://nature-api.test.miljoeportal.dk/openapi/ |
| TEST | Report | https://naturereport.test.miljoeportal.dk/ |
| TEST | Geoserver WMS | https://naturarealdatageo.test.miljoeportal.dk/geoserver/ows?  |
| DEMO | Url | https://naturdata.udv.miljoeportal.dk/ |
| DEMO | Swagger | https://nature-api.udv.miljoeportal.dk/swagger/index.html |
| DEMO | API Document | https://nature-api.udv.miljoeportal.dk/openapi/ |
| DEMO | Report | https://naturereport.udv.miljoeportal.dk/ |
| DEMO | Geoserver WMS | https://naturarealdatageo.demo.miljoeportal.dk/geoserver/ows?  |
| PROD | Url | https://naturdata.udv.miljoeportal.dk/ |
| PROD | Swagger | https://nature-api.udv.miljoeportal.dk/swagger/index.html |
| PROD | API Document | https://nature-api.udv.miljoeportal.dk/openapi/ |
| PROD | Report | https://naturereport.udv.miljoeportal.dk/ |
| PROD | Geoserver WMS | https://naturarealdatageo.miljoeportal.dk/geoserver/ows?  |

### Endpoints
| Environment | Url | Swagger | API Document|
| ----------- | ---------------- |----|---|
| UDV       |  https://naturdata.udv.miljoeportal.dk/ | https://nature-api.udv.miljoeportal.dk/swagger/index.html | https://nature-api.udv.miljoeportal.dk/openapi/|
| TEST        | https://naturdata.test.miljoeportal.dk/ | https://nature-api.test.miljoeportal.dk/swagger/index.html | https://nature-api.test.miljoeportal.dk/openapi/|
| DEMO        | https://naturdata.demo.miljoeportal.dk/ | https://nature-api.demo.miljoeportal.dk/swagger/index.html | https://nature-api.demo.miljoeportal.dk/openapi/| 
| PROD        | https://naturdata.miljoeportal.dk/ | https://nature-api.miljoeportal.dk/swagger/index.html | https://nature-api.miljoeportal.dk/openapi/ |

If you need information on how to use Swagger, we have added a small guideline [here](https://github.com/danmarksmiljoeportal/natur/wiki/Swagger---How-To).

If you need information on how to get authorized for using the REST endpoint, please click [here](https://github.com/danmarksmiljoeportal/natur/wiki/Authentication-and-Authorisation).

If you need information on the necessary roles and rights in order to use methods in the REST service, please click [here](https://github.com/danmarksmiljoeportal/natur/wiki/Roles).
