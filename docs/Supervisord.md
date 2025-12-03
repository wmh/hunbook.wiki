# Supervisord

Supervisor is a process control system for Unix-like operating systems.

## Configuration

### Kill Child Processes

To ensure child processes are stopped when the parent is stopped (e.g., for Revel apps):

```ini
[program:myapp]
stopasgroup = true
killasgroup = true
```
