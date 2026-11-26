# Xiaomi Marble (Redmi Note 12 Turbo / POCO F5) WLAN Driver

Extracted WLAN driver sources from the Melt kernel.

## Source

| Item | Value |
|---|---|
| Upstream repo | https://github.com/Pzqqt/android_kernel_xiaomi_marble |
| Tag | `Melt-marble-v5.3` |
| Commit | `82fe665b8ee13941621f03f10cc614d5d2032b35` |
| Kernel version | 5.10.275 |
| Device | Xiaomi Marble (Redmi Note 12 Turbo / POCO F5, codename `marble`) |
| Extraction date | 2026-11-26 |

## Target hardware

Qualcomm **QCA6490** (WCN6855 / FastConnect 6900, Wi-Fi 6E).

From `config/marble_defconfig`:

```
CONFIG_QCA_CLD_WLAN=m
CONFIG_QCA_CLD_WLAN_PROFILE="qca6490"
CONFIG_CNSS2=m
CONFIG_CNSS2_QMI=y
CONFIG_CNSS_GENL=m
CONFIG_CNSS_UTILS=m
CONFIG_WCNSS_MEM_PRE_ALLOC=m
```

## Contents

| Path | Description |
|---|---|
| `drivers/staging/qcacld-3.0/` | CLD (Converged Linux Driver) — main WLAN driver |
| `drivers/staging/qca-wifi-host-cmn/` | Shared host layer: HAL / WMI / data path / HIF |
| `drivers/net/wireless/cnss2/` | Platform driver: firmware load, PCIe transport |
| `drivers/net/wireless/cnss_utils/` | CNSS utility interface |
| `drivers/net/wireless/cnss_genl/` | Generic netlink channel |
| `drivers/net/wireless/cnss_prealloc/` | WLAN memory pre-allocation |
| `drivers/net/wireless/mi_cnss_statistic/` | Xiaomi CNSS statistics |
| `config/marble_defconfig` | Device kernel config (WLAN-related options) |

## Driver architecture

```
Userspace (wpa_supplicant / hostapd)
        |
   cfg80211 / nl80211
        |
  qcacld-3.0 (HDD layer, os_if/)
        |
  qca-wifi-host-cmn (umac / dp / hal / wmi / hif)
        |
     cnss2 (PCIe transport, QMI, firmware download)
        |
   QCA6490 hardware
```

Module name produced by this platform: `wlan.ko`

## Build notes

These sources are extracted from a full kernel tree. To build them standalone
they are typically compiled as an out-of-tree module against a prepared kernel
build directory:

```bash
make -C <kernel_build_dir> M=$PWD/drivers/staging/qcacld-3.0 \
     WLAN_ROOT=$PWD/drivers/staging/qcacld-3.0 \
     WLAN_CHIPSET=qca6490 CONFIG_QCA_CLD_WLAN=m modules
```

Requires an Android 5.10 kernel tree with `CONFIG_CNSS2` and
`CONFIG_QCA_CLD_WLAN` support, plus an AOSP Clang toolchain.

## License

The source files retain their original licenses (dual BSD/GPL for qcacld and
qca-wifi-host-cmn, GPL-2.0 for kernel-integrated parts). See the individual
files and the upstream repository.
