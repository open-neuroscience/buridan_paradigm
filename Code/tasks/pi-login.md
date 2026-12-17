# Task: Pi login

Status: waiting on Andre (decision)

Goal: the Pi's login is not published, and each arena has its own password or key.

Inputs:
- `README.md` states the Pi user name and password.
- The GUI defaults to the same user name and password
  (`bonsai/src/Buridan.Bonsai/Network/CreatePiConnection.cs`), and `RestartPiServer.cs`
  uses the password for `sudo -S systemctl restart buridan-server`.
- `docs/getting-started.md`, section 6 (security notes).

Done when:
- `README.md` no longer contains the password;
- setup (`pi/scripts/setup_pi.sh` or the getting-started guide) makes the user set
  their own password, or sets up SSH keys;
- the GUI no longer pre-fills a shared password.

Open decisions:
- A new password per arena, or SSH keys? With keys, restarting the service still needs
  sudo: a sudoers rule that allows only `systemctl restart buridan-server` would cover it.
- Is github.com/open-neuroscience/buridan_paradigm public?
