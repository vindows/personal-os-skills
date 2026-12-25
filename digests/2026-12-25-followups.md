# Friday Follow-ups — 2026-12-25

**Status: FAILED — config missing**

## Error

The skill was invoked in `--mode auto` (scheduled run) but `.friday-followups-config.json` does not exist in `/home/user/personal-os-skills/`.

Auto mode will not start the setup wizard. The skill cannot determine which connectors to use, your identity, or your working hours without a config file.

## What to do

Run the skill interactively to complete first-time setup:

1. Open a Claude Code session in the `personal-os-skills` repository.
2. Run: `/skill friday-followups`
3. The wizard will walk through connector detection, identity, working hours, and adapter selection, then save `.friday-followups-config.json`.
4. After setup, the next scheduled run (next Friday 07:00 your timezone) will proceed automatically.

You can also do a dry-run immediately after setup to verify everything works:

```
/skill friday-followups --dry-run
```

## Notes on this run

- Calendar events created: 0
- Digest written: yes (this file)
- Run log written: yes (`.friday-followups-runs.jsonl`)
- Connectors checked: none (config missing, cannot determine adapter)
