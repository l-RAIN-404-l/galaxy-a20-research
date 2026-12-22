# How far can today’s software push yesterday’s hardware?

<p><em>Pushing a 2019 Galaxy A20 to its true hardware limits</em></p>

<p><strong>Akilesh Busawon</strong> (RAIN(aki)) · <a href="https://github.com/I-RAIN-404-I">GitHub</a> · 22 December 2026</p>

> <strong>⚠️ WARNING:</strong> Rooting, overclocking and extra voltage can <strong>destroy the hardware, erase your data and void your warranty</strong>. Heat can harm the battery. <strong>Anyone repeating it does so at their own risk.</strong>

<a id="samsung-built-it-for-156-ghz-i-ran-it-at-2496-ghz"></a>

## Samsung built it for 1.56 GHz. I ran it at 2.496 GHz.

<p>I compiled my own kernel, took control of the chip’s speed, voltage and heat, and pushed a 2019 budget phone until <strong>the silicon itself gave up</strong>. Not one chip was replaced.</p>

<table>
<tr><th align="center"><strong>2.496 GHz</strong></th><th align="center"><strong>244 → 348</strong></th><th align="center"><strong>11.76 s → 7.29 s</strong></th><th align="center"><strong>60.2 FPS</strong></th></tr>
<tr><td align="center">peak clock, <strong>+60%</strong> (2.39 stable)</td><td align="center">Geekbench 5 single-core, <strong>+43%</strong></td><td align="center">single-core loop, <strong>38% less time</strong> (at 2.50 GHz)</td><td align="center">Minecraft peak, high settings</td></tr>
</table>

<p align="center"><img src="images/paper/01-stock-a20-blue-vs-modified-a20-red-clo.png" alt="Stock A20 (blue) vs modified A20 (red): clock +60%, memory +84%, single-core +43%, multi-core -18%" width="420"></p>

<p><strong>What I engineered</strong> (click any line to see how)</p>

<ul>
<li><a href="#8-phase-5-going-beyond-what-eureka-offers"><strong>Compiled a custom Linux kernel</strong></a> from source, with its own installer and menus</li>
<li><a href="#11-phase-8-the-25-ghz-attempt"><strong>Overclocked all 8 cores:</strong></a> big 1.56 → 2.496 GHz, little 1.35 → 1.90 GHz</li>
<li><a href="#9-phase-6-green-screens-freezes-and-the-right-voltage"><strong>Took control of the voltage:</strong></a> up to +250 mV, proven on the regulators</li>
<li><a href="#10-phase-7-turning-up-the-heat"><strong>Rewrote the thermal limits</strong></a> up to 105 °C, cooled with water and ice</li>
<li><a href="#12-phase-9-the-memory-wall"><strong>Pushed the memory bus</strong></a> to 2093 MHz, until the screen turned solid green</li>
<li><a href="#7-phase-4-faster-clocks-slower-scores"><strong>Exposed a hidden bottleneck:</strong></a> scheduler fix, 40.94 s → 15.64 s</li>
<li><a href="#5-phase-2-fighting-samsungs-locks"><strong>Got past Samsung’s locks</strong></a> and, three soft bricks later, onto a new system</li>
</ul>

<p><a href="#14-the-true-hardware-limits"><strong>Where the hardware won:</strong></a> heavy math at 2.496 GHz fails even at +250 mV, and multi-core stayed below stock without Samsung’s own scheduler tuning.</p>

<a id="abstract"></a>

## Abstract

<p>This project tests how much performance software alone can unlock in a 2019 budget smartphone, the Samsung Galaxy A20, and where its hardware finally stops it. Starting from Samsung’s stock software, I replaced the operating system with LineageOS, installed the Eureka custom kernel, and then modified and compiled my own kernel to control clock speed, voltage, memory speed and thermal limits. Every stage was measured with the same tests.</p>

<p><strong>Key achievements</strong></p>

<ul>
<li><strong>Big cores:</strong> 1.56 GHz → <strong>2.39 GHz</strong> fully stable (+53%), and <strong>2.50 GHz</strong> reached</li>
<li><strong>Little cores:</strong> 1.35 GHz → <strong>1.90 GHz</strong> (+40%)</li>
<li><strong>Geekbench 5 single-core:</strong> 244 → <strong>348</strong> (+43%)</li>
<li><strong>Single-core loop test:</strong> 11.76 s → <strong>7.29 s</strong> (38% less time)</li>
<li><strong>App launch (average of 3 apps):</strong> 754 ms → <strong>469 ms</strong></li>
<li><strong>GPU compute (Geekbench 5 OpenCL):</strong> <strong>1153</strong>, against an A20 average of 488</li>
<li><strong>Minecraft (high settings):</strong> <strong>60.2 FPS</strong> peak, typically 45 to 60 FPS in play (stock: about 45 FPS peak)</li>
</ul>

<p><strong>Limits found</strong></p>

<ul>
<li>The silicon cannot complete heavy floating-point work at 2.50 GHz, even with +250 mV</li>
<li>The memory bus cannot run above its stock 1794 MHz</li>
<li>Higher temperatures need more voltage to stay stable</li>
<li>Multi-core performance depends on scheduler tuning made for the exact chip</li>
</ul>

<a id="1-introduction"></a>

## 1. Introduction

<p>Old phones are rarely broken. They are replaced because they feel slow, and millions end up unused every year. This raises a simple question: how much of that slowness comes from the hardware itself, and how much from software that can be changed?</p>

<p><strong>Research question:</strong> How far can today’s software push yesterday’s hardware before it reaches its true limits?</p>

<p><strong>Test device: Samsung Galaxy A20 (SM-A205FN, released 2019)</strong></p>

<table>
<tr><th>Part</th><th>Specification</th></tr>
<tr><td>Processor</td><td>Exynos 7884B, 14 nm</td></tr>
<tr><td>Big cores</td><td>2 × Cortex-A73, 1.56 GHz</td></tr>
<tr><td>Little cores</td><td>6 × Cortex-A53, 1.35 GHz</td></tr>
<tr><td>GPU</td><td>Mali-G71 MP2</td></tr>
<tr><td>RAM</td><td>3 GB</td></tr>
<tr><td>Storage</td><td>32 GB eMMC</td></tr>
<tr><td>Stock software</td><td>One UI (Android 11)</td></tr>
</table>

<a id="2-background-key-terms"></a>

## 2. Background: key terms

<ul>
<li><strong>Kernel:</strong> the core of the operating system. It controls the processor, memory, clock speeds, voltages and temperature limits.</li>
<li><strong>ROM:</strong> the full operating system installed on the phone. <strong>One UI</strong> is Samsung’s ROM; <strong>LineageOS</strong> is a lighter, open-source ROM.</li>
<li><strong>GSI (Generic System Image):</strong> a ROM built to run on many different phones, instead of one specific model.</li>
<li><strong>Custom recovery (TWRP):</strong> a separate startup menu used to install ROMs, kernels and other modifications.</li>
<li><strong>Root (Magisk):</strong> full administrator access to the system.</li>
<li><strong>big.LITTLE:</strong> the processor has two groups of cores: two fast <strong>big</strong> cores for heavy tasks, and six efficient <strong>little</strong> cores for light tasks.</li>
<li><strong>DVFS (Dynamic Voltage and Frequency Scaling):</strong> the processor changes its clock speed many times per second, and each speed needs a matching voltage.</li>
<li><strong>ECT table (Exynos Characteristic Table):</strong> a table written by Samsung and stored in the phone’s bootloader. It lists every frequency step each part of the chip may run at, and the voltage for each step. It is shared by the whole Exynos 7885 chip family, so it contains steps the A20 never uses at stock. The kernel reads this table at startup, but cannot add new steps to it.</li>
<li><strong>ACPM:</strong> a small separate processor inside the chip that actually sets the voltages. The kernel cannot set a voltage directly. It can only send ACPM a <strong>voltage margin</strong>: an extra amount added on top of Samsung’s own values.</li>
<li><strong>Scheduler:</strong> the part of the kernel that decides which core runs each task. This chip uses <strong>HMP</strong> (Heterogeneous Multi-Processing).</li>
<li><strong>Governor:</strong> decides how fast each core runs at any moment, based on how busy it is.</li>
<li><strong>Thermal limiter:</strong> lowers the clock speed when the chip gets too hot, to protect it.</li>
<li><strong>Memory bus (MIF):</strong> the link between the processor and the RAM. Its speed affects both the CPU and the GPU.</li>
</ul>

<a id="3-method"></a>

## 3. Method

<p><strong>Tools</strong></p>

