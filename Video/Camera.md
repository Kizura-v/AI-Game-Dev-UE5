# Cinematography and camera design

## Core principles
A shot communicates information, emotion, spatial relationships and action. Choose framing and movement for intent, not visual novelty. Separate gameplay camera usability from authored cinematic composition.

## Shot sizes
| Term | Purpose |
|---|---|
| Extreme wide / establishing shot | Establish geography, scale and context |
| Wide / full shot | Show subject and surroundings or full-body action |
| Medium shot | Show gesture and interaction |
| Medium close-up | Emphasize expression while retaining context |
| Close-up | Isolate emotion or important detail |
| Extreme close-up / insert | Emphasize a specific object or detail |
| Two-shot | Frame two subjects and their relationship |
| Over-the-shoulder | Establish conversational perspective |
| Point-of-view (POV) | Present a subject's viewpoint |
| Reaction shot | Show response to an event |
| Cutaway | Show related information outside the primary action |

## Angles and composition
| Term | Purpose |
|---|---|
| Eye-level | Neutral viewpoint |
| High angle | Look down; may emphasize geography or vulnerability |
| Low angle | Look up; may emphasize scale or dominance |
| Dutch angle | Tilt horizon to suggest instability |
| Bird's-eye / overhead | Reveal layout and spatial relationships |
| Worm's-eye | Ground-level upward viewpoint |
| Rule of thirds | Organize focal subjects along thirds |
| Leading lines | Direct attention through geometry |
| Negative space | Use empty areas to emphasize subject or direction |
| Headroom / lead room | Space above subject or ahead of gaze/motion |
| Screen direction | Maintain consistent apparent movement |
| 180-degree rule | Preserve spatial orientation by respecting action axis; break intentionally |
| Eyeline match | Align cuts with subject gaze |

## Camera motion
| Term | Definition |
|---|---|
| Pan / tilt | Rotate horizontally / vertically from a fixed position |
| Roll | Rotate around optical axis |
| Dolly | Translate toward or away from subject |
| Truck / pedestal | Translate sideways / vertically |
| Tracking shot | Follow moving subject |
| Orbit | Move around subject |
| Crane / jib | Elevated sweeping movement |
| Zoom | Change focal length without translating camera |
| Dolly zoom | Combine translation and opposing zoom to alter apparent perspective |
| Rack focus | Shift focus between subjects |
| Handheld | Deliberately imperfect motion |
| Stabilized camera | Smooth movement with controlled acceleration |
| Static shot | Fixed camera emphasizing action or composition |

## Gameplay camera design variables
First-person, third-person chase, over-the-shoulder, top-down, isometric, orthographic, side-scrolling, fixed-room, tactical free camera and cockpit views. Select projection, field of view, distance, rotation, collision, shoulder switching, target lock, camera lag, look-ahead, zoom and transitions independently. In UE5 (Unreal Engine 5), evaluate Camera Components, Spring Arm, Player Camera Manager and Cine Camera Actor for their intended roles. Test obstruction, clipping, fast traversal, controller input, motion sensitivity and accessibility; expose shake and motion blur settings where appropriate.

## Lens and exposure
Focal length and sensor size determine field of view; camera position determines perspective. Aperture affects depth of field and exposure; shutter affects motion blur; ISO (camera sensitivity setting standardized by the International Organization for Standardization) affects exposure response. Lock or deliberately animate exposure, focus and white balance between shots. Avoid treating wide lenses as inherently distorted regardless of viewpoint.

## Editing and visual storytelling
Storyboard, shot list, blocking, animatic, continuity, match cut, jump cut, montage, cross-cutting, J-cut (next audio precedes image), L-cut (previous audio continues), dissolve, fade, pacing and motivated cuts. Record shot ID, intent, duration, lens, transform, focus, action, dialogue, lighting, dependencies and acceptance criteria. Review geography, eyelines, action continuity and audio sync.


For interactive camera architecture, mode variables and acceptance tests see [Camera systems](../Systems/Camera.md).
