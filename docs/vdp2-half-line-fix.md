# VDP2 half-line counter fix: what it changes and whether it helps

This describes the `vdp2-half-line-fix` branch: one commit, which only touches `rtl/Saturn/VDP2/VDP2.sv`.

## Verdict

**Yes, it is an improvement: it removes a lasting error and changes nothing the rest of the time.**

- **What it fixes:** if a game changes the horizontal resolution at the wrong moment, the line counter can end up half a line off and stay that way. Interlaced video is then wrong, or cannot be turned on at all.
- **When nothing goes wrong, it has no effect.** Simulated timing is identical to the original.
- **Not proven:** that this bug causes the sync problems seen on real displays, or that a real Saturn recovers in the same way.
- **It does not fix the length or position of VSYNC.** That is `vdp2-vsync-fix`. The two branches are best used together.

## The problem

The VDP2 counts lines in `{VCT,VCT0}`. `VCT` is the line and `VCT0` the half of the line. The count goes up by one at two dots of each line, and those dots depend on the horizontal resolution (`HRES`):

| Width | `VINC_DOT0` (mid-line) | `VINC_DOT1` (end of line) |
|---|---|---|
| 320/640 | 132 | 346 |
| 352/704 | 146 | 374 |

The core applies a new `HRES` almost immediately, even in the middle of a line. So a switch can make the counter pass two mid-line dots, or miss one:

- **320 to 352 at dot 140:** dot 132 has already been counted, then dot 146 is counted too. That line gets three half lines.
- **352 to 320 at dot 140:** dot 146 is not reached yet, and dot 132 is already past. That line gets one half line.

From then on, `VCT0` is 0 where it should be 1, and the reverse. Nothing corrected it until a console reset or another badly timed switch.

### How often

Share of the dot positions in a line where a switch causes the error:

| Switch | Before | After |
|---|---|---|
| 320 to 352 | 3.3% (dots 133-146) | 0 |
| 352 to 320 | 9.2% (dots 133-146 and 347-374) | 0 |
| 31 kHz mode to 320 | 50% | 0 |

This is not the chance of seeing the bug in a game, because games do not switch at random positions. A given game may hit it every time or never.

### Consequences

- **Interlace changes are ignored.** The interlace setting is only read at `VINC_DOT1` when the counter has an odd value (`NEXT_TO_LAST_LINE`). With `VCT0` inverted, that never happens, so a game can no longer turn interlace on or off.
- **The two fields are badly spaced** if interlace was already on (see the table below).
- **VBLANK and its interrupt are half a line off.**
- **A progressive picture looks normal**, as long as the slip happened in progressive mode. The fault can therefore stay hidden until a game switches to 480i.

## The fix

`VCT0` does not need to be remembered: the dot is enough to know it. It must be 0 just before `VINC_DOT0`, and 1 just before `VINC_DOT1`. The fix rebuilds the count from the dot before using it:

```systemverilog
wire [9:0] VCT_CUR = {VCT,(HRES[2] ? VCT0 : HCT == VINC_DOT1)};
```

The increment and all the comparisons in that block now use `VCT_CUR` instead of `{VCT,VCT0}`. A wrong `VCT0` is corrected at the next of the two dots, so within about a line.

In the 31 kHz modes (`HRES[2]`), both dots are at the same place and say nothing about the half line, so the old behaviour is kept.

## Effect on sync

320-wide modes, with the switch at a bad position. Spacing is between VSYNCs, and both values are in lines.

| Case | | `main` | This branch | Both fixes |
|---|---|---|---|---|
| NTSC, slip during interlaced video | Spacing | **261.5 / 263.5** | 262.5 / 262.5 | 262.5 / 262.5 |
| | VSYNC length | **1.5 / 4.5** | 2.5 / 3.5 | 3 / 3 |
| NTSC, slip in progressive, then switch to interlaced | Spacing | **262.5 / 263.5** | 262.5 / 262.5 | 262.5 / 262.5 |
| | Interlace turned on | **no** | yes | yes |
| PAL, slip during interlaced video | Spacing | 312.5 / 312.5 | **311.5 / 313.5** | 312.5 / 312.5 |
| | VSYNC length | 2.5 / 3.5 | **1.5 / 4.5** | 3 / 3 |
| PAL, slip in progressive, then switch to interlaced | Spacing | **312.5 / 313.5** | **311.5 / 313.5** | 312.5 / 312.5 |
| | Interlace turned on | **no** | yes | yes |

**PAL 320/640 interlaced needs both fixes.** `main` has a separate VSYNC error there, which gives 311.5 / 313.5 even without a slip. During interlaced video, a slip happens to cancel it out. This branch removes the slip, so the VSYNC error shows again until `vdp2-vsync-fix` is applied.

Conversely, with `vdp2-vsync-fix` alone, a slip in progressive NTSC followed by a switch to 480i gives steady fields of 263 lines, which are not interlaced.

The branches do not depend on each other and merge cleanly.

## Is it closer to a real Saturn?

**Probably in the result, but the mechanism is unknown.** Real consoles output correct 480i in games that change modes, so a lasting half-line error is unlikely on the original chip. No measurement of this case was found.

The real VDP2 may, for example, wait for the end of the line before it applies the new width. In that case, delaying `HRES` would be more faithful than correcting the counter.

**One side effect of a badly timed switch remains.** From 352 to 320 at dots 347-374, the end of the line is missed and that one line is much too long. This branch corrects the half-line count afterwards, but not that line.

## Link with the sync problems seen on displays

A RetroTINK 4K had trouble with the core over analog, in interlaced modes only. This bug is a good candidate: it can stay hidden in progressive modes, and it depends on the game.

- **For:** the problem was seen with the older stable release (`Saturn_20251003`) but not with `Saturn_20261108`. In between, commit `03d9f55` (October 2025) made console resets realign the counter, including the reset used to change between the 320 and 352 clocks. That makes the bug rarer, but a game can still trigger it by changing the width after the reset.
- **For:** a sync problem seen with `Saturn_20261223` seems to go away with both fixes applied.
- **Against, or missing:** the two fixes have not been tested separately against it, and no game has been shown to cause a slip.

[Issue #528](https://github.com/MiSTer-devel/Saturn_MiSTer/issues/528) (sync loss over component) is a weaker match. Its reporter says that the stable core works and the unstable one does not, which is the opposite of what this bug would suggest.

## How far this has been checked

- **Simulation of the real Verilog** (the counter and sync block): the percentages above, and identical timing before and after in 144 mode combinations without a switch.
- **Model:** the "Effect on sync" table comes from a simplified script that reproduces the counters. It gives the same percentages as the simulation for the 320/352 switches.
- **Hardware:** only builds with both fixes have been tried against the sync problem.
- **Quartus:** `main` already fails timing. In one build of each, hold failures went from 1 path (-0.425 ns) to 32 (-0.434 ns), 31 of them on VDP2 VRAM addresses that this branch does not edit. This may be placement noise, but that is not proven.

The line counter can be read by games and drives the vertical blanking interrupt, so this branch deserves wider game testing than `vdp2-vsync-fix`, which only changes the sync output.

## What is left to do

1. Find a way to reproduce the sync problem reliably on `main`, then repeat it with each fix alone.
2. Log the dot at which games change `HRES`, to see whether any of them really causes a slip.
3. Ideally, on a real Saturn, switch between 320 and 352 at every dot of a line and check that the line counter and the fields stay correct.