<ul>
<li><strong>Odin:</strong> flashes Samsung firmware and recovery images from a PC</li>
<li><strong>TWRP:</strong> custom recovery for installing ROMs and kernels</li>
<li><strong>Magisk:</strong> root access</li>
<li><strong>Multidisabler:</strong> turns off Samsung encryption and recovery protection</li>
<li><strong>ADB (Android Debug Bridge):</strong> runs commands on the phone from a PC; every test was run through ADB</li>
<li><strong>Geekbench 5:</strong> CPU (single-core, multi-core) and GPU (OpenCL) benchmark</li>
<li><strong>Linux build environment with the Clang compiler:</strong> for compiling the kernel</li>
</ul>

<p><strong>Tests</strong></p>

<ul>
<li><strong>Geekbench 5:</strong> single-core and multi-core scores</li>
<li><strong>Personal tests</strong>, my own repeatable tests run over ADB:
<ul>
<li><strong>Single-core loop:</strong> time to count to 1,000,000 on one big core (lower is better)</li>
<li><strong>Multi-core:</strong> time for 8 parallel jobs, each hashing 50 MB with SHA-256 (lower is better)</li>
<li><strong>Memory speed:</strong> 3 GB copied in RAM, in GB/s</li>
<li><strong>Storage write:</strong> 200 MB written to storage, in MB/s</li>
<li><strong>App launch:</strong> time to open Settings, Gallery and Camera (<code>am start -W</code>), in ms</li>
</ul></li>
<li><strong>Live monitoring:</strong> core clock speeds, CPU temperature, thermal limiter state and voltages, read every second over ADB</li>
<li><strong>Minecraft:</strong> frame rate (FPS), CPU and GPU load in real gameplay</li>
</ul>

<p><strong>Fairness rules</strong></p>

<ul>
<li>The same tests and commands at every stage</li>
<li>Background apps closed before each run</li>
<li>Each run started from a cool phone (Thermal Paste + Heatsink + Fan + Water)</li>
</ul>

<p align="center"><img src="images/paper/02-the-workbench-the-a20-opened-up-with-h.jpg" alt="The workbench: the A20 opened up, with heatsinks and thermal paste ready" width="225"></p>
<p align="center"><strong>Figure 1. The workbench:</strong> the A20 opened up, heatsinks and thermal paste ready</p>

<a id="4-phase-1-measuring-the-phone-as-samsung-made-it"></a>

## 4. Phase 1: Measuring the phone as Samsung made it

<p><strong>Goal:</strong> a clean, fair baseline before any modification.</p>

<blockquote>
<p><strong>Result: 244 single-core, 921 multi-core.</strong> These are the numbers to beat.</p>
</blockquote>

<p><strong>Steps</strong></p>

<ol>
<li>Reflashed the A20 with fresh stock firmware (One UI) through Odin.
<p align="center"><img src="images/paper/03-the-a20-reflashed-with-fresh-stock-fir.jpg" alt="The A20 reflashed with fresh stock firmware (One UI)" width="200"></p>
<p align="center"><strong>Figure 2. Fresh stock firmware</strong> (One UI) on the A20</p>
<details>
<summary>Show picture: Odin flashing the firmware</summary>
<p align="center"><img src="images/paper/04-odin-flashing-the-stock-samsung-firmwa.jpg" alt="Odin flashing the stock Samsung firmware" width="195"></p>
<p align="center">Odin flashing the stock Samsung firmware</p>
</details></li>
<li>Ran <strong>Geekbench 7</strong>. It did not finish: Android closed it for running out of memory (exit reason LOW_MEMORY, about 790 MB in use).
<p align="center"><img src="images/paper/05-geekbench-7-closed-by-android-exit-rea.jpg" alt="Geekbench 7 closed by Android: exit reason LOW_MEMORY, using about 790 MB" width="480"></p>
<p align="center"><strong>Figure 3. Geekbench 7 closed by Android:</strong> LOW_MEMORY, about 790 MB in use</p>
<details>
<summary>Show picture: the benchmark apps</summary>
<p align="center"><img src="images/paper/06-benchmark-apps-installed-for-the-basel.jpg" alt="Benchmark apps installed for the baseline, including Geekbench 7" width="48"></p>
<p align="center">Benchmark apps installed for the baseline</p>
</details></li>
<li>Switched to the lighter <strong>Geekbench 5</strong>: <strong>244 single-core, 921 multi-core</strong>.
<p align="center"><img src="images/paper/07-geekbench-5-on-stock-one-ui-244-single.jpg" alt="Geekbench 5 on stock One UI: 244 single-core, 921 multi-core" width="230"></p>
<p align="center"><strong>Figure 4. 244 single-core, 921 multi-core:</strong> Geekbench 5, stock One UI</p></li>
<li>Rooted the phone with <strong>Magisk</strong>.
<details>
<summary>Show picture: root access in Magisk</summary>
<p align="center"><img src="images/paper/08-root-access-with-magisk.jpg" alt="Root access with Magisk" width="195"></p>
<p align="center">Root access with Magisk</p>
</details></li>
<li>Debloated over ADB: removed Google services, most Samsung services and every app except Magisk, Phone, Calculator, Gallery and Clock.
<table>
<tr><td align="center"><p align="center"><img src="images/paper/09-app-drawer-before-debloating.jpg" alt="App drawer before debloating" width="200"></p>
<p align="center"><strong>Figure 5. Before debloating:</strong> the app drawer</p></td><td align="center"><p align="center"><img src="images/paper/10-app-drawer-after-debloating.jpg" alt="App drawer after debloating" width="200"></p>
<p align="center"><strong>Figure 6. After debloating:</strong> the app drawer</p></td></tr>
</table>
<details>
<summary>Show picture: removing apps over ADB</summary>
<p align="center"><img src="images/paper/11-removing-samsung-apps-and-services-ove.jpg" alt="Removing Samsung apps and services over ADB" width="480"></p>
<p align="center">Removing Samsung apps and services over ADB</p>
</details></li>
<li>Ran Geekbench 5 again: <strong>244 / 922</strong>.
<p align="center"><img src="images/paper/12-geekbench-5-after-root-and-debloat-244.jpg" alt="Geekbench 5 after root and debloat: 244 / 922, almost no change" width="200"></p>
<p align="center"><strong>Figure 7. 244 / 922, almost no change:</strong> Geekbench 5 after root and debloat</p></li>
<li>Ran the personal tests: app launch <strong>Settings 650 ms, Gallery 361 ms, Camera 1252 ms</strong>; single-core loop <strong>11.9 s</strong>.
<p align="center"><img src="images/paper/13-personal-app-launch-test-on-one-ui-cam.jpg" alt="Personal app launch test on One UI: Camera 1252 ms, Gallery 361 ms, Settings 650 ms" width="520"></p>
<p align="center"><strong>Figure 8. Camera 1252 ms, Gallery 361 ms, Settings 650 ms:</strong> app launch test, One UI</p></li>
</ol>

<p><strong>Findings</strong></p>

<ul>
<li><strong>3 GB of RAM is too little for a modern benchmark</strong> (Geekbench 7).</li>
<li><strong>Removing bloat did not make the processor faster</strong>: the scores stayed the same (921 → 922). The limit was elsewhere.</li>
</ul>

<a id="5-phase-2-fighting-samsungs-locks"></a>

## 5. Phase 2: Fighting Samsung’s locks

<p><strong>Goal:</strong> keep One UI and replace only the kernel with <strong>Eureka</strong>, a custom kernel for the Exynos 7885 family that allows higher clock speeds.</p>

<blockquote>
<p><strong>Result: two soft bricks.</strong> One UI would not accept a custom kernel.</p>
</blockquote>

<p><strong>Steps</strong></p>

