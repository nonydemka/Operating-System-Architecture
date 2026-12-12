# Lab 1 -- Your first virtual machine

Pair: <Surname> / <Partner>  Driver first half: <Surname>
Machine: host laptop (HP OMEN 16), guest `osarch-ubuntu` (Ubuntu Server 24.04 LTS)
Date: 12.12.2026

## What I did

1. Hypervisor: **VirtualBox 7.2.6**. Lab 0 showed Windows already runs on
   Hyper-V (VBS), so VirtualBox runs through the Windows Hypervisor Platform
   ("NEM: Snail execution mode is active!" in `VBox.log`) -- slower, but WSL and
   Docker keep working, which disabling Hyper-V would break.
2. Created the VM from the command line, disk on **D:**, see justification below:

   ```powershell
   $vb = "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe"
   & $vb createvm --name osarch-ubuntu --ostype Ubuntu_64 --basefolder D:\VMs --register
   & $vb modifyvm osarch-ubuntu --cpus 2 --memory 2048 --vram 16 --graphicscontroller vmsvga --firmware efi `
       --nic1 nat --natpf1 "ssh,tcp,127.0.0.1,2222,,22" --audio-enabled off --usb-ohci off --usb-ehci off --usb-xhci off `
       --boot1 dvd --boot2 disk
   & $vb createmedium disk --filename D:\VMs\osarch-ubuntu\osarch-ubuntu.vdi --size 25600 --format VDI
   & $vb storagectl osarch-ubuntu --name SATA --add sata --controller IntelAhci --portcount 2 --bootable on
   & $vb storageattach osarch-ubuntu --storagectl SATA --port 0 --device 0 --type hdd --medium D:\VMs\osarch-ubuntu\osarch-ubuntu.vdi --nonrotational on
   & $vb storageattach osarch-ubuntu --storagectl SATA --port 1 --device 0 --type dvddrive --medium D:\ubuntu-24.04.4-live-server-amd64.iso
   ```

   The NAT port forward `127.0.0.1:2222 -> 22` lets me `ssh -p 2222 <user>@127.0.0.1`
   from the host and save guest output as text instead of screenshots.
3. Installed Ubuntu Server **by hand** through the installer (not VirtualBox's
   unattended install): "Ubuntu Server" (not minimized), guided storage with LVM
   (creates a swap file -- needed in Lab 6), hostname `osarch-ubuntu`,
   OpenSSH server ticked, one snap (`powershell`).
4. Set up key login from the host (my public key typed into the console once),
   so all text evidence is collected over SSH:
   `ssh -p 2222 nonydemka@127.0.0.1`.
5. First login, checked the release (saved over SSH, see Evidence):

   ```bash
   lsb_release -a | tee guest-release.txt
   hostnamectl
   ip -br addr
   ```

6. Powered the guest off (`sudo systemctl poweroff`) and took snapshot
   **`clean-install`** with the VM off, before touching anything else:

   ```powershell
   VBoxManage snapshot osarch-ubuntu take clean-install --description "Fresh Ubuntu Server 24.04.4 install, only the hostname typo fixed. Taken before any other change, VM powered off."
   ```

   After the snapshot, the VM's disk is no longer `osarch-ubuntu.vdi` itself but a
   differencing image under `Snapshots\{...}.vdi` (see `vm-settings.txt`): every
   change from now on goes into that file, and the base image stays as it was.

7. Broke it on purpose ([broken.txt](evidence/broken.txt), [broken.png](evidence/broken.png)):

   ```bash
   sudo rm /etc/hostname
   sudo systemctl reboot
   # after boot:
   cat /etc/hostname    # cat: /etc/hostname: No such file or directory
   hostname             # localhost
   hostnamectl          # Static hostname: (unset)   Transient hostname: localhost
   ```

   With no `/etc/hostname`, systemd has no static name and falls back to the
   transient `localhost`; the prompt became `nonydemka@localhost`. Anything that
   identifies the machine by name (logs, SSH known_hosts, monitoring) would now
   see a different machine.

8. Rolled back and confirmed the damage is gone ([rollback.txt](evidence/rollback.txt)):

   ```powershell
   VBoxManage controlvm osarch-ubuntu poweroff
   VBoxManage snapshot osarch-ubuntu restore clean-install
   VBoxManage startvm osarch-ubuntu --type gui
   VBoxManage snapshot osarch-ubuntu list --details
   ```

   ```bash
   cat /etc/hostname    # osarch-ubuntu
   hostname             # osarch-ubuntu
   ls -l /etc/hostname  # -rw-r--r-- 1 root root 14 ... /etc/hostname
   ```

   The snapshot is still there after the restore -- restoring does not consume it,
   so the same break-and-rollback can be repeated.

