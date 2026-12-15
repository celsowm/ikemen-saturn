# Shared LibSaturn texture cache qualification

This branch replaces the demo's duplicated fighter/effect texture eviction
with the SDK logical cache from LibSaturn PR #8. It intentionally does not
switch to the native fixed-slot cache: KFM and FightFX use variable-sized
INDEXED8 sprites, palette registry ownership, Gouraud and VDP2 composition.

Preserved: 32 logical entries, soft preference to evict effects after three
resident entries, per-staged-frame pinning, prefetch without pinning,
cart read/decode only on misses, sprite geometry and all draw parameters.
The library's exact LRU avoids timestamp wrap. No new VRAM reservation.

CI builds the installed SDK at the pinned experimental commit. After the
SDK PR merges, update the dependency to its merged commit/main.

Qualification still required: compare baseline and candidate with the same
pad tapes in Ymir and Mednafen, including both KFM fighters, helpers,
projectiles, afterimages, sparks, additive effects, and long-running bouts.
Compare screenshots, VRAM and CRAM dumps, frame pacing and cache statistics
(`g_frame_cache_stats` in the ELF). Validate the console as well. The
policy refactor does not change the existing texture HAL synchronization
contract and is not proof of visual parity or a performance improvement.
