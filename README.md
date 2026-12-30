# Frame Time Calculator Guide

Average FPS hides uneven frame delivery. Frame time shows how long each frame actually took, which is why two systems at 60 FPS can feel different.

## The formula

```text
frame time (ms) = 1000 / FPS
FPS = 1000 / frame time (ms)
```

## Quick reference

| FPS | Frame time |
|---:|---:|
| 30 | 33.33 ms |
| 45 | 22.22 ms |
| 60 | 16.67 ms |
| 90 | 11.11 ms |
| 120 | 8.33 ms |
| 144 | 6.94 ms |
| 165 | 6.06 ms |
| 240 | 4.17 ms |

## Worked example
A capture averages 90 FPS (11.11 ms), but its 1% low is 45 FPS (22.22 ms). The slowest frames take about twice as long as the average frame, so brief hitches may be visible even though the average looks high.

## Reading lows
- **Average FPS:** overall throughput over the capture.
- **1% low:** average of the slowest 1% of frames, converted back to FPS; useful for recurring dips.
- **0.1% low:** the slowest 0.1%; useful for rare severe stutter, but noisy in short captures.
- Compare lows only between captures of similar length, scene and settings.

## A simple stutter check
1. Capture at least 60 seconds in a repeatable scene.
2. Note average, 1% low and 0.1% low.
3. If average is high but lows collapse, check CPU thread saturation, RAM/VRAM pressure, shader compilation, storage activity and background tasks.
4. Change one setting and repeat.

## Related tool
Estimate a CPU/GPU pairing before testing with the [PC Bottleneck Calculator](https://pcbottleneckcalc.net/), then confirm smoothness with your own frame-time capture.

Maintained by David Milan, tech researcher focused on PC hardware, CPU, GPU and RAM bottleneck research. Public contact: info@pcbottleneckcalc.com
