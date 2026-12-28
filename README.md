# ec2-boot-image-ubuntu

Ubuntu 26.04 as a bootable OCI image, `config0/ec2-boot-image-ubuntu` on Docker Hub, public.

| System | Stage 1 tag | Stage 2 tag |
|---|---|---|
| Ubuntu 26.04 | `docker.io/config0/ec2-boot-image-ubuntu:26.04-stage1` | `docker.io/config0/ec2-boot-image-ubuntu:26.04-stage2` |

The tag without `-stage1` or `-stage2` names the same image as `<tag>-stage2`. Commit tags use the same pattern, for example `:<commit>-stage1` and `:<commit>-stage2` beside `:<commit>`. The release tag `26.04` has `26.04-stage1` and `26.04-stage2` beside it.

Ordinary Docker base images have no kernel, no initrd and no init. This one has:

- the AWS kernel and one initrd in `/boot`, not tied to one host
- systemd, DHCP on ethernet with systemd-networkd, DNS with systemd-resolved
- the AWS SSM agent, started at boot
- systemd-timesyncd, which takes the time from the Amazon Time Sync Service at `169.254.169.123`

There is no SSH server, no cloud-init and no password. Access is through SSM.

## The stage 1 image

`config0/ec2-boot-image-ubuntu:latest-stage1` (and `<commit>-stage1`, `26.04-stage1`) is a small memory OS built from
this image by the recipe in [ec2-install-boot](https://github.com/config0/ec2-install-boot): the same
kernel, systemd, networkd, resolved, timesyncd and the small part of the ec2-install-boot CLI. It has no
SSM agent, no sudo and no install code. It is an image `FROM scratch` with three files: `stage1-vmlinuz`,
`stage1-initrd.img` and `stage1.sha256`.

## How ec2-install-boot uses it

The memory OS installs the pair on the selected OS disk. It puts the stage 1 kernel, initramfs, boot settings
and image name under `/disk1/` or `/disk2/` on the boot volume (`BOOT_CTRL`). It unpacks stage 2 onto the
corresponding ext4 volume labelled `DISK1` or `DISK2` and writes that label to `/etc/fstab`.

GRUB starts the selected stage 1 with `eib.disk=1` or `eib.disk=2`. Stage 1 reads the boot request from S3
without loading OS definitions. If the operator sets `hold`, stage 1 clears the GRUB selection and reboots
into the memory OS for repair. If S3 selects the other installed OS, stage 1 selects it in GRUB and reboots.
Before starting an OS, stage 1 verifies the S3 assignment and checks the selected disk's owner record on disk 0
against the EC2 instance ID and role ID. If membership is missing or conflicting, stage 1 returns to the memory OS.

By default, stage 1 switches root to its own OS and keeps the running kernel. Build both stages from the
same image so the kernel and its modules match. With `TRANSITION=kexec`, stage 1 loads the kernel and
initrd from the selected OS disk. For disk 1, the kernel command line starts with

```
root=LABEL=DISK1 ro console=ttyS0 selinux=0 systemd.tty.term.console=dumb
```

Disk 2 uses `root=LABEL=DISK2`. GRUB and kexec both append the disk's optional `KERNEL_OPTIONS`
from its `options.cfg` on the boot volume.

To add your own packages or units on top of this image, follow [Own images](https://github.com/config0/ec2-install-boot/blob/main/docs/own-images.md) in ec2-install-boot.

## Scripts of stage 2

The key `STAGE2_SCRIPTS` of ec2-install-boot names scripts in S3. An install puts them into
`/etc/ec2-install-boot/stage2.d/` on the OS disk (`DISK1` or `DISK2`) and does nothing else with them. Running them is the work of the
stage 2 image. This is what every stage 2 image has to do:

> At every boot, after the network is online, the image runs every executable file in that directory as root, in
> sorted order, stops at the first failure, output in the journal. An empty or missing directory is not an error.

Here `stage2-scripts.service` does it, with `/usr/local/sbin/stage2-scripts`:

- `journalctl -u stage2-scripts` has the output.
- When a script fails, the unit is failed (`systemctl --failed`). The boot and the SSM agent do not wait for the
  scripts, so they go on.
- Sorted means byte order, so `10-` comes before `9-`.
- The network is online when there are a default route and a name server. After a minute without them the scripts
  run anyway.
- The scripts also wait for the mount of `/data`, on a machine that has one. When its disk is missing they run after
  90 seconds without it. A script that must not write below the mount point begins with `mountpoint -q /data || exit 1`.

An image built `FROM` this one has the unit too. An image from elsewhere needs the same, or `STAGE2_SCRIPTS` does
nothing on it.

## Build and test

```
task build   # builds the image and its stage 1 image
task test    # requires /dev/kvm
```

The tests compare the two kernels, boot stage 2 on `DISK1`, then run the script cases on `DISK2`.
Stage 1 boots separately with an unreachable metadata endpoint so the test can check retries.
The installer repository tests the full switch root and recovery with `hold` in QEMU.

## Proven and not proven

- The stage 1 image is built from the recipe of ec2-install-boot at the commit named in the Taskfile.
- The QEMU test of stage 1 boots its files and checks DHCP, the time server, the ena module, the CA bundle
  and that the SSM agent, sudo and the unit of the scripts are not there. The tests use no AWS account.
- Proven on one `t3.small` on 2026-12-25 with ec2-install-boot (one OS disk, label `TARGET_ROOT` at the time). Stage 1 of `c942101…` got its network over
  ENA, read S3 over TLS and switched root. This image as stage 2 then ran on the same kernel with its own
  networkd, resolved, timesyncd synced to `169.254.169.123`, and its SSM agent registered (Run Command).
  The same with 3 GB more data, pulled from a private ECR repository. No other instance type was tried.
- An interactive Session Manager shell was not tried. Run Command only.
- On `DISK2`, the script tests check execution order, root privileges, a delayed `/data` mount and
  what happens when the first script fails.

License: Apache License 2.0, see [LICENSE](LICENSE).
