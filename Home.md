# Purpose and Reading Guide

Natur (a.k.a. "Naturdatabasen") collects and distributes information about nature observations and occurrences in Denmark. The information is retrieved from a variety of stakeholders including Miljøstyrelsen, the municipalities, private companies, and many others. Besides both a REST and SOAP endpoint, Naturdatabasen also offers a web site where users can analyze the collected data. [Click here](https://naturdata.miljoeportal.dk/) to read more.

The REST API has predictable resource-oriented URLs, accepts form-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes, authentication, and verbs.

You can learn more about using the REST service via Swagger or OpenAPI. You can find links to these below.

### Endpoints
| Environment | Url |Swagger | API Document|
| ----------- | ---------------- |----|---|
| UDV       |  https://naturdata.udv.miljoeportal.dk/ | https://naturdata.udv.miljoeportal.dk/services/swagger/ | https://naturdata.udv.miljoeportal.dk/services/openapi/|
| TEST        | https://naturdata.test.miljoeportal.dk/ | https://naturdata.test.miljoeportal.dk/services/swagger/ | https://naturdata.test.miljoeportal.dk/services/openapi/|
| DEMO        | https://naturdata.demo.miljoeportal.dk/ | https://naturdata.demo.miljoeportal.dk/services/swagger/ | https://naturdata.demo.miljoeportal.dk/services/openapi/|
| PROD        | https://naturdata.miljoeportal.dk/ | https://dkjord-api.miljoeportal.dk/swagger/ | https://naturdata.miljoeportal.dk/services/openapi/ |

If you need information on how to use Swagger, we have added a small guideline [here](https://github.com/danmarksmiljoeportal/DkJord/wiki/Swagger---How-To).

If you need information on how to get authorized for using the SOAP endpoint, please click [here](https://github.com/danmarksmiljoeportal/DkJord/wiki/Authentication-and-Authorisation).

If you need information on the necessary roles and rights in order to use methods in the SOAP service, please click [here](https://github.com/danmarksmiljoeportal/DkJord/wiki/Roles).
