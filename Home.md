# Purpose and Reading Guide

Natur (a.k.a. "Naturdatabasen") collects and distributes information about nature observations and occurrences in Denmark. The information is retrieved from a variety of stakeholders including Miljøstyrelsen, the municipalities, private companies, and many others. Besides a REST service endpoint and a Geoserver, Naturdatabasen also offers a web site where users can analyze the collected data. [Click here](https://naturdata.miljoeportal.dk/) to try it out.

The REST API has predictable resource-oriented URLs, accepts form-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes, authentication, and verbs.

You can learn more about using the REST service via Swagger or OpenAPI. You can find links to these below.

### Endpoints
| Environment | Url | Swagger | API Document| WFS/WMS |
| ----------- | ---------------- |----|---|---|
| UDV       |  https://naturdata.udv.miljoeportal.dk/ | https://nature-api.udv.miljoeportal.dk/swagger/index.html | https://nature-api.udv.miljoeportal.dk/openapi/| https://b0401-udv-dai-geo-app.azurewebsites.net/geoserver/ows?service=wms&version=1.3.0&request=GetCapabilities</br>https://b0401-udv-dai-geo-app.azurewebsites.net/geoserver/ows?service=wfs&version=1.3.0&request=GetCapabilities |
| TEST        | https://naturdata.test.miljoeportal.dk/ | https://nature-api.test.miljoeportal.dk/swagger/index.html | https://nature-api.test.miljoeportal.dk/openapi/| https://b0401-test-dai-geo-app.azurewebsites.net/geoserver/ows?service=wms&version=1.3.0&request=GetCapabilities</br>https://b0401-test-dai-geo-app.azurewebsites.net/geoserver/ows?service=wfs&version=1.3.0&request=GetCapabilities |
| DEMO        | https://naturdata.demo.miljoeportal.dk/ | https://nature-api.demo.miljoeportal.dk/swagger/index.html | https://nature-api.demo.miljoeportal.dk/openapi/| https://b0401-demo-dai-geo-app.azurewebsites.net/geoserver/ows?service=wms&version=1.3.0&request=GetCapabilities</br>https://b0401-demo-dai-geo-app.azurewebsites.net/geoserver/ows?service=wfs&version=1.3.0&request=GetCapabilities |
| PROD        | https://naturdata.miljoeportal.dk/ | https://nature-api.miljoeportal.dk/swagger/index.html | https://nature-api.miljoeportal.dk/openapi/ | https://b0401-prod-dai-geo-app.azurewebsites.net/geoserver/ows?service=wms&version=1.3.0&request=GetCapabilities</br>https://b0401-prod-dai-geo-app.azurewebsites.net/geoserver/ows?service=wfs&version=1.3.0&request=GetCapabilities |

If you need information on how to use Swagger, we have added a small guideline [here](https://github.com/danmarksmiljoeportal/natur/wiki/Swagger---How-To).

If you need information on how to get authorized for using the REST endpoint, please click [here](https://github.com/danmarksmiljoeportal/natur/wiki/Authentication-and-Authorisation).

If you need information on the necessary roles and rights in order to use methods in the REST service, please click [here](https://github.com/danmarksmiljoeportal/natur/wiki/Roles).
