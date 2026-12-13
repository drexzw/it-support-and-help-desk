# New Employee Onboarding & Endpoint Security Hardening

> **Ticket #HD-1147** | Priority: Medium | Requested by: Office Manager | Assigned to: Victor Z. (Junior IT Support Technician) | Status: Closed
> **Subject:** Provision and harden a Linux endpoint for a new front-desk hire

## Project Overview

BarberPro Studios LLC is a growing business that needs a repeatable, secure process for onboarding new employees onto its systems. This lab simulates the Help Desk ticket that comes in when a new hire starts: create their account, lock the endpoint down to a reasonable security baseline, and prove — not just claim — that it all actually works before closing the ticket.

## Business Scenario

The new hire, **Jason Will** (`jwill`), was joining BarberPro's front-desk staff and needed a Linux endpoint account. As the Junior IT Support Technician on the ticket, my job was to:

- Create the user account and put it in the right access group
- Configure a password policy that meets baseline security expectations
- Harden remote access to the box (SSH) so it isn't sitting wide open
- Put a firewall and brute-force protection in front of it
- Verify every control actually holds — against the real account, not just the config file
- Document the process the way a help desk ticket write-up should read, including what broke and how I fixed it

---

## Objectives

- Create and manage Linux user accounts
- Assign users to appropriate groups
- Enforce a password aging policy
- Harden SSH access (key-based auth, non-default port, restricted users)
- Configure a host firewall (UFW)
- Deploy brute-force protection (Fail2ban)
- Verify user access and system configuration end-to-end
- Document the onboarding process using IT support procedures — including the troubleshooting encountered along the way

---

## Environment

**Operating System:** Ubuntu 26.04 LTS (running under WSL2 on Windows)
**System Role:** Linux workstation/server environment used to simulate an employee endpoint
**Users involved:**
- `victor_zw` — admin/sudo account performing the onboarding
- `jwill` (Jason Will) — new employee account, front-desk-staff

---

## Tools Used

| Category | Tools |
|---|---|
| User & group management | `adduser`, `usermod`, `id`, `groups` |
| Password policy | `chage`, `/etc/login.defs` |
| SSH hardening | `/etc/ssh/sshd_config`, `sshd -t`, `systemctl edit ssh.socket` |
| Firewall | `ufw` |
| Brute-force protection | `fail2ban`, `/etc/fail2ban/jail.local` |
| Verification | `ss -tulpn`, `systemctl status`, `fail2ban-client status` |

Every command run during the lab, grouped by phase, is in [`docs/commands.md`](docs/commands.md).

---

## Related Documentation

| Doc | What's in it |
|---|---|
| [`commands.md`](docs/commands.md) | Every command from this lab, grouped by phase — copy/paste reference |
| [`docs/endpoint-security-report.md`](docs/endpoint-security-report.md) | Manager-facing summary: controls implemented, verification results, residual risk |
| [`docs/troubleshooting.md`](docs/troubleshooting.md) | Full write-up of the issues hit during the build — symptom, root cause, fix, verification |
| [`docs/deployment-checklist.md`](docs/deployment-checklist.md) | Sign-off checklist used to close the ticket |

---

## Implementation Walkthrough

### 1. Create the User & Assign Groups
![Create and add user](screenshots/01-create-and-add-user.png)

Created the `jwill` account with `sudo adduser jwill`, set full name (Jason Will), and added the account to the `front-desk-staff` group with `usermod -aG front-desk-staff jwill`. Verified group membership with `id jwill` and `groups jwill`.

### 2. Confirm Least Privilege
![Change password policy](screenshots/02-change-password-policy.png)

Confirmed `jwill` does **not** have sudo rights (`sudo -U jwill -l` → "not allowed to run sudo") before moving into password policy configuration.

### 3. Set Password Aging Policy
![Change password policy](screenshots/02-change-password-policy.png)

![Password aging policy](screenshots/03-password-aging-policy.png)

Applied a per-user aging policy with:
```
sudo chage -m 7 -M 90 -W 14 -I 7 jwill
```
Then set the same values as the system-wide default in `/etc/login.defs`:
```
PASS_MAX_DAYS   90
PASS_MIN_DAYS   7
PASS_WARN_AGE   14
```
This enforces a 90-day max password age, a 7-day minimum between changes (to prevent password cycling), and a 14-day expiry warning.

