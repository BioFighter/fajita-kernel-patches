# Validation detail — Wi-Fi MFP-optional throughput collapse (LineageOS #8865)

Everything below was measured on the same phone (OnePlus 6T `fajita`, WCN3990, LineageOS 22.2 /
Android 15) and the same AP, in one session. Only the boot image changed between legs.

## AP rig

Host: a small ARM SBC with two USB 802.11ac dongles; the MT7610U (`mt76x0u`) one is enough.
Both dongles reject VHT80 in AP mode on that kernel (`Could not set channel for kernel driver`),
so **VHT40 is the ceiling** — about 95 Mbps of TCP, which is still 3x above the failure mode.

```sh
IF=wlxXXXX
nmcli device set $IF managed no      # NetworkManager must let go
pkill -f "wpa_supplicant.*$IF"       # otherwise hostapd: mode 3: -16 (Device or resource busy)
ip link set $IF down
iw dev $IF set type managed; iw dev $IF set type __ap   # only if hostapd reports "Match already configured"
ip addr add 10.99.60.1/24 dev $IF
ip link set $IF up
hostapd -B /etc/hostapd-mfp.conf
```

`/etc/hostapd-mfp.conf` — the broken configuration (WPA2/WPA3 mixed, MFP optional):

```
interface=wlxXXXX
driver=nl80211
ssid=mfptest
hw_mode=a
channel=36
ieee80211n=1
ieee80211ac=1
ht_capab=[HT40+]
vht_oper_chwidth=0
country_code=US
wmm_enabled=1
auth_algs=1
wpa=2
wpa_key_mgmt=WPA-PSK SAE
wpa_passphrase=<psk>
rsn_pairwise=CCMP
ieee80211w=1
sae_require_mfp=0
```

Control leg: same file with `wpa_key_mgmt=WPA-PSK` and `ieee80211w=0`.

DHCP and payload on the AP host (the point: no routing, no AP CPU in the data path):

```sh
# dnsmasq: interface=$IF, bind-interfaces, port=0, dhcp-range=10.99.60.10,10.99.60.60,...
dnsmasq --conf-file=/etc/dnsmasq-mfptest.conf
head -c 104857600 /dev/urandom > /srv/mfptest/t100.bin
cd /srv/mfptest && python3 -m http.server 8099 --bind 10.99.60.1
```

Phone (needs root — as `shell`, `cmd wifi` returns `Permission denied`):

```sh
cmd wifi connect-network mfptest wpa2 <psk>
cmd wifi status                      # record SSID, link tx/rx, RSSI, channel width
for i in 1 2 3; do curl -s -o /dev/null -w '%{speed_download}\n' http://10.99.60.1:8099/t100.bin; done
```

## Raw results

Stock kernel (`#5`, no PMF patch), mixed + MFP optional:

```
SSID: "mfptest", Link speed: 162Mbps, Tx 162Mbps, Max Tx 200Mbps, Rx 180Mbps, Max Rx 200Mbps
mbps=31.2
mbps=29.4
mbps=28.7
```

Stock kernel, control (WPA2-only, PMF off):

```
Link speed: 180Mbps, Tx 180Mbps, Rx 39Mbps
mbps=88.0
mbps=85.3
mbps=88.7
```

Patched kernel (`#2`), mixed + MFP optional:

```
Link speed: 180Mbps, Tx 180Mbps, Max Tx 200Mbps, Rx 52Mbps
mbps=89.1
mbps=88.7
mbps=91.4
```

Patched kernel, control:

```
Link speed: 162Mbps, Tx 162Mbps, Rx 135Mbps
mbps=92.2
mbps=86.4
mbps=87.8
```

(Earlier in the same session the patched kernel measured 91.8 / 97.4 / 92.7 on the mixed leg; the
re-run above is after a reflash of the same image.)

## Decision-path evidence

`csr_set_mgmt_enc_type()` now logs its inputs and result at `sme_debug` level:

```
HERMES PMF: mfp_en=1 mfp_req=0 ap_mfpc=1 mgmt_enc=0
```

- `mfp_req=0`, `ap_mfpc=1` → a transition AP with PMF optional.
- `mgmt_enc=0` → management frames are sent unprotected, which is what the AP expects.
- Stock code sets `mgmt_enc` non-zero here (that is the bug).

## Failure signature in the wrong direction

If you flash a kernel built with the clock patch *reverted* but keep a DTB that requests 780 MHz,
the GPU does not probe:

```
kgsl-3d: probe of 5000000.qcom,kgsl-3d0 failed with error -34     (-34 = -ERANGE)
```

No `kgsl-3d0` sysfs, no SurfaceFlinger, `system_server` restart loop, no adb, no Wi-Fi HAL. Five
consecutive bad flashes on this device were caused by exactly this, not by the PMF patch.

## What this rig cannot do

- It is 1x1 VHT40; absolute throughput tops out near 95 Mbps. The 3x ratio is the measurement, not the
  absolute number.
- A routed AP invalidates the test. An earlier attempt through a MIPS router AP measured a flat
  ~57 Mbps for both configurations — that was the AP's IP forwarding, not the radio. Widening the
  channel changed nothing, which is the tell.
- Android will not pass traffic on a network that never completed DHCP; a hand-set static IP produces
  0 Mbps, not a slow result.

## Peak-clock benchmark — 780 MHz vs 710 MHz (measured 2026-12-04)

Same phone, kernel carrying both patches, skin-temperature governor pinned to its L0 step (GPU 780 MHz,
big cluster 2803 MHz), `gpuclk` sampled at **780 MHz with 99 % GPU busy for the whole run**, skin peak
75.8 °C (reached in the physics phase, which runs last).

| Test | 710 MHz | 780 MHz | Delta |
|---|---|---|---|
| Sling Shot Extreme ES 3.1 — graphics | 6024 | 6025 | +0.02 % (noise) |
| Sling Shot Extreme ES 3.1 — physics | 3603 | 3052 | −15 % (thermal, not clock: physics is last, die ≈ 76 °C) |
| Sling Shot Extreme ES 3.1 — overall | 5241 | 4953 | −5.5 % (physics-bound) |
| Wild Life — overall | 2344 | 2529 | **+7.9 %** |

Reading: on this device **Sling Shot Extreme is bandwidth/CPU-bound and gains nothing from the extra GPU
clock** — the graphics sub-score is a tie, and the overall drop is entirely the physics phase running on a
hot die. **Wild Life, which is pure GPU, gains 7.9 % for 9.9 % more clock**, i.e. sub-linear, which is what
you expect when the GPU is sharing memory bandwidth with the CPU cluster. So the 780 MHz bin is worth
having for genuinely GPU-bound workloads and worthless for Sling Shot Extreme; it changes nothing unless a
DT asks for it.
