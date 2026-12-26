# PVE + Tesla P40 vGPU Deployment Notes

[简体中文](README.md) | **English** | [日本語](README.ja.md)

## 1. My Server Configuration

| Component | Configuration |
| --- | --- |
| Motherboard | HUANANZHI X79-8D3 |
| CPU | 2 × Intel Xeon E5-2680 v2 (20 cores, 40 threads) |
| Memory | 64 GB DDR3 |
| First PCIe slot | NVIDIA Tesla P40 24 GB |
| Second PCIe slot | GPU with display output and UEFI GOP support |
| Host OS | Proxmox VE 9.2 |
| Host kernel | `6.14.11-9-pve` |
| Windows VM | Windows 10 |
| Windows installation ISO | `_Windows_X-Lite__Optimum_10_Pro_v6.iso` |
| Linux VM | Lumi OS Developer |
| Linux installation ISO | `lumi-os-developer-r5-fc9fb80f145a-amd64-online.iso` |

## 2. Dual-GPU BIOS Settings

I installed the P40 in the first PCIe slot and a display-output GPU in the second slot. The monitor is connected to the second GPU.

| BIOS menu | Option | Setting |
| --- | --- | --- |
| Chipset → North Bridge → IOH Configuration | Intel VT-d | Enabled |
| Chipset → North Bridge → IOH Configuration | VGA Priority | Offboard |
| Advanced → PCI Subsystem Settings | Above 4G Decoding | Enabled |
| Boot → CSM parameters | Launch CSM | Enabled |
| Boot → CSM parameters | Launch Video OpROM policy | UEFI only |

The key to getting display output from the second slot was changing **Launch Video OpROM policy** from `Legacy only` to `UEFI only`. The P40 has no display outputs and requires adequate power and active cooling.

## 3. vGPU Drivers

I used NVIDIA vGPU Software 16.9.

| Installation target | Driver version |
| --- | --- |
| PVE host | 535.230.02 |
| Windows VM | 539.19 |
| Linux VM | 535.230.02 |

- [PVE download](https://www.proxmox.com/en/downloads)
- [Complete vGPU 16.9 Linux KVM driver package](https://github.com/nvidiavgpuarchive/index/blob/main/details/5bbc8d_Complete_vGPU_16.9_package_for_Linux_KVM_ALL_including_supported_guest_drivers.md)

Download and extract `NVIDIA-GRID-Linux-KVM-535.230.02-539.19.zip`. Use the following files:

| Installation target | Driver file |
| --- | --- |
| PVE | `Host_Drivers/NVIDIA-Linux-x86_64-535.230.02-vgpu-kvm.run` |
| Windows | `Guest_Drivers/539.19_grid_win10_win11_server2019_server2022_dch_64bit_international.exe` |
| Linux | `Guest_Drivers/nvidia-linux-grid-535_535.230.02_amd64.deb` |

I uploaded the host driver to PVE and installed the original driver without applying any additional patches. Make sure the required build dependencies and matching kernel headers are installed first.

## 4. VRAM Allocation

Shut down the VM. In PVE, go to **Hardware → Add → PCI Device**, select the Tesla P40, and choose the appropriate mediated device (mdev) type, such as P40-12Q (12 GB of VRAM).

Start the VM, install the 539.19 driver on Windows or the 535.230.02 Debian package on Linux, then reboot and confirm that the GPU is detected.

## 5. FastAPI-DLS License Server

I deployed FastAPI-DLS on a VPS so that the license service remains available around the clock.

| Component | Environment |
| --- | --- |
| VPS OS | Debian |
| Docker | 26.1.5 |
| Docker Compose | 2.26.1 |
| FastAPI-DLS | 2.0.3 |

- [FastAPI-DLS project](https://github.com/starpsp/fastapi-dls)
- [Docker image](https://hub.docker.com/r/collinwebdesigns/fastapi-dls)

Deploy the service with Docker Compose, generate the instance signing keys and HTTPS certificate, and persist the certificate directory and database. I used a self-signed certificate with the following settings:

| Setting | Value |
| --- | --- |
| Port mapping | `8443:443` |
| `DLS_URL` | VPS public IP address |
| `DLS_PORT` | 8443 |
| Lease duration | 90 days |

Allow the VMs to access the license service port through the VPS firewall or security group, preferably restricting access by source IP.

Token download URL: `https://REPLACE_VPS_IP:8443/-/client-token`

## 6. Using FastAPI-DLS on Windows

Download the client token (`.tok` file) and place it in:

```text
C:\Program Files\NVIDIA Corporation\vGPU Licensing\ClientConfigToken\
```

If an old token exists, back it up and move it out of this directory before adding the new one. Restart the NVIDIA service or Windows, and confirm that the license status is `Licensed`.

## 7. Using FastAPI-DLS on Linux

Download the client token (`.tok` file) from the same VPS and place it in:

```text
/etc/nvidia/ClientConfigToken/
```

Set the token file permissions to `744` and set `FeatureType=1` in `/etc/nvidia/gridd.conf`.

Restart the `nvidia-gridd` service, confirm that the license status is `Licensed`, and ensure that the service starts automatically at boot.

Windows and Linux use the same FastAPI-DLS instance, and licensing was successful on both. Keeping the token in place allows the system to obtain or renew its license automatically after a reboot, without repeating the manual configuration.

Verify the VPS certificate when downloading the token over HTTPS. `REPLACE_VPS_IP` is a placeholder for the public IP address; do not disclose actual addresses, tokens, or private keys. FastAPI-DLS is a third-party service and should be used only with the appropriate software entitlements.
