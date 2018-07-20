## Database
Any relational database supported by Laravel should do. The application does make use of Enums, however, so this should be taken into consideration.

## Email
Any email service supported by Laravel can be used. If a custom driver is needed, either issue a pull request or create an issue to request implementation.

## SMS
Any SMS service supported by Laravel can be used. If a custom driver is needed, either issue a pull request or create an issue to request implementation.

## Cache
Any object caching service supported by Laravel can be used. If a custom driver is needed, either issue a pull request or create an issue to request implementation.

## Queue
Any queue service supported by Laravel can be used. If a custom driver is needed, either issue a pull request or create an issue to request implementation.

## Search
Any search service supported by Laravel Scout can be used. If a custom driver is needed, either issue a pull request or create an issue to request implementation.

## Logging
Following the principles of [The Twelve-Factor App](https://12factor.net/), the logging output of the app will go to `stdout` or `stderror`. This will then be gathered by an external logging service by [creating a log drain service](https://docs.cloud.service.gov.uk/monitoring_apps.html#using-third-party-log-management-services).