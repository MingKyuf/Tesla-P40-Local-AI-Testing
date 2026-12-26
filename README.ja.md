# PVE + Tesla P40 vGPU 構築記録

[简体中文](README.md) | [English](README.en.md) | **日本語**

## 1. 使用したサーバー構成

| 項目 | 構成 |
| --- | --- |
| マザーボード | HUANANZHI X79-8D3 |
| CPU | Intel Xeon E5-2680 v2 × 2（20コア・40スレッド） |
| メモリ | 64 GB DDR3 |
| 第1 PCIeスロット | NVIDIA Tesla P40 24 GB |
| 第2 PCIeスロット | 映像出力端子を備え、UEFI GOPに対応するグラフィックスカード |
| ホストOS | Proxmox VE 9.2 |
| ホストカーネル | `6.14.11-9-pve` |
| Windows仮想マシン | Windows 10 |
| WindowsインストールISO | `_Windows_X-Lite__Optimum_10_Pro_v6.iso` |
| Linux仮想マシン | Lumi OS Developer |
| LinuxインストールISO | `lumi-os-developer-r5-fc9fb80f145a-amd64-online.iso` |

## 2. 2枚のGPUを使用するためのBIOS設定

第1 PCIeスロットにP40、第2 PCIeスロットに画面出力用のグラフィックスカードを取り付け、モニターは第2スロットのカードに接続しました。

| BIOSメニュー | 項目 | 設定値 |
| --- | --- | --- |
| Chipset → North Bridge → IOH Configuration | Intel VT-d | Enabled |
| Chipset → North Bridge → IOH Configuration | VGA Priority | Offboard |
| Advanced → PCI Subsystem Settings | Above 4G Decoding | Enabled |
| Boot → CSM parameters | Launch CSM | Enabled |
| Boot → CSM parameters | Launch Video OpROM policy | UEFI only |

第2スロットのカードから映像が出力されない問題は、**Launch Video OpROM policy** を `Legacy only` から `UEFI only` に変更することで解決しました。P40には映像出力端子がないため、適切な電源供給とアクティブ冷却が必要です。

## 3. vGPUドライバー

NVIDIA vGPU Software 16.9を使用しました。

| インストール先 | ドライバーバージョン |
| --- | --- |
| PVEホスト | 535.230.02 |
| Windows仮想マシン | 539.19 |
| Linux仮想マシン | 535.230.02 |

- [PVEのダウンロード](https://www.proxmox.com/en/downloads)
- [vGPU 16.9 Linux KVM 完全ドライバーパッケージのダウンロード](https://github.com/nvidiavgpuarchive/index/blob/main/details/5bbc8d_Complete_vGPU_16.9_package_for_Linux_KVM_ALL_including_supported_guest_drivers.md)

`NVIDIA-GRID-Linux-KVM-535.230.02-539.19.zip` をダウンロードして展開し、以下のファイルを使用します。

| インストール先 | ドライバーファイル |
| --- | --- |
| PVE | `Host_Drivers/NVIDIA-Linux-x86_64-535.230.02-vgpu-kvm.run` |
| Windows | `Guest_Drivers/539.19_grid_win10_win11_server2019_server2022_dch_64bit_international.exe` |
| Linux | `Guest_Drivers/nvidia-linux-grid-535_535.230.02_amd64.deb` |

ホスト用ドライバーをPVEにアップロードし、追加パッチを適用せずにインストールしました。事前にビルドに必要なパッケージと、使用中のカーネルに対応するヘッダーを揃えておきます。

## 4. VRAMの割り当て

仮想マシンを停止し、PVEの **Hardware → Add → PCI Device** でTesla P40を選択します。続いて、P40-12Q（VRAM 12 GB）など、必要なMediated Device（mdev）タイプを選択します。

仮想マシンを起動し、Windowsには539.19ドライバー、Linuxには535.230.02のDebianパッケージをインストールします。再起動後、GPUが正常に認識されていることを確認します。

## 5. FastAPI-DLSライセンスサーバー

ライセンスサービスを常時稼働させるため、VPS上にFastAPI-DLSを構築しました。

| 項目 | 使用環境 |
| --- | --- |
| VPSのOS | Debian |
| Docker | 26.1.5 |
| Docker Compose | 2.26.1 |
| FastAPI-DLS | 2.0.3 |

- [FastAPI-DLSプロジェクト](https://github.com/starpsp/fastapi-dls)
- [Dockerイメージ](https://hub.docker.com/r/collinwebdesigns/fastapi-dls)

Docker Composeでデプロイし、インスタンス署名鍵とHTTPS証明書を生成します。証明書ディレクトリとデータベースは永続化します。私は自己署名証明書を使用し、以下の設定にしました。

| 設定項目 | 設定値 |
| --- | --- |
| ポートマッピング | `8443:443` |
| `DLS_URL` | VPSのパブリックIPアドレス |
| `DLS_PORT` | 8443 |
| リース有効期間 | 90日 |

VPSのファイアウォールまたはセキュリティグループで、仮想マシンからライセンスサービスのポートへのアクセスを許可します。接続元IPアドレスを制限することを推奨します。

トークンのダウンロードURL：`https://REPLACE_VPS_IP:8443/-/client-token`

## 6. WindowsでのFastAPI-DLS利用方法

クライアントトークン（`.tok` ファイル）をダウンロードし、以下のディレクトリに配置します。

```text
C:\Program Files\NVIDIA Corporation\vGPU Licensing\ClientConfigToken\
```

古いトークンがある場合はバックアップして別の場所に移動してから、新しいトークンを配置します。NVIDIAのサービスまたはWindowsを再起動し、ライセンス状態が `Licensed` になっていることを確認します。

## 7. LinuxでのFastAPI-DLS利用方法

同じVPSからクライアントトークン（`.tok` ファイル）をダウンロードし、以下のディレクトリに配置します。

```text
/etc/nvidia/ClientConfigToken/
```

トークンファイルのパーミッションを `744` に設定し、`/etc/nvidia/gridd.conf` に `FeatureType=1` を設定します。

`nvidia-gridd` サービスを再起動し、ライセンス状態が `Licensed` になっていることを確認します。また、サービスの自動起動を有効にしておきます。

WindowsとLinuxは同じFastAPI-DLSを利用し、どちらもライセンス認証に成功しました。トークンを保持しておけば、再起動後もライセンスの取得や更新が自動で行われるため、再設定は不要です。

HTTPSでトークンをダウンロードする際は、VPSの証明書を検証してください。`REPLACE_VPS_IP` はパブリックIPアドレスのプレースホルダーです。実際のアドレス、トークン、秘密鍵は公開しないでください。FastAPI-DLSはサードパーティー製のサービスです。必要なソフトウェア利用権を有する環境で使用してください。