<ol>
<li>Flashed <strong>TWRP</strong> with Odin. It failed with a <strong>vbmeta</strong> error (“Error validating footer”): Samsung’s verified boot rejected the unsigned recovery.
<p align="center"><img src="images/paper/14-the-first-twrp-attempt-failed-error-va.jpg" alt="The first TWRP attempt failed: &quot;Error validating footer&quot; for VBMETA" width="225"></p>
<p align="center"><strong>Figure 9. First TWRP attempt failed:</strong> “Error validating footer” for VBMETA</p>
<details>
<summary>Show picture: Samsung’s stock recovery, later replaced by TWRP</summary>
<p align="center"><img src="images/paper/15-soft-brick-the-phone-only-boots-into-r.jpg" alt="Soft brick: the phone only boots into recovery" width="336"></p>
<p align="center">Samsung’s stock recovery: the menu that TWRP replaced</p>
</details></li>
<li>Flashed TWRP again, together with a <strong>vbmeta-disable image</strong> (<code>vbmeta_disabled_R.tar</code>, kept from setting up a Galaxy J5 Pro) in the USERDATA slot. <strong>TWRP worked.</strong>
<details>
<summary>Show pictures: the vbmeta image and the Odin setup</summary>
<p align="center"><img src="images/paper/16-the-vbmeta-disabled-r-tar-image-kept-f.jpg" alt="The vbmeta_disabled_R.tar image kept from the Galaxy J5 Pro setup" width="480"></p>
<p align="center">The vbmeta_disabled_R.tar image kept from the Galaxy J5 Pro setup</p>
<p align="center"><img src="images/paper/17-odin-twrp-in-ap-and-the-vbmeta-disable.jpg" alt="Odin: TWRP in AP and the vbmeta-disable image in USERDATA" width="195"></p>
<p align="center">Odin: TWRP in AP, vbmeta-disable image in USERDATA</p>
</details></li>
<li>Installed <strong>Magisk</strong> and <strong>Eureka R15 for One UI</strong> from TWRP. Result: <strong>soft brick</strong>, the phone only booted back into TWRP.
<p align="center"><img src="images/paper/18-eureka-s-built-in-frequency-profiles-s.jpg" alt="Eureka&#x27;s built-in frequency profiles: stock limit 1.56 GHz, Eureka maximum 2.29 GHz" width="225"></p>
<p align="center"><strong>Figure 10. Stock limit 1.56 GHz, Eureka maximum 2.29 GHz:</strong> Eureka’s built-in profiles</p>
<details>
<summary>Show pictures: the files, Magisk and the Eureka installer</summary>
<p align="center"><img src="images/paper/19-files-used-in-twrp-eureka-r15-for-one.jpg" alt="Files used in TWRP: Eureka R15 for One UI, Magisk and multidisabler" width="180"></p>
<p align="center">Files used in TWRP: Eureka R15, Magisk, multidisabler</p>
<p align="center"><img src="images/paper/20-magisk-installed-from-twrp.jpg" alt="Magisk installed from TWRP" width="180"></p>
<p align="center">Magisk installed from TWRP</p>
<p align="center"><img src="images/paper/21-eureka-kernel-installer-r15.jpg" alt="Eureka kernel installer (R15)" width="122"></p>
<p align="center">Eureka kernel installer (R15)</p>
</details></li>
<li>Ran <strong>multidisabler</strong> to turn off Samsung’s encryption and recovery protection, then flashed again. <strong>Soft brick again: it booted straight back to TWRP.</strong>
<p align="center"><img src="images/paper/22-twrp-3-7-0-running-on-the-a20.jpg" alt="TWRP 3.7.0 running on the A20" width="225"></p>
<p align="center"><strong>Figure 11. Back to TWRP:</strong> after each soft brick, the phone only booted into this screen</p>
<details>
<summary>Show picture: multidisabler running in TWRP</summary>
<p align="center"><img src="images/paper/23-multidisabler-disabling-samsung-encryp.jpg" alt="Multidisabler disabling Samsung encryption and recovery protection" width="180"></p>
<p align="center">Multidisabler disabling Samsung encryption and recovery protection</p>
</details></li>
</ol>

<p><strong>Finding</strong></p>

<ul>
<li><strong>One UI’s security layers (verified boot, encryption, recovery protection) blocked every kernel change.</strong> A different ROM was needed.</li>
</ul>

<a id="6-phase-3-brick-after-brick-then-lineageos"></a>

## 6. Phase 3: Brick after brick, then LineageOS

<p><strong>Goal:</strong> replace One UI with <strong>LineageOS 18.1</strong> (Android 11), which is lighter, has no Samsung security layers, and supports Eureka’s AOSP kernel builds.</p>

<blockquote>
<p><strong>Result: LineageOS 18.1 running, at 230 / 780.</strong> Free of Samsung’s locks, but slower at the same clock speed.</p>
</blockquote>

<p><strong>Steps</strong></p>

<ol>
<li>Flashed the LineageOS 18.1 ROM zip for the A20 in TWRP: <strong>Error 1</strong>.</li>
<li>Eureka R15 also failed. Tried again with <strong>Eureka R11</strong>: still <strong>Error 1</strong>.</li>
<li>Opened the ROM zip and edited <strong><code>system.transfer.list</code></strong>, the file that tells the installer how to write the system partition, removing the line that failed.
<details>
<summary>Show pictures: the ROM zip and the edited file</summary>
<p align="center"><img src="images/paper/24-the-lineageos-18-1-rom-zip-contents-in.jpg" alt="The LineageOS 18.1 ROM zip contents, including system.transfer.list" width="480"></p>
<p align="center">The LineageOS 18.1 ROM zip contents, including system.transfer.list</p>
<p align="center"><img src="images/paper/25-editing-system-transfer-list-to-remove.jpg" alt="Editing system.transfer.list to remove the failing line" width="600"></p>
<p align="center">Editing system.transfer.list to remove the failing line</p>
</details></li>
<li>The edited zip installed, but the phone booted into a soft brick. The recovery log showed <strong>“Failed to mount /system_root”</strong>: the system partition could not be mounted.
<p align="center"><img src="images/paper/26-the-edited-zip-installs-but-the-system.jpg" alt="The edited zip installs, but the system partition fails to mount (&quot;/system_root&quot;)" width="225"></p>
<p align="center"><strong>Figure 12. System partition fails to mount</strong> (“/system_root”) after the edited zip installs</p></li>
<li>Switched to a <strong>GSI</strong>: LineageOS 18.1 arm64 <strong>bvS</strong> (A/B system layout, vanilla without Google apps, root included). Formatted data, ran multidisabler and flashed the GSI from TWRP.</li>
<li><strong>LineageOS booted.</strong>
<p align="center"><img src="images/paper/27-lineageos-18-1-gsi-booting-for-the-fir.jpg" alt="LineageOS 18.1 (GSI) booting for the first time" width="225"></p>
<p align="center"><strong>Figure 13. First boot</strong> of LineageOS 18.1 (GSI)</p></li>
<li>Measured LineageOS on its stock kernel at stock clocks: Geekbench 5 <strong>230 single-core, 780 multi-core</strong>; app launch (first, cold launches) Settings 756 ms, Gallery 480 ms, Camera 765 ms.
<p align="center"><img src="images/paper/28-personal-app-launch-test-on-lineageos.jpg" alt="Personal app launch test on LineageOS, stock kernel (cold launches)" width="520"></p>
<p align="center"><strong>Figure 14. App launch test on LineageOS,</strong> stock kernel, cold launches</p>
<p align="center"><img src="images/paper/29-geekbench-5-on-lineageos-with-the-stoc.jpg" alt="Geekbench 5 on LineageOS with the stock kernel: 230 / 780, lower than One UI" width="200"></p>
<p align="center"><strong>Figure 15. 230 / 780, lower than One UI:</strong> Geekbench 5 on LineageOS, stock kernel</p></li>
</ol>

<p><strong>Findings</strong></p>

<ul>
<li><strong>A ROM zip built for one exact setup can fail on another; a GSI is more flexible.</strong></li>
<li><strong>At the same clock speed, LineageOS scored lower than One UI</strong> (230 vs 244 single-core, 780 vs 921 multi-core). Something other than the clock speed was holding it back.</li>
</ul>

<a id="7-phase-4-faster-clocks-slower-scores"></a>

## 7. Phase 4: Faster clocks, slower scores?

<p><strong>Goal:</strong> run the Eureka overclock on LineageOS and find what was really limiting performance.</p>

<blockquote>
<p><strong>Result: 2.29 GHz, 313 single-core, loop 11.76 s → 7.84 s.</strong> Fixing the scheduler cut a 2-million loop from 40.94 s to 15.64 s.</p>
</blockquote>

<p><strong>Steps</strong></p>

