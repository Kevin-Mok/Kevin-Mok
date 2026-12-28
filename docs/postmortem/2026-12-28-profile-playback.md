# Profile playback

The live profile served an 88-frame fluid GIF and three 104-frame game and video GIFs over eight seconds each. That limits motion to 11 and 13 fps. The incident lookup for "GIF frame rate lag" was blocked by a duplicate ledger hash. No matching stored GIF fix was apparent. Source motion and timing were checked separately.

The prior real-time capture also repeated frames. Of 103 adjacent Bullet frame pairs, 98 changed by less than 0.1 intensity levels on average at 128×72. Re-encoding those frames would preserve the stalls.

Fresh Chrome captures advance the demos one simulation step per screenshot. Animated WebP supports 16 and 17 ms delays. Chrome can stretch GIF delays of 10 ms to 100 ms. The GIFs remain for clients without picture support.

The four loops contain 825 frames. The timing check decodes every frame and compares its end time with the rounded 60 Hz schedule. Chrome selected the new files at 1280 and 390 CSS pixels locally. Actual display cadence depends on the device.
