Eric-AirportItlwm FIX31 BE200 - idle Wi-Fi signal drop fix
Build marker: 2.4.0_FIX31_20261109 + station RSSI fix

Root cause
When macOS starts a background/WCL scan while joined, the driver keeps the
interface in RUN. Beacons and probe responses of other BSSes are passed to
ieee80211_inputm() with ic_bss as the RX node, and the unconditional
`ni->ni_rssi = rxi->rxi_rssi` overwrote the associated AP's RSSI with the
foreign AP's RSSI for the duration of the scan. The menu bar signal therefore
fell to 1-2 bars while idle, whenever macOS ran a periodic scan.

Fix
ieee80211_inputm() now updates ni_rssi/ni_rstamp/ni_inact only when Address 2
of the frame matches the node's own MAC, and skips control frames (no
Address 2). Per-BSS scan results are still recorded on each BSS's own node by
the beacon/probe response parser, so scanning, roaming, MLD/EMLSR link
selection and WCL reporting keep working as before.

Files
- AirportItlwm-Tahoe-BE200.kext: Release x86_64 kext for macOS 26.x Tahoe,
  built from tag FIX31-20261109 + commit fix(net80211): keep the station RSSI
  on frames from its own AP.
- Fix31-RSSI.patch: the same fix as a patch on top of FIX31-20261109.
- main-RSSI.patch: the same fix on top of upstream main (for the upstream PR).

Install
Replace the existing AirportItlwm-Tahoe-BE200.kext under OC/Kexts with this
one (or copy Contents/MacOS/AirportItlwm over the old binary), keep the same
folder name and Kernel/Add entry, then reboot.
