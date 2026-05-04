# Scene Safety Policy: <scope>

## Scope

<scope>

## Sensitive Data and Assets

- Secrets, tokens, API keys, signed URLs, credentials.
- Licensed/proprietary assets and texture packages.
- Personal or contractual production data.
- Logs containing sensitive information.

## Blender Production Rules

- Never read, display, store, or copy secrets.
- Mask any sensitive value observed accidentally.
- Verify licensing and usage rights before importing external assets.
- Govern scene size and cache footprint against project limits.
- Ask for approval before publish, external sync, deletion, reset, overwrite, merge, or rebase.
- Review Python scripts for unsafe file/network operations before enabling automation.

## Sensitive Actions

| Action | Approval Required | Notes |
| --- | --- | --- |
| <action> | yes | <notes> |

## Verification

```bash
<scene_safety_check_command>
```

## Escalation

Contact: <owner_or_team>
