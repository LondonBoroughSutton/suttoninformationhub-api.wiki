This represents a physical location which a service may be offered at.

The location has a latitude and longitude which are generated automatically whenever a location is created or updated.

A geocoding API is used to convert the postcode to the geocode, so the latitude and longitude will not be 100% correct, however, they are only used for ordering search by distance, so it works just fine for its purpose.

It's worth acknowledging that multiple services (regardless or organisation) may share the same location. For this reason, an update request must be made to update the details of a location which a `Global Admin` must approve.