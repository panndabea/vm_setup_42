# 42 Berlin — Standard VM Setup

A clean, ready-to-use guide for preparing identical development VMs on 42 Berlin school computers.

Goal:
- Oracle VirtualBox
- Ubuntu Desktop VM
- SSH enabled (passwordless)
- VS Code Remote-SSH ready
- Uniform, repeatable settings for all 42 machines

You can copy/paste this directly into a repository README.

---

## 1. Requirements

On every school computer (all 42):

- Oracle VirtualBox installed
- Ubuntu Desktop ISO downloaded (same version for all machines)
- Internet access (optional but recommended)

---

## 2. Standard VirtualBox VM Configuration (apply on every host)

VM name: `student-ubuntu`

Create the VM with these exact settings to keep every VM identical.

- Type: Linux  
- Version: Ubuntu (64-bit)  
- Base Memory: 4096 MB (or 8192 MB if school PCs allow)  
- CPUs: 2  
- Video Memory: 128 MB  
- Enable 3D: Optional  
- Disk: 40 GB (VDI, dynamically allocated)

Networking:
- Adapter 1 (for SSH + VS Code)
  - Attached to: Bridged Adapter
  - Promiscuous Mode: Allow VMs
  - Cable connected: ✓
- Optional Adapter 2 (isolated debugging)
  - Attached to: Host-Only Adapter

Example table (for quick copy):

| Setting      | Value |
|--------------|-------|
| VM Name      | student-ubuntu |
| Type         | Linux |
| Version      | Ubuntu (64-bit) |
| Base Memory  | 4096 MB (or 8192 MB) |
| CPUs         | 2 |
| Video Memory | 128 MB |
| Disk         | 40 GB (VDI, dynamically allocated) |
| Adapter 1    | Bridged Adapter, Promiscuous: Allow VMs, Cable connected |
| Adapter 2    | (Optional) Host-Only Adapter |

---

## 3. Install Ubuntu Desktop (same on every machine)

Boot the VM from the Ubuntu ISO and choose these options:

- Installation type: Normal Installation  
- Download updates while installing: Yes  
- Installation disk: the 40 GB virtual disk  
- Create user: `student`  
- Password: `student` (password will later be unnecessary for SSH if you use key-based auth)

After installation, reboot the VM.

---

## 4. Install SSH Server inside the VM (precise steps)

Run these commands inside the VM as the `student` user:

1. Update packages and install OpenSSH:
   ```bash
   sudo apt update
   sudo apt install -y openssh-server
   ```

2. Enable and start the SSH service:
   ```bash
   sudo systemctl enable --now ssh
   ```

3. Optional: allow SSH through UFW (Ubuntu firewall):
   ```bash
   sudo ufw allow OpenSSH
   sudo ufw enable   # only if you want the firewall active on the VM
   sudo ufw status
   ```

4. Verify SSH is listening:
   ```bash
   ss -tlnp | grep ':22'   # should show sshd listening on 0.0.0.0:22 or the guest IP:22
   sudo systemctl status ssh
   ```

Notes:
- If Adapter is "Bridged", sshd will be reachable directly on the VM's LAN IP (no port-forwarding required).
- If Adapter is "NAT", use VirtualBox port forwarding to reach guest port 22 from the host.

---

## 5. Get the VM's IP (quick & reliable)

Inside the VM, run one of:

- Preferred (shows IPv4 addresses):
  ```bash
  hostname -I
  ```
  or
  ```bash
  ip -4 addr show scope global
  ```

- Inspect all interfaces:
  ```bash
  ip a
  ```

Interpretation:
- Bridged: use the LAN-range address (e.g., 192.168.x.y). SSH to `student@192.168.x.y`.
- NAT: guest IP will be in VirtualBox NAT subnet (e.g., 10.0.2.15) and is not directly reachable from the host without port forwarding.

---

## 6. Configure password-less SSH (on the host) — use ed25519 key named ed2334_id_ed25519

Perform these steps on the host machine (the physical school PC running VirtualBox).

1. Create an ed25519 keypair (example filename: ed2334_id_ed25519):
   ```bash
   ssh-keygen -t ed25519 -f ~/.ssh/ed2334_id_ed25519 -C "student-host-key" -N ""
   ```
   - -t ed25519: modern, compact key algorithm
   - -f: sets the filename (keeps other keys separate)
   - -N "": creates key without passphrase; omit -N "" if you want a passphrase

2. Copy the public key to the VM:

- If VM is reachable by IP (Bridged):
  ```bash
  ssh-copy-id -i ~/.ssh/ed2334_id_ed25519.pub student@192.168.x.y
  ```
  or if ssh-copy-id is unavailable:
  ```bash
  cat ~/.ssh/ed2334_id_ed25519.pub | ssh student@192.168.x.y "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat > ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
  ```

- If VM uses NAT + port-forwarding (host port 2222 forwarded to guest 22), copy using the forwarded host port:
  ```bash
  ssh-copy-id -i ~/.ssh/ed2334_id_ed25519.pub "-p 2222 student@127.0.0.1"
  ```
  or:
  ```bash
  cat ~/.ssh/ed2334_id_ed25519.pub | ssh -p 2222 student@127.0.0.1 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat > ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
  ```

3. Test login (no password prompt):
   - For bridged:
     ```bash
     ssh -i ~/.ssh/ed2334_id_ed25519 student@192.168.x.y
     ```
   - For NAT+port-forward:
     ```bash
     ssh -i ~/.ssh/ed2334_id_ed25519 -p 2222 student@127.0.0.1
     ```

If the connection succeeds without asking for a password, passwordless SSH is correctly configured.

---

