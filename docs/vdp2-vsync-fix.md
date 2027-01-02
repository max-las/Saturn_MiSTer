# VDP2 VSYNC fix: what it changes and whether it helps

This describes the `vdp2-vsync-fix` branch: one commit, which only touches `rtl/Saturn/VDP2/VDP2.sv`.

## Verdict

**Yes, it is an improvement, but a small one for NTSC, and no visible benefit has been proven yet.**

- **PAL 320/640 interlaced: a clear fix.** Fields were unevenly spaced (311.5 / 313.5 lines). They are now 312.5 lines apart.
- **Other interlaced modes, NTSC included: a modest fix.** VSYNC alternated between 2.5 and 3.5 lines. It is now always 3. Field spacing was already correct.
- **PAL 320/640 progressive: probably a small step back.** VSYNC now starts one line earlier, like in the other modes, but the old position matched the best reference available. See [Vertical position](#vertical-position).
- **Other progressive modes: almost no change.**
- **It does not cover every interlace fault.** The half-line counter bug is separate and needs `vdp2-half-line-fix`. The two branches are best used together.

## What the branch changes

| Mode (15 kHz) | | Before | After |
|---|---|---|---|
| NTSC interlaced, all widths | VSYNC length | 2.5 / 3.5 lines | 3 / 3 |
| | Spacing between VSYNCs | 262.5 / 262.5 lines | unchanged |
| PAL interlaced, 352/704 wide | VSYNC length | 2.5 / 3.5 lines | 3 / 3 |
| | Spacing between VSYNCs | 312.5 / 312.5 lines | unchanged |
| PAL interlaced, 320/640 wide | VSYNC length | **1.5 / 4.5 lines** | 3 / 3 |
| | Spacing between VSYNCs | **311.5 / 313.5 lines** | 312.5 / 312.5 |
| Progressive, all | VSYNC length | 3 lines | unchanged |
| | VSYNC start | half a dot before HSYNC | aligned with HSYNC |
| PAL progressive, 320/640 wide | VSYNC start | one line later than in 352/704 | same line as in 352/704 |

The last row can move the picture by one line on an analog display.

Game-visible timing is unaffected: the line counter, `ODD`, VBLANK, the interrupts and HSYNC do not depend on VSYNC. The 31 kHz modes were not examined.

## What was wrong

**1. The start and end of VSYNC used different values of `ODD`.** `ODD` selects where VSYNC is placed in the line: at HSYNC for one field, mid-line for the other. But `ODD` toggles when the line counter jumps, which happens one line into VSYNC. A pulse that started mid-line therefore ended at HSYNC, and the reverse. That adds or removes half a line.

**2. In PAL 320/640, the line comparison was one line late compared with the other modes.** HSYNC starts just before the line counter is incremented, so the comparison still saw the previous line. Only VSYNCs aligned with HSYNC were affected, so in interlace one field out of two was shifted.

## How it is fixed

- `VSYNC_HALF` stores the position chosen at the start, so the end uses the same one.
- `VSYNC_CNT` counts 3 lines from the start. The end no longer depends on the mode, the counter jump or `ODD`. This is why all the `VS_END` parameters were removed: nothing uses them any more.
- `VS_LINE` corrects the one-line offset in PAL 320/640.

## Why it was made

It was made to solve a problem, not to comply with the broadcast standard. A RetroTINK 4K had trouble with the core's 480i output over analog composite sync, while it accepted the PSX core's. The uneven VSYNC length was the one steady NTSC difference found between the two cores, so the target became a regular 3 lines.

**The link with that problem is unproven:**

- `Saturn_20261108`, which does not have this fix, later worked on the same setup.
- A sync problem was then seen again with the stable release `Saturn_20261223`. Its VDP2 code should be the same as in `Saturn_20261108`: it is a renamed 4 November build, and git shows no VDP2 change after 31 October.
- That problem seems to go away with this branch **and** `vdp2-half-line-fix` applied. They have not been tested separately against it.

An intermittent problem fits the half-line counter bug better, because that bug depends on when a game changes the horizontal resolution. This is a hypothesis.

[Issue #528](https://github.com/MiSTer-devel/Saturn_MiSTer/issues/528) (sync loss over component) may be related. Test builds were posted there, with no result as of 2 January 2027.

## Compared with a real Saturn and the standard

| | Real hardware | Broadcast standard | This branch |
|---|---|---|---|
| NTSC progressive, VSYNC length | 3 lines [1] | – | 3 |
| NTSC interlaced, VSYNC length | 3 lines [2] | 3 | 3 |
| PAL, VSYNC length | **not known** | 2.5 | 3 |
| Interlaced field spacing | no measurement found | 262.5 / 312.5 | 262.5 / 312.5 |
| Equalizing pulses in 480i | present [2] | present | absent |

1. [Charles MacDonald's Saturn hardware notes](https://www.neperos.com/article/q3n26x86189b14c2), from visual inspection on real consoles.
2. His [ST-V wiki](https://github-wiki-see.page/m/charlesmacd/Sega-ST-V-Tech-Wiki/wiki/Composite-sync-output) (arcade board based on the Saturn). The page could not be opened, so this comes from search engine summaries only.

**PAL stays at 3 lines by choice.** The previous code aimed for 3, and [Mednafen](https://raw.githubusercontent.com/libretro-mirrors/mednafen-git/master/src/ss/vdp2.cpp) uses 3 as well, although it marks the value as uncertain (`+ 3/*?*/`). Only a capture from a PAL console would settle it.

Equalizing pulses are outside this branch. MiSTer builds composite sync in `sys/sys_top.v`, which does not generate them.

### Vertical position

Full lines between the end of the picture and the start of VSYNC, in 224-line progressive modes:

| Mode | Reference | `main` | This branch |
|---|---|---|---|
| NTSC, all widths | 13 (real console [1], Mednafen) | 12 | 12 |
| PAL, 352/704 wide | 35 (Mednafen) | 34 | 34 |
| PAL, 320/640 wide | 35 (Mednafen) | **35** | **34** |

The core starts VSYNC one line early in every mode except PAL 320/640, where the late comparison happened to compensate for it. This branch makes all modes consistent, but by aligning PAL 320/640 with the early position. For PAL, the reference is only an emulator: no measurement on a console was found.

The early start seems to date from commit `ff9bf03` (August 2025), which compares VSYNC with `VCT` instead of `V_CNT`. `VCT` is incremented before HSYNC in most modes, and `V_CNT` after it. Starting VSYNC one line later in all modes would match the reference and keep the even spacing. It would also move the picture by one line in the other modes.

**This is left as is for now, by choice.** The one-line offset already exists in all the other modes, so this branch accepts it in PAL 320/640 too. Correcting it everywhere would be a separate change.

## Relation with `vdp2-half-line-fix`

The branches do not depend on each other and merge cleanly, but they fix different faults. If a game changes the horizontal resolution at the wrong dot, the line counter slips by half a line and stays that way. Results in 320-wide interlaced modes:

| After such a slip | Spacing between VSYNCs | VSYNC length | Later switch to interlace works |
|---|---|---|---|
| NTSC, neither fix | 261.5 / 263.5 | 1.5 / 4.5 | no |
| NTSC, this branch only | 261.5 / 263.5 | 3 / 3 | no |
| NTSC, `vdp2-half-line-fix` only | 262.5 / 262.5 | 2.5 / 3.5 | yes |
| NTSC, both | 262.5 / 262.5 | 3 / 3 | yes |
| PAL, neither fix | 312.5 / 312.5 | 2.5 / 3.5 | no |
| PAL, this branch only | **311.5 / 313.5** | 3 / 3 | no |
| PAL, `vdp2-half-line-fix` only | 311.5 / 313.5 | 1.5 / 4.5 | yes |
| PAL, both | 312.5 / 312.5 | 3 / 3 | yes |

**One case gets worse with this branch alone:** PAL 320 after a slip. Without either fix, the two faults happen to cancel out in the field spacing. With both fixes, the spacing is always right.

## How far this has been checked

- **Simulation:** the same logic, in an earlier version of the code, was compared with the original RTL over 164 million clock cycles. VSYNC lasted 3 lines in every 15 kHz mode tested, and the line counter, field flag, VBLANK and HSYNC were identical. With mode changes at random moments in PAL, the old code could leave VSYNC active for 289 lines; the new code never exceeded 3.
- **Model:** the slip and vertical position results come from a simplified script that reproduces the counters, not from the RTL.
- **Hardware:** a build with the fix displayed 480i correctly on a RetroTINK 4K. As an official build without it did too, this only shows that nothing broke.
- **Quartus:** `main` already fails timing. In one build of each, hold failures went from 1 path (-0.425 ns) to 9 (-0.470 ns), all on VDP2 VRAM addresses that this branch does not edit. This may be placement noise, but that is not proven.

## What is left to do

1. Find a way to reproduce the sync problem reliably on `main`.
2. Repeat it with each fix alone, to learn which one solves it.
3. Possibly, in a separate change, start VSYNC one line later in all modes (see [Vertical position](#vertical-position)).
4. Ideally, capture the sync output of a real PAL Saturn, in progressive and interlaced modes.
