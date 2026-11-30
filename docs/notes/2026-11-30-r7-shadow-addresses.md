# R-7: read dynamic shadow view addresses from the stride table

On Windows with an RTX 5060 Ti 8 GB and Ryzen 5 9600X, I ran a fresh
`translate --list --validate --pipelines` census against the local build. The
archive contained 26,084 unique shader programs and 712 refusals:

| Stage | Reason | Count |
| --- | --- | ---: |
| Host pipeline | Invalid parameter | 391 |
| Resource tracking | Address in an SGPR outside root parameters | 195 |
| DXIL validation | Vertex plus primitive output exceeds 32,768 | 71 |
| DXIL validation | TEXCOORD interpolation mismatch | 28 |
| DXIL validation | SV_IsFrontFace interpolation mismatch | 11 |
| DXIL validation | COLOR interpolation mismatch | 6 |
| Emitter | Descriptor read only as data | 5 |
| DXIL validation | Out-of-bounds coordinate must be undef | 3 |
| DXIL validation | Thread-group shared memory exceeds 32 KiB by 4 bytes | 2 |

The previous 40-program terrain-control-flow refusal family was absent in this
census. No water or visibility program refused because a lane mask was read as
data. The 195 SGPR cases are geometry-stage ring-buffer addresses outside root
parameters; geometry programs are not translated by this path, so I left that
family unsupported rather than broadening raw-memory access to another stage.

The five shadow-ray compute programs read a descriptor at a runtime-selected
resource-heap index. The opt-in `LEONIDA_VIEW_ADDRS=1` path stores each view's
title address in two dwords after its stride in the existing heap table and
loads those dwords using the computed slot. The address extension adds 16 MiB
per resource heap and is allocated only when the switch is enabled; the switch
is off by default. Acceleration-structure descriptors have no resource range,
so their console `Location` is converted from 256-byte units with `Location >>
8` for both heap-slot and descriptor-table reads.

With the switch enabled, focused validation of the five programs emitted and
validated four; three created host pipelines. One of the four emitted shaders
was validated but the host rejected its pipeline parameter. The fifth still
refuses at a lane-mask read in divergent control flow. The separate mask-copy
regression test passes, but that pattern does not cover this remaining case.

I then ran the same unattended opening with `-SkipScenes -Seconds 330 -From
170` on the `nvidia-8gb` profile, twice with the switch off and twice on. The
switch changes no F1 profile settings. Driver 621.40 was active.

| Address switch | Median FPS | Median frame time | Peak dedicated VRAM |
| --- | ---: | ---: | ---: |
| Off | 3.55 | 280.75 ms | 7,851.5 MiB |
| On | 3.60 | 280.05 ms | 7,852.5 MiB |

The difference is within run variation, so this is not an FPS improvement.
All four runs ended at the planned timeout, reached the world in 58–67 seconds,
and showed no device-loss marker or crash-log growth. A separate one-run test
with the texture stage reduced from 512 MiB to 256 MiB measured 3.5 FPS,
285 ms/frame and a 7,862 MiB VRAM peak; it did not reduce VRAM or improve frame
time, so the `nvidia-8gb` 512 MiB setting remains the better-supported choice.

VRAM stayed near 7.85 GiB of the card's 8,151 MiB dedicated memory. This is
high usage, but neither the address switch nor the smaller texture stage
changed that peak. A separate Series S run reached the world in 53 seconds and
measured 8.5 FPS (118 ms/frame), with 3,483 median draws and no device loss;
the earlier black-screen stall did not reproduce.

Across the four 330-second address-switch runs and the 256 MiB stage run, the
texture-change warning appeared 9–20 times per run. The existing aggregate
upload counter reported about 38–40 MB per run. That does not substantiate the
older report of 200-plus warnings in a run, and the aggregate includes uploads
that are not re-uploads. I did not add a dedicated re-upload-byte counter, so
these samples cannot quantify repeat-upload bytes or establish a tracking-gap
fix. No separate F1-switch or 15-minute stability comparison was run.

An archive-wide translation census recorded 25,689 emitted modules. The ten
largest by static host instruction count were all compute programs, with
counts of 126,336, 122,875, 120,320, 80,098, 70,082, 59,371, 56,482, 55,005,
54,218, and 50,631. These are translation counts, not a warmed gameplay
frequency profile; I did not make an emitter optimization without a verified
redundant operation that could be removed safely.