## 7. VirtualBox port-forwarding (what to forward and where)

Recommendation:
- Preferred: use Bridged Adapter → each VM receives a LAN IP → no port forwarding required.
- If Bridged isn't possible, use NAT with port forwarding from host -> guest port 22.

A. GUI method (VirtualBox Manager)
1. Power off the VM.
2. Select VM → Settings → Network.
3. Ensure Adapter 1 is "Attached to: NAT".
4. Open "Advanced" → click "Port Forwarding".
5. Add a rule:
   - Name: SSH
   - Protocol: TCP
   - Host IP: 127.0.0.1 (leave blank to listen on all host interfaces)
   - Host Port: 2222  (choose a unique host port per host/VM)
   - Guest IP: (leave blank or enter guest IP such as 10.0.2.15)
   - Guest Port: 22
6. Save settings and start the VM.
7. Connect from host to the VM with:
   ```bash
   ssh -i ~/.ssh/ed2334_id_ed25519 -p 2222 student@127.0.0.1
   ```

B. Command-line (VBoxManage)
```bash
# Example: add rule "guestssh" forwarding host 2222 -> guest 22 on Adapter1
VBoxManage modifyvm "student-ubuntu" --natpf1 "guestssh,tcp,127.0.0.1,2222,,22"
```
- To delete the rule:
```bash
VBoxManage modifyvm "student-ubuntu" --natpf1 delete "guestssh"
```

Notes on host port selection:
- If multiple VMs run on the same host, each forwarded host port must be unique (e.g., 2221, 2222, 2223).
- If you use 127.0.0.1 as Host IP, the forwarded port is only accessible on the host itself. Leaving Host IP blank (or using 0.0.0.0) exposes the port to the host network — only do that if you intend remote access from other machines.

---

## 8. VS Code Remote - SSH Setup (exact config examples)

1. Install the "Remote - SSH" extension in VS Code.

2. Open your SSH config file in VS Code:
   - Command Palette → Remote-SSH: Open SSH Configuration File...
   - Choose the config file (usually ~/.ssh/config).

3. Add one of these entries depending on networking mode:

- If Bridged (VM IP 192.168.x.y):
  ```
  Host student-ubuntu
      HostName 192.168.x.y
      User student
      IdentityFile ~/.ssh/ed2334_id_ed25519
      IdentitiesOnly yes
  ```

- If NAT + port forwarded to host 2222 (connect via localhost):
  ```
  Host student-ubuntu-local
      HostName 127.0.0.1
      Port 2222
      User student
      IdentityFile ~/.ssh/ed2334_id_ed25519
      IdentitiesOnly yes
  ```

4. Connect: Remote-SSH → Connect to Host → choose the Host entry you added.

Troubleshooting VS Code SSH:
- Use the "Remote - SSH" output channel to view connection logs.
- Ensure private key file permissions:
  ```bash
  chmod 600 ~/.ssh/ed2334_id_ed25519
  ```

---

## 9. Replication Checklist (clear, per workstation)

On each of the 42 school workstations, perform:

1. Install VirtualBox.  
2. Copy the same Ubuntu Desktop ISO to the workstation.  
3. Create VM `student-ubuntu` with standardized settings.  
4. Network decision:
   - Prefer: Adapter 1 → Bridged Adapter (recommended).
   - Alternative: Adapter 1 → NAT and add port-forwarding (host port 2222 → guest 22). If you use NAT and run multiple VMs on a host, ensure each host port is unique.  
5. Install Ubuntu Desktop in the VM and create user `student`.  
6. In VM: install and enable SSH server (see section 4).  
7. On host: generate ed25519 keypair named `ed2334_id_ed25519`:
   ```bash
   ssh-keygen -t ed25519 -f ~/.ssh/ed2334_id_ed25519 -N ""
   ```
8. Copy host public key to VM's `~/.ssh/authorized_keys` (see section 6).  
9. Add the appropriate SSH config entry for VS Code (section 8).  
10. Verify: From host, SSH into VM (bridged or NAT+port) using the new key, then connect with VS Code.

---

## 10. Troubleshooting & Tips (precise actions)

- No IP shown in VM:
  - Check VirtualBox → VM Settings → Network → Adapter type and "Cable connected".
  - If Bridged: ensure host network allows multiple MAC addresses (some networks block them).
  - Restart the VM network:
    ```bash
    sudo systemctl restart NetworkManager
    sudo dhclient -v
    ```

- SSH authentication failing:
  - Confirm `authorized_keys` on VM:
    ```bash
    ls -l ~/.ssh
    sed -n '1,120p' ~/.ssh/authorized_keys
    ```
  - Ensure permissions:
    ```bash
    chmod 700 ~/.ssh
    chmod 600 ~/.ssh/authorized_keys
    ```
  - On host, ensure private key permissions:
    ```bash
    chmod 600 ~/.ssh/ed2334_id_ed25519
    ```

- Port-forwarding not working:
  - Make sure the VM is powered off when editing some GUI settings (recommended).
  - Verify rules with VBoxManage:
    ```bash
    VBoxManage showvminfo "student-ubuntu" --machinereadable | grep natpf
    ```
  - Test connectivity:
    ```bash
    nc -vz 127.0.0.1 2222
    ssh -v -i ~/.ssh/ed2334_id_ed25519 -p 2222 student@127.0.0.1
    ```

- Multiple identical hostnames: use unique SSH Host entries in `~/.ssh/config` (e.g., `student-ubuntu-01`, `student-ubuntu-02`) and/or unique host ports for NAT.

- Security note: keys without passphrases on shared machines are higher risk — ensure filesystem and account security, and consider passphrases or agent usage.

---