### 4. Harden SSH — Move Off the Default Port
![Ssh port change socket override fix](screenshots/04-ssh-port-change-socket-override-fix.png)

Edited `/etc/ssh/sshd_config` and set the listening port to `2222`. Confirmed the change was staged with:
```
sudo sshd -T | grep -E "permitrootlogin|passwordauthentication|port"
```
**Ran into a real issue here:** connecting on port 2222 kept failing with "Connection refused" even after the config edit and a service restart — across `127.0.0.1`, the private IP, and the public interface IP. Root cause: on this Ubuntu setup, **`ssh.socket` was overriding the port defined in `sshd_config`**, since socket activation controls the listening port independently of the daemon config. Fixed it with a socket override:
```
sudo systemctl edit ssh.socket
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket
```
After that, `ssh -p 2222 jwill@<server-ip>` connected and prompted for host key verification as expected. Full breakdown in [`docs/troubleshooting.md`](docs/troubleshooting.md).

### 5. Install and Configure the Firewall
![Install ufw](screenshots/05-install-ufw.png)

![Configure ufw status](screenshots/06-configure-ufw-status.png)

UFW wasn't installed by default (`sudo: 'ufw': command not found`), so it was installed via `apt install ufw` along with its dependencies (`iptables`, `nftables`, etc.). Configured a default-deny posture:
```
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 2222/tcp
sudo ufw enable
```
Verified with `sudo ufw status verbose` — confirmed active, default deny incoming, and only 2222/tcp (v4 + v6) allowed in.

### 6. Set Up SSH Key-Based Authentication
![Ssh key auth setup](screenshots/07-ssh-key-auth-setup.png)

Backed up the working config first (`sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak`), then built out the `.ssh` directory structure for key-based login:
```
mkdir -p ~/.ssh
chmod 700 ~/.ssh
touch ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```
Validated the edited config with `sudo sshd -t` before restarting the service (`systemctl restart ssh`) — catches syntax errors before they lock you out of the session.

### 7. Restrict SSH Access by User
![Restrict ssh by user](screenshots/08-restrict-ssh-by-user.png)

Locked SSH down further in `sshd_config`:
```
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
AllowUsers victor_zw jwill

Match User jwill
    MaxAuthTries 3
```
Root login is disabled, only key-based auth is allowed by default, and only two named accounts can connect at all. `jwill` specifically gets a tighter `MaxAuthTries 3` to feed into the Fail2ban jail below.

### 8. Configure Fail2ban
![Fail2ban jail config](screenshots/09-fail2ban-jail-config.png)

Set up `/etc/fail2ban/jail.local` to monitor SSH:
```
[sshd]
enabled  = true
port     = ssh
maxretry = 3
findtime = 10m
bantime  = 1h
```
Three failed attempts within a 10-minute window triggers a 1-hour IP ban.

### 9. Verify SSH Is Listening Correctly
![Ssh service status](screenshots/10-ssh-service-status.png)

![Ssh port listening check](screenshots/11-ssh-port-listening-check.png)

Confirmed via `systemctl status ssh` that the service was active and the log line explicitly showed `Server listening on 0.0.0.0 port 2222`. Double-checked with `ss -tulpn | grep ssh`, confirming `sshd` bound to `0.0.0.0:2222`.

### 10. Test the SSH Hardening End-to-End
![Ssh access verification](screenshots/12-ssh-access-verification.png)

Ran negative tests before positive ones:
- `ssh jwill@<ip>` (no port) → refused — port 22 is closed, as expected.
- `ssh victor_zw@<ip>` (no port) → refused — same reason.
- `ssh -p 2222 victor_zw@<ip>` → **succeeds**, authenticated via SSH key.
- `ssh -p 2222 jwill@<ip>` → **denied (publickey)** — correct, since `jwill` had no key loaded yet at this point.

This confirmed the hardening was actually enforcing what it was supposed to: unauthorized users and the default port are both blocked, and key-based auth for the authorized account works.

### 11. Troubleshoot Fail2ban Startup Failure
![Fail2ban start failure](screenshots/13-fail2ban-start-failure.png)

![Fail2ban troubleshooting](screenshots/14-fail2ban-troubleshooting.png)

