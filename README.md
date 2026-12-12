# VAPT Lab Notes

Notes, evidence and write-ups from a hands-on beginner VAPT (Vulnerability Assessment and Penetration Testing) learning project, built to prepare for real engagements and, later, bug bounty work.

This repository documents what actually happened, including the mistakes. Every issue hit during setup is recorded with its cause and fix, so the lab can be rebuilt without repeating them.

## Scope and safety rules

- Only my own lab machines and intentionally vulnerable practice targets are ever tested.
- The vulnerable target lives on an isolated virtual network with no route to the internet or my home network.
- This repository holds lab work only. No client data, client names, real IP addresses or real findings from any employer engagement are ever committed.
- Large files (VM disks, archives, packet captures) are excluded through `.gitignore`.

## Repository layout

| Folder | Purpose |
|---|---|
| `notes/` | Write-ups and learning notes per topic |
| `evidence/` | Screenshots and command output supporting the write-ups |
| `reports/` | Practice pentest reports |

## Lab overview

```
 Ubuntu 26.04 host (KVM / libvirt / virt-manager)
   |
   +-- labnet (isolated virtual switch, 10.77.77.0/24, no forwarding)
         |
         +-- kali             10.77.77.134   attacker
         +-- metasploitable2  10.77.77.158   deliberately vulnerable target
```

Addresses come from the `labnet` DHCP range (10.77.77.100 to 10.77.77.200) and may differ on a rebuild. The host side of the switch is `10.77.77.1`.

### Host

| Item | Value |
|---|---|
| Machine | ASUS ROG Zephyrus G15 |
| CPU | AMD Ryzen 9 6900HS, 16 threads, virtualization supported |
| RAM | 14 GB |
| OS | Ubuntu 26.04.1 LTS, dual boot with Windows |
| Secure Boot | Enabled |
| VM storage | Dedicated 64 GB ext4 partition mounted at `/mnt/vms` |

### Virtual machines

| VM | RAM | vCPUs | Disk bus | NIC | Network |
|---|---|---|---|---|---|
| kali (Kali Linux 2026.3, QEMU image) | 4 GB | 4 | virtio | virtio | labnet only |
| metasploitable2 | 512 MB | 1 | IDE | e1000 | labnet only |

Metasploitable 2 uses older emulated hardware (IDE disk, e1000 network card, VGA video) because its 2008 era Linux kernel (2.6.24) predates the fast virtio drivers.

## Setup walkthrough

### 1. Check the hardware and storage

```
free -h
nproc && lscpu | grep "Model name"
df -h
lsblk -f
egrep -c '(vmx|svm)' /proc/cpuinfo
```

The virtualization check printed 16, one per CPU thread, which means hardware virtualization is available. The existing `/mnt/vms` partition meant the roughly 18 GB of VM disks would not need to compete with the root partition (about 40 GB free).

### 2. Choose the hypervisor

The original plan used VirtualBox. Checks before installing:

```
mokutil --sb-state
lsmod | grep -E "kvm|vbox"
```

Result: Secure Boot was enabled and the `kvm_amd` module was already loaded. See Issue 2 for the decision.

Installed KVM tooling and confirmed it worked:

```
sudo apt install -y qemu-system-x86 libvirt-daemon-system libvirt-clients virt-manager
sudo virsh list --all
```

An empty VM table with no error means the hypervisor is working. Then added my user to the VM management groups (least privilege, so day to day work does not need root):

```
sudo usermod -aG libvirt,kvm $USER
```

After logging out and back in, `virsh -c qemu:///system list --all` worked without `sudo`.

### 3. Create the isolated lab network

`labnet.xml`:

```xml
<network>
  <name>labnet</name>
  <bridge name="virbr-lab" stp="on" delay="0"/>
  <ip address="10.77.77.1" netmask="255.255.255.0">
    <dhcp>
      <range start="10.77.77.100" end="10.77.77.200"/>
    </dhcp>
  </ip>
</network>
```

The network has no `<forward>` element. That absence is what makes it isolated: libvirt will not NAT or route its traffic to anything else. Registered with:

```
virsh -c qemu:///system net-define /mnt/vms/vapt-lab/labnet.xml
virsh -c qemu:///system net-start labnet
virsh -c qemu:///system net-autostart labnet
```

### 4. Kali Linux

