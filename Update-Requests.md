Certain resources cannot be updated immediately. Instead, an update request must be made against the resource which will need to be approved by a `Global Admin`.

Only once the update request has been approved will the resource actually be updated. This is to prevent users making data entry mistakes, or accidentally updating something that they shouldn't have.

## Resources That Require Update Requests
* Locations
* Organisations
* Service Locations
* Services

## Validation
An update request is created whenever a user attempts to update one of the resources listed above. Validation occurs twice during the update procedure - once when the user makes the initial request, and also when the update request is approved.

This is to prevent an edge case of an update request being created, a non-backwards compatible system update being applied, and then the update request being approved after. In this scenario the update request would require a different set of data.

In this case, when the user tries to approve the update request, the validation would fail, preventing the update request from being applied.

## Applying The Update Request
As there is a single endpoint for approving an update request, regardless of the resource, the update logic has been placed within the resource model itself.

The model must implement the `\App\UpdateRequest\AppliesUpdateRequests` interface which provides two methods:
1. `validateUpdateRequest()`
2. `applyUpdateRequest()`

The `applyUpdateRequest()` method returns a `Illuminate\Contracts\Validation\Validator` instance with the rules applied from the corresponding `UpdateRequest` class for the model. So the exact same rules are used when making the update request, and also validating it before applying.

The `applyUpdateRequest()` method contains the logic for applying the update request.

## Images
Certain resources contain optional images, such as the logo for an organisation. You'll notice that there is a separate endpoint for the image, however the update request created is for the organisation itself.

The `validateUpdateRequest()` and `applyUpdateRequest()` methods must therefore check the contents of the update request to see which type of update request has been provided.

### Deleting Images
Deleting images will also create an update request. This will simply request to update the image's `file_id` field to `null` (as well as delete the image from disk).

## Partial Fields
When the user submits an update request, client-side logic should only submit the changed fields. Once the API receives this, it will check if any pending update requests for the same resource have been submitted with the same fields. If they have, then those fields will be removed from the older pending update requests.

For arrays (e.g. service useful info's), the request has been designed to assume if you provide an array, it is to replace the exiting. So individual elements won't be removed, but instead the entire array.

### Empty Data Deletion
Once the partial fields have been removed, the system checks all the pending update requests for any which may now contain an empty `data` object, and deletes them.