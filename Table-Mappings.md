## Preamble
The Open Referral standard specifies a [Human Services Data Specification (HSDS)](https://openreferral.readthedocs.io/en/latest/hsds) which provides a schema for the data stored to conform to:

![Human Services Data Specification (HSDS) ERD](https://openreferral.readthedocs.io/en/latest/_images/hsds_er_diagram_v1.1.png)

This schema is very extensive and covers certain concepts which are not applicable to this application. So rather model the database directly from the schema, the database has been modelled primarily for the purpose of this application with the HSDS model in mind.

This allows for a simple and understandable database model that can easily be mapped onto the resources described in the HSDS model. This is how the Open Referral API and export works, the database is mapped into virtual resources that conform to the standard whereas unused entities return empty stub responses.

## Mappings
Below are the Open Referral resources and what tables they consist of. _If a resource is not present, then you can assume that it is not user and therefore has been omitted._

### `organization`
This is a simple mapping to the `organisations` table.

### `service`
This is a simple mapping to the `services` table.

### `service_taxonomy`
This is a simple mapping to the `service_taxonomies` table.

### `service_at_location`
This is supposed to be a pivot between a `location` and a `service`, however in this implementation `location` belongs to a `service`, omitting the need for the `service_at_location` pivot.

A generated resource is created by using the `o_r_service_at_location` column on the `services` table.

### `location`
This is a simple mapping to the `locations` table.