1. Downloaded the QEMU image from the official kali.org page.
2. Verified the SHA-256 checksum against the value published on kali.org. It matched.
3. Extracted it onto the VM partition with `7z x ... -o/mnt/vms/vapt-lab/`.
4. Imported it as a VM with `virt-install --import`, 4 GB RAM, 4 vCPUs, virtio disk, initially on the `default` NAT network so it could update.
5. Changed the default password immediately (default credentials are a classic real world finding, so the habit starts here).
6. Ran `sudo apt update && sudo apt full-upgrade -y`, rebooted, and confirmed the new kernel with `uname -r` (7.2.15+kali-amd64).
7. Took a `clean-baseline` snapshot while the VM was powered off.

### 5. Metasploitable 2

1. Downloaded `metasploitable-linux-2.0.0.zip` from the official SourceForge project page.
2. Checked the MD5 checksum (`abb0a95bd4422397ed235a7284e2ed7f`). See Issue 6 for the limits of this verification.
3. Extracted the zip and converted the VMware disk to qcow2:

```
qemu-img convert -f vmdk -O qcow2 Metasploitable.vmdk metasploitable2.qcow2
```

4. Created the VM attached to `labnet` only, with older hardware models:

```
virt-install --connect qemu:///system --name metasploitable2 --memory 512 --vcpus 1 \
  --disk path=/mnt/vms/vapt-lab/metasploitable2.qcow2,format=qcow2,bus=ide \
  --import --osinfo ubuntu8.04 --network network=labnet,model=e1000 \
  --graphics spice --video vga --noautoconsole
```

5. Left the default credentials unchanged on purpose. They are part of what a scan should discover.

### 6. Move Kali onto labnet

Kali was switched from `default` (internet) to `labnet` (isolated) before any attack practice:

```
virsh -c qemu:///system detach-interface kali network --config
virsh -c qemu:///system attach-interface kali network labnet --model virtio --config
virsh -c qemu:///system domiflist kali
```

`domiflist` confirmed a single interface on `labnet`.

### 7. Verify isolation from inside the VMs

Verification means testing behavior, not only reading the configuration.

| Test | From | Result | Meaning |
|---|---|---|---|
| `ping 10.77.77.1` | metasploitable2 | 2 of 2 replies | Target can reach the host side of labnet |
| `ping 8.8.8.8` | metasploitable2 | `Network is unreachable` | Target has no route to the internet (expected) |
| `ping 10.77.77.158` | kali | 2 of 2 replies | Attacker can reach the target |
| `ping 8.8.8.8` | kali | `Network is unreachable` | Attacker is cut off from the internet (expected) |

Two independent layers produce this result: the DHCP lease gives no default gateway, and `labnet` has no forward mode, so the host would not route the traffic even if a VM tried.

### 8. Final snapshots

| VM | Snapshot | State captured |
|---|---|---|
| kali | `clean-baseline` | Updated, password changed, on the internet connected NAT network |
| kali | `labnet-ready` | Updated, on labnet only, path to the target verified |
| metasploitable2 | `clean-baseline` | Fresh import, labnet only, default credentials |

Reset commands:

```
virsh -c qemu:///system snapshot-revert kali labnet-ready
virsh -c qemu:///system snapshot-revert metasploitable2 clean-baseline
```

## Issues encountered and how they were solved

### Issue 1: Permission denied writing to /mnt/vms

**Symptom**

```
touch: cannot touch '/mnt/vms/test.txt': Permission denied
```

**Cause:** `/mnt/vms` is owned by root, so a normal user cannot write there. VirtualBox or libvirt tooling run as a normal user would fail later with a more confusing error.

**Fix:** Rather than changing ownership of the whole partition (which already held other projects), create a dedicated folder and give only that folder to my user:

```
sudo mkdir -p /mnt/vms/vapt-lab
sudo chown $USER:$USER /mnt/vms/vapt-lab
```

**Lesson:** Test write access before downloading large files. Change ownership of the smallest folder that solves the problem.

### Issue 2: Secure Boot made VirtualBox the wrong choice

**Symptom:** None yet, found during pre-install checks. `mokutil --sb-state` reported `SecureBoot enabled`, and `kvm_amd` was already loaded.

