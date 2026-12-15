# AirportItlwm BE200 FIX31 — 闲置时 Wi-Fi 信号跌落修复

针对 [Ersiter/Eric-AirportItlwm](https://github.com/Ersiter/Eric-AirportItlwm) 的 **FIX31（2026-11-09）** BE200 驱动，修复长时间闲置时 macOS 菜单栏 Wi-Fi 图标信号从满格掉到两格甚至一格的问题。

上游 PR：[Ersiter/Eric-AirportItlwm#12](https://github.com/Ersiter/Eric-AirportItlwm/pull/12)

## 现象

路由器与网卡距离只有十几厘米，正常 RSSI 约 `-33 dBm`，但 macOS 运行周期性后台扫描时，菜单栏信号会短暂掉到两格或一格，扫描结束后恢复。主动用 CoreWLAN 扫描可以稳定复现：

```text
-33 -> -74 -> -33 -> -39 -> -33 -> -50 -> -33
```

## 根因

`itl80211/openbsd/net80211/ieee80211_input.c` 的 `ieee80211_inputm()` 原来无条件执行：

```c
if (ic->ic_state > IEEE80211_S_SCAN) {
    ni->ni_rssi = rxi->rxi_rssi;
    ni->ni_rstamp = rxi->rxi_tstamp;
    ni->ni_inact = 0;
    ...
}
```

后台扫描时 `ic_state` 仍保持在 `IEEE80211_S_RUN`。STA 模式下，其他 BSS 的 beacon / probe response 会被 `ieee80211_find_rxnode()` 以 `ic_bss` 作为临时 RX node 送进 `ieee80211_inputm()`，于是这些**其他路由器的 RSSI 覆盖了当前已连接 AP 的 `ni_rssi`**。菜单栏读取的是 `ieee80211_mld_active_node(ic)->ni_rssi`，因此扫描期间显示的是被扫到的其他 AP 的信号强度。

## 修复

只修改 `ieee80211_inputm()` 中更新节点信号的条件：

- 仅当收到帧的 Address 2 等于该节点自己的 `ni_macaddr` 时，才更新 `ni_rssi`、`ni_rstamp`、`ni_inact`；
- 跳过没有 Address 2 的控制帧；
- beacon / probe response 解析器仍会把各 BSS 的 RSSI 记录到各自节点上，因此扫描结果、漫游、MLD/EMLSR 链路选择和 WCL 上报不受影响。

改动只有 1 个文件、11 行新增、1 行删除，完整 diff 见 [main-RSSI.patch](main-RSSI.patch)（基于上游 `main`）与 [Fix31-RSSI.patch](Fix31-RSSI.patch)（基于 `FIX31-20261109`）。

## 下载

编译好的 kext 以 4 MB 分卷保存在本仓库中，因为当前网络上传单个 18 MB 文件会超时：

- `AirportItlwm-Tahoe-BE200-Fix31-RSSI.zip.part00` ~ `.part04`（必须全部下载到同一目录）
- [Fix31-RSSI.patch](Fix31-RSSI.patch)、[main-RSSI.patch](main-RSSI.patch)

下载全部 5 个分卷后，在它们所在目录执行：

```bash
cat AirportItlwm-Tahoe-BE200-Fix31-RSSI.zip.part?? > AirportItlwm-Tahoe-BE200-Fix31-RSSI.zip
shasum -a 256 AirportItlwm-Tahoe-BE200-Fix31-RSSI.zip
# 应输出：894eac3a1c862cb9f35132911e3a86549fadcae03a856d75b304e2aef1288f61
unzip AirportItlwm-Tahoe-BE200-Fix31-RSSI.zip
```

合并后的 ZIP SHA-256：

```text
894eac3a1c862cb9f35132911e3a86549fadcae03a856d75b304e2aef1288f61
```

编译产物信息：

- 版本：`2.4.0_FIX31_20261109`（修复后重新编译）
- 架构：`x86_64`
- 目标：`AirportItlwm-Tahoe` / macOS 26.x Tahoe
- 构建：Xcode 26，`CODE_SIGNING_ALLOWED=NO`

## 安装

1. 解压 `AirportItlwm-Tahoe-BE200-Fix31-RSSI.zip`，取出 `AirportItlwm-Tahoe-BE200.kext`。
2. 用它替换 EFI 分区 `OC/Kexts` 中现有的 `AirportItlwm-Tahoe-BE200.kext`（保持文件名/目录名不变，并确认 `config.plist` 的 `Kernel/Add` 仍指向它）。
3. 重启 macOS。

> 本仓库提供的是重新编译后的 kext；请自行备份现有 EFI 后再替换。

## 验证范围

- 已在 BE200 / macOS 26.7.4 / 原 FIX31 驱动上通过 CoreWLAN 扫描复现信号瞬时跌落。
- 修复后的 `AirportItlwm-Tahoe` Release x86_64 已用 Xcode 26 编译通过；需要在加载该 kext 后重启实机确认修复效果。
