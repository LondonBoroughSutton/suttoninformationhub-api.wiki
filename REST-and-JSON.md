This API has been designed to fit closely in line with the [Government Digital Service (GDS)](https://www.gov.uk/guidance/gds-api-technical-and-data-standards) standards.

The endpoints have been implemented using a RESTful architecture (a summary of all resources can be found below). It makes use of HTTP verbs to indicate the action you are wanting to perform.

Safe methods (`GET`) will never alter data, whilst unsafe methods (`POST`, `PUT` and `DELETE`) will.

The entire API is designed to work with JSON, and expects all input to be sent as JSON. The following headers are expected to be sent with each request:

```
Content-Type: application/json
Accept: application/json
```