| Table | Description |
| --- | --- |
| **`audits`** | An access log of all API interactions. |
| **`collections`** | A grouping of related taxonomies. |
| **`collection_taxonomies`** | A pivot to link collections to taxonomies. |
| **`files`** | The representations of all physical files stored on disk/cloud. |
| **`holiday_opening_hours`** | The opening hours for a service location during a holiday period. |
| **`locations`** | The physical locations that services operate in. |
| **`notifications`** | A log of all communications (email and SMS) that have been sent out. |
| **`organisations`** | The organisations that provide services. |
| **`page_feedbacks`** | End-user feedback provided for pages on the frontend website. |
| **`referrals`** | When a person is referred to a service either by themself or on behalf of. Most of the fields on this table are encrypted. |
| **`referral_taxonomies`** | A pivot table to link referrals to taxonomies (only `Organisation` taxonomies). |
| **`regular_opening_hours`** | The standard opening hours for a service location. |
| **`reports`** | An internal report to provide the data stored in the database in a presentable aggregated form. This is a physical file (e.g. `PDF` or `Spreadsheet`). |
| **`report_schedules`** | A schedule used to automatically generate reports. |
| **`report_types`** | The type of report that can be generated. |
| **`roles`** | The different types of backend users. |
| **`search_histories`** | A log of all searches made and a count of the results returned. Used for analytics. |
| **`services`** | A service offered by an organisation (e.g. `Debt Advice`). |
| **`service_taxonomies`** | A pivot to link services to taxonomies. |
| **`status_updates`** | A paper-trail of when users update the status of a referral. |
| **`taxonomies`** | A categorisation for data (e.g. `Category` or `Persona`). |
| **`update_requests`** | Stores the information for updating a resource. The data is used to update the resource/table(s) if the update request is accepted by an admin. |
| **`user_roles`** | A pivot to link users to roles. |
| **`users`** | A backend user of the system. |