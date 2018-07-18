In order to keep personal data secure, encryption at rest has been implemented on several tables (only on particular columns). 

Listed below are the tables that include encrypted columns:

| Table | Encrypted Column |
| --- | --- |
| `referrals` | `name` |
|| `email` |
|| `phone` |
|| `address` |
|| `referee_name` |
|| `referee_email` |
|| `referee_phone` |
| `notifications` | `recipient` |
|| `message` |