<ol>
<li>Flashed <strong>Eureka R11</strong> (AOSP version) with these installer options: <strong>highest frequency profile</strong>, <strong>no dm-verity patch</strong>, SELinux <strong>permissive</strong>, and the security patch option for builds from February 2022 onwards (required by this GSI).
<details>
<summary>Show pictures: the Eureka R11 installer</summary>
<p align="center"><img src="images/paper/30-eureka-r11-installer-on-lineageos.jpg" alt="Eureka R11 installer on LineageOS" width="180"></p>
<p align="center">Eureka R11 installer on LineageOS</p>
<p align="center"><img src="images/paper/31-eureka-option-dm-verity-patch-not-appl.jpg" alt="Eureka option: dm-verity patch not applied" width="195"></p>
<p align="center">Eureka option: dm-verity patch not applied</p>
</details></li>
<li>The phone booted. <strong>CPU-Z confirmed the overclock: big cores 2288 MHz, little cores 1794 MHz.</strong>
<p align="center"><img src="images/paper/32-cpu-z-eureka-overclock-active-big-core.jpg" alt="CPU-Z: Eureka overclock active, big cores 2288 MHz, little cores 1794 MHz" width="200"></p>
<p align="center"><strong>Figure 16. Big cores 2288 MHz, little cores 1794 MHz:</strong> Eureka overclock active in CPU-Z</p></li>
<li>The phone heated up quickly, so a fan was used, and every test waited for the temperature to return to normal.</li>
<li>Geekbench 5 at 2.29 GHz: <strong>313 single-core, 698 multi-core</strong>. Single-core improved, but multi-core was still far below One UI, and one run froze in the Gaussian Blur test.
<p align="center"><img src="images/paper/33-geekbench-5-freezing-in-the-gaussian-b.jpg" alt="Geekbench 5 freezing in the Gaussian Blur test at 2.29 GHz" width="225"></p>
<p align="center"><strong>Figure 17. Geekbench 5 freezes at 2.29 GHz</strong> in the Gaussian Blur test</p></li>
<li>Locked all CPU governors to “performance” to rule out the frequency settings.
<details>
<summary>Show pictures: the governor locked</summary>
<p align="center"><img src="images/paper/34-kernel-manager-big-cores-locked-with-t.jpg" alt="Kernel manager: big cores locked with the performance governor" width="150"></p>
<p align="center">Big cores locked with the performance governor</p>
<p align="center"><img src="images/paper/35-governor-locked-over-adb-and-the-frequ.jpg" alt="Governor locked over ADB and the frequencies checked" width="520"></p>
<p align="center">Governor locked over ADB and the frequencies checked</p>
</details></li>
<li>Monitored every core’s clock speed live during the benchmark. <strong>The big cores were idle at 208 MHz while the slow little cores did the work.</strong> The HMP scheduler was not moving heavy tasks to the fast cores.</li>
<li>Confirmed it with the loop test (2 million counts): <strong>40.94 s</strong> left to the scheduler, <strong>15.48 s</strong> forced onto a big core.</li>
<li>Tuned the scheduler: lowered the threshold for moving a task to the big cores (700 → 200) and enabled HMP boost and aggressive up-migration. The same test: <strong>15.64 s</strong>.
<details>
<summary>Show picture: the scheduler settings</summary>
<p align="center"><img src="images/paper/36-scheduler-hmp-settings-changed-the-2-m.jpg" alt="Scheduler (HMP) settings changed; the 2-million loop now finishes in 15.64 s" width="600"></p>
<p align="center">Scheduler (HMP) settings changed; the 2-million loop now finishes in 15.64 s</p>
</details></li>
<li>Found an <strong>NFC crash loop</strong> with <code>top</code>: the NFC service crashed and restarted constantly, using a full core. Fixed it with a Magisk module that hides the broken NFC app at boot. Idle CPU capacity rose from 615% to 780% (out of 800%).
<details>
<summary>Show picture: watching processes with top</summary>
<p align="center"><img src="images/paper/37-watching-processes-with-top-while-test.jpg" alt="Watching processes with top while testing" width="600"></p>
<p align="center">Watching processes with top while testing</p>
</details></li>
<li>Further optimisations: <strong>2 GB zRAM</strong> (compressed memory), background apps closed, system logging (logd) stopped, memory merging (UKSM) controlled, animations turned off.
<details>
<summary>Show picture: setting up zRAM</summary>
<p align="center"><img src="images/paper/38-zram-compressed-swap-set-up-over-adb.jpg" alt="zRAM (compressed swap) set up over ADB" width="560"></p>
<p align="center">zRAM (compressed swap) set up over ADB</p>
</details></li>
<li>For benchmarks, each thread was pinned to its own core with <code>taskset</code>.</li>
</ol>

<p><strong>Personal tests at this stage</strong></p>

<table>
<tr><th>Configuration</th><th>Single-core loop</th><th>Multi-core</th><th>Memory</th><th>Storage write</th></tr>
<tr><td>Stock clocks, 1.56 / 1.35 GHz</td><td>11.76 s</td><td>0.86 s</td><td>4.3 GB/s</td><td>95 MB/s</td></tr>
<tr><td>Eureka, 2.29 / 1.79 GHz</td><td>7.84 s</td><td>0.78 s</td><td>5.5 GB/s</td><td>99 MB/s</td></tr>
<tr><td>Eureka + scheduler tuning</td><td>7.75 s</td><td>0.50 s</td><td>7.7 GB/s</td><td>105 MB/s</td></tr>
</table>

<p align="center"><img src="images/paper/39-personal-tests-at-stock-clocks-1-56-1.jpg" alt="Personal tests at stock clocks (1.56 / 1.35 GHz)" width="620"></p>
<p align="center"><strong>Figure 18. Stock clocks (1.56 / 1.35 GHz):</strong> personal tests</p>

<p align="center"><img src="images/paper/40-personal-tests-at-eureka-s-maximum-2-2.jpg" alt="Personal tests at Eureka&#x27;s maximum (2.29 / 1.79 GHz)" width="620"></p>
<p align="center"><strong>Figure 19. Eureka’s maximum (2.29 / 1.79 GHz):</strong> personal tests</p>

<details>
<summary>Show picture: personal tests after scheduler tuning</summary>
<p align="center"><img src="images/paper/41-personal-tests-after-scheduler-tuning.jpg" alt="Personal tests after scheduler tuning" width="600"></p>
<p align="center">Personal tests after scheduler tuning</p>
</details>

<p><strong>Findings</strong></p>

<ul>
<li><strong>The scheduler was a bigger bottleneck than the clock speed</strong>: the same work ran almost 3× faster on the right core.</li>
<li><strong>A single crashing service (NFC) can waste a whole core.</strong></li>
<li><strong>Multi-core still trailed One UI</strong>, because Samsung tunes its scheduler for this exact chip and the GSI does not have that tuning. From here, <strong>single-core performance became the main measure</strong>, as multi-core comparisons would be unfair.</li>
<li><strong>GPU compute (Geekbench 5 OpenCL) scored 1153</strong>, more than double the A20 average of 488.
<p align="center"><img src="images/paper/42-geekbench-5-opencl-gpu-compute-1153.jpg" alt="Geekbench 5 OpenCL (GPU compute): 1153" width="225"></p>
<p align="center"><strong>Figure 20. OpenCL score 1153:</strong> Geekbench 5 GPU compute</p></li>
</ul>

<a id="8-phase-5-going-beyond-what-eureka-offers"></a>

## 8. Phase 5: Going beyond what Eureka offers

<p><strong>Goal:</strong> Eureka stops at 2.29 GHz. To go further, I modified and compiled my own version of the kernel.</p>

<blockquote>
<p><strong>Result: one kernel with 7 clock profiles, 11 voltage steps, 3 memory speeds and 4 thermal limits.</strong></p>
</blockquote>

<p><strong>Step 1: Source and tools</strong></p>

<ul>
<li>Downloaded the Eureka R11 (AOSP) kernel source for the A20.</li>
<li>Set up a Linux build environment with a Clang toolchain.</li>
</ul>

<p><strong>Step 2: Understanding how clocks and voltages work</strong></p>

<ul>
<li>Clock steps and their voltages come from the <strong>ECT table</strong> in the bootloader. The kernel can only choose among the steps the table already contains.</li>
<li>Editing voltage numbers in the kernel’s copy of the table changes nothing in hardware. The only voltage change that reaches the chip is a <strong>margin sent to ACPM</strong>.
<details>
<summary>Show picture: the kernel images studied</summary>
<p align="center"><img src="images/paper/43-kernel-images-extracted-for-study-boot.jpg" alt="Kernel images extracted for study: boot, dtb and dtbo" width="195"></p>
<p align="center">Kernel images extracted for study: boot, dtb and dtbo</p>
</details></li>
</ul>

<p><strong>Step 3: Editing the files</strong></p>

