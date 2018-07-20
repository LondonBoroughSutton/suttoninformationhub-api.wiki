## Preamble
All custom commands are prefixed with `cwk:<command-name>` which stands for `Connect Well Kingston`. This way the custom commands are namespaced to avoid collisions with other packages that provide artisan commands.

## Command List
| Command | Scheduled | Description |
| --- | --- | --- |
| `cwk-user` | No | Creates a new global admin. |
| `cwk:run-scheduler` | No | Starts an infinite loop to run the `schedule:run` command every minute. (Needed for PaaS architecture) |
| `cwk:set-cf-secrets` | No | Parses a Cloud Foundry secrets file and replaces placeholder variables with variables from the current environment. |