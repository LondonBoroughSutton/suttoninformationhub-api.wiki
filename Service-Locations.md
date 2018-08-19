This is a pivot which links a service to a location.

Attached to this is the opening hours for the service at this location. This also implies that service can have more than one location, which is true.

As mentioned on the [locations page](Locations), a location represents a physical location. But what if the service is offered in a particular room or floor at that physical location? To solve this issue, service locations can be given a name, which further describes the location, specific to the service offered.

## Opening Hours
Service locations can have opening hours attached to them allowing the user to see when the service is available at the location.

The opening hours are split into two types:
1. Regular opening hours
2. Holiday opening hours

### Regular Opening Hours
These are the standard opening hours that represent a standard day. There are different **frequencies** that the standard opening hour can be set to which dictates the logic behind it:

#### Weekly
Indicates that this opening hour should apply weekly on the given `weekday`.

#### Monthly
Indicates that this opening hour should apply monthly on the given `day_of_month`.

#### Fortnightly
Indicates that this opening hour should apply fortnightly in relation to the given `starts_at` date.

#### Nth Occurrence of Month
Indicates that this opening hour should apply monthly on the given `weekday` at the `occurrence_of_month`.

> For example, if `weekday` is set to `2` and `occurrence_of_month` is set to `3` - this would resolve to `the 3rd Tuesday of every month`.

### Holiday Opening Hours
These have a start and end date which dictate when the opening hours are applied from and to. If holiday opening hours are applied to the current date, they will take precedence over the regular opening hours when working out if the service is currently open at the location.