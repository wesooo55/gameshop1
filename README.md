# Game Shop — PS4 Host (9.00 - 14.05)

Game Shop branded edition of the static WebKit jailbreak host for **PS4 9.00 - 14.05** loading **GoldHEN v2.4b19** (9.00 - 14.04) and **GoldHEN v2.4b19.3** (14.05), with offline AppCache support.

The Game Shop edition changes branding and styling only. Exploit logic, payloads and the AGPL-3.0 license are unchanged; the credit list was updated for this edition.

Hosted by WESOO.

The main page supports the full PS4 9.00 - 14.05 range. The automatic 14.05 cache preload only runs on 14.05; the 9.00 - 14.04 flow is unchanged.

## Live Host

https://shehaelek-dotcom.github.io/game-shop/

1. Power on the console (not Rest Mode).
2. Open the link above in the PS4 browser.
3. Press **Start** and wait for GoldHEN to load.

After the first load, files are cached offline automatically. Wait until the page shows **Cached offline - Press Start when ready** (on 14.05 it shows **Offline ready - Press Start when ready** after preloading the separate 14.05 page cache) before disconnecting.

**14.05 offline tip:** Caching is per console/browser. Open this link online once on each PS4, wait for **Offline ready**, then exit and turn off internet. Offline runs finish in 7-9 seconds (online takes 83 seconds). Clearing the PS4 browser cache removes the offline copy and you will need one online visit again.

## PS4 Pro

**PS4 Pro on firmware 14.04 is currently not supported.**

On PS4 Pro 14.04 the jailbreak gets through the WebKit (userland) stage, but then stops in Stage 1 (`host/js/stages/01_fire_bh.js`), which plans the DMEM memory layout for the kernel exploit. The planner needs one candidate (`q`) that has both the free prime blocks and a free gate block it requires. On the tested PS4 Pro the free DMEM blocks and the free gate region fall into different `q` ranges that never overlap, including after the extended Pro fallback and the multi-slab search, so no valid plan exists for this memory map.

When that happens, Stage 1 halts safely at its DMEM checks ("NOTHING fired, no pool opened") instead of running an unverified exploit path, and GoldHEN is not loaded. A full cold boot and disconnecting USB drives did not change the memory map. The optional manual DMEM release (`pro_dmem_manual=1`) is experimental and has not been tested. PS4 Pro support on 14.04 is still under investigation.

On 9.00 - 14.02, PS4 Pro uses a different exploit path: the Wobkot chain with the Afterglow kernel exploit (`host/src/`), which does not use the 14.04 DMEM planner. This path is not affected by the DMEM issue above and has been tested on PS4 Pro.

## Credits

- **ufm42** - Wobkot (9.00 - 14.02)
- **SaudiDos** - 14.04 exploit
- **Mansour (mansoor0x)** - 14.04 kernel work & 14.05 exploit
- **THE GAMING MASTER (gm13j)** - 14.05 host files
- **SiSTR0 / GoldHEN team** - GoldHEN
- **WESOO** - Game Shop edition hosting & branding

## License

AGPL-3.0. See `LICENSE`. For consoles you own.
