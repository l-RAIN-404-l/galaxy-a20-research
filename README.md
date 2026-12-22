# Galaxy A20: 1.56 GHz → 2.496 GHz

**Samsung built it for 1.56 GHz. I ran it at 2.496 GHz.**

A research project on a 2019 Samsung Galaxy A20 (Exynos 7884B): how far can today's software push yesterday's hardware? I compiled a custom kernel, took control of the clock speed, voltage, memory speed and thermal limits, and kept going until the silicon gave up.

## 📄 [Read the full research →](RESEARCH.md)

Every step, test, picture and mistake, from stock One UI to the point where the silicon gave up. Also available as a [PDF](paper.pdf).

**Jump to:** [Building the kernel](RESEARCH.md#8-phase-5-going-beyond-what-eureka-offers) · [Finding the right voltage](RESEARCH.md#9-phase-6-green-screens-freezes-and-the-right-voltage) · [The 2.5 GHz attempt](RESEARCH.md#11-phase-8-the-25-ghz-attempt) · [Results](RESEARCH.md#13-results) · [Hardware limits](RESEARCH.md#14-the-true-hardware-limits)

![Stock A20 vs modified A20](images/stock_vs_modified.png)

> **⚠️ WARNING:** rooting, overclocking and extra voltage can **destroy the hardware, erase your data and void your warranty**. Heat can harm the battery. **Anyone repeating this does so at their own risk.**

## Results

| Test | Stock | Modified | Change |
|---|---|---|---|
| Peak big-core clock | 1.56 GHz | **2.496 GHz** (2.39 GHz stable) | +60% |
| Little-core clock | 1.35 GHz | **1.90 GHz** | +40% |
| Geekbench 5 single-core | 244 | **348** (best run) | +43% |
| Geekbench 5 multi-core | **921** | 759 | −18% |
| Single-core loop | 11.76 s | **7.29 s** (at 2.496 GHz) | 38% less time |
| App launch, average of 3 | 754 ms | **469 ms** | 38% less time |
| Minecraft, peak | about 45 FPS | **60.2 FPS** | +34% |

Stock means One UI. Modified means LineageOS 18.1 (GSI) with this kernel. Multi-core dropped because LineageOS lacks Samsung's scheduler tuning for this chip.

## Where the hardware won

- **2.496 GHz** fails heavy floating-point work, even at +250 mV
- **The little cores** never ran stably at 2.0 GHz
- **The memory bus** cannot go above its stock 1794 MHz
- **Above about 90 °C**, heat becomes the main limit

## Get the kernel

The source code, installer and build steps are in the kernel repo: **[galaxy-a20-kernel-overclock](https://github.com/l-RAIN-404-l/galaxy-a20-kernel-overclock)**

## Credits

- [Eureka Kernel](https://t.me/eureka_kernel) by Chatur27, Gabriel260BR and roynatech. This kernel is based on Eureka R11
- [AnyKernel3](https://forum.xda-developers.com/t/dev-template-anykernel3-easily-mod-rom-ramdisk-pack-image-gz-flashable-zip.2670512/) by osm0sis
- [TWRP](https://twrp.me), [LineageOS](https://lineageos.org) and [Magisk](https://topjohnwu.github.io/Magisk/) by topjohnwu
- [Multidisabler](https://forum.xda-developers.com/t/pie-10-11-system-as-root-multidisabler-disables-encryption-vaultkeeper-auto-flash-of-stock-recovery-proca-wsm-cass-etc.3919714/) by ianmacd

---

By **RAIN(aki)** · [l-RAIN-404-l](https://github.com/l-RAIN-404-l)
