# Wazuh Auditd Suspicious Command Rules

Custom [Wazuh](https://wazuh.com) rules that alert on commands executed on monitored endpoints (via `auditd`), using a CDB list to assign a severity color to each command.

## How it works

| Color  | Rule ID | Level | Meaning                   |
|--------|---------|-------|---------------------------|
| red    | 100210  | 12    | Highly suspicious         |
| orange | 100212  | 10    | Suspicious                |
| yellow | 100211  | 7     | Potentially suspicious    |
| (none) | 100220  | 0     | Not in the list, silenced |

All rules are children of rule `80792` (auditd command execution) from the default Wazuh ruleset. Commands not in the list are silenced (level 0) to reduce noise.

## Repository layout

```
.
├── lists/suspicious-programs      # CDB list: command:color
└── rules/suspicious-commands.xml  # Wazuh rules
```

## CDB list

`lists/suspicious-programs` uses one `command:color` pair per line:

| Key (command) | Value (color) |
|---------------|---------------|
| `ncat`        | `yellow`      |
| `nc`          | `red`         |
| `tcpdump`     | `orange`      |

Add more commands by appending new lines. Valid colors are `red`, `orange` and `yellow`.

## Installation

On the Wazuh manager:

```bash
git clone https://github.com/YOUR-USER/wazuh-auditd-suspicious-commands.git
cd wazuh-auditd-suspicious-commands

sudo cp lists/suspicious-programs /var/ossec/etc/lists/
sudo cp rules/suspicious-commands.xml /var/ossec/etc/rules/
sudo chown wazuh:wazuh /var/ossec/etc/lists/suspicious-programs /var/ossec/etc/rules/suspicious-commands.xml
sudo chmod 660 /var/ossec/etc/lists/suspicious-programs /var/ossec/etc/rules/suspicious-commands.xml
```

Register the list in `/var/ossec/etc/ossec.conf`, inside the `<ruleset>` block:

```xml
<list>etc/lists/suspicious-programs</list>
```

Restart the manager (lists are compiled on restart):

```bash
sudo systemctl restart wazuh-manager
```

## Requirements

- Wazuh manager with the default ruleset (rule `80792` must exist).
- `auditd` installed on the agents, with `execve` command logging enabled, for example:

  ```bash
  auditctl -a always,exit -F arch=b64 -S execve -k audit-wazuh-c
  auditctl -a always,exit -F arch=b32 -S execve -k audit-wazuh-c
  ```

- Wazuh agents configured to read `/var/log/audit/audit.log`.

## Testing

Run `wazuh-logtest` on the manager and paste a sample auditd log line for one of the listed commands:

```bash
sudo /var/ossec/bin/wazuh-logtest
```

You should see the matching rule ID (for example `100210` for `nc`).

## Notes

- Rule IDs `100000` to `120000` are reserved for custom rules. Change the IDs if they conflict with rules you already have.
- The list matches on the command name only, not on arguments.

## Contributing

Suggestions for more commands (and their color) are welcome. Open an issue or a pull request that edits `lists/suspicious-programs`.

## License

[MIT](LICENSE)
