# Patch index

Apply in numerical order against Linux 7.4. See the [build instructions](../README.md#apply).

| Patch | Area | Change |
| --- | --- | --- |
| [0001](0001-mmcc-byte-dividers.patch) | Display clocks | Register the DSI interface dividers as internal clocks so the link rate stays independent. |
| [0002](0002-gpucc-supply-binding.patch) | GPU power binding | Describe the optional supply for the GX power domain. |
| [0003](0003-gpu-smmu-binding.patch) | GPU SMMU binding | Describe the four clocks needed by the graphics SMMU. |
| [0004](0004-gpucc-droop-control.patch) | GPU clocks | Write the droop detector control register instead of the GFX3D clock gate. |
| [0005](0005-gpucc-gx-supply.patch) | GPU power | Sequence the external graphics supply with the GX domain. |
| [0006](0006-rmi4-reset.patch) | Touch reset | Hold reset through power-up and release it before RMI4 discovery. |
| [0007](0007-rmi4-f12-reads.patch) | Touch reports | Stop F12 reads after the contact data and bound decoding to the received bytes. |
| [0008](0008-s6e3fa5-binding.patch) | Panel binding | Describe the Samsung S6E3FA5 supplies, reset line and DSI endpoint. |
| [0009](0009-s6e3fa5-panel.patch) | Panel driver | Drive the 1080 × 1920 command-mode AMOLED panel and control brightness. |
| [0010](0010-walleye-sound-binding.patch) | Sound binding | Register the Walleye sound card compatible string. |
| [0011](0011-walleye-capture.patch) | Audio capture | Configure mono capture and the WCD934x receive map on Walleye. |
| [0012](0012-walleye-board-binding.patch) | Board binding | Identify the Google Pixel 2 as an MSM8998 board. |
| [0013](0013-walleye-dts.patch) | Board device tree | Describe the MP1 memory layout and peripherals, wire the MDSS reset and register the DTB target. |
| [0014](0014-msm8998-slimbus.patch) | SLIMbus | Describe the MSM8998 NGD controller and its BAM engine, disabled by default. |
| [0015](0015-walleye-audio.patch) | Audio device tree | Enable SLIMbus and connect the audio DSP, codec and handset microphones. |
| [0016](0016-arm-smmu-firmware-handoff.patch) | Arm SMMU | Prepare page tables for firmware reservations before switching live streams. |
| [0017](0017-ath10k-board-frequency-limits.patch) | ath10k | Restore board frequency limits after regulatory changes and before updating the firmware channel list. |
| [0018](0018-walleye-wlan-bands.patch) | WLAN device tree | Describe the Pixel 2 radio bands so a full passive scan stays within the board limits. |
| [0019](0019-scm-adreno-smmu.patch) | Secure memory assignment | Resume the MSM8998 Adreno SMMU while firmware transfers memory ownership, then allow autosuspend. |
| [0020](0020-ath10k-split-amsdu.patch) | ath10k | Reassemble WCN3990 receive aggregates split across firmware messages. [Upstream submission v4](https://lore.kernel.org/linux-wireless/20261020-ath10k-a-msdu-v4-1-670b69d39059@ixit.cz/) by David Heidelberg, based on work by Richard Acayan. |
