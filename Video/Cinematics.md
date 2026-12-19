# Cinematic production and playback architecture

## Core mechanic
Deliver authored narrative or presentation sequences. Production rendering and runtime playback are separate decisions.

| Mode | Implementation | Trade-offs |
|---|---|---|
| Pre-rendered in-engine cinematic | Capture authored game-engine scene to video; decode at runtime | Predictable visual quality and lower simulation cost; storage, decoding and fixed appearance |
| Offline rendered cinematic | Render in engine or external renderer at non-real-time quality | Higher possible quality; production time and visual consistency |
| Real-time in-engine cinematic | Execute camera, animation and scene tracks during play | Reflects customization and state; runtime cost and streaming dependencies |
| Hybrid | Fixed video segments plus real-time transitions or interactive shots | Flexible; requires careful continuity |
| Interactive sequence | Player choices or control affect presentation | Needs authoritative state and interruption handling |

Prefer pre-rendered in-engine video for fixed noninteractive scenes when storage, localization and visual continuity permit. Do not replay the full gameplay simulation merely to show an invariant sequence. Real-time is appropriate for player appearance, equipment, branching, seamless transitions or interaction. Video playback still incurs decoding, memory, storage and presentation cost; profile it.

## UE5 production workflow
1. Define story beat, storyboard, shot list, dialogue, target aspect ratio and delivery frame rate.
2. Reuse production assets, materials and lighting in a dedicated cinematic level or isolated capture configuration. Pin source revision; avoid modifying live saves or multiplayer state.
3. Use Sequencer Level Sequences, Camera Cuts, Cine Camera Actors and animation tracks. Block action and camera movement; use Take Recorder where gameplay performance capture is needed. Bake or cache nondeterministic motion, physics and effects when necessary; test repeatability.
4. Capture review proxies, then render using Movie Render Queue (MRQ) or Movie Render Graph (MRG) where supported by installed version. Configure warm-up, temporal sampling, exposure, motion blur and output color management. Rendering can be offline rather than real-time; do not depend on screen recording when frame-accurate export is required.
5. Export image sequence or high-quality master, edit, mix audio, add subtitles/localization assets, encode platform-supported delivery video. Retain editable sequences and masters; avoid repeated lossy encoding.
6. Integrate using UE Media Framework or platform-appropriate playback backend; verify codec, container, hardware decode and packaging support. Use Media Player/Media Texture or appropriate UI (User Interface) presentation; preload and handle failure. Test audio routing, captions, aspect ratio, skip, pause, accessibility and controller input.
7. Transition back to gameplay only when required assets and state are ready. Loading may occur during playback if measured budgets allow. Never assume playback automatically frees all world resources.

## Runtime state contract
Cinematic trigger, eligibility, playback state, completion/skip policy, destination, input ownership, camera restoration and durable progression are explicit. Gameplay consequences are authoritative and idempotent (safe to apply once even if requests repeat), not dependent on a particular video frame or decoder callback. Multiplayer policy may be local playback, synchronized group viewing, or optional viewing; server simulation must not pause for one client unless rules explicitly permit it. Handle disconnect, late join, skip and replay without duplicate rewards or lost progression. Provide fallback if media cannot play.

## Deliverables and QA (Quality Assurance)
Storyboard, shot list, editable sequence, capture scene, source revision, review render, master, delivery encodes, audio stems, subtitles, licenses and integration contract. Test packaged builds on target hardware, cold start, decode spikes, storage size, audio/video sync, black frames, aspect ratios, localization, skip/replay, state restoration and multiplayer. Record frame-time and memory during playback and transitions. Verify visual continuity with gameplay assets; fixed videos may need regeneration when assets change.

## Reference sources
- [Unreal Engine documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) — consult installed-version Sequencer, Cine Camera, Take Recorder, Movie Render Queue, Movie Render Graph and Media Framework documentation.
- The Five C's of Cinematography — Joseph V. Mascelli.
- Cinematography: Theory and Practice — Blain Brown.
- Film Directing Shot by Shot — Steven D. Katz.
- In the Blink of an Eye — Walter Murch.
- The Visual Story — Bruce Block.

Titles and tools are study candidates; editions and platform support require verification. Do not redistribute copyrighted source material.
