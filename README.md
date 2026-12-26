# PVE + Tesla P40 vGPU 部署记录

**简体中文** | [English](README.en.md) | [日本語](README.ja.md)

## 1. 我的服务器配置

| 项目 | 配置 |
| --- | --- |
| 主板 | 华南金牌 HUANANZHI X79-8D3 |
| CPU | Intel Xeon E5-2680 v2 × 2（20 核 40 线程） |
| 内存 | 64 GB DDR3 |
| 第一 PCIe 插槽 | NVIDIA Tesla P40 24 GB |
| 第二 PCIe 插槽 | 带显示输出、支持 UEFI GOP 的显卡 |
| 宿主系统 | Proxmox VE 9.2 |
| 宿主内核 | `6.14.11-9-pve` |
| Windows 虚拟机 | Windows 10 |
| Windows 安装镜像 | `_Windows_X-Lite__Optimum_10_Pro_v6.iso` |
| Linux 虚拟机 | Lumi OS Developer |
| Linux 安装镜像 | `lumi-os-developer-r5-fc9fb80f145a-amd64-online.iso` |

## 2. 双显卡 BIOS 设置

我将 P40 安装在第一 PCIe 插槽，亮机卡安装在第二 PCIe 插槽，显示器接亮机卡。

| BIOS 菜单 | 参数 | 设置 |
| --- | --- | --- |
| Chipset → North Bridge → IOH Configuration | Intel VT-d | Enabled |
| Chipset → North Bridge → IOH Configuration | VGA Priority | Offboard |
| Advanced → PCI Subsystem Settings | Above 4G Decoding | Enabled |
| Boot → CSM parameters | Launch CSM | Enabled |
| Boot → CSM parameters | Launch Video OpROM policy | UEFI only |

解决第二槽显卡不亮的关键是将 **Launch Video OpROM policy** 从 `Legacy only` 改为 `UEFI only`。P40 没有显示输出，注意供电和主动散热。

## 3. vGPU 驱动

我使用 NVIDIA vGPU Software 16.9。

| 安装位置 | 驱动版本 |
| --- | --- |
| PVE 宿主机 | 535.230.02 |
| Windows 虚拟机 | 539.19 |
| Linux 虚拟机 | 535.230.02 |

- [PVE 下载地址](https://www.proxmox.com/en/downloads)
- [vGPU 16.9 Linux KVM 完整驱动包下载地址](https://github.com/nvidiavgpuarchive/index/blob/main/details/5bbc8d_Complete_vGPU_16.9_package_for_Linux_KVM_ALL_including_supported_guest_drivers.md)

下载 `NVIDIA-GRID-Linux-KVM-535.230.02-539.19.zip`，解压后使用以下文件：

| 安装位置 | 驱动文件 |
| --- | --- |
| PVE | `Host_Drivers/NVIDIA-Linux-x86_64-535.230.02-vgpu-kvm.run` |
| Windows | `Guest_Drivers/539.19_grid_win10_win11_server2019_server2022_dch_64bit_international.exe` |
| Linux | `Guest_Drivers/nvidia-linux-grid-535_535.230.02_amd64.deb` |

我将宿主驱动上传到 PVE 安装，使用原版驱动，没有额外打补丁。安装前确保编译依赖和对应内核头文件齐全。

## 4. 显存分配

关闭虚拟机，在 PVE 的 **Hardware → Add → PCI Device** 中选择 Tesla P40，再选择对应的 Mediated Device（mdev）类型，例如 P40-12Q（12 GB 显存）。

启动虚拟机，Windows 安装对应的 539.19 驱动，Linux 安装对应的 535.230.02 Debian 软件包。安装完成后重启，确认系统能正常识别显卡。

## 5. FastAPI-DLS 授权服务器

我使用 VPS 部署 FastAPI-DLS，让授权服务全天在线。

| 项目 | 使用环境 |
| --- | --- |
| VPS 系统 | Debian |
| Docker | 26.1.5 |
| Docker Compose | 2.26.1 |
| FastAPI-DLS | 2.0.3 |

- [FastAPI-DLS 项目](https://github.com/starpsp/fastapi-dls)
- [Docker 镜像](https://hub.docker.com/r/collinwebdesigns/fastapi-dls)

通过 Docker Compose 部署，生成实例签名密钥和 HTTPS 证书，保留证书目录和数据库。我使用自签证书及以下配置：

| 配置项 | 设置 |
| --- | --- |
| 端口映射 | `8443:443` |
| `DLS_URL` | VPS 公网 IP |
| `DLS_PORT` | 8443 |
| 租约有效期 | 90 天 |

VPS 防火墙或安全组允许虚拟机访问授权端口即可，建议限制来源 IP。

Token 下载地址：`https://REPLACE_VPS_IP:8443/-/client-token`

## 6. Windows 使用 FastAPI-DLS

下载客户端 Token（`.tok` 文件），放入：

```text
C:\Program Files\NVIDIA Corporation\vGPU Licensing\ClientConfigToken\
```

已有旧 Token 时先备份移出，再添加新的 Token。重启 NVIDIA 服务或 Windows 系统，确认授权状态为 `Licensed`。

## 7. Linux 使用 FastAPI-DLS

下载同一 VPS 的客户端 Token（`.tok` 文件），放入：

```text
/etc/nvidia/ClientConfigToken/
```

将 Token 文件权限设置为 `744`，在 `/etc/nvidia/gridd.conf` 中设置 `FeatureType=1`。

重启 `nvidia-gridd` 服务，确认授权状态为 `Licensed`，并确保服务开机自启。

Windows 和 Linux 共用同一套 FastAPI-DLS 服务，均已授权成功。保留 Token 后，系统重启时可自动获取或续期授权，无需重复手动配置。

使用 HTTPS 下载 Token 时，验证 VPS 的证书。`REPLACE_VPS_IP` 为公网 IP 占位符，不公开实际地址、Token 或私钥。FastAPI-DLS 是第三方服务，请在具备软件使用权益的环境中使用。
