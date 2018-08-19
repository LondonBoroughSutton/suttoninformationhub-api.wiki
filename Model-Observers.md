The use of model observers has been used in several places of the app to reduce error for missing mandatory tasks that need to be invoked upon creation/modification/deletion of a model.

It is crucial to know where these are used and what their purposes are, as it is not clear when an observer is being invoked due to it working off of model events (no reference to the observer can be found within the model class itself).

Below are the observers for the models along with what their purposes are.

## Collection
| Event | Action |
| --- | --- |
| `created` | Update the order for all other collections of the same type. |
| `updating` | Update the order for all other collections of the same type. |
| `updated` | Touch the related services (to synchronise with the search index). |
| `deleting` | Delete the child `collectionTaxonomies` records. |
| `deleted` | Update the order for all other collections of the same type. |

## CollectionTaxonomy
| Event | Action |
| --- | --- |
| `created` | Touch the related services (to synchronise with the search index). |
| `deleted` | Touch the related services (to synchronise with the search index). |

## File
| Event | Action |
| --- | --- |
| `deleted` | Remove the physical file from disk. |

## Location
| Event | Action |
| --- | --- |
| `updated ` | Touch the related services (to synchronise with the search index). |
| `deleting` | Delete the child `updateRequests ` records. |
| |  Delete the child `serviceLocations ` records. |
| `deleted` | Touch the related services (to synchronise with the search index). |

## Organisation
| Event | Action |
| --- | --- |
| `created` | Make all `Global Admins` an `Organisation Admin` for the created organisation. |
| `updated` | Touch the related services (to synchronise with the search index). |
| `deleting` | Delete the child `userRoles ` records. |
| | Delete the child `updateRequests ` records. |
| | Delete the child `services ` records. |

## Referral
| Event | Action |
| --- | --- |
| `creating` | Create a unique reference for the referral. |
| `deleting` | Delete the child `statusUpdates ` records. |