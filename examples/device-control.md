# Device Control examples

Use this skill only after the user explicitly asks for a device action.

```bash
node skills/device-control/ctl.js --action set_volume --value 50
node skills/device-control/ctl.js --action open_app --app firefox
node skills/device-control/ctl.js --action list_app_processes --app firefox
node skills/device-control/ctl.js --action close_app --app firefox --pid 12345 --confirm yes
```

Applications are allowlisted and arbitrary shell commands are not accepted. Closing is intentionally two-step: list the current process IDs, select one, then explicitly confirm graceful termination. It targets only that PID; it does not terminate every matching browser or editor instance, descendants, or a process tree.
