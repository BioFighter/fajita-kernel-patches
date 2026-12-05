# OnePlus 6T (fajita) / SDM845 kernel patches for LineageOS 22.2

Two independent patches against
[`LineageOS/android_kernel_oneplus_sdm845`](https://github.com/LineageOS/android_kernel_oneplus_sdm845),
branch `lineage-22.2`, tested on top of `228c16bfc`.

Both were built and measured on a real OnePlus 6T (WCN3990 Wi-Fi, Adreno 630),
LineageOS 22.2, Android 15, with gzip `Image.gz-dtb` payloads.

| Patch | Effect | Risk |
|---|---|---|
| `0001-clk-qcom-gpucc-sdm845-add-745-780-MHz-...` | Adds 745 MHz and 780 MHz gfx3d bins for `sdm845v2` and raises its `rate_max` to 780 MHz. Also turns a hard GPU probe failure into a non-event (see below). | Low for the bins (opt-in, nothing changes for a DT that asks for ≤710 MHz). 780 MHz is outside the vendor's validated range — experimental. |
| `0002-qcacld-don-t-enable-management-frame-encryption-...` | Stops the driver from enabling management-frame encryption on APs that advertise PMF as *optional* (MFPC without MFPR). Fixes the ~3x throughput collapse reported as [LineageOS issue #8865](https://gitlab.com/LineageOS/issues/android/-/work_items/8865). | Low. Only the mgmt-encryption decision for MFPC-only APs changes; PMF-required and no-PMF paths are untouched. |

The patches are independent — apply either or both.

## Validation: the Wi-Fi fix (measured, not projected)

Rig: hostapd on a 1x1 802.11ac dongle, 5 GHz ch36 **VHT40**, SSID test network, WPA2/WPA3 mixed
(`wpa_key_mgmt=WPA-PSK SAE`, `ieee80211w=1`, `sae_require_mfp=0`) — the exact broken configuration.
DHCP and the 100 MB HTTP payload are served **by the AP host itself**, so no packet is routed and the
AP's CPU is not in the path. Phone ~1 m away. Three runs per leg, `curl` to /dev/null.

| Kernel | AP security | Link tx/rx (Mbps) | Throughput (Mbps) |
|---|---|---|---|
| stock `#5` | WPA2/WPA3 mixed, **PMF optional** | 162 / 180 | **31.2 / 29.4 / 28.7** ← bug |
| stock `#5` | WPA2-only, PMF off (control) | 180 / 39 | 88.0 / 85.3 / 88.7 |
| patched `#2` | WPA2/WPA3 mixed, **PMF optional** | 162-180 / 52-180 | **91.8 / 97.4 / 92.7** |
| patched `#2` | WPA2-only, PMF off (control) | 162 / 135 | 92.2 / 86.4 / 87.8 |

Stock loses ~3.1x the moment the AP advertises MFPC without MFPR, at a link rate where it otherwise
saturates the rig. The patched kernel does not. Same AP, same phone, same file, same session; only the
kernel changed. Reproduced on demand; see `docs/validation.md` for the full rig and the
`HERMES PMF:` dmesg marker used to confirm the decision path.

The marker is a `sme_debug()` call at the decision point:

```
HERMES PMF: mfp_en=1 mfp_req=0 ap_mfpc=1 mgmt_enc=0
```

`mgmt_enc=0` on an MFPC-only AP is the fixed behaviour. Drop that hunk before submitting upstream if you
want a minimal diff — it is diagnostic only.

## Validation: the clock patch

Adding the bins is harmless by itself: with a stock DTB (top OPP 710 MHz) behaviour is unchanged.
It becomes load-bearing when a DTB (or a modified `qcom,gpu-pwrlevels` / appended DTB) asks for
745 or 780 MHz. Without the bins, `clk_set_rate()` fails `-ERANGE` at the `rate_max` ceiling, the error
propagates through kgsl, and the GPU device never probes:

```
[0.766604] kgsl-3d: probe of 5000000.qcom,kgsl-3d0 failed with error -34
```

Consequences on fajita: no `kgsl-3d0` sysfs, no SurfaceFlinger, `system_server` restart loop, no adb,
no Wi-Fi HAL. It looks like an unrelated boot failure. With the bins in place the same DT boots and
reports `max_freq=780000000`, with OPP pairs resolving at the same `417 uV` corner as 710 MHz.

Peak-clock performance is **benchmarked (2026-12-04)**: Wild Life gains **+7.9 %** at 780 vs 710 MHz
(2344 → 2529), while Sling Shot Extreme does not move (graphics 6024 → 6025) because that test is
bandwidth/CPU-bound on this device. Treat the bins as useful for GPU-bound workloads only; nothing is
enabled by default. Numbers and rig in `docs/validation.md`.
What is proven is that the clocks resolve, the GPU probes, and the device runs.

## Build

```sh
export PATH=<ndk>/toolchains/llvm/prebuilt/linux-x86_64/bin:$PATH   # clang 19 / NDK r28b used here
make O=out ARCH=arm64 CC=clang CLANG_TRIPLE=aarch64-linux-gnu- \
     CROSS_COMPILE=aarch64-linux-gnu- LOCALVERSION= -j$(nproc) Image.gz
```

`LOCALVERSION=` must be passed **empty** — otherwise `setlocalversion` appends `+` to the vermagic and
every module on the device refuses to load. Resulting `Image.gz` must be repacked with the stock
appended DTBs, i.e. `Image.gz` + the three SOC DTBs (fajita: 1,243,640 bytes total, `d0 0d fe ed` magic).
A bitexact way to do this is to unpack the currently booting `boot_a` with `magiskboot unpack`, swap only
`kernel`, and `magiskboot repack` — the ramdisk, cmdline and DTBs stay untouched.

## Flash and rollback

```sh
fastboot flash boot_a new-boot.img    # never boot_b
```

Keep a byte-exact dump of the original `boot_a` first; restoring it is the whole rollback. On fajita,
`fastboot boot` is AVB-blocked for modified images, so `flash boot_a` is the only path.

## Known context

- Wi-Fi: nothing in Android userspace can decline PMF — `/vendor/etc/wifi/wpa_supplicant.conf` is not
  even parsed on an AIDL build (the supplicant runs without `-c`), and re-saving the network as WPA2-PSK
  does not help because the framework keeps the WPA3-SAE entry while the AP still advertises MFPC.
  The AP side (WPA2-only + PMF off, or WPA3-only + PMF required) remains the portable fix for networks
  you control; this patch is the device-side answer for networks you do not.
- The bug is SDM845-specific only in the sense that this driver tree never got the fix its siblings did
  (#7672 Exynos, #7584/#7721 sdm765g). #8865 is still open and unassigned.