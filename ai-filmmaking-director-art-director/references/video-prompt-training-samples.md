# Video Prompt Training Sample Layer

Use this file when learning from user-provided `训练素材` video prompts. These samples are iterative evidence for AI video prompt writing. They may refine or merge over time, but they must not overwrite the foundation knowledge layer or foundation prompt layer.

## V1 Multi-Shot High-Altitude Rescue Sequence

Type: `训练素材`

Core structure:

- Opens with a project-level header: duration, aspect ratio, sequence subject, number of shots, style, world, atmosphere, and dominant motion forces.
- Uses three timecoded shots instead of one undifferentiated paragraph.
- Shot 1 is black-screen sound design only, using sound to create speed, space, and anticipation before the image appears.
- Shot 2 is a close tactile action insert: one hand/paw grabs a large fabric path, with material deformation and a hard cut point.
- Shot 3 is a longer continuous action shot with start and end keyframe references, timecoded camera movement, dialogue, character blocking, and environmental motion.
- Each shot block contains visual description, action beats, sound design, and transition/cut rule.
- The final action shot uses sub-time ranges to describe camera progression: overhead/front view, 180-degree rotation, side transition, then low-angle upward view.
- Sound evolves with picture: black-screen wind, fabric strike, close grip friction, then full high-altitude rescue soundscape and ritual music.
- Character identity and anatomy locks are repeated because video generation tends to drift over time.
- Environmental motion is directional and layered: upward petals/debris/gold dust, downward snow, violent wind, fabric motion, and camera shake.
- Unified negative constraints protect aspect ratio, anatomy, grip action, banner scale, particle direction, style, and transitions.

Transferable methods:

- **Sound-first opening**: use a black-screen audio beat to establish speed, scale, space, and danger before showing the first image.
- **Physical cut motivation**: make a cut happen at a tactile action peak, such as a grip, impact, snap, or fabric tightening.
- **Timecoded shot blocks**: divide the video into exact time ranges and define image/action/sound/transition for each.
- **Keyframe bridge**: for a continuous shot, define start-frame reference, end-frame reference, and the camera movement that connects them.
- **Action escalation ladder**: move from sound anticipation -> close tactile proof -> ensemble action and spatial reveal.
- **Video identity reinforcement**: repeat stylized character anatomy and material locks inside later shots to prevent drift across time.
- **Sound-density progression**: increase sound layers as the action becomes more visible and urgent.

Prompt grammar additions:

```text
Create a [duration] horizontal cinematic storyboard video, 16:9, containing [number] shots: [shot 1 function], [shot 2 function], [shot 3 function].
Shot 1 | [time range] | black screen / sound only: [sound elements], no image, no text, no flash.
Shot 2 | [time range] | close-up insert: [object/action], [material response], [sound], hard cut on [physical action peak].
Shot 3 | [time range] | continuous shot from [start keyframe/reference] to [end keyframe/reference]; camera moves [timecoded movement path].
Dialogue: [speaker] says [line/language/pronunciation], [voice quality], [spatial treatment].
Do not use fade, flash, black frame, or extra cuts except [specified cut].
```

## V2 One-Shot 180-Degree Direction Conversion Around a Character Axis

Type: `训练素材`

Core structure:

- Opens with duration, aspect ratio, scene type, and the instruction to keep the shot as a continuous single take.
- States the core camera logic before details: the shot must not face one direction throughout; it begins facing one background and ends facing the opposite/background goal.
- Gives an ordered action chain before the time breakdown.
- Maps each reference image to a precise role: opening background, creature design, anatomy detail, full character design, final pose, final environment.
- Establishes world, class/power tone, scale relationships, and hierarchy.
- Defines the main character's non-human anatomy as a highest-priority rule before the timeline.
- Uses timecoded phases: entrance and rolling interruption, dismissive physical interaction, half-circle camera orbit, platform ascent, final pose.
- Camera movement is a motivated spatial transformation: a continuous half-circle arc around the character axis produces a 180-degree direction change.
- Background continuity proves camera rotation: opening corridor slides out, conductor platform and orchestra space enter.
- Character action is behaviorally nuanced: not a violent kick, but a restrained, disgusted, aristocratic shove.
- Sound spatialization follows camera orientation, shifting from opening space to final orchestra space.
- Negative constraints target the exact failures video models are likely to make: hard cuts, direction not changing, human legs, merged creatures, wrong treatment action, scene jumps.

Transferable methods:

- **Core camera logic upfront**: summarize the one-shot camera transformation before describing props, characters, or style.
- **Reference-role map for video continuity**: assign each reference to a start frame, final frame, anatomy detail, character design, or environment role.
- **Directional proof through background change**: describe how one background exits and another enters to prove a continuous camera turn.
- **Character-axis orbit**: use a character's body as the pivot point for a camera arc, especially when changing screen direction without cutting.
- **Behavioral verb precision**: distinguish shove/flick/brush/guide/kick/strike because small action differences change character psychology.
- **Anatomy priority block**: put fragile non-human body mechanics before timeline beats, then reinforce during movement.
- **Audio perspective rotation**: make sound space rotate with the camera, not remain flat.

Prompt grammar additions:

```text
Core camera logic: this is not a shot facing one direction throughout. The camera begins facing [opening background], then orbits around [subject axis] in a continuous [arc degree] movement, ending behind/in front of [subject] facing [final background].
Reference map: Image 1 = [opening environment], Image 2 = [secondary creature], Image 3 = [anatomy/detail], Image 4 = [full character], Image 5 = [final pose], Image 6 = [final environment].
The background must visibly change during the orbit: [opening background] slides out of frame while [final background] enters.
[Subject] does not [wrong action]; instead [precise behavioral action] with [tone/force level].
Sound perspective follows the camera rotation: [source A] shifts behind, [source B] opens ahead.
```

## V3 Reference-Sequence FPV One-Take With Volumetric Transition

Type: `训练素材`

Core structure:

- Opens with duration, aspect ratio, strict reference-image order, and the rule that this is one continuous take rather than separate shots.
- Explicitly bans hard cuts, black frames, flashes, cross dissolves, and ordinary transitions.
- Defines the complete camera path as one FPV/drone trajectory.
- Uses a staged timeline: fixed opening, fog-cover transition, high-speed backward reveal to tower, faster backward reveal to full world, final stop and object impact.
- The first stage delays camera movement until a visual event threshold is reached: the fog must cover most of the tower before the camera begins slight retreat.
- Character actions are secondary scale/reaction beats and must not hijack the camera.
- The transition is diegetic: volumetric fog fully covers the lens, then clears to reveal the next reference stage.
- The FPV reveal locks onto a central axis while scale expands from intimate pavilion/tower to entire sacred environment.
- The prompt distinguishes real motion from false motion: fog must descend through space, not merely flicker or brighten; characters must swim/backpedal, not walk.
- Environmental motion has multiple directional systems: falling snow, downward fog waterfall, outward steam expansion, upward anti-gravity sand, high-speed backward camera movement.
- A final punctuation beat ends the take: the camera stops, a foreground object bumps once, sound pierces the music, and residual motion continues.
- Highest-priority rules and negative constraints are numbered to preserve order and prevent the model from simplifying the sequence.

Transferable methods:

- **Reference-order one-take**: when using multiple references, state that the video must pass through them in order within one continuous camera path.
- **Diegetic transition occluder**: use fog, smoke, fabric, darkness, water, crowd, or debris to cover the frame and reveal the next space without a cut.
- **Event-threshold camera trigger**: specify what must happen before the camera is allowed to move.
- **Axis-locked FPV reveal**: keep the main subject centered while the camera flies backward to reveal increasingly large spatial scales.
- **Secondary character discipline**: keep foreground characters as scale/reaction evidence, not camera targets.
- **Motion differentiation**: describe how each moving element moves differently so the shot does not become generic drifting.
- **Final punctuation beat**: end a continuous shot with one precise action and sound event, then hold residual motion.

Prompt grammar additions:

```text
Create a [duration] horizontal cinematic video, 16:9, strictly following Reference 1 -> Reference 2 -> Reference 3 -> Reference 4 in one continuous take.
This is not [number] separate shots. No hard cuts, black frames, flashes, cross dissolves, or ordinary transitions.
The entire video is one [FPV/drone/handheld/steadicam] trajectory: [fixed start] -> [diegetic occlusion transition] -> [backward reveal] -> [larger reveal] -> [final stop/action].
Stage 1 | [time range]: camera remains completely fixed until [event threshold]. Do not move before [threshold].
Transition | [time range]: [fog/smoke/fabric/debris] fully covers the lens, then clears to reveal [next reference].
Stage 2 | [time range]: camera locks onto [axis/subject] and flies backward, revealing [larger structure].
Stage 3 | [time range]: camera continues faster backward/ upward/downward to reveal [full world].
Final beat | [time range]: camera stops; [foreground object/action] happens once; [sound] cuts through music; hold residual motion.
```

## Current Video Training-Layer Rules Added From V1-V3

These are provisional and may be refined by later video prompt samples:

