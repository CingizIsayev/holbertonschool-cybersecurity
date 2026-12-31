#holbertonschool-cybersecurity

# Linux Fundamentals & Security Baseline

## Task 0: Who Dis?

### Objective
Create and execute a Bash script to identify the effective username on a remote Linux machine.

### Script
The `0-its_me.sh` script:

```bash
#!/bin/bash
whoami
```

### Execution

Make the script executable:

```bash
chmod +x 0-its_me.sh
```

Execute locally:

```bash
./0-its_me.sh
```

Transfer the script to the remote server:

```bash
scp 0-its_me.sh student@IP:/home/student/
```

Execute remotely:

```bash
ssh student@IP
./0-its_me.sh
```

### Flag
The flag obtained from the remote server is stored in `0-flag.txt`.

### Skills Practiced
- Bash scripting
- Linux user identification
- SSH remote access
- SCP file transfer
- Basic Linux administration
