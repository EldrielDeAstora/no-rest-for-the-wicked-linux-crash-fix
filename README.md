# No Rest for the Wicked – Crash Fix (Linux Memory / OOM)

### Fix crashes in heavy Proton / Vulkan games on Linux

Fixing Crashes in Heavy Proton Games on Linux (OOM / RAM / Swap Guide). Many heavy games running through Proton (especially Vulkan-based ones) can crash frequently on Linux, even on systems with 16 GB of RAM, while the same game works fine on Windows. This guide explains why it happens and shows how to fix it properly.

### Tested on
- Linux (Manjaro / Arch-based)
- 16 GB RAM
- Proton + Vulkan
- BTRFS filesystem

### Note:
- Some distros (Ubuntu, Fedora) may use systemd-oomd instead of earlyoom.
- If you do not have earlyoom installed, skip that section.

### The Problem
On Linux, Games + Proton can cause short RAM usage spikes. Linux is more conservative with memory overcommit. So when RAM + swap run out → OOM killer / earlyoom kills the game (If earlyoom is installed; otherwise the system may freeze or hard-lock).

Result: sudden crash without clear error

### (Optional) How to check (Earlyoom)

After a crash attempt:
```bash
journalctl -u earlyoom --since "10 minutes ago"
```
# The Fix
### The Solution (Overview)

- Create a proper swapfile (16–32 GB recommended)
- Adjust earlyoom to be less aggressive (Just if you have earlyoom installed)
- Tune Linux memory behavior for gaming (swappiness)

### Important Concepts (Quick Explanation)

- RAM = physical memory (fast, limited)
- Swap = disk-based memory (slow, but prevents crashes)
- Swap is used only to absorb short memory spikes, not for performance

### 1- Check Current Swap
```bash
swapon --show
```

If you see no swap or something very small (2–4 GB), this explains the crashes.

### 2- Create a Swapfile
Recommended size: 16 GB RAM → 16–32 GB swap

### Check your filesystem
```bash
lsblk -f
```

### If your filesystem is EXT4 or XFS
```bash
sudo fallocate -l 32G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```
### If your filesystem is BTRFS (very common on distros like Manjaro)

⚠️ Order matters!
```bash
sudo swapoff /swapfile 2>/dev/null
sudo rm /swapfile

sudo truncate -s 0 /swapfile
sudo chattr +C /swapfile
sudo fallocate -l 32G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```
✔️ Verify
```bash
swapon --show
```

Expected:
```bash
/swapfile  file  32G  0B
```
### Make Swap Permanent

Edit /etc/fstab:
```bash
sudo nano /etc/fstab
```

Add at the end:
```bash
/swapfile none swap defaults 0 0
```

### Test:
```bash
sudo mount -a
```

No errors = OK.

### Optional (If you use earlyoom)
### Reduce earlyoom Aggressiveness

earlyoom is useful, but too aggressive for games by default.

Edit the service:
```bash
sudo systemctl edit earlyoom
```

Paste:
```bash
[Service]
ExecStart=
ExecStart=/usr/bin/earlyoom -m 5 -s 5 -r 120
```
```bash
Apply:
sudo systemctl daemon-reexec
sudo systemctl restart earlyoom
```
What this does:

Acts only below 5% RAM; Acts only below 5% swap. Avoids killing the same process repeatedly

### Optimize Linux Memory Behavior for Games
Temporary (immediate effect):
```bash
sudo sysctl -w vm.swappiness=10
```
Permanent:
```bash
sudo nano /etc/sysctl.d/99-gaming.conf
```

Add:
```bash
vm.swappiness=10
```

Apply:
```bash
sudo sysctl --system
```
Why this helps:
- RAM is prioritized
- Swap is used only as emergency
- Less stutter, fewer crashes

### Final Result

With:
- Proper swap (16–32 GB)
- Tuned earlyoom (optional)
- Lower swappiness

Linux behaves much closer to Windows under memory pressure, and the game stops crashing due to OOM conditions.

## Questions / Help

If you have questions, feel free to open an **Issue** or start a **Discussion** in this repository.
 I’ll be happy to help if I can 🙂
