To comply with open standards wherever possible, the application has been developed with the [Open Referral](https://openreferral.org/) standard in mind.

There is a separate public API confirming to the Open Referral standard available to consume. This API shares only the public information available with only the resources and fields specified in the standard. The application stores extra information which is **not available** through the Open Referral API, but only the Core API.

The Open Referral API does not provide endpoints for any unsafe HTTP methods that performs any modification to data. Only `GET` requests to retrieve data are allowed.