**Cause:** With Secure Boot on, VirtualBox's kernel modules must be signed with a key I enroll myself (a reboot into a MOK enrollment screen). It is a common place for beginners to lose time, and VirtualBox and KVM can also compete for the CPU's virtualization features.

**Decision:** Use KVM with libvirt and virt-manager. KVM is part of the Linux kernel, already signed, and already loaded. The skills practiced inside the VMs (Kali, Nmap, Metasploit) are identical.

**Note:** I did not test VirtualBox on this machine, so this decision is based on the pre-checks and known behavior, not on a failed install.

### Issue 3: Lab subnet overlapped with the Wi-Fi network

**Symptom**

```
error: Failed to start network labnet
error: internal error: Network is already in use by interface wlp4s0
```

**Cause:** The first version of `labnet` used `192.168.100.0/24`. The Wi-Fi interface was already on `192.168.100.11/24`, and libvirt refuses to create a virtual network that overlaps with a real one. Confirmed with:

```
ip -br addr
```

**Fix:** Remove the network, change the range to `10.77.77.0/24`, and recreate it:

```
virsh -c qemu:///system net-undefine labnet
sed -i 's/192\.168\.100/10.77.77/g' /mnt/vms/vapt-lab/labnet.xml
virsh -c qemu:///system net-define /mnt/vms/vapt-lab/labnet.xml
virsh -c qemu:///system net-start labnet
```

**Side effect worth knowing:** `net-autostart` still reported success on the first attempt even though `net-start` failed, so a failed start does not stop later commands from running. Always read each command's output.

**Lesson:** Check the addresses already in use on the host before picking a lab range. Overlapping subnets cause confusing routing problems, and the same check matters on real engagements.

### Issue 4: Warnings in the host terminal when virt-manager opens

**Symptom**

```
Gdk-WARNING: cursor image size (181x181) not an integermultiple of scale (2)
GSpice-CRITICAL: spice_gtk_session_request_auto_usbredir: assertion 's->auto_usbredir_reqs > 0' failed
```

**Cause:** The first is a cosmetic mismatch between the cursor image and 2x display scaling on Wayland. The second comes from SPICE's USB redirection feature being asked to start with no device to redirect.

**Outcome:** Both are harmless here. The VM display, input and networking all worked.

**Lesson:** A warning only matters if something visibly breaks. Note it, move on, and come back to it only if there is a real symptom.

### Issue 5: Metasploitable checksum could not be fully verified

**Symptom:** The SourceForge download page did not show the checksums in an obvious place.

**What was done:** The computed MD5 (`abb0a95bd4422397ed235a7284e2ed7f`) matched the value reported for this file by a third party Metasploitable guide, and the file size was consistent with the expected download.

**Limit of this check:** It confirms the file matches what other people report, not that the vendor signed it. The Kali check was stronger, since that checksum came directly from kali.org.

**Why it was accepted:** The VM is deliberately insecure by design and runs on a network with no route out. The isolation tests in step 7 are what actually contain the risk, which is why they are not optional.

### Issue 6: Snapshot restores bring back the old network card

**Observation:** The Kali `clean-baseline` snapshot was taken while the VM was still on the internet connected `default` network. Snapshots store the VM's hardware definition, so reverting to it would bring that network card back.

**Rule adopted:** Use `labnet-ready` as the Kali restore point, and after any revert run:

```
virsh -c qemu:///system domiflist kali
```

to confirm the only interface is on `labnet` before attacking anything.

### Minor observations

- Metasploitable's DHCP lease shows no hostname (`-`). The old system does not announce one when requesting an address. Harmless.
- Stray escape characters (`^[[D`) in terminal output came from arrow keys pressed while a command ran. Harmless.

## Evidence

Screenshots are stored in `evidence/`.

![Metasploitable isolation test](evidence/metasploitable-isolation-test.png)

![Kali connectivity on labnet](evidence/kali-labnet-connectivity.png)

![Lab state from the host](evidence/virsh-lab-state.png)

## What is next

- Network penetration testing against Metasploitable 2: scanning, enumeration, exploitation and evidence handling.
- Web application testing with intentionally vulnerable apps.
- A short practice pentest report.

## Tools and references

- Kali Linux, QEMU image (kali.org)
- Metasploitable 2, from Rapid7 via the official SourceForge project
- KVM, QEMU, libvirt, virt-manager
