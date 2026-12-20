<p align="center">
  <img src="assets/tiramisu.svg" width="320" alt="tiramisu">
</p>
<p align="center">
  <a href="https://discord.gg/xcQgEFqmp5">Join Our Discord</a>
</p>


# Tiramisu

**Standalone kernel root for Meta Quest 3 (eureka) , Quest 3S (panther) , Quest 2 (hollywood) and Quest Pro (seacliff).**

Doesnt unlock your bootloader. No Magisk. No soft reboot.

Run it directly on the headset and the process is `uid=0` in the
**running** kernel within seconds (estimate of 2s) nothing is written to `boot.img`,
`vbmeta` or any locked bootloader partition. From it intsalls a SukiSU Nova LKM (KernelSU
fork) late loaded into the running kernel with `ksud` which installs
usual `/system/bin/su` without touching the read only system
image.

The backend is 100% C. No Python anywhere.

## Target

| | Quest 3S | Quest 3 | Quest 2 | Quest Pro |
|---|---|---|---|---|
| Codename | `panther` | `eureka` | `hollywood` | `seacliff` |
| SoC | Snapdragon XR2 Gen 2 | Snapdragon XR2 Gen 2 | Snapdragon XR2 | Snapdragon XR2+ |
| Kernel | `5.10.252-g3da587732ff5` | `5.10.252` | `4.19.325-cip132` | `4.19.325-cip132` |
| OS | Android 14 | Android 14 | Android 10 | Android 11 |


Per OTA offset profiles are built in. unknown builds are refused rather
than guessed.

# Developers 

| |Byte | Axiom |
|---|---|---|


The developers of tiramisu made nearly everything. The ui was slightly improved using ai. We still worked on the ais improvement which left no traces of it.

i see YOU.
