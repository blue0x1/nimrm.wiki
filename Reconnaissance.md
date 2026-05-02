# Reconnaissance

nimrm includes built-in read-only reconnaissance commands for gathering Active Directory context and auditing the target's logging posture.

## AD Info

Display Active Directory and domain context:

```
PS> ad-info
```

This command queries the remote system for domain information, trust relationships, and other AD-relevant data. It helps establish situational awareness of the target environment.

Some data requires sufficient remote privileges to retrieve.

## OPSEC Check

Audit the target's logging and auditing configuration:

```
PS> opsec-check
```

This command inspects the remote system's logging posture, checking for configurations that may generate alerts or audit trails. It is a passive, read-only operation that does not modify any settings.

Useful for understanding what monitoring is in place before performing further operations on the target.

## Notes

- Both commands are read-only and do not modify the remote system
- Results depend on the privileges of the authenticated account
- Output is displayed directly in the interactive shell
