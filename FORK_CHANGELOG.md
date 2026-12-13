# Fork Change Log

Changes made in this fork (github.com/srsanford/sdrtrunk) on top of upstream DSheirer/sdrtrunk.
Upstream's own history is in `CHANGELOG` and the upstream git log. Newest entries first.

## 2026-12-13 — HydraSDR: sample packing option

Adds a **Packing** checkbox to the HydraSDR tuner editor (Options section, next to Bias-T). When enabled, the
device packs its 12-bit samples for USB transfer, using about 1/4 less USB bandwidth. Default: off.

**Files**
- `src/main/java/io/github/dsheirer/source/tuner/hydrasdr/HydraSdrTunerConfiguration.java`
  - New `packing` setting (`isPacking()` / `setPacking()`), saved as the `packing` XML attribute, default `false`.
    Existing configs without the attribute load as `false`.
- `src/main/java/io/github/dsheirer/source/tuner/hydrasdr/HydraSdrTunerController.java`
  - New `setPacking(boolean)` / `isPacking()`. Calls jHydraSDR `HydraSdrDevice.setPacking()`. Stops the sample
    stream for the change and restarts it, because libhydrasdr can't change packing while streaming. Does nothing
    when the value is unchanged.
  - `apply()` calls `setPacking(config.isPacking())` before setting the sample rate.
  - `start()` resets the packing state to off when the device opens.
- `src/main/java/io/github/dsheirer/source/tuner/hydrasdr/HydraSdrTunerEditor.java`
  - New "Packing" checkbox, wired like Bias-T: loaded from config, applied live to the tuner, saved to config.

**Notes**
- Changing Packing while channels are decoding briefly interrupts the sample stream.
- With packing, USB buffers carry fewer samples per transfer. The controller updates its buffer sample count from
  the first received buffer, so only the starting estimate is briefly off.
- Needs a hardware test: streaming with packing on at each sample rate, and the drop in USB bandwidth.
