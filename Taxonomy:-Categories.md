These represent the categories that a service falls within. The categories conform to the [Open Eligibility](https://about.auntbertha.com/openeligibility) standards.

When a service is assigned to a category that has children, it is implied the service is also assigned to all the descendants (children including, children of children, etc.). A `service_taxonomies` record is created for each descendant as well as the category.

A service `MUST` belong to at least 1 or more categories.