- Start video prompts with duration, aspect ratio, sequence type, continuity rule, style/world, and major motion premise.
- For multi-shot video, use **timecoded shot blocks** with image, action, sound, and transition notes.
- For one-take video, state the **core camera logic** before detailed description.
- Use **reference-role maps** for video: start frame, end frame, environment, anatomy, character, final pose, and transition state.
- Use **event thresholds** to control when camera movement begins.
- Use **diegetic occlusion transitions** instead of generic transitions when a one-take must pass between reference images.
- Use **camera path grammar**: fixed, push, pull, orbit, half-circle arc, FPV backward flight, rise, descend, stop, hold.
- Describe **sound by timeline** and make it respond to camera position, action, space, and emotional escalation.
- Protect fragile continuity with negative constraints: no unwanted cuts, no wrong aspect ratio, no anatomy drift, no merged characters, no early camera movement, no wrong transition.

## V4 Production-Grade High-Altitude Rescue Prompt Standard

Type: `训练素材`

Relationship to V1-V3:

- V4 does not replace the previous video samples. It refines them by showing the required output density for a serious video prompt.
- V1 already introduced multi-shot rescue structure; V4 makes the structure stricter: each shot has a function title, exact time range, picture block, sound block, action sub-beats, cut rule, character locks, prop physics, environmental motion, lighting, and unified negative constraints.
- V4 proves that video prompts should often be closer to a compact director's breakdown than to a single visual paragraph.

Core structure:

- Opens with duration, horizontal 16:9, dramatic sequence name, exact shot count, and a list of the three shot functions.
- Defines the overall visual world before the shot list: surreal ritual fantasy, painterly/3D hybrid rendering, palette, weather, atmosphere, dominant forces, and emotional scale.
- Uses a black-screen sound-only opening as a full shot, not an aside. The image absence is explicitly protected: no text, no flash, no visual content.
- Builds the sequence as escalation: sound-only high-speed approach -> tactile insert proving physical attachment -> longer continuous action shot with ensemble rescue movement.
- Uses a close-up insert to make the later action believable: the character's hand grabs a giant cloth object, the material deforms, and the cut happens when tension peaks.
- The longest shot is subdivided into 2-3 second camera phases. Each phase names camera height, angle, rotation direction, subject placement, relative scale, motion blur, environmental interference, and final frame state.
- Reference images are assigned to exact keyframe roles: insert keyframe, start frame, tail frame, character identity, and sound identity.
- The prompt repeats character identity/anatomy locks after the camera breakdown because video models often drift during action.
- Group staging is not generic: each character has a separate path, position, relative distance from camera, size/clarity hierarchy, expression, material behavior, and motion response.
- The major prop is treated as a physical system: scale, thickness, fabric folds, translucency, reflective powder, tension, flutter, deformation, near/far perspective, and non-convergence rules.
- Environmental motion is layered and contradictory: some particles rise with violent updrafts while snow may still fall downward, creating dreamlike force conflict.
- Sound is a parallel timeline. It starts before picture, motivates the first reveal, marks the insert contact, expands into high-altitude action, introduces dialogue, and adds music only when the third shot opens.
- The negative constraints are broad but specific, covering aspect ratio, body drift, incorrect grip, wrong ground/platform logic, prop scale, weather direction, missing debris, style drift, unwanted transitions, and text/logos.

Transferable methods:

- **Video prompt as shot breakdown**: output a dense sequence document with shot function, time, picture, action, sound, and edit logic. Avoid a single descriptive paragraph for complex video.
- **Absence as content**: when using a black screen, specify what must not appear and make sound carry speed, scale, and anticipation.
- **Insert as physical proof**: use a close-up of hand/object/contact/deformation before a larger action shot so the model understands how the action works.
- **Cut on tension peak**: define the exact moment for a hard cut, such as cloth tightening, impact, grip lock, recoil, or snap.
- **Sub-beat camera design**: divide long shots into timed camera phases, each with a camera position, movement, subject hierarchy, and environmental interference.
- **Final frame lock**: state what the last frame should still be doing; do not let the model fade, stop motion, or cut to black unless requested.
- **Character lock repetition under motion**: repeat fragile body proportion, anatomy, material, costume, and accessory rules inside action shots, not only in the opening reference map.
- **One-subject-one-path assignment**: in ensemble action, assign every character to a separate path/object/line and specify relative depth so the group does not merge.
- **Material system as action system**: describe cloth/rope/banner/cable/chain not just by look, but by width, thickness, tension, folds, flutter, deformation, edge behavior, and foreground-to-background scale.
- **Particle direction grammar**: separate each environmental layer by direction and depth: foreground particles, midground particles around subjects, background particles as scale field.
- **Opposing force fields**: allow different elements to move in conflicting directions when the world is surreal, but name which element follows which force.
- **Sound-density escalation**: start with sparse offscreen or black-screen sound, then add close material sound, then full environment, breath, dialogue, and music.
- **Negative taxonomy**: group negative constraints by failure class instead of relying on generic "no bad quality" language.