<ul>
<li><strong><code>exynos7885.dts</code></strong> (device tree, which describes the hardware to the kernel):
<ul>
<li>maximum clock of the big and little cores → <strong>F</strong> setting</li>
<li>a new section holding the voltage margin → <strong>V</strong>, and the CPU thermal limit → <strong>T</strong></li>
<li>maximum memory bus speed → <strong>M</strong></li>
<li>a faster start-up clock, and the CPU deep-sleep states removed</li>
</ul>
<table>
<tr><td align="center"><p align="center"><img src="images/paper/44-little-core-maximum-clock-in-the-devic.png" alt="Little core maximum clock in the device tree" width="290"></p>
<p align="center"><strong>Figure 21. Little cores:</strong> maximum clock, line 307</p></td><td align="center"><p align="center"><img src="images/paper/45-big-core-maximum-clock-in-the-device-t.png" alt="Big core maximum clock in the device tree" width="290"></p>
<p align="center"><strong>Figure 22. Big cores:</strong> maximum clock, line 355. Shown at F3; the other F profiles change these two numbers</p></td></tr>
</table>
<details>
<summary>Show code: the memory bus speed and the full device tree view</summary>
<p align="center"><img src="images/paper/46-device-tree-memory-bus-frequency-line.png" alt="Device tree: memory bus frequency line" width="480"></p>
<p align="center"><strong>Memory bus (M):</strong> the 5th value, 1794000, is the maximum. M2 and M3 change it to 2002000 and 2093000.</p>
<p align="center"><img src="images/paper/47-editing-the-device-tree-exynos7885-dts.jpg" alt="Editing the device tree (exynos7885.dts): the CPU frequency limits" width="480"></p>
<p align="center"><strong>Editing the CPU frequency limits</strong> in the device tree (exynos7885.dts)</p>
</details></li>
<li><strong><code>fvmap.c</code></strong> (voltage code): a new function that reads the voltage margin at start-up and sends it through ACPM to the big cores, little cores and GPU. The memory bus receives half of it, capped at +50 mV.
<p align="center"><img src="images/paper/48-fvmap-c-the-function-that-sends-the-vo.png" alt="fvmap.c: the function that sends the voltage margin" width="520"></p>
<p align="center"><strong>Figure 23. The voltage code:</strong> the chosen margin goes to the big cores, little cores and GPU, capped at +250 mV</p></li>
<li><strong><code>of-thermal.c</code></strong> (thermal code): no CPU throttling below 90 °C, and Samsung’s limits moved up to the chosen temperature. The 115 °C emergency shutdown and battery protection were left unchanged.
<details>
<summary>Show code: the thermal limit</summary>
<p align="center"><img src="images/paper/49-of-thermal-c-no-throttling-below-90-c.png" alt="of-thermal.c: no throttling below 90 °C, then the chosen limit" width="520"></p>
<p align="center"><strong>Thermal limit (T):</strong> nothing is throttled below 90 °C, and Samsung’s limits move up to the chosen temperature. This code is active in the build; the editor only shows it greyed out.</p>
</details></li>
<li><strong><code>exynos-acme.c</code></strong> (CPU frequency driver): the clock speeds used while the phone starts up.
<details>
<summary>Show code: the safe start-up clocks</summary>
<p align="center"><img src="images/paper/50-exynos-acme-c-start-up-clocks-of-1352.png" alt="exynos-acme.c: start-up clocks of 1352 and 1560 MHz" width="480"></p>
<p align="center"><strong>Safe start-up clocks:</strong> the phone always starts at stock speed, 1352 / 1560 MHz. This code is active in the build; the editor only shows it greyed out.</p>
</details></li>
<li><strong>Kernel configuration:</strong> Spectre security mitigations disabled for speed, and a custom version tag (<code>-RAINaki</code>).
<details>
<summary>Show code: the kernel configuration</summary>
<p align="center"><img src="images/paper/51-kernel-configuration-with-the-rainaki.png" alt="Kernel configuration with the -RAINaki version tag" width="380"></p>
<p align="center"><strong>Kernel configuration:</strong> the custom version tag, -RAINaki.</p>
</details></li>
</ul>

<p><strong>Step 4: Compiling</strong></p>

```bash
# 1. Load the A20 configuration
make O=out ARCH=arm64 exynos7885-a20_defconfig
# 2. Compile the kernel image and the device tree
make O=out ARCH=arm64 CC=clang CLANG_TRIPLE=aarch64-linux-gnu- CROSS_COMPILE=aarch64-linux-gnu- -j2 Image dtbs
# 3. Pack each device tree variant into a flashable DTB image
mkdtboimg.py create dtb.img --page_size=2048 --custom0=0xff000000 exynos7885.dtb
```

<ul>
<li>A script generated one device tree image for every combination of settings.</li>
</ul>

<p><strong>Step 5: Packaging</strong></p>

<ul>
<li>Everything was packed into an <strong>AnyKernel3</strong> installer zip, flashed from TWRP.</li>
<li>The installer shows menus controlled with the volume keys (Vol+ = next, Vol– = select) and installs the matching profile.
<details>
<summary>Show code: the installer menus</summary>
<p align="center"><img src="images/paper/52-anykernel-sh-the-f-v-m-and-t-menus.png" alt="anykernel.sh: the F, V, M and T menus" width="600"></p>
<p align="center"><strong>Installer script (anykernel.sh):</strong> the F, V, M and T menus. Long lines continue past the edge; the full list is in the table below.</p>
</details></li>
<li>Installer title: “Eureka Kernel R11 - modded by RAIN(aki)”, with credit to the Eureka Team.
<p align="center"><img src="images/paper/53-android-version-screen-showing-kernel.png" alt="Android version screen showing kernel 4.4.302-p4-RAINaki" width="220"></p>
<p align="center"><strong>Figure 24. 4.4.302-p4-RAINaki:</strong> the custom kernel running on the A20</p></li>
<li>Nine builds were made in total as the project progressed.
<details>
<summary>Show picture: all the builds</summary>
<p align="center"><img src="images/paper/54-the-custom-kernel-builds-build-1-to-bu.jpg" alt="The custom kernel builds, build 1 to build 9" width="520"></p>
<p align="center">The custom kernel builds, build 1 to build 9</p>
</details></li>
</ul>

<p><strong>Final installer menus</strong></p>

<table>
<tr><th>Menu</th><th>Options</th></tr>
<tr><td><strong>F</strong>: clock speed, big / little (GHz)</td><td>F1 2.08 / 1.69 · F2 2.18 / 1.79 · F3 2.29 / 1.79 · F4 2.39 / 1.90 · F5 2.50 / 2.00 · F6 2.50 / 1.90 · F7 2.39 / 2.00</td></tr>
<tr><td><strong>V</strong>: extra voltage</td><td>V1 +0 · V2 +12.5 · V3 +25 · V4 +50 · V5 +100 · V6 +125 · V7 +150 · V8 +175 · V9 +200 · V10 +225 · V11 +250 mV</td></tr>
<tr><td><strong>M</strong>: memory bus</td><td>M1 1794 MHz (stock) · M2 2002 MHz · M3 2093 MHz</td></tr>
<tr><td><strong>T</strong>: CPU thermal limit</td><td>T1 90 °C · T2 95 °C · T3 100 °C · T4 105 °C</td></tr>
</table>

<table>
<tr><td align="center"><p align="center"><img src="images/paper/55-first-custom-build-in-twrp-frequency-a.jpg" alt="First custom build in TWRP: frequency and voltage menus" width="260"></p>
<p align="center"><strong>Figure 25. F and V menus in TWRP:</strong> clock speed and voltage, from the first custom build</p></td><td align="center"><p align="center"><img src="images/paper/56-final-kernel-menus-memory-bus-m-and-th.jpg" alt="Final kernel menus: memory bus (M) and thermal limit (T)" width="260"></p>
<p align="center"><strong>Figure 26. M and T menus in TWRP:</strong> memory bus and thermal limit, from the final build</p></td></tr>
</table>

<a id="9-phase-6-green-screens-freezes-and-the-right-voltage"></a>

## 9. Phase 6: Green screens, freezes and the right voltage

<p><strong>Goal:</strong> run the big cores at 2.39 GHz and the little cores at 1.90 GHz (profile F4).</p>

<blockquote>
<p><strong>Result: 2.39 GHz at +100 mV, loop 7.68 s.</strong> 53% above the stock clock.</p>
</blockquote>

<p><strong>Steps</strong></p>

