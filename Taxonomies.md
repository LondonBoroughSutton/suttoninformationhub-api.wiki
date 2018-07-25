## Preamble
Taxonomies are a way of categorising things. A category itself is a taxonomy. Rather than having several layers of nested categories, it makes sense to split these out into separate taxonomies and make them core to the application.

Taxonomies can be nested under a parent taxonomy. The system prevents you from creating a top-level taxonomy (a record with no parent) and instead forces you to create a taxonomy under a predefined parent.

The available parent taxonomies are:
- `Category`
- `Organisation`

## Organisation
Different to the `organisation` table, the organisation taxonomy is used when someone is making a referral on behalf of someone else. The _referee_ must select the organisation they work for, these are not linked to the organisations offering services. The list of organisations to choose from are generated from the organisation taxonomies.