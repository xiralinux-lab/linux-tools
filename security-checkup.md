# security-checkup: what it checks and why

A plain-English security checkup for Debian-based Linux (Debian, Ubuntu, Mint). You don't need to know nmap or read logs: it tells you what it found and whether it matters.

Script: [`security-checkup`](security-checkup)

Run it: type `security-checkup` in a terminal (asks for your sudo password once).
It only looks. The one thing it changes is refreshing apt's package list.

The first run records what's "normal" for this PC. Every later run compares to that
and flags anything NEW. If the new thing was you (you installed something, added a key),
run `security-checkup --accept` and it becomes the new normal.

Reports are kept in `~/.local/share/security-checkup/reports/`. If you see a WARN, read that report closely.

**OK** = fine. **NOTE** = worth knowing, not urgent. **WARN** = look at it now.

---

## 1. Updates
**What:** Are updates waiting? Are any of them security fixes? Is the PC running its newest kernel?

**Why:** Most real break-ins use holes that were already fixed. The fix just wasn't installed yet.
This is the most important check of all.

**Watch for:** security updates waiting more than a few days.

## 2. Open doors
**What:** Which programs are listening for connections from other machines.

**Why:** An attacker can only get in through an open door. Installing software sometimes
opens one without telling you.

**Watch for:** a NEW door, or one marked "unknown".

Typical on a desktop: SSH (22) if you use it, clock sync (123), network discovery (5353).

## 3. SSH
**What:** SSH is your remote-login door. The check asks whether it accepts passwords or only keys,
whether root can log in, and which keys are allowed in.

**Why:** A key is like a 600-character password that can't be guessed.
A password can be guessed. Every allowed key is a way in, so you should know every one.

**Watch for:** a NEW key you didn't add.

## 4. Logins
**What:** Failed SSH logins over the last 30 days, and the most recent successful remote logins.

**Why:** Failed logins show someone knocking. A successful login you didn't make is the
most serious thing this script can show.

**Watch for:** many failures, or a login that wasn't you.

## 5. Accounts
**What:** Who can log in, and who has sudo (full control).

**Why:** Attackers who get in often create a quiet extra account so they can come back.

**Watch for:** any NEW name.

## 6. Things that start by themselves
**What:** Services, autostart programs and scheduled jobs (cron).

**Why:** Unwanted programs make sure they restart with every boot. This is where they hide.

**Watch for:** a NEW item right after you installed nothing.

## 7. Devices on your network
**What:** Every device on your home network, by its MAC address (a fixed hardware ID) and maker.
Needs nmap installed. Without it the list is partial and isn't compared.

**Why:** A device you don't recognize may be someone on your Wi-Fi.

**Watch for:** a NEW device. (Phones, TVs and visitors count. Usually it's innocent.)

## 8. Right now
**What:** How busy the PC is and which programs use the most CPU.

**Why:** Hidden programs, such as crypto miners, show up as heavy CPU use while you're doing nothing.

**Watch for:** an unknown program near the top while the PC should be idle.

---

## When to run it
- **Monthly**, as a routine.
- **After installing** anything outside Debian's own repos.
- **Right away** if the fan roars while the PC is idle, the network is slow for no reason,
  or anything looks off.

## Things the script can't check (your habits)
- Install from Debian's repos when you can. Be wary of `curl ... | bash` from random sites.
- Give AI agents only the access the task needs.
- Router, twice a year: update its firmware, use a strong admin password, no port forwarding
  you don't need, UPnP off.