## Result

| Resource | Given to guest | Host total (Lab 0) | Why |
|---|---|---|---|
| vCPU | 2 | 8 cores / 16 threads | a console server idles at ~0%; 2 leave 14 threads for Windows and the second guest in Lab 2 |
| Memory | 2 GiB | 15.3 GiB usable | measured on the host 12.12.2026 with `Get-CimInstance Win32_OperatingSystem` (`FreePhysicalMemory`): only **3.4 GiB free**, later **2.8 GiB**, with my usual apps open -- Windows and apps hold ~12 GiB. 2 GiB is the Ubuntu Server minimum with margin, and it fits in what is actually free; inside the guest only 324 MiB of it is used at idle (`free -h` in `guest-release.txt`). The Windows guest in Lab 2 needs 4 GiB, so I must close apps before running both |
| Disk | 25 GiB, dynamically allocated | D: 359.8 GiB free | server install uses ~5 GiB; 25 GiB leaves room for Lab 4 packages and logs; on D: so it does not compete with C: |
| Network | NAT + port forward 2222 -> 22 | -- | internet for `apt`, SSH from the host for text evidence; changed in Lab 2 |
| Firmware | EFI | host is UEFI (Lab 0) | same boot model as the host |
| Audio, USB | off | -- | a console server needs neither; fewer devices to emulate |

## What did not work the first time

My first VM (`ubuntu-server`, made with the New VM wizard) **would not start**:

```
VERR_PATH_NOT_FOUND - RTVfsChainQueryInfo failed to open
'C:\Users\...\UnattendedTemplates/ubuntu_autoinstall_meta_data'
PIIX3 cannot attach drive to the Primary Master
Power up failed (vrc=VERR_PATH_NOT_FOUND)
```

What it turned out to be: the wizard had used **Unattended Install**. It builds a
helper ISO (`*-aux-iso.viso`) that points at template files on the host, and one of
those files no longer existed, so the virtual DVD could not be attached. Reading
the generated `user-data` showed more problems with that VM: the installer was
skipped entirely, `root` got a password and sudo, the hostname was `ubuntu`,
**swap was set to 0** (Lab 6 needs swap), and it had 5 GiB RAM / 4 vCPU while the
host had under 3 GiB free. The disk already held 18.7 GB, so it was not a clean
install either -- a `clean-install` snapshot of it would have been a lie.

What I did: abandoned that VM (it was later removed in VirtualBox), built
`osarch-ubuntu` from the command line with justified resources and no unattended
install, and ran the installer by hand.

A side effect worth knowing: the VirtualBox window was running **as
administrator**, the command line was not. Each gets its own VBoxSVC with its own
copy of the VM list, so the GUI did not see the VM I had registered from the
command line -- and when it saved its list, `osarch-ubuntu` disappeared from it.
Fix: open VirtualBox normally (not elevated) and add the VM with Machine -> Add.

Second problem, after the manual install: the login prompt said
`osarch-ubontu login:` -- I had mistyped the server name in the installer. I fixed
it **before** taking the snapshot, so the snapshot and all evidence carry the right name:

```bash
sudo hostnamectl set-hostname osarch-ubuntu
sudo sed -i 's/osarch-ubontu/osarch-ubuntu/g' /etc/hosts
```

Also noticed: the guided LVM layout gave the root volume only **11 GiB of the
21.9 GiB** partition (`lsblk` in `guest-release.txt`) -- Ubuntu leaves the rest of the
volume group free on purpose. Not a problem yet; if it fills up:
`sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv`.

## Evidence

- [x] [evidence/vm-settings.png](evidence/vm-settings.png) -- CPU, memory, disk as configured (VirtualBox Manager)
- [x] [evidence/vm-settings.txt](evidence/vm-settings.txt) -- the same settings as text, from `VBoxManage showvminfo`
- [x] [evidence/guest-release.txt](evidence/guest-release.txt) -- `lsb_release -a` and system facts inside the guest, over SSH
- [x] [evidence/broken.png](evidence/broken.png) -- the guest console in its broken state: no `/etc/hostname`, hostname `localhost`
- [x] [evidence/broken.txt](evidence/broken.txt) -- the break as text: delete, reboot, state after reboot, journal line
- [x] [evidence/rollback.txt](evidence/rollback.txt) -- poweroff, restore, start, hostname back, snapshot still listed
- [x] [evidence/snapshot-list.png](evidence/snapshot-list.png) -- Snapshots tab after the rollback: `clean-install` still there, current state below it
