Search is used for filtering the services offered in a quick and convenient way. The API endpoint accepts a few parameters which can be used to filter and order the service returned.

## Search Methods
Below are all the ways you can perform a search. These methods can be mixed and matched to provide a truly flexible yet simple search service.

### Search By Query
A query can be given with any search that will filter down services which contain the term within the following fields (in order of highest weight first):

1. Service Name
2. Service Description
3. Category Taxonomy
4. Organisation Name

### Filter By Category (Collection)
You can filter down the services that fall within a certain collection category by providing the name of the category in the `category` parameter.

### Filter By Persona (Collection)
You can filter down the services that fall within a certain collection persona by providing the name of the category in the `persona` parameter.

### Filter By Cost
You can filter down services to ones that are paid or free by passing the `is_free` boolean parameter.

### Order Results
Results will be ordered by `relevance` by default. You can also order by `distance` if you provide a location (latitude and longitude).

## Search Lifecycle
All the heavy work of the search is done through the search service, which is Elasticsearch by default. The search service will perform the search, pagination and ordering by itself. It will then return the service ID's as the results.

A simple `WHERE IN()` query is then invoked on the database to retrieve the models.

## Synchronising Models
The only index that exists is for the services, as they are the only resources that need to be searched. However, there are relationships for this resource that will need to be included within the search - such as the organisation name of the service.

The logic which converts a service into a searchable document is located within the `toSearchableArray()` method on the `\App\Models\Service` class.

The model is automatically synchronised with Elasticsearch whenever a new model is created, updated or deleted. However, this automatic behaviour doesn't work on relationships. In the example mentioned earlier, the organisation name is also included with the service - so within the [model observer](https://laravel.com/docs/5.6/eloquent#observers) for the organisation, upon any update the services are loaded and have their `updated_at` timestamp touched to trigger a save which will synchronise them with Elasticsearch.

This pattern is used with any relationship that is added to the index for the service model.