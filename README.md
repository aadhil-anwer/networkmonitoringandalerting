# Network monitoring

A small syslog collector in Python. It listens for syslog messages over UDP, parses them, and stores them in SQLite so they can be queried.

Standard library only, no dependencies.

## How it works

1. `syslogserver.py` listens on UDP port 514.
2. Each message is matched against a pattern for systemd-style unit logs. Messages in other formats are printed but not stored.
3. Severity (`priority % 8`) and facility (`priority // 8`) are decoded from the syslog priority value.
4. The parsed fields are written to the `logs` table in `logs.db` with a parameterized query.

## Usage

```bash
git clone https://github.com/aadhil-anwer/networkmonitoringandalerting.git
cd networkmonitoringandalerting
sudo python3 syslogserver.py   # port 514 is privileged
```

Point a device's syslog output at the host on UDP 514. Run it from the repo directory: the server expects `logs.db` to exist, and the included copy has the table plus sample entries from a VyOS lab router.

`python3 demo.py` prints the table schema.

## Limitations

- Alerting is not implemented yet. The `email_notified` column is there for it.
- Syslog over UDP is unauthenticated and unencrypted, and the server binds to all interfaces. Use it on a lab or management network only.
