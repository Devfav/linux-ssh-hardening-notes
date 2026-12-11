# Linux SSH Hardening Notes

Notes on locking a Raspberry Pi's real SSH service to key-only login, with the exact steps and the tests I used to prove it works.

I did this on the Pi 4 that runs my [Cowrie SSH honeypot](https://github.com/Devfav/pi-cowrie-honeypot). After I shared the Pi with outside testers over Tailscale, they could reach the real SSH on port 22 as well as the fake one on port 2222. A password alone should not guard that door, so I switched it to keys only.

## Why keys instead of passwords

* A password can be guessed, reused or stolen. A key pair cannot be guessed over the network.
* With keys, the Pi only holds the public half. The private half never leaves my laptop.
* A passphrase on the private key means a stolen key file is still locked.

## What I did, step by step

Placeholders used below: `youruser` is the Pi account, `PI_IP` is the Pi address.

### 1. Create a key pair on the laptop

```
ssh-keygen -t ed25519 -C "laptop-to-pi"
```

Choose a passphrase when asked. This makes a private key (`id_ed25519`) and a public key (`id_ed25519.pub`) in the `.ssh` folder. The private key stays on the laptop and is never shared.

### 2. Put the public key on the Pi

Linux or macOS:

```
ssh-copy-id youruser@PI_IP
```

Windows PowerShell has no ssh-copy-id, so append the key by hand:

```
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh youruser@PI_IP "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

The permissions matter. If `authorized_keys` is writable by others, SSH ignores it.

### 3. Test the key BEFORE turning passwords off

```
ssh -o PasswordAuthentication=no youruser@PI_IP
```

This must log in using the key and the passphrase. If it fails, stop and fix it. Do not continue.

### 4. Turn passwords off

Keep one logged in session open as a safety net. Then, on the Pi:

```
printf 'PasswordAuthentication no\nKbdInteractiveAuthentication no\n' | sudo tee /etc/ssh/sshd_config.d/00-keyonly.conf
sudo sshd -t
sudo systemctl reload ssh
```

* `sshd -t` checks the config for mistakes before reloading. No output means it is fine.
* The file name starts with `00` on purpose. SSH uses the first value it reads for each setting, so an earlier file wins over later files that say passwords are allowed.

### 5. Confirm the setting took effect

```
sudo sshd -T | grep -i -e passwordauthentication -e kbdinteractive
```

Expected:

```
passwordauthentication no
kbdinteractiveauthentication no
```

### 6. Prove passwords are refused

From the laptop, force the password route and skip the key:

```
ssh -o PubkeyAuthentication=no youruser@PI_IP
```

Expected result: `Permission denied (publickey)`. The server no longer even offers a password prompt. A normal login with the key still works.

## Quick check table

| Check | Command | Good result |
|---|---|---|
| Key login works | `ssh youruser@PI_IP` | Asks for key passphrase, logs in |
| Password route is closed | `ssh -o PubkeyAuthentication=no youruser@PI_IP` | `Permission denied (publickey)` |
| Setting is active | `sudo sshd -T \| grep -i passwordauthentication` | `passwordauthentication no` |

## Things that tripped me up

* **Other devices need their own key.** My iPad SSH app logged in with a password, so it stopped working. Each device gets its own key pair, and its public key is added as a new line in `~/.ssh/authorized_keys`.
* **Do not lock yourself out.** Test the key first and keep a second session open until the final test passes. If it goes wrong, a keyboard and monitor on the Pi is the fallback.
* **Config order matters.** Files in `sshd_config.d` are read in alphabetical order and the first value wins, so the `00` prefix is intentional.
* **The honeypot is unaffected.** Cowrie on port 2222 still accepts any password by design. Only the real SSH on port 22 changed.

## What I would add next (not done yet)

* Disable root login.
* Limit which users may log in with `AllowUsers`.
* Add fail2ban to block repeated failed attempts.
* Restrict SSH to the Tailscale address only.

## What I learned

* Prove a change with a test that is supposed to fail. The refused password attempt is the evidence.
* A server shared over a VPN is reachable on every port, not just the one you meant to share.
* Small details such as file permissions and config order decide whether a hardening step really works.