Prompt grammar additions:

```text
生成一段约 [duration] 的横屏电影分镜视频，16:9，[sequence name]。
视频包含 [number] 个镜头：[shot 1 function]、[shot 2 function]、[shot 3 function]。
整体风格为 [world / genre]，[render language]，[palette / weather / atmosphere]，[dominant force] 和 [emotional scale]。

镜头 1｜[time]｜黑场，只有声音
画面：
纯黑场，不出现文字，不出现闪光，不出现任何图像。
声音：
[sound approaches from far to near], [large spatial sound], [voice/dialogue with language/pronunciation], [echo/spatial treatment].

镜头 2｜[time]｜[close insert action]
画面关键帧参考 [reference].
画面：
[main physical object] 从画面近处斜向远处延伸，形成强烈纵深；[material details]; foreground [cropped/soft], background [world depth].
动作：
[sub-time]: [cut in / surface motion].
[sub-time]: [hand/object enters and grabs/impacts].
[sub-time]: [pressure/deformation/tension].
声音：
[material sound], [contact sound], [tension sound].
切镜：
[hard cut] on [tension/action peak]. Do not fade, flash, or cut to black.

镜头 3｜[time]｜连续镜头，[ensemble action + camera transformation]
画面关键帧：
起始帧参考 [reference]. 尾帧参考 [reference].
这是一个连续镜头，不要中途切开。
整体动作：
[characters] 分别抓着 [separate objects/paths], 在 [force field] 中 [action]. They are not on the ground/platform.
镜头运动：
[sub-time]: [high/overhead/front angle + positions + depth hierarchy].
[sub-time]: [orbit/rotation/side transition + wind/camera shake/blur].
[sub-time]: [low-angle/upward/final frame + residual motion].
角色形象严格要求：
[group identity/anatomy/material lock + do-not rules].
[Character A]: [reference, closest/farthest, path, action, material, expression, dialogue role].
[Character B]: [reference, path, action, material, expression].
[Character C]: [reference, path, action, material, expression].
关键道具：
[scale, thickness, folds, texture, reflection, translucency, tension, deformation, divergent far ends].
环境运动：
[particle A direction], [particle B direction], [debris material and direction], [weather direction], [foreground/midground/background behavior].
光线：
[source, rim light, bounce, color contrast, night/day lock].
声音设计：
镜头 1 [sound]. 镜头 2 [sound]. 镜头 3 [sound, breath, dialogue, music entry, final behavior].
统一负面要求：
不要 [wrong aspect], 不要 [identity/anatomy drift], 不要 [wrong ground/support], 不要 [wrong prop scale/material], 不要 [wrong particle direction], 不要 [missing action/debris], 不要 [unwanted transition], 不要 [wrong style/text/logo].
```

## Current Video Training-Layer Rules Added From V1-V4

These rules supersede the shorter V1-V3 summary for future video prompt output:

- Treat serious video prompts as **shot-design documents** with exact blocks, not as single paragraph descriptions.
- Begin with duration, 16:9, dramatic function, continuity rule, style/world, force system, and emotional scale.
- Use a **reference/keyframe role map** whenever references are present: start frame, insert frame, tail frame, character identity, anatomy, material, sound identity.
- For multi-shot prompts, each shot must include time range, shot function, picture, action, camera if visible, sound, and cut/transition rule.
- For any shot longer than 5 seconds, add 2-4 second sub-beats with camera position, movement, subject hierarchy, and final state.
- Use black-screen or offscreen sound only when it has a narrative job; explicitly ban unwanted visuals during black screen.
- Make cuts happen on physical or sonic peaks, and state the exact peak.
- For action, provide physical proof: contact point, pressure, deformation, tension, friction, recoil, residue, or resistance.
- For group movement, assign each character to a specific path/object/position with relative scale and clarity.
- Repeat identity/anatomy/material locks inside long action shots where drift is likely.
- Treat key props as physical systems: scale, thickness, material, force, deformation, foreground/background behavior, and wrong-form exclusions.
- Define environmental motion by layer and direction, especially particles, debris, fog, snow, smoke, cloth, hair, and water.
- Sound must be timecoded or shot-coded, spatialized, and emotionally escalated; include dialogue language, pronunciation, voice quality, and audibility under noise when needed.
- End with a grouped negative taxonomy: aspect, identity, anatomy, action, prop, environment, transition, style, text/logo.
