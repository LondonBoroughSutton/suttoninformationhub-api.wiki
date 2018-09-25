# Connected Kingston
Connected Kingston is a scheme run by RBK to help residents take control of their own health by connecting them with services and events in their local area.

The Connected Kingston Tool is an online website that allows residents to discover services and events in their area.

It also allows them to be referred to these services by other individuals or organisations.

Once a referral is made for the resident, it then lies with the service provider to respond to the referral, most likely by contacting the resident.

This is a [Laravel 5.7](https://laravel.com/docs/5.7) application and as such, you are expected to have a good knowledge of the Laravel framework.

## Terminology
- **CK** - Connected Kingston
- **Client** - The person who has been referred to a service (most likely a resident of RBK)
- **Referrer** - The person who refers a client to a service

## System Architecture
### API and Data
- [[REST and JSON]]
- [[Database Tables]]
- [[Encrypted Fields]]
- [[Open Referral API]]
  - [[Table Mappings]]
- [[Core API]]
  - [[Authentication]]
  - [[Creating Clients]]
  - [[API Rate Limiting]]
  - [[ACL]]

### Devops
- [[Branching and Release Strategy]]
- [[Environment Variables]]
- [[External Services]]
- [[Queues]]
- [[Scheduler]]
- [[Artisan Commands]]

### Patterns and Design
- [[Request Lifecycle]]
- [[Model Structure]]
- [[Model Observers]]

### External Links
- [GOV.UK PaaS](https://docs.cloud.service.gov.uk/#gov-uk-platform-as-a-service)
- [The Twelve-Factor App](https://12factor.net/)
- [Open Eligibility](https://about.auntbertha.com/openeligibility)
- [Open Referral](https://openreferral.readthedocs.io/en/latest/)
- [Cloud Foundry](https://www.cloudfoundry.org/)
- [Travis CI](https://travis-ci.com/RoyalBoroughKingston/ck-api)

## API Resources
For more context, you can [view the full API docs/blueprint here](https://ck-api-staging.cloudapps.digital/docs). The pages below offer high level explanations of each resource with some technical details of how to use them.

- [[Audits]]
- [[Collections]]
  - [[Collection: Categories]]
  - [[Collection: Personas]]
- [[Locations]]
- [[Notifications]]
- [[Organisations]]
- [[Page Feedbacks]]
- [[Referrals]]
- [[Report Schedules]]
- [[Reports]]
- [[Search]]
- [[Service Locations]]
- [[Services]]
- [[Status Updates]]
- [[Taxonomies]]
  - [[Taxonomy: Categories]]
  - [[Taxonomy: Organisations]]
- [[Update Requests]]
- [[Users]]

## Examples
- [[Login]]
- [[Search By Query]]
- [[Search By Category]]
- [[Create a Service]]