<ol>
<li><strong>Build 1</strong> raised the clocks, added the F and V menus, and set the memory bus to its maximum (2093 MHz). Result: <strong>green screen</strong> and a complete freeze on boot.
<p align="center"><img src="images/paper/57-build-1-green-screen-on-boot-memory-bu.jpg" alt="Build 1: green screen on boot (memory bus raised to 2093 MHz)" width="149"></p>
<p align="center"><strong>Figure 27. Build 1, green screen on boot:</strong> memory bus raised to 2093 MHz</p></li>
<li>Removed the memory bus change. The phone booted, but <strong>froze about 3 seconds after reaching the home screen</strong>: exactly when the safe start-up clock is released and the cores jump to the overclocked speed. The chip was not getting enough voltage.</li>
<li>F4 with V1, V2 and V3 still froze.
<details>
<summary>Show picture: F4 with V3 in the installer</summary>
<p align="center"><img src="images/paper/58-custom-kernel-installer-profile-f4-wit.jpg" alt="Custom kernel installer: profile F4 with V3" width="173"></p>
<p align="center">Custom kernel installer: profile F4 with V3</p>
</details></li>
<li>Verified that the voltage control works: on the stable F3 profile, the regulators read <strong>1.24375 V at V1 and 1.26875 V at V3</strong> on the big cores (1.0875 → 1.1125 V on the little cores), exactly +25 mV.
<p align="center"><img src="images/paper/59-regulator-readings-proving-the-voltage.jpg" alt="Regulator readings proving the voltage step: big cores 1.24375 V to 1.26875 V" width="520"></p>
<p align="center"><strong>Figure 28. 1.24375 V to 1.26875 V:</strong> regulator readings prove the big-core voltage step</p></li>
<li>Back on F4: V4 froze as soon as an app opened. <strong>V5 (+100 mV) booted and stayed stable.</strong> CPU-Z: <strong>big cores 2392 MHz, little cores 1898 MHz.</strong>
<p align="center"><img src="images/paper/60-cpu-z-big-cores-at-2392-mhz-little-cor.jpg" alt="CPU-Z: big cores at 2392 MHz, little cores at 1898 MHz" width="225"></p>
<p align="center"><strong>Figure 29. Big cores 2392 MHz, little cores 1898 MHz</strong> in CPU-Z</p>
<details>
<summary>Show picture: F4 with V5 in the installer</summary>
<p align="center"><img src="images/paper/61-f4-with-v5-100-mv-the-first-stable-2-3.jpg" alt="F4 with V5 (+100 mV): the first stable 2.39 GHz profile" width="180"></p>
<p align="center">F4 with V5 (+100 mV): the first stable 2.39 GHz profile</p>
</details></li>
<li>The extra speed produced more heat, so a <strong>heatsink</strong> was fixed over the processor with thermal paste and a clamp. The temperature then settled at a steady average instead of climbing.
<table>
<tr><td align="center"><p align="center"><img src="images/paper/62-heatsink-fixed-over-the-processor-with.jpg" alt="Heatsink fixed over the processor with a clamp" width="225"></p>
<p align="center"><strong>Figure 30. Heatsink</strong> clamped over the processor</p></td><td align="center"><p align="center"><img src="images/paper/63-fan-cooling-during-tests.jpg" alt="Fan cooling during tests" width="280"></p>
<p align="center"><strong>Figure 31. Fan cooling</strong> during tests</p></td></tr>
</table>
<details>
<summary>Show picture: the heatsink from the side</summary>
<p align="center"><img src="images/paper/64-the-heatsink-setup-from-the-side.jpg" alt="The heatsink setup from the side" width="195"></p>
<p align="center">The heatsink setup from the side</p>
</details></li>
<li>Personal tests at 2.39 GHz: loop <strong>7.68 s</strong>, multi-core <strong>0.38 s</strong>, memory <strong>7.9 GB/s</strong>, storage <strong>99 MB/s</strong>.
<p align="center"><img src="images/paper/65-personal-tests-at-2-39-ghz-loop-7-68-s.jpg" alt="Personal tests at 2.39 GHz: loop 7.68 s, multi-core 0.38 s" width="620"></p>
<p align="center"><strong>Figure 32. Loop 7.68 s, multi-core 0.38 s:</strong> personal tests at 2.39 GHz</p>
<details>
<summary>Show picture: memory and storage tests</summary>
<p align="center"><img src="images/paper/66-memory-and-storage-personal-tests-at-2.jpg" alt="Memory and storage personal tests at 2.39 GHz" width="600"></p>
<p align="center">Memory and storage personal tests at 2.39 GHz</p>
</details></li>
</ol>

<p><strong>Measured big-core voltage at each step</strong></p>

<table>
<tr><th>Step</th><th>Added</th><th>Big-core voltage (measured)</th></tr>
<tr><td>V1</td><td>+0 mV</td><td>1.24375 V</td></tr>
<tr><td>V3</td><td>+25 mV</td><td>1.26875 V</td></tr>
<tr><td>V5</td><td>+100 mV</td><td>1.34375 V</td></tr>
<tr><td>V6</td><td>+125 mV</td><td>1.36875 V</td></tr>
<tr><td>V7</td><td>+150 mV</td><td>1.39375 V</td></tr>
<tr><td>V8</td><td>+175 mV</td><td>1.41875 V</td></tr>
<tr><td>V9</td><td>+200 mV</td><td>1.44375 V</td></tr>
</table>

<p><strong>Findings</strong></p>

<ul>
<li><strong>Each voltage step reached the hardware exactly as designed</strong>, even above the regulator’s stock maximum of 1.30 V.</li>
<li><strong>2.39 GHz needed +100 mV</strong> to be stable.</li>
<li><strong>The memory bus at 2093 MHz caused the green screen</strong> (confirmed again in Phase 9).</li>
</ul>

<a id="10-phase-7-turning-up-the-heat"></a>

## 10. Phase 7: Turning up the heat

<p><strong>Goal:</strong> make 2.39 GHz stable under heavy load, and keep it from being slowed down by heat.</p>

<blockquote>
<p><strong>Result: 348 single-core (+43% over stock) and 60.2 FPS peak in Minecraft.</strong></p>
</blockquote>

<p><strong>Steps</strong></p>

<ol>
<li>Geekbench froze at V5. Raised the voltage step by step to <strong>V7 (+150 mV)</strong>, and Geekbench completed.</li>
<li>The scores were higher, but fell off as the test went on. Live monitoring showed why: <strong>at about 91 °C, Samsung’s thermal limiter cut the big cores to 2288 MHz and the little cores from 1898 MHz down to 902–1144 MHz.</strong>
<table>
<tr><td align="center"><p align="center"><img src="images/paper/67-cpu-temperature-under-load-79-c.jpg" alt="CPU temperature under load: 79 °C" width="225"></p>
<p align="center"><strong>Figure 33. 79 °C</strong> CPU temperature under load</p></td><td align="center"><p align="center"><img src="images/paper/68-cpu-temperature-at-peak-95-c.jpg" alt="CPU temperature at peak: 95 °C" width="219"></p>
<p align="center"><strong>Figure 34. 95 °C</strong> CPU temperature at peak</p></td></tr>
</table>
<p align="center"><img src="images/paper/69-thermal-limiter-active-above-about-90.jpg" alt="Thermal limiter active above about 90 °C: big 2288 MHz, little cores cut to 902-1144 MHz" width="225"></p>
<p align="center"><strong>Figure 35. Thermal limiter active above about 90 °C:</strong> big 2288 MHz, little cores cut to 902-1144 MHz</p></li>
<li>Added the <strong>T</strong> setting to the kernel to raise the CPU thermal limit (to 100 °C, and tested from 90 to 105 °C).</li>
<li>Upgraded the cooling: <strong>water and ice</strong> under the heatsink, with a fan.
<p align="center"><img src="images/paper/70-water-and-ice-cooling-under-the-heatsi.jpg" alt="Water and ice cooling under the heatsink" width="336"></p>
<p align="center"><strong>Figure 36. Water and ice cooling</strong> under the heatsink</p></li>
<li>Geekbench then gave the expected results. The temperature stayed at <strong>90–97 °C</strong> and only rarely reached the limiter.</li>
<li>For the cleanest single-core run, all other processes were moved to the little cores, so the benchmark had the big cores to itself.</li>
<li><strong>Minecraft</strong> at high settings: tested FPS, CPU and GPU load, and temperatures.
<details>
<summary>Show picture: Minecraft loading</summary>
<p align="center"><img src="images/paper/71-minecraft-loading-on-the-modified-a20.jpg" alt="Minecraft loading on the modified A20" width="195"></p>
<p align="center">Minecraft loading on the modified A20</p>
</details></li>
<li>Settings scrolling test: <strong>0% janky (dropped) frames</strong>.
<p align="center"><img src="images/paper/72-settings-scrolling-test-0-janky-frames.jpg" alt="Settings scrolling test: 0% janky frames" width="480"></p>
<p align="center"><strong>Figure 37. 0% janky frames:</strong> Settings scrolling test</p></li>
</ol>

<p><strong>Results</strong></p>

