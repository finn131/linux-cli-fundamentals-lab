# Linux CLI Fundamentals Lab

Hands-on Linux Command Line Interface (CLI) lab. Mulai dari navigasi dasar, manajemen file, sampai manajemen user dan permission.

## Environment
- OS: Arch Linux
- Kernel: 7.2.11-arch1-1
- Shell: zsh
- User: nyxx

Detail environment lengkap di `docs/lab-environment.md`.

## Struktur
```
.
├── README.md
├── docs/
│   ├── lab-environment.md
│   └── learning-outcome.md
├── scripts/
│   ├── system-info.sh
│   └── user-audit.sh
└── labs/
    ├── LINUX-01-basic-linux/
    │   ├── 01-directory-navigation/
    │   │   └── evidence/
    │   ├── 02-file-management/
    │   │   └── evidence/
    │   ├── 03-basic-linux-command/
    │   │   └── evidence/
    │   ├── 04-file-permissions/
    │   │   └── evidence/
    │   └── 05-command-output-analysis/
    │       └── evidence/
    ├── LINUX-02-user-management/
    │   ├── 01-user-management/
    │   │   └── evidence/
    │   ├── 02-group-management/
    │   │   └── evidence/
    │   ├── 03-permission-fundamentals/
    │   │   └── evidence/
    │   ├── 04-ownership-management/
    │   │   └── evidence/
    │   ├── 05-access-testing/
    │   │   └── evidence/
    │   └── 06-permission-analysis/
    │       └── evidence/
    ├── LINUX-04-network-remote-access/
    │   ├── 01-network-configuration/
    │   │   └── evidence/
    │   ├── 02-network-troubleshooting/
    │   │   └── evidence/
    │   ├── 03-ssh-key-auth/
    │   │   └── evidence/
    │   └── 04-host-firewall/
    │       └── evidence/
    └── LINUX-05-monitoring-storage-troubleshooting/
        ├── 01-log-analysis/
        │   └── evidence/
        ├── 02-resource-monitoring/
        │   └── evidence/
        ├── 03-storage-management/
        │   └── evidence/
        ├── 04-backup-and-recovery/
        │   └── evidence/
        └── 05-system-troubleshooting/
            └── evidence/
```

## Cara Mulai
1. Baca `docs/learning-outcome.md` untuk paham tujuan tiap lab.
2. Cek `docs/lab-environment.md` untuk detail environment.
3. Ikuti langkah-langkah di README masing-masing folder `labs/`.
4. Jalankan perintah di terminal, catat output ke folder `evidence/` (screenshot atau `tee`).
5. Untuk contoh script, lihat `scripts/system-info.sh`, `scripts/user-audit.sh`, dan `scripts/storage-check.sh`.

## Daftar Lab

### LINUX-01: Basic Linux
- [01 Directory Navigation](labs/LINUX-01-basic-linux/01-directory-navigation/README.md)
- [02 File Management](labs/LINUX-01-basic-linux/02-file-management/README.md)
- [03 Basic Linux Command](labs/LINUX-01-basic-linux/03-basic-linux-command/README.md)
- [04 File Permissions](labs/LINUX-01-basic-linux/04-file-permissions/README.md)
- [05 Command Output Analysis](labs/LINUX-01-basic-linux/05-command-output-analysis/README.md)

### LINUX-02: User Management
- [01 User Management](labs/LINUX-02-user-management/01-user-management/README.md)
- [02 Group Management](labs/LINUX-02-user-management/02-group-management/README.md)
- [03 Permission Fundamentals](labs/LINUX-02-user-management/03-permission-fundamentals/README.md)
- [04 Ownership Management](labs/LINUX-02-user-management/04-ownership-management/README.md)
- [05 Access Testing](labs/LINUX-02-user-management/05-access-testing/README.md)
- [06 Permission Analysis](labs/LINUX-02-user-management/06-permission-analysis/README.md)

### LINUX-03: Software, Process, Services
- [01 Package Management](labs/LINUX-03-software-process-services/01-package-management/README.md)
- [02 Process Management](labs/LINUX-03-software-process-services/02-process-management/README.md)
- [03 Service Management](labs/LINUX-03-software-process-services/03-service-management/README.md)
- [04 Task Scheduling](labs/LINUX-03-software-process-services/04-task-scheduling/README.md)

### LINUX-04: Network, Remote Access
- [01 Network Configuration](labs/LINUX-04-network-remote-access/01-network-configuration/README.md)
- [02 Network Troubleshooting](labs/LINUX-04-network-remote-access/02-network-troubleshooting/README.md)
- [03 SSH Key Authentication](labs/LINUX-04-network-remote-access/03-ssh-key-auth/README.md)
- [04 Host Firewall](labs/LINUX-04-network-remote-access/04-host-firewall/README.md)

### LINUX-05: Monitoring, Storage, Troubleshooting
- [01 Log Analysis](labs/LINUX-05-monitoring-storage-troubleshooting/01-log-analysis/README.md)
- [02 Resource Monitoring](labs/LINUX-05-monitoring-storage-troubleshooting/02-resource-monitoring/README.md)
- [03 Storage Management](labs/LINUX-05-monitoring-storage-troubleshooting/03-storage-management/README.md)
- [04 Backup and Recovery](labs/LINUX-05-monitoring-storage-troubleshooting/04-backup-and-recovery/README.md)
- [05 System Troubleshooting](labs/LINUX-05-monitoring-storage-troubleshooting/05-system-troubleshooting/README.md)
