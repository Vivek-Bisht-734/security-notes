# Lab Charter

**Owner:** sav.vy_scriptor
**Version:** 1.0 · **Date:** 2026-12-15 · **Next review:** 2027-01-15

## 1. Purpose
I run a private cybersecurity lab to learn. This charter says what I may test, what I never touch, and how I keep my lab and my real life safe.

## 2. In scope (I may test only these)
- My own virtual box: Kali VM, Ubuntu Desktop
- My lab network: VirtualBox Host-Only, range 192.168.100.0/24
- TryHackMe, Hack The Box, PortSwigger Academy and CyLab Security Academy:
  only their own machines/labs, by their rules

## 3. Out of scope (I never touch)
- My real home network and every device on it
- Any school, university or workplace network or computer
- Any website, app or server I do not own, unless a bug-bounty program's written scope allows it
- Other people's accounts, Wi-Fi, devices or data
- The practice platforms' own servers and other players

## 4. Allowed activities (inside scope only)
Port scanning, exploiting my own lab targets, password cracking of my own
lab hashes, privilege escalation practice, malware analysis in the isolated zone / internal-network zone

## 5. Safety routine (before every risky step)
1. Take a snapshot.
2. Network mode is Host-Only or Internal. **Never Bridged.**
3. The target IP is inside my lab range 192.168.100.0/24.
4. No shared folders or clipboard sharing with a malware VM.
5. Write the goal in my lab note first.

## 6. Accounts and passwords
- Lab email only for learning accounts. Password manager + MFA on everything.
- No real passwords inside VMs. I use obviously fake ones.
- Secrets keys, tokens, VPN files never go into Git.

## 7. Data and malware
- If I find real personal data or secrets: stop, do not copy, delete any copy, note *where* I found it (not the data).
- Malware only from trusted sources, only in an Internal-network VM, never on my main computer.

## 8. If something goes wrong
1. Stop.
2. Disconnect the VM's network adapter.
3. Revert to the last good snapshot.
4. Change any password that may be exposed.
5. Write a short incident note: what, when, why, fix.
6. If a real system outside my lab was affected: stop all testing and tell my trusted contact (details in my private copy).

## 9. Publishing rules
I publish cleaned write-ups, scripts and notes. I never publish secrets,
private network details, personal data or real people's information.

## 10. Review and sign
I re-read this every [month] and before starting each new module.
Signed: sav.vy_scriptor, 2026-12-15