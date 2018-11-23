A notification is either an SMS or email that has been sent by the system.

The notification may be sent and attached to:
* A service contact
* A client
* A referee
* Ad hoc (not attached to a resource)

It is saved into the database to allow a paper trail to be formed as to what has been sent to who.

They keep track of when the notification was created, and also when it was sent, or failed to send.

## Notification Types
Listed below are all the notifications that the system sends out, including what the notification is for, and what event triggers it.

For notifications that support SMS, it will first check if the recipient has an available email address and prefer that. It is only when a phone number has been provided without an email address that an SMS will be sent.

### Referral Created

| Sent To | Email | SMS | Summary |
| --- | :---: | :---: | --- |
| Client | ✅| ✅ | Details of the service they’ve referred to. |
| Referee | ✅| ✅| Details of the service they’ve referred the client to. |
| Service Contact | ✅| ❌ | Details of the referral that has been made to the service. |

### Referral Unactioned

| Sent To | Email | SMS | Summary |
| --- | :---: | :---: | --- |
| Service Contact | ✅| ❌ | Prompt to action the referral and make it as either `completed` or `incompleted`. Triggered after 8 working days from referral creation. |

### Referral Completed

| Sent To | Email | SMS | Summary |
| --- | :---: | :---: | --- |
| Client | ✅| ✅ | Advises that referral completed. |
| Referee | ✅| ✅ | Advises that referral completed. |

### Referral Incompleted

| Sent To | Email | SMS | Summary |
| --- | :---: | :---: | --- |
| Client | ✅| ✅ | Advises that referral incompleted. |
| Referee | ✅| ✅ | Advises that referral incompleted. |

### Page Feedback Received

| Sent To | Email | SMS | Summary |
| --- | :---: | :---: | --- |
| Global Admin Team | ✅| ❌ | Sends the page feedback. |

### Update Request Created

| Sent To | Email | SMS | Summary |
| --- | :---: | :---: | --- |
| Submitting User | ✅| ❌ | Advises that the request has been received, and needs to be reviewed. |
| Global Admin Team | ✅| ❌ | Informs of the request that needs to be reviewed and either accepted or rejected. |

### Update Request Accepted

| Sent To | Email | SMS | Summary |
| --- | :---: | :---: | --- |
| Submitting User | ✅| ❌ | Advises that the update request has been accepted. |

### Update Request Rejected

| Sent To | Email | SMS | Summary |
| --- | :---: | :---: | --- |
| Submitting User | ✅| ❌ | Advises that the update request has been rejected. |

### User Created

| Sent To | Email | SMS | Summary |
| --- | :---: | :---: | --- |
| Created User | ✅| ❌ | Advises them that an account has been created for them. |

### User Updated

| Sent To | Email | SMS | Summary |
| --- | :---: | :---: | --- |
| Updated User | ✅| ❌ | Advises them that their roles have been updated (only if the roles have been updated). |


### Service Created

| Sent To | Email | SMS | Summary |
| --- | :---: | :---: | --- |
| Global Admin Team | ✅| ❌ | Only sent when the service was created by an organisation admin. Prompts the global admin team to review the service. |