<ul>
<li><strong>Geekbench 5 single-core: 340, then 348 at best</strong> (stock One UI: 244, <strong>+43%</strong>)
<table>
<tr><td align="center"><p align="center"><img src="images/paper/73-geekbench-5-at-2-39-ghz-340-single-cor.jpg" alt="Geekbench 5 at 2.39 GHz: 340 single-core" width="280"></p>
<p align="center"><strong>Figure 38. 340 single-core:</strong> Geekbench 5 at 2.39 GHz</p></td><td align="center"><p align="center"><img src="images/paper/74-best-clean-result-348-single-core.jpg" alt="Best clean result: 348 single-core" width="200"></p>
<p align="center"><strong>Figure 39. 348 single-core:</strong> the best clean result</p></td></tr>
</table></li>
<li><strong>Minecraft: 60.2 FPS peak, typically 45 to 60 FPS in play</strong> (the screen’s limit is 60; stock: about 45 FPS peak)
<p align="center"><img src="images/paper/75-minecraft-running-at-60-2-fps.jpg" alt="Minecraft running at 60.2 FPS" width="246"></p>
<p align="center"><strong>Figure 40. 60.2 FPS</strong> in Minecraft</p>
<p align="center"><img src="images/minecraft.webp" alt="Short silent Minecraft gameplay clip with the FPS counter showing 51 to 55 FPS" width="600"></p>
<p align="center"><strong>Figure 41. Live gameplay:</strong> short clip, 51 to 55 FPS on the counter while moving</p></li>
<li><strong>Minecraft temperatures:</strong> average 75–80 °C, peak <strong>97 °C</strong>; GPU 76–98% busy
<p align="center"><img src="images/paper/77-live-log-during-minecraft-gpu-76-98-bu.jpg" alt="Live log during Minecraft: GPU 76-98% busy, CPU 91-97 °C" width="600"></p>
<p align="center"><strong>Figure 42. GPU 76-98% busy, CPU 91-97 °C:</strong> live log during Minecraft</p></li>
</ul>

<p><strong>Findings</strong></p>

<ul>
<li><strong>Heat, not clock speed, became the main limit</strong> once the chip ran above about 90 °C.</li>
<li><strong>A higher thermal limit does not always mean more performance.</strong> At 105 °C, multi-core runs crashed even with +200 mV, while 90 °C was stable at +150 mV. A hotter chip needs more voltage to stay stable.
<p align="center"><img src="images/paper/78-geekbench-5-frozen-at-90-at-2-39-ghz-w.jpg" alt="Geekbench 5 frozen at 90% at 2.39 GHz with +200 mV and the 105 °C limit" width="205"></p>
<p align="center"><strong>Figure 43. Geekbench 5 frozen at 90%:</strong> 2.39 GHz, +200 mV, 105 °C limit</p></li>
<li><strong>Passing a benchmark is not the same as being stable in real use.</strong> Locking every core at maximum speed in Minecraft caused a crash (memory error, SIGSEGV) and graphics corruption. Letting the cores change speed normally was stable.
<p align="center"><img src="images/paper/79-graphics-corruption-in-minecraft-when.jpg" alt="Graphics corruption in Minecraft when every core was locked at maximum" width="336"></p>
<p align="center"><strong>Figure 44. Graphics corruption in Minecraft</strong> with every core locked at maximum</p></li>
</ul>

<a id="11-phase-8-the-25-ghz-attempt"></a>

## 11. Phase 8: The 2.5 GHz attempt

<p><strong>Goal:</strong> use the highest step in Samsung’s ECT table: 2.496 GHz on the big cores.</p>

<blockquote>
<p><strong>Result: 2.496 GHz reached, loop 7.29 s, the fastest of the project.</strong> Heavy load still froze it, even at +250 mV.</p>
</blockquote>

<p><strong>Steps</strong></p>

<ol>
<li><strong>F5 (big 2.496 GHz, little 2.002 GHz):</strong> the phone booted at the safe start-up clock (1560 / 1352 MHz), then <strong>froze within seconds of reaching full speed</strong>. Raising the voltage step by step up to V10 (and V11) did not help.
<details>
<summary>Show pictures: F5 selected, then stuck at start-up clocks</summary>
<p align="center"><img src="images/paper/80-profile-f5-2-50-2-00-ghz-selected-with.jpg" alt="Profile F5 (2.50 / 2.00 GHz) selected with V5" width="166"></p>
<p align="center">Profile F5 (2.50 / 2.00 GHz) selected with V5</p>
<p align="center"><img src="images/paper/81-f5-stuck-at-boot-clocks-1560-1352-mhz.jpg" alt="F5 stuck at boot clocks (1560 / 1352 MHz) before freezing" width="600"></p>
<p align="center">F5 stuck at boot clocks (1560 / 1352 MHz) before freezing</p>
</details></li>
<li>Since more voltage changed nothing, the problem was likely not the big cores. Built a split profile, <strong>F6: big cores 2.496 GHz, little cores kept at 1.898 GHz.</strong>
<p align="center"><img src="images/paper/82-f6-v5-2-50-ghz-reached-at-1-34375-v-54.jpg" alt="F6 V5: 2.50 GHz reached at 1.34375 V, 54 °C" width="620"></p>
<p align="center"><strong>Figure 45. 2.50 GHz reached:</strong> F6 V5 at 1.34375 V, 54 °C</p>
<p align="center"><img src="images/paper/83-f6-v7-1-39375-v-57-c.jpg" alt="F6 V7: 1.39375 V, 57 °C" width="620"></p>
<p align="center"><strong>Figure 46. F6 V7:</strong> 1.39375 V, 57 °C</p>
<details>
<summary>Show picture: F6 in the installer</summary>
<p align="center"><img src="images/paper/84-split-profile-f6-2-50-ghz-big-cores-1.jpg" alt="Split profile F6: 2.50 GHz big cores, 1.90 GHz little cores" width="170"></p>
<p align="center">Split profile F6: 2.50 GHz big cores, 1.90 GHz little cores</p>
</details></li>
<li>F6 with V8 booted, but froze when apps were opened. <strong>This showed that 2.5 GHz could work, but needed more voltage.</strong> The little cores at 2.0 GHz had been the real cause of the F5 freezes.</li>
<li><strong>F6 with V9 (+200 mV)</strong> booted, opened apps and stayed up, idling at about 65 °C. <strong>CPU-Z: big cores at 2496 MHz.</strong> Measured big-core voltage: 1.44375 V.
<p align="center"><img src="images/paper/85-cpu-z-big-cores-at-2496-mhz.jpg" alt="CPU-Z: big cores at 2496 MHz" width="225"></p>
<p align="center"><strong>Figure 47. Big cores at 2496 MHz</strong> in CPU-Z</p>
<p align="center"><img src="images/paper/86-f6-v9-1-44375-v-77-c.jpg" alt="F6 V9: 1.44375 V, 77 °C" width="620"></p>
<p align="center"><strong>Figure 48. F6 V9:</strong> 1.44375 V, 77 °C</p></li>
<li>Personal tests at 2.50 GHz: single-core loop <strong>7.29 s</strong>, the fastest result of the project.
<p align="center"><img src="images/paper/87-personal-tests-at-2-50-ghz-loop-7-29-s.jpg" alt="Personal tests at 2.50 GHz: loop 7.29 s" width="620"></p>
<p align="center"><strong>Figure 49. Loop 7.29 s, the fastest:</strong> personal tests at 2.50 GHz</p></li>
<li>Geekbench 5 at V9: <strong>froze at 27%</strong>.</li>
<li>V10 (+225 mV): progressed further, then <strong>froze at 41%</strong>.</li>
<li>V11 (+250 mV), the last step. The voltage increase was verified on the regulators first. Geekbench still <strong>froze at 41%</strong>, in the same floating-point test (Structure from Motion).
<details>
<summary>Show picture: F6 with V11 in the installer</summary>
<p align="center"><img src="images/paper/88-f6-with-v11-250-mv-the-highest-voltage.jpg" alt="F6 with V11 (+250 mV), the highest voltage step" width="151"></p>
<p align="center">F6 with V11 (+250 mV), the highest voltage step</p>
</details></li>
<li>The temperature was hitting the thermal limiter constantly at these voltages, so Minecraft was not attempted at 2.5 GHz.</li>
</ol>

<p><strong>Findings</strong></p>

<ul>
<li><strong>2.5 GHz is reachable, but not stable under heavy floating-point work.</strong></li>
<li><strong>Voltage helped only up to a point:</strong> from V10 to V11 the failure point did not move. The chip’s circuits cannot finish their heaviest calculations in time at this clock. This is a <strong>silicon limit</strong>, not a power-delivery limit.</li>
<li><strong>The little cores cannot run at 2.0 GHz</strong> at any tested voltage.</li>
</ul>

<a id="12-phase-9-the-memory-wall"></a>

## 12. Phase 9: The memory wall

<p><strong>Goal:</strong> raise the memory bus speed. Geekbench single-core depends heavily on memory, and the bus was still at its stock 1794 MHz.</p>

<blockquote>
<p><strong>Result: 1794 MHz is the ceiling.</strong> Every faster memory speed gave a green screen.</p>
</blockquote>

<p><strong>Steps</strong></p>

