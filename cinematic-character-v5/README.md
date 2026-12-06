# AiTechApp Cinematic Character System V5

Public technical specification for a reusable, film-inspired character video workflow. The illustrated private reference pack and personal photographic material are intentionally not published here.

## Identity
- Default actor ID: mascot; character name: Chitti; exact user-supplied Sketchware AI logo, navy suit, natural head proportions.
- Optional actor ID: developer; human presenter, activated only by explicit request. Store personal face references and display name in a private local configuration.
- Keep one rig and body identity per actor. Swap only the approved head artwork. Preserve original PixelLab blue double-line P, Green Pixel App, and full AiTechApp badge with all original text and artwork. Never extract the Ai symbol, redraw logos, mirror marks or invent missing assets.
- Chair materials, badge and year text independent; 2026–2027, 2027–2028 and plain variants.

## Film-inspired production
Study performance capture, virtual cinematography, in-camera depth compositing and lighting from publicly documented Avatar production. Adopt the principles, not film assets, proprietary software or copied shots. Use a licensed mesh with skin weights, IK/FK, corrective shapes, hand controls and facial visemes for human actor. Weight transfer before steps; planted feet, shoulder/hip counter-rotation, contact constraints and subtle cloth follow-through. Chitti expresses emotions via body language without adding facial marks. Do not animate a flat poster as a human substitute.

## White studio
Background #F5F5F7; text #151619; accent #E58A28. Optional 56px radial dots/crosses at 4–8% opacity at 1080p. Use clean white cards, Roman-Telugu captions, product readable, neutral soft lighting and realistic contact shadows. Starting lights: large key -35° azimuth/45° elevation/5400K, fill 45%/5600K, rim 25%/5900K. Adjust to shot. 28–35mm wide, 45–55mm medium, 75–85mm close-up, 45–70mm over shoulder; consistent eyelines and screen direction. Orbit true 3D geometry only.

## Rendering
Blender Eevee for 720p proof; Cycles for physically based beauty RGBA, shadow catcher, masks and optional EXR depth. Start adaptive 64–128 samples for preview, 128–256 for final if needed; inspect noise and flicker. Apply one consistent color transform. Use Remotion as primary deterministic editor/compositor with useCurrentFrame, Sequence, interpolate and spring; optional HyperFrames for HTML inserts. Render final H.264/AAC 1080p60 or 4K only as required. Cache assets and render segments by hashes of rig, action, camera, lights, logo, materials, fps and resolution. Measure memory before raising concurrency.

## Acting and audio
Use a short anticipation, action, hold, settle; stagger shoulders, elbows and wrists by a few frames. Phone screen click at actual fingertip contact; UI response just after. Idea chime on discovery, footstep at heel strike, chair creak at seat contact, success cue at verified completion. Nine acting modes: appreciation, humor, empathy, frustration, courage, apprehension, rejection, wonder, calm. Comic reaction: problem, brief pause, safe expressive gesture, short licensed meme sting, recovery. Only local rights-cleared meme and foley audio; unknown rights means silence or original sound. Do not download copyrighted film dialogue. Narration remains intelligible.

## Claude Sonnet 5.5 workflow
Read stable spec once, then use compact scene JSON with actorId, headLogoId, actionId, emotion, cameraId, studioId, durationFrames, fps, events, materialOverrides, screenAsset. Use relevant references only. Use API prompt caching or structured outputs where available; no guaranteed token savings. Validate assets/toolchain, build/reuse rig, render six-second motion proof, inspect, then final render. Return actual paths, measured checks and blockers. Do not invent outputs.

Example scene (frames illustrative; replace with actual contact frame):
```json
{"actorId":"mascot","headLogoId":"pixellab_original","actionId":"phone_tap_then_success","emotion":"adbhuta","cameraId":"over_shoulder","studioId":"white_grid","fps":60,"durationFrames":360,"events":[{"frame":90,"type":"contact","sfxId":"tap"},{"frame":180,"type":"success","sfxId":"success"}],"materialOverrides":{}}
```

## Acceptance
Check logo source fidelity, head connection, no joint/phone clipping or foot slide, no identity drift, consistent shadows, exact SFX onset and readable typography. Require actual 6-second proof and final MP4 validation. This document is not a rig or actual render.

## Sources
- https://www.wetafx.co.nz/films/filmography/avatar-sequels
- https://theasc.com/article/avatar-the-way-of-water/
- https://thewaltdisneycompany.org/news/how-avatar-the-way-of-water-revolutionizes-underwater-cinematography/index.html
- https://indianexpress.com/article/entertainment/bollywood/watch-video-baahubalis-vfx-breakdown-is-as-mesmerising-as-the-movie/
- https://docs.blender.org/manual/en/latest/render/layers/passes.html
- https://www.remotion.dev/docs/renderer/render-frames
- https://www.remotion.dev/docs/flickering
- https://platform.claude.com/docs/en/models/sonnet-5-5/overview
- https://platform.claude.com/docs/en/build-with-claude/prompt-caching