`systemctl start fail2ban` came up as `failed (Result: exit-code)`. Diagnosed with `fail2ban-client -t`, which returned:
```
ERROR - Failed during configuration: While reading from '/etc/fail2ban/jail.conf' [line 282]: section 'sshd' already exists
```
**Root cause:** a duplicate `[sshd]` section between the packaged `jail.conf` and the custom `jail.local`, left over from earlier edits/reinstalls. Attempted a package reinstall first (`apt-get install --reinstall fail2ban`), which didn't fully resolve it since the local override files persisted. Full breakdown, including the dead ends, in [`docs/troubleshooting.md`](docs/troubleshooting.md).

### 12. Resolve the Fail2ban Conflict
![Fail2ban fix verification](screenshots/15-fail2ban-fix-verification.png)

Fixed it by removing the stale local override files and rebuilding the jail config cleanly:
```
sudo rm -f /etc/fail2ban/jail.local
sudo rm -rf /etc/fail2ban/jail.d/*
sudo nano /etc/fail2ban/jail.local   # re-added the sshd jail settings only
sudo fail2ban-client -t              # OK: configuration test is successful
sudo systemctl restart fail2ban
sudo fail2ban-client status sshd     # jail active, 0 currently banned
```
**Lesson learned:** Fail2ban merges `jail.conf`, `jail.d/*.conf`, and `jail.local` — if the same section is defined in more than one of those, the parser fails outright rather than merging silently. Keeping all custom jail definitions in a single `jail.local` file (and clearing `jail.d`) avoids the conflict.

### 13. Final Firewall & Port Verification
![Final firewall port check](screenshots/16-final-firewall-port-check.png)

Re-ran `ss -tulpn` and `ufw status verbose` after the Fail2ban fix to confirm nothing had regressed: `sshd` still listening only on `2222`, UFW still active with default-deny incoming and only `2222/tcp` allowed.

### 14. Final Endpoint Readiness Check — jwill Account
![Final jwill account verification](screenshots/17-final-jwill-account-verification.png)

Completed the onboarding by provisioning `jwill`'s own SSH key access and proving the security controls hold under real conditions:
```
sudo mkdir -p /home/jwill/.ssh
sudo cp ~/.ssh/authorized_keys /home/jwill/.ssh/authorized_keys
sudo chown -R jwill:jwill /home/jwill/.ssh
sudo chmod 700 /home/jwill/.ssh
sudo chmod 600 /home/jwill/.ssh/authorized_keys
```
Then validated the full policy stack in one pass:
- Forced password change on first login (administrator-enforced) — accepted.
- Re-entering the same password → **rejected** ("password is the same as the old one").
- A password containing the username → **rejected** ("BAD PASSWORD: contains the username").
- Enough consecutive failed login attempts → account temporarily locked out under the `MaxAuthTries 3` / Fail2ban policy.

Every control configured earlier in the lab — password aging, weak-password rejection, SSH key requirement, per-user auth limits, and Fail2ban banning — was independently verified working against the actual new-hire account.

---

## Troubleshooting & Lessons Learned

Two real issues came up during this build, and both are worth calling out because they reflect actual on-the-job debugging rather than a clean, scripted walkthrough. The full diagnostic trail — including the dead ends — is in [`docs/troubleshooting.md`](docs/troubleshooting.md).

1. **SSH port change not taking effect** — `sshd_config` correctly specified port 2222, but connections kept refusing. The cause was `ssh.socket` overriding the daemon's listening port via socket activation. Fixed with a `systemctl edit ssh.socket` override, not a `sshd_config` change.
2. **Fail2ban failing to start** — a duplicate `[sshd]` jail section across `jail.conf` and `jail.local` caused the config parser to fail outright. Fixed by consolidating all custom jail rules into a single `jail.local` and clearing `jail.d`.

---

## Outcome

By the end of this lab, the endpoint met the following state:

- New employee account created, grouped, and permission-scoped correctly
- Password aging policy enforced system-wide and per-user
- SSH restricted to key-based auth, non-default port (2222), and a named allowlist of two users
- Root login disabled entirely
- UFW active with default-deny incoming, allowing only the SSH port
- Fail2ban actively monitoring SSH and banning after 3 failed attempts within 10 minutes
- All controls verified against the live `jwill` account, not just assumed from config files

See [`docs/deployment-checklist.md`](docs/deployment-checklist.md) for the sign-off checklist used to close this ticket, and [`docs/endpoint-security-report.md`](docs/endpoint-security-report.md) for the manager-facing summary.
