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

## 4. Install SSH Server inside the VM

Open a terminal in the VM and run:

```bash
sudo apt update
sudo apt install -y openssh-server
sudo systemctl enable ssh
sudo systemctl start ssh

# optional: check status
systemctl status ssh
```

---

## 5. Get the VM’s IP

Inside the VM, run:

```bash
ip a
```

Look for the IP address on the bridged interface, e.g. `192.168.x.y`. This is the VM’s SSH address.

---

## 6. Configure Password-less SSH (host machine)

This is performed on the **host** (the school computer running VirtualBox), once per computer.

Step 1 — Generate an SSH key pair (do once per host):

```bash
ssh-keygen -t rsa -b 4096
# Press ENTER for all prompts (accept defaults)
# Keys are stored in ~/.ssh/id_rsa and ~/.ssh/id_rsa.pub
```

Step 2 — Copy the public key to the VM (replace with the VM IP):

```bash
ssh-copy-id student@192.168.x.y
```

If `ssh-copy-id` is not available:

```bash
cat ~/.ssh/id_rsa.pub | ssh student@192.168.x.y "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

Test the connection:

```bash
ssh student@192.168.x.y
# Should log in without asking for a password
```

---

## 7. VS Code Remote - SSH Setup

1. Install the extension:
   - In VS Code: Extensions → search for "Remote - SSH" → Install

2. Add an SSH config entry:
   - Open the SSH config file:
     - Command Palette → `Remote-SSH: Open SSH Config File`
   - Add this entry (replace `192.168.x.y` with the VM IP):

```text
Host student-ubuntu
    HostName 192.168.x.y
    User student
    IdentityFile ~/.ssh/id_rsa
```

3. Connect from VS Code:
   - Remote SSH → Connect to Host → `student-ubuntu`

Note: If each host has a different VM IP, update the config on each workstation accordingly.

---

## 8. Replication Checklist (do on each of the 42 workstations)

Follow these steps on each workstation to produce identical VMs:

1. Install VirtualBox  
2. Copy the Ubuntu ISO to the workstation  
3. Create the VM using the standardized settings above  
4. Install Ubuntu Desktop in the VM  
5. Install and enable SSH server in the VM  
6. Generate a local SSH keypair on the host workstation  
7. Copy the host public key to the VM (`~/.ssh/authorized_keys`)  
8. Add the SSH config entry for VS Code on the host

When complete on all 42 machines, each will run identical Ubuntu Desktop VMs and accept key-based SSH connections accessible via VS Code.

---

## 9. Optional: Automation (recommended for speed)

If you'd like to automate the 42-machine setup, you can create:

- A VirtualBox creation script (VBoxManage commands)
- An SSH provisioning script (apt installs, user creation)
- A preseed or cloud-init style automated install config for Ubuntu

I can generate:
- VBoxManage scripts to create & configure VMs
- shell scripts to run inside the VM to install SSH and other packages
- an automated installer config (seed file) to fully automate the VM install

This can reduce a manual 42-machine setup to ~15 minutes.

---

## 10. Troubleshooting & Tips

- If VM networking shows no IP, verify the VM's Adapter is set to the correct bridged interface and that the host network allows multiple MAC addresses.  
- Ensure firewall settings on the host or network do not block SSH.  
- If using multiple hosts with same hostname, use unique Host entries in `~/.ssh/config` (e.g., `student-ubuntu-01`, etc.).  
- Keep the Ubuntu ISO version identical across all installs to avoid software/version drift.

---

## Summary

After following this guide, all 42 systems will:

- Run identical Ubuntu Desktop VMs
- Accept SSH connections without passwords (key-based)
- Be accessible through VS Code Remote - SSH
