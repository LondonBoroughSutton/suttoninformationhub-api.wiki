The actual referral that has been made by, or on behalf of a client.

This includes sensitive information about the client, so all identifying information is encrypted at rest.

Once a referral has been made, it cannot be modified in any way. Instead only a status update can be applied. This will also update the status of the referral.

## Permissions
Referrals are tied to a specific service and as such, only a `Service Worker` at that service can view and manage the referral.

## Auto deletion
Referrals are scheduled to be automatically deleted after 6 months.