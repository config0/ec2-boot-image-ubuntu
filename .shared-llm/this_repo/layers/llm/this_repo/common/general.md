# ec2-boot-image-ubuntu

The Dockerfile builds the installed OS for Ubuntu 26.04 with the AWS kernel. The installed OS uses systemd networkd for DHCP, resolved for DNS, timesyncd for time and SSM for access. The network and time settings live under `rootfs/etc/systemd/`.

`Taskfile.yml` builds a small stage 1 from the finished stage 2 image. The pinned `EC2_INSTALL_BOOT` revision supplies the stage 1 recipe. Keep the two kernels identical for switch root. The memory OS installs the pair. Stage 1 reads S3 before handing over to the installed OS.

The installed OS runs scripts from `/etc/ec2-install-boot/stage2.d/` as root in byte order. The systemd unit orders the service after the data mount. A script failure stops later scripts and leaves SSM available. Keep the service and runner in `rootfs/` consistent with the Rocky images.

`test/pair.sh` compares kernels. `test/boot.sh` boots the installed OS and checks networking, SSM and script behavior. `test/stage1.sh` boots stage 1 with metadata unavailable and checks the retry. The installer repository tests the full handover with fake AWS.
