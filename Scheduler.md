## Spoofing CRON with PaaS
The Laravel scheduler is designed to be setup with a CRON job running `php artisan schedule:run` every minute. As this app is designed to run in a PaaS environment, this simply isn't possible (in most cases).

To solve this issue, a custom artisan command has been created (`php artisan cwk:run-scheduler`) which will start an infinite loop, running the `php artisan schedule:run` every minute.

## Potential Issues
Behind the scenes, this command actually does 2 things:
1. Run the `php artisan cwk:run-scheduler` command
2. Wait 60 seconds

This can be an issue as running the command is not instant and will take a tiny amount of time. The problem arrises when left running for some time, it may skip a minute due to the buildup of time taken for each run.

To minimise the effects of this, any scheduled tasks should be designed to take as little time as possible, and if the task is intensive, a job should instead be dispatched to the queue offloading the work.

As CD has been implemented, the chances of this happening are slim due to the nature of frequent releases essentially resetting the offset buildup. If this proves to be an issue, logic can be put in place to reduce the wait time from 60 seconds to compensate for the time taken to run the `schedule:run` command.