<ol>
<li>Added the <strong>M</strong> menu to the kernel, so the memory speed could be tested on its own.</li>
<li><strong>M2 (2002 MHz)</strong>, a speed Samsung itself uses on related Exynos 7885 phones: <strong>green screen</strong>.
<details>
<summary>Show picture: M2 in the installer</summary>
<p align="center"><img src="images/paper/89-memory-bus-m2-2002-mhz-selected.jpg" alt="Memory bus M2 (2002 MHz) selected" width="180"></p>
<p align="center">Memory bus M2 (2002 MHz) selected</p>
</details></li>
<li><strong>M3 (2093 MHz):</strong> <strong>green screen</strong>.
<p align="center"><img src="images/paper/90-green-screen-with-the-memory-bus-at-m3.jpg" alt="Green screen with the memory bus at M3 (2093 MHz)" width="132"></p>
<p align="center"><strong>Figure 50. Green screen again:</strong> memory bus at M3 (2093 MHz)</p></li>
<li>Stopped here.</li>
</ol>

<p><strong>Findings</strong></p>

<ul>
<li><strong>The A20’s memory chips already run at their real limit at stock speed.</strong> No kernel setting can change this.</li>
<li>This also confirmed the cause of the green screen in build 1: <strong>the memory bus, not the clock or voltage settings.</strong></li>
</ul>

<a id="13-results"></a>

## 13. Results

<p>The fully modified A20 is faster than stock in single-core speed, memory speed and app launches. <strong>Two things did not improve:</strong> Geekbench multi-core fell from 921 to 759, because LineageOS lacks Samsung’s scheduler tuning, and storage speed barely changed.</p>

<p align="center"><img src="images/paper/91-stock-vs-fully-modified-a20-relative-t.png" alt="Stock vs fully modified A20, relative to stock" width="640"></p>

<p align="center"><img src="images/paper/92-geekbench-5-single-core-score-at-each.png" alt="Geekbench 5 single-core score at each stage" width="640"></p>

<p align="center"><img src="images/paper/93-single-core-loop-time-at-each-clock-sp.png" alt="Single-core loop time at each clock speed" width="640"></p>

<p align="center"><img src="images/paper/94-app-launch-time-one-ui-vs-lineageos-wi.png" alt="App launch time, One UI vs LineageOS with the custom kernel" width="640"></p>

<p><strong>Geekbench 5 scores at each stage</strong></p>

<table>
<tr><th>Stage</th><th>Single-core</th><th>Multi-core</th></tr>
<tr><td>One UI (stock)</td><td>244</td><td>921</td></tr>
<tr><td>One UI, rooted and debloated</td><td>244</td><td>922</td></tr>
<tr><td>LineageOS, stock kernel</td><td>230</td><td>780</td></tr>
<tr><td>Eureka, 2.29 GHz</td><td>313</td><td>698</td></tr>
<tr><td>Custom kernel, 2.39 GHz</td><td>340</td><td>548</td></tr>
<tr><td>Custom kernel, 2.39 GHz, tuned</td><td>348</td><td>759</td></tr>
</table>

<p><strong>Personal tests across all stages</strong></p>

<table>
<tr><th>Configuration</th><th>Multi-core</th><th>Memory</th><th>Storage write</th></tr>
<tr><td>Stock clocks, 1.56 / 1.35 GHz</td><td>0.86 s</td><td>4.3 GB/s</td><td>95 MB/s</td></tr>
<tr><td>Eureka, 2.29 / 1.79 GHz</td><td>0.78 s</td><td>5.5 GB/s</td><td>99 MB/s</td></tr>
<tr><td>Eureka + scheduler tuning</td><td>0.50 s</td><td>7.7 GB/s</td><td>105 MB/s</td></tr>
<tr><td>Custom kernel, 2.39 / 1.90 GHz</td><td>0.38 s</td><td>7.9 GB/s</td><td>99 MB/s</td></tr>
<tr><td>Custom kernel, 2.50 / 1.90 GHz</td><td>0.50 s</td><td>6.4 GB/s</td><td>96 MB/s</td></tr>
</table>

<ul>
<li><strong>Storage write barely changed (95–105 MB/s):</strong> it depends on the eMMC storage chip, not the processor.</li>
</ul>

<a id="14-the-true-hardware-limits"></a>

## 14. The true hardware limits

<table>
<tr><th>Limit</th><th>Where it stopped</th><th>Evidence</th></tr>
<tr><td><strong>Silicon (big cores)</strong></td><td>2.39 GHz fully stable; 2.50 GHz fails under heavy load</td><td>Geekbench froze at the same test from +225 mV to +250 mV</td></tr>
<tr><td><strong>Silicon (little cores)</strong></td><td>1.90 GHz; 2.00 GHz never stable</td><td>Froze within seconds at every voltage</td></tr>
<tr><td><strong>ECT table</strong></td><td>2.496 GHz is the highest step that exists</td><td>The kernel can only select steps from Samsung’s table</td></tr>
<tr><td><strong>Memory bus</strong></td><td>Stock 1794 MHz</td><td>Green screen at 2002 and 2093 MHz</td></tr>
<tr><td><strong>Heat</strong></td><td>Limiter at about 91 °C cuts the little cores to ~1.1 GHz</td><td>Live clock and temperature logs</td></tr>
<tr><td><strong>Temperature vs stability</strong></td><td>90 °C limit stable; 105 °C crashed</td><td>Multi-core crashed at 105 °C even at +200 mV</td></tr>
<tr><td><strong>Storage</strong></td><td>95–105 MB/s at every stage</td><td>Personal storage test</td></tr>
<tr><td><strong>RAM</strong></td><td>3 GB</td><td>Geekbench 7 closed for low memory</td></tr>
<tr><td><strong>Multi-core software</strong></td><td>Below One UI</td><td>GSI lacks Samsung’s scheduler tuning for this chip</td></tr>
</table>

<a id="15-conclusion"></a>

## 15. Conclusion

<p>Software pushed the 2019 Galaxy A20 much further than its stock limits: <strong>+43% single-core performance, a 2.39 GHz stable overclock (2.50 GHz reached), and app launches about 1.6× faster</strong>, without changing a single hardware part. Multi-core is the exception: it stayed below stock (759 against 921).</p>

<p>The largest gains did not come from clock speed alone:</p>

<ul>
<li><strong>Fixing the scheduler</strong> made the same work run almost 3× faster.</li>
<li><strong>Removing a crashing service</strong> freed a whole core.</li>
<li><strong>Controlling voltage and temperature</strong> made the higher clocks usable.</li>
</ul>

<p>Every path eventually ended at a physical limit: the silicon’s timing at 2.5 GHz, the memory chips at 1794 MHz, heat above 90 °C, and the storage chip. <strong>Today’s software can push yesterday’s hardware a long way, but the hardware decides where it stops.</strong></p>

<p>For daily use, the phone now runs at Eureka’s maximum clocks (2.29 / 1.79 GHz) with the stock voltage and a 90 °C thermal limit: a stable balance of speed, heat and lifespan.</p>

<p>This project began with a simple observation: old phones are rarely broken, they are replaced because they feel slow. Part of that slowness really is software, and software can win it back. But even with every modification in this paper, the A20 still struggles to keep up with today’s technology. <strong>For daily use, it is enough. For demanding games and modern heavy apps, it is not.</strong></p>

<blockquote>
<p><strong>Old phones do not die because they break. They die because the world moves on. Software can buy them time, but it can never buy them a new chip.</strong></p>
</blockquote>

<a id="credits-and-references"></a>

## Credits and references

<ul>
<li><strong>Eureka Kernel</strong> by the Eureka Team (Chatur27, Gabriel260BR, roynatech), the base of the custom kernel: <a href="https://t.me/eureka_kernel">official Eureka Kernel channel</a></li>
<li><strong>TWRP</strong> (Team Win Recovery Project): <a href="https://twrp.me">twrp.me</a></li>
<li><strong>LineageOS</strong>: <a href="https://lineageos.org">lineageos.org</a></li>
<li><strong>Magisk</strong> by topjohnwu: <a href="https://topjohnwu.github.io/Magisk/">Magisk documentation</a></li>
<li><strong>Multidisabler</strong> by ianmacd: <a href="https://forum.xda-developers.com/t/pie-10-11-system-as-root-multidisabler-disables-encryption-vaultkeeper-auto-flash-of-stock-recovery-proca-wsm-cass-etc.3919714/">XDA thread</a></li>
<li><strong>AnyKernel3</strong> by osm0sis, used for the kernel installer: <a href="https://forum.xda-developers.com/t/dev-template-anykernel3-easily-mod-rom-ramdisk-pack-image-gz-flashable-zip.2670512/">XDA thread</a></li>
<li><strong>Geekbench</strong> by Primate Labs: <a href="https://www.geekbench.com">geekbench.com</a></li>
</ul>
