# Animated Workshop preview: the Toxin run

The record of turning the artist's animated `Preview.mp4` into `.steamworkshop/Preview.gif`:
first built 2026-11-01 with a per-pixel gate, rebuilt 2026-11-18 from the same MP4 with the
band hold. `Scripts/preview-gif.py`'s header is the compact record of the method;
`~/dev/PREVIEW_GIF_FROM_MP4.md` is the family guide. This file keeps what was measured on this
delivery.

## Inputs

| item | value |
|---|---|
| delivery | `Preview.mp4`, 2,873,922 bytes, never tracked, kept with the gameplay recordings |
| sha256 | `6c9d4d844303198802489009d70ed3698edf6d188e772b6413de01e2f601eced` |
| stream | H.264, 1920x1080, 12 fps padded to 29.97 in a 3/2 cadence: 180 frames, 72 slots, 6.00 s |
| badge | the video's own, reading "1.7" |

A rebuild needs the MP4 at `.steamworkshop/Preview.mp4` (or `--mp4`); `About/Preview.png` is
not an input. With the same MP4 the script's output is byte-identical to the committed GIF.

## What the script measures on it

- **Mask:** 45% of the frame, bbox (0, 11)-(572, 360), 1,909 hole pixels filled: the hero and
  the ground fog.
- **Decode:** ffmpeg's default matrix (`-pix_fmt rgb24`). The olive palette is too
  unsaturated for the matrix to show, so it was left.

## The hold: band 10 in place of gate 19

Decoded GIF against the clean composite frames inside the mask, max channel /255.

| build | bytes | of limit | error mean / rms / worst |
|---|---|---|---|
| clean (band 0) | 3,011,602 | 287.2% | 2.64 / 3.30 / 31 |
| gate 19 with the temporal denoise (shipped until 2026-11-18) | 1,025,737 | 97.8% | 6.52 / 8.53 / 41 |
| band 8 | 1,192,871 | 113.8% | 4.41 / 5.46 / 39 |
| band 9 | 1,101,103 | 105.0% | 4.71 / 5.85 / 40 |
| **band 10 (shipped)** | 1,017,790 | 97.1% | 5.05 / 6.27 / 41 |
| band 11 | 949,987 | 90.6% | 5.35 / 6.66 / 42 |
| band 9 after the temporal denoise | 1,085,679 | 103.5% | 5.01 / 6.19 / 34 |
| band 10 after the temporal denoise | 1,003,881 | 95.7% | 5.33 / 6.59 / 31 |

The clean row is the palette's own cost. The gate added 5.2 rms to it and the band adds 3.0.
The temporal denoise that ran before the gate is gone: ahead of the band it saves 1.4%, which
does not bring band 9 under the limit, and it moves band 10 further from the clean frames.

Before the swap, the unchanged script reproduced the then-shipped GIF byte for byte from this
MP4, so the two builds differ in the hold and the denoise only.

## Validation

- 1,017,790 bytes; `gifsicle --info`: 640x360, global colour table of 256, loop forever, 72
  frames, 6.00 s.
- Outside the mask, every frame equals frame 0 (max change 0).
- `gif-patch bump --from 1.7 --to 1.7` finds the badge (rms 0.034), changes nothing outside
  it, and writes 201 bytes fewer.
- The author compared the gate and band builds side by side in a browser and kept the band.
