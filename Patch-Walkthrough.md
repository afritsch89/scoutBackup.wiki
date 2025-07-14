# MariaDB Patch and Upgrade Guide

This step-by-step guide walks you through backing up, preparing, upgrading, and validating a MariaDB instance using best practices, code snippets, and configuration recommendations. Assumes RHEL/CentOS-based system.

---

## ✅ STEP 1: Backup Existing Databases

> ⏳ This takes time — **start it first!**

```bash
# Remove old backup if present
rm -fr /maria/backups/prePatch

# Set open files to mitigate backup issues
ulimit -n 8192

# Run the backup
mariabackup -umariabackup -p'Chr@M@riaB@ckUP1885' --backup --target-dir='/maria/backups/prePatch'
```

---

## ⚙️ STEP 1A: Prep Scripts & Validate Package Details

Before stopping MariaDB, gather info on current and replacement packages.

### 🔍 List Currently Installed Packages

```bash
rpm --query --all | grep -i -E "mariadb|galera|jemalloc" | sort
```

Save this list. You will match it when selecting updated packages in STEP 4.

### 📦 Prepare Updated Packages

1. Download from [MariaDB Enterprise](https://mariadb.com/downloads/enterprise/enterprise-server/) (DOD Safe if needed).
2. Place the tarball in `/maria/patch/`.
3. Extract and review contents:

```bash
tar -xf /maria/patch/mariadb-enterprise-10*.tar.gz -C /maria/patch/
cd /maria/patch/mariadb-enterprise-10*
ls | sort
```

Copy output to use for STEP 4 and remove unneeded RPMs.

---

## 🔻 STEP 2: Stop MariaDB Cleanly

```bash
mariadb-admin shutdown
```

---

## ❌ STEP 3: Remove Old Packages

> 🔁 No trailing empty lines — each line but the last ends with `\`

```bash
sudo /usr/bin/rpm -e --nodeps \
  galera-enterprise-4-26.4.20-1.el8.x86_64 \
  MariaDB-backup-10.6.20_16-1.el8.x86_64 \
  MariaDB-client-10.6.20_16-1.el8.x86_64 \
  MariaDB-common-10.6.20_16-1.el8.x86_64 \
  MariaDB-compat-10.6.20_16-1.el8.x86_64 \
  MariaDB-cracklib-password-check-10.6.20_16-1.el8.x86_64 \
  MariaDB-server-10.6.20_16-1.el8.x86_64 \
  MariaDB-shared-10.6.20_16-1.el8.x86_64
```

---

## 📥 STEP 4: Install New Packages

> Use 1:1 replacements from your tarball

```bash
cls  # Clear screen for sanity

sudo /usr/bin/rpm -ivh \
  galera-enterprise-4-26.4.21-1.el8.x86_64.rpm \
  MariaDB-backup-10.6.21_17-1.el8.x86_64.rpm \
  MariaDB-client-10.6.21_17-1.el8.x86_64.rpm \
  MariaDB-common-10.6.21_17-1.el8.x86_64.rpm \
  MariaDB-compat-10.6.21_17-1.el8.x86_64.rpm \
  MariaDB-cracklib-password-check-10.6.21_17-1.el8.x86_64.rpm \
  MariaDB-server-10.6.21_17-1.el8.x86_64.rpm \
  MariaDB-shared-10.6.21_17-1.el8.x86_64.rpm
```

---

## 🔧 STEP 5: Reapply STIG-Compatible Configuration

Edit the MariaDB config:

```bash
sudo vi /etc/my.cnf.d/mariadb-enterprise.cnf
```

Paste in your STIG-compliant configuration block (see your organization’s reference).

---

## 🚀 STEP 6: Start MariaDB

```bash
sudo /bin/systemctl start mariadb.service
```

Verify operation:

```bash
# Check if databases are intact
mariadb -e 'show databases;'

# Confirm version
mariadb -e 'select @@version;'
```

---

## 🆙 STEP 6B: (Major Version Upgrade Only)

```bash
mariadb-upgrade --force --force
```

---

## 🧹 STEP 7: Cleanup Patch Files

```bash
# Retain new tarball for fallback, delete old & extracted files
rm -rf /maria/patch/mariadb-enterprise-10*/
```

---

## 📎 Optional: Monitoring Scripts

### Disk Space Monitor

```bash
#!/bin/bash
DATADIR=/maria/auditLog/
CURRENT=$(df ${DATADIR?} | grep / | awk '{ print $5}' | sed 's/%//g')
THRESHOLD=75

if [ "$CURRENT" -gt "$THRESHOLD" ]; then
  mail -s 'Disk Space Alert' user@example.com <<EOF
The data directory is nearly full. Used: $CURRENT%
EOF
fi
```

### Hourly Cron Job

```cron
0 * * * * /glide/scripts/logSizeCheck
```

---

## 🎉 You're Done!

You've backed up, patched, validated, and hardened MariaDB. Congratulations — you're now officially a MariaDB DBA.
