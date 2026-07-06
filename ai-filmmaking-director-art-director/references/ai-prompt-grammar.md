# AI 生图 / 生视频 Prompt Writing

Use when creating or improving image-generation or video-generation prompts for short-film visual development.

If the user provides prompts as learning material, first read `prompt-evolution-layers.md`. Do not absorb unlabeled prompts; ask whether they are `地基提示词` or `训练素材`.
For accumulated iterative methods from labeled training prompts, read `training-samples.md`.
For accumulated iterative methods from labeled video prompt samples, also read `video-prompt-training-samples.md`.

## 1. Prompt Hierarchy

Write prompts in cinematic order:

```text
Reference roles
+ shot function / aspect ratio / duration
+ subject + action + relationship
+ space + blocking + foreground/midground/background
+ camera language
+ light + color + material
+ worldbuilding details
+ style mechanism
+ sound/motion/editing notes for video
+ negative constraints
```

Do not begin with style tags unless the user only wants a style test.

## 1A. Foundation-Aware Prompt Learning

When updating prompt-writing methods from user samples:

- Preserve the SSS course-derived audiovisual framework as `地基知识层`.
- Preserve the eight foundation prompts and future `地基提示词` as `地基提示词层`.
- Treat `训练素材` as iterative evidence only.
- Never let a training sample erase foundation prompt methods such as reference-role assignment, shot-first structure, functional detail density, material/color systems, camera grammar, and specific negative constraints.
- Add new training-layer rules only when they improve reusable directing, art direction, visual design, or prompt grammar.

Learning output must include:

```text
提示词类型
结构拆解
画面细节方法
美术设定方法
风格设定方法
镜头 / 构图方法
可加入 skill 的新规则
是否修正训练样本层
更新后的 prompt writing 方法库摘要
```

## 2. Reference Role Assignment

```text
Use image 1 as character silhouette and costume reference.
Use image 2 as environment density and architecture reference.
Use image 3 as lighting, color, and material reference.
Create a new shot that combines these reference roles without copying the exact composition.
```

Role types:

- Character: silhouette, costume, hair, age, posture, expression.
- Environment: location, density, architecture, weather, social texture.
- Style: palette, grain, reflectivity, render/film quality.
- Prop: construction logic, material, scale, surface details.
- Motion: gesture, camera movement, pacing, action arc.

When using a reference image only partly, define both inheritance and rejection:

```text
Use image 1 only for [scene/content/composition]. Do not copy its [color grading/scale/style/layering].
Use image 2 as strict character identity reference; preserve [identity lock list].
```

## 3. Image Prompt Formula

```text
[Reference roles if any].
[Shot type], [aspect ratio].
[Subject] [action] in [specific location], with [relationship/conflict].
Foreground: [framing/obstruction/detail].
Midground: [main action].
Background: [worldbuilding and spatial depth].
Camera: [shot size], [angle], [viewpoint], [lens feeling], [depth of field].
Lighting: [source], [direction], [quality], [contrast], [shadow behavior].
Color: [dominant palette], [accent color], [saturation/value strategy].
Art direction: [shape language], [material system], [props/costume/world evidence].
Style: [film still / concept art / architectural visualization / 3D render / documentary], [grain/texture/clarity].
No [specific likely failures].
```

## 4. Video Prompt Formula

```text
[Reference roles].
[Duration], [aspect ratio], [shot type].
Camera begins at [start frame] and moves [movement] toward/around/away from [subject].
[Subject] performs [action] with [emotion and physical detail].
Blocking: [actor movement], [space relation], [foreground/midground/background].
Lighting and color remain/shift from [start] to [end].
Motion details: [cloth, hair, smoke, water, crowd, objects].
Sound design: [diegetic sound], [offscreen cue], [music/silence].
Editing intent: [hold, reveal, transition, match cut, loop].
Style and constraints.
```

Video prompt must include:

- Start frame and end frame.
- Camera movement or clear static reason.
- Subject motion and secondary motion.
- Continuity of lighting, color, and space.
- Sound or rhythm note if relevant.

## 4A. Structured Video Prompt Formula From Training Layer

Use this expanded formula for short-film video generation, especially when the user needs multi-shot storyboards, one-take camera paths, reference-image sequences, or precise audiovisual timing.

### Video Header

```text
Create a [duration] horizontal cinematic video, 16:9, [sequence name / dramatic function].
Continuity rule: [multi-shot with specified cuts / one continuous take / FPV one-take / single continuous orbit].
Overall style and world: [genre, render/film language, palette, atmosphere, scale, major materials].
Core motion premise: [what moves, what force drives it, what emotional direction the shot has].
```

### Reference Map

```text
Reference map:
Image 1 = [opening environment / start frame / first keyframe].
Image 2 = [character / creature / anatomy detail / material reference].
Image 3 = [intermediate keyframe / camera target / action pose].
Image 4 = [final frame / final environment / end composition].
```

For video references, assign each image to time, motion, or continuity roles. Do not only say "use as reference."

### Multi-Shot Video Structure

```text
Shot 1 | [time range] | [shot function]
Image:
Action:
Camera:
Sound:
Cut/transition:

Shot 2 | [time range] | [shot function]
Image:
Action:
Camera:
Sound:
Cut/transition:
```

Use multi-shot structure when the sequence needs deliberate montage, sound-only openings, inserts, reaction shots, or hard cuts.

### One-Take Video Structure

```text
Core camera logic: this is one continuous take. The camera begins at [start position/background], moves through [path], and ends at [final position/background].
No hard cuts, no black frames, no flashes, no cross dissolves, no ordinary transitions.

Stage 1 | [time range]:
Camera:
Action:
Environment:
Sound:

Transition / movement bridge | [time range]:
Camera:
Occluder or spatial bridge:
Sound:

Stage 2 | [time range]:
Camera:
Action:
Reveal:
Sound:

Final beat | [time range]:
Camera stop/hold:
Action punctuation:
Sound punctuation:
Residual motion:
```

Use one-take structure when the sequence depends on continuous geography, a direction change, a reference-image sequence, or a reveal from small scale to large scale.

### Video Priority Rules

- Define **when the camera is allowed to move**. If an event must happen first, state the threshold.
- Define **start frame, end frame, and intermediate camera path**, not only the final image.
- For reference sequences, specify the exact order and whether the path is continuous.
- Sound should be timecoded and spatial: near/far, muffled/open, behind/ahead, growing/fading, synced to action.
- Negative constraints should target temporal failures: unwanted cuts, early movement, wrong final frame, skipped action, frozen motion, merged characters, drifting anatomy, missing sound beat.

## 4B. Production-Grade Video Prompt Standard

When the user asks for a serious video prompt, do not answer with one short descriptive paragraph. Output a production-grade prompt that reads like a compact shot design document. The model should know exactly what happens, when it happens, what the camera is doing, what sound is heard, what physical contact proves the action, and what failures are forbidden.

Use Chinese for this structure when the user's video prompt examples or project language are Chinese. Keep exact dialogue lines in the intended spoken language, with pronunciation notes when useful.

### Required Block Order

```text
生成一段约 [duration] 的横屏电影视频，16:9，[sequence name / dramatic function]。
视频包含 [shot count / one-take rule]：[shot 1 function]、[shot 2 function]、[shot 3 function]。
整体风格：[world genre]，[render / film language]，[palette]，[weather / atmosphere]，[dominant forces]，[emotional scale]。

参考图 / 关键帧：
[Reference A] = [start frame / scene / character / material / sound identity].
[Reference B] = [insert action / anatomy / prop behavior].
[Reference C] = [end frame / final pose / environment target].

最高优先级：
1. [aspect ratio / duration / shot count or one-take rule].
2. [character identity and anatomy lock].
3. [physical action that must occur].
4. [camera path / transition rule].
5. [forbidden simplification].
```

### Multi-Shot Prompt Template

Use this when the sequence needs montage, black-screen sound, inserts, or a hard cut motivated by physical action.

```text
镜头 1｜[time]｜[shot function]

画面：
[What is visible, or pure black if sound-only. State no text/no flash/no image when black.]

声音：
[Time-progressive sound: source, distance, texture, spatial size, growth/fade, emotional function.]

切镜：
[Only if needed. Name the exact physical or sonic peak that triggers the cut.]

镜头 2｜[time]｜[shot function]

画面关键帧参考 [reference].
画面：
[Shot size, aspect ratio, main subject, foreground/midground/background, depth direction.]

动作：
[sub-time A]:
[sub-time B]:
[sub-time C]:

声音：
[Close sound, material sound, offscreen sound, music if any.]

切镜：
[Hard cut / no fade / no flash / no black frame / cut on exact action.]

镜头 3｜[time]｜连续镜头，[core camera transformation]

画面关键帧：
起始帧参考 [reference].
尾帧参考 [reference].
这是一个连续镜头，不要中途切开。

整体动作：
[Who is moving, what they are attached to, what force drives them, what emotional urgency is readable.]

镜头运动：
[time A]: [camera position + shot size + subject positions + depth hierarchy].
[time B]: [camera movement + rotation/orbit/push/pull + motion blur/wind/camera shake].
[time C]: [final angle + final frame state + hold or residual motion].

主体 / 角色形象严格要求：
[Group identity lock: body proportions, material, anatomy, costume/hair/accessories, do-not-change rules.]

[Character A]:
[reference, position, relative size, action, expression, material details, motion details, sound/dialogue role.]

[Character B]:
[reference, position, relative size, action, expression, material details, motion details.]

关键道具 / 接触物理：
[Object material, thickness, scale, deformation, tension direction, grip/contact point, foreground-to-background behavior.]

环境运动：
[Particle/debris/weather systems by direction and layer: foreground, midground, background.]

光线：
[Source, direction, rim light, bounce, color contrast, time of day/night rule.]

声音设计：
镜头 1：[sound layers].
镜头 2：[sound layers].
镜头 3：[sound layers, dialogue, music entry, sound perspective, final sound behavior].

统一负面要求：
不要 [aspect mistakes]，不要 [identity/anatomy mistakes]，不要 [wrong action]，不要 [wrong prop behavior]，不要 [wrong environment/weather direction]，不要 [wrong transition/edit]，不要 [wrong style/world].
```

### One-Take / Reference-Sequence Prompt Template

Use this when the video must stay continuous through multiple references.

```text
生成一段约 [duration] 的横屏电影视频，16:9，严格按照 [Reference 1] -> [Reference 2] -> [Reference 3] -> [Reference 4] 的顺序完成一镜到底。
这不是 [number] 个独立镜头。禁止硬切、黑场、闪白、交叉溶解、普通转场。

核心运镜逻辑：
镜头从 [start frame / facing direction] 开始，[camera behavior]. 当 [event threshold] 发生后，镜头才开始 [movement].
镜头通过 [diegetic occluder / spatial bridge / orbit / FPV pullback] 连续抵达 [next stage].
最终停在 [final frame], 保留 [residual motion].

时间线：
[time A]: [fixed/opening state].
[time B]: [event threshold and transition cover].
[time C]: [camera path, subject scale change, background change].
[time D]: [final punctuation beat and hold].

声音：
[timecoded sound perspective moving with camera].

最高优先级与负面要求：
[numbered rules for no cuts, no skipped reference, no wrong direction, no early movement, no identity drift].
```

### Granularity Rules For Video Prompts

- Use 2-4 second sub-beats inside any shot longer than 5 seconds.
- Give every important action a physical proof: contact point, pressure, deformation, recoil, resistance, impact, friction, or residue.
- For group action, assign each character to a separate path/object/position and state relative size and clarity.
- For moving cloth, rope, cable, banner, chain, hair, water, smoke, fog, debris, or particles, define direction, force, scale, and layer.
- For one-takes, state the start frame, transition mechanism, intermediate orientation, end frame, and what proves there was no cut.
- Repeat fragile identity/anatomy rules inside the shot where the model is most likely to drift.
- Sound is a parallel timeline, not an afterthought: build space, speed, tension, cut motivation, and emotional escalation through sound.
- End the prompt with grouped negatives, not scattered warnings only.

### Video Prompt QA Checklist

Before finalizing a video prompt, check:

- Does the header state duration, 16:9, sequence function, shot count or one-take rule?
- Are reference images assigned to precise roles: start frame, end frame, character, anatomy, material, environment, sound identity?
- Is each shot timecoded, with image/action/camera/sound/cut?
- If black screen is used, does it explicitly say no image, no text, no flash?
- Is every cut motivated by an action or sound peak?
- Does the longest shot have sub-time camera beats and a final frame state?
- Are character identity, anatomy, body proportions, and material locks repeated where needed?
- Does the prompt prove physical contact through deformation, tension, friction, pressure, or residue?
- Are foreground, midground, background, relative size, and depth hierarchy stated for ensemble shots?
- Are particle/weather/debris directions separated instead of generic drifting?
- Does sound change with distance, camera orientation, action, and emotional escalation?
- Are negative constraints grouped by aspect ratio, identity, action, prop, environment, transition, and style?

## 5. Shot Grammar Presets

### Wide Establishing Shot

```text
WIDE establishing shot, 16:9. [Character/subject] is positioned in [specific location], performing [readable action]. The location stretches into the background with [spatial density]. Foreground [anchor], midground [main action], background [world evidence]. Camera uses [lens/angle] to show [scale or relation]. Lighting [time/source], palette [strategy], art direction [materials/details]. Cinematic film still. No [failures].
```

### Overhead Table / Ritual / Food Shot

```text
Cinematic top-down overhead shot, 16:9, looking straight down at [surface]. [Objects] form a readable pattern. [Hands/tools/figures] enter from different frame edges, each identified by [accessory/action]. The action shows [conflict/cooperation/ritual]. Warm/cool overhead light, tactile materials, clear composition. No [failures].
```

### Back-Follow Shot

```text
Shot from behind [subject] as they move through [environment]. The back view reveals [identity/equipment]. [Companion/object] moves beside them. The space stretches ahead with [perspective and layers]. Camera follows at [distance], [lens feeling], [movement quality]. No [failures].
```

### Low-Angle Monumental Shot

```text
Camera low near [ground], foreground sharp and massive: [object/character]. Background: [architecture/sky/world] slightly softer, creating monumental scale. [Light/color/material] turn the subject into [sacred/threatening/comic] icon. No [failures].
```

### Close-Up Psychological Shot

```text
CLOSE-UP of [face/hand/object] filling the frame. Shallow depth of field isolates [detail]. [Light] reveals [emotion]. Background is [soft clue/color/shape]. The image expresses [psychological state] through [material/action/color]. No [failures].
```

### Symmetrical Ritual / Power Shot

```text
Perfectly symmetrical frontal view, 16:9. [Structure/character group] centered on a strong axis. Foreground [reflection/path/threshold], central focal point [altar/object/person], mirrored sides [architecture/figures]. [Color/light] create sacred order or institutional pressure. No [failures].
```

## 6. Translating Abstract Emotion

- 孤独 -> small figure, negative space, long lens, cool palette, distant sound.
- 压迫 -> low ceiling, top light, close framing, hard shadows, barriers.
- 神圣 -> symmetry, vertical scale, gold/white/black, slow movement, echo, ritual objects.
- 荒诞 -> serious cinematic treatment of mismatched everyday object.
- 温暖 -> side golden light, steam, wood, ceramic, soft contrast, human gesture.
- 危险 -> diagonal composition, high contrast, red accent, offscreen sound, shallow breath.
- 梦境 -> soft edges, unstable scale, floating objects, uncertain light source, slow motion.
- 记忆 -> desaturated palette, warm residue, grain, soft focus, repeated motif.

## 7. Prompt Diagnosis

Check:

- Is the visual focus clear?
- Does each detail serve identity, world, emotion, composition, or continuity?
- Is the camera position explicit?
- Are foreground/midground/background readable?
- Are light and color tied to emotion or story?
- Are materials tactile?
- Is style described as mechanisms, not only labels?
- Are negative constraints specific?

## 7A. Advanced Control Patterns From Training Layer

Use these when a prompt needs high precision:

- **Identity lock list**: preserve exact age, face, hair, costume, accessories, body type, expression, and personality.
- **Anatomy lock list**: for stylized characters, describe correct anatomy and exclude likely substitutions.
- **Color corridor lock**: name the desired hue with several precise synonyms, then exclude neighboring failure hues.
- **Physical attachment**: if fabric, cable, chain, banner, or rope connects to a body/object, name the attachment point, tension direction, folds, deformation, and visibility.
- **Material pressure realism**: show force through buckling, wrinkles, pressure marks, pulled fibers, frost/dust, or contact deformation.
- **Scale dominance**: use measurable frame language such as "spans 80-95 percent of the image width," "cropped by the top edge," "occupies the lower third."
- **Altitude proof**: show clouds, mist, distant buildings, fragments, or terrain far below the subject.
- **Opposite-motion atmosphere**: combine elements moving in conflicting directions, such as snow falling while petals/fabric rise upward.
- **Explicit layer map**: foreground, midground, background, and top/upper layer when the scene is visually dense.
- **Ensemble depth choreography**: for group action, define each subject's position, distance, apparent size, and geometric relationship; avoid flat rows unless flatness is the point.
- **Clean complexity budget**: reduce small particles, debris, micro-ornament, or background clutter by a stated amount when readability matters; protect air pockets around faces, hands, and silhouettes.
- **Divergent path control**: when multiple roads, banners, bridges, cables, or sightlines should imply separation or escape, state that they fan toward different destinations and do not converge into one object.
- **Value hierarchy map**: assign major visual layers by value/color before detail: main bright shape, clean background field, pale atmospheric layer, dark negative-space mass.
- **Distance-scaled detail**: give foreground macro texture and cropping, midground readable structure, and background haze/simplification.
- **Action camera simulation**: even in a still image, describe implied camera movement, speed, wind pressure, and viewpoint so the frame feels captured from a moving sequence.
- **Exact count mapping**: for repeated characters, props, paths, vehicles, rooms, or ritual objects, state the exact number and assign one subject to one object when merging is a likely failure.
- **Visible separation proof**: make separation legible through gaps of sky, floor, wall, water, shadow, architecture, or negative space between repeated forms.
- **Oblique camera bias**: define front-left, front-right, rear-left, or rear-right camera relation when a generic frontal/centered view would weaken staging; negate adjacent wrong views.
- **Emissive material lock**: for glowing objects, specify luminous hue, internal glow, reflective highlights, edge glow, cast light, and unwanted dull neighboring colors/materials.
- **Abstract symbol control**: for runes, glyphs, signage-like marks, interfaces, or script patterns, define whether they are readable text or non-readable abstract marks.
- **Prop-as-light-source**: when a prop is visually dominant and glowing, state how it lights faces, hands, costumes, ground, or nearby surfaces.
- **Diegetic interface foreground**: when the shot needs readable information, make the display object belong to the world through local materials, ornament, wear, refraction, light, or ritual/industrial logic.
- **Exact text lock**: for readable numbers or short text, provide the exact string, required symbols, one-display-only rule, sharp focus, centered placement, and exclusions for nearby wrong values.
- **Focus hierarchy as story hierarchy**: make the most important readable object razor sharp and push secondary narrative elements into softer focus when clarity matters.
- **Foreground information / background fate split**: place a system/result/sign in the sharp foreground and the affected character/action small and blurred behind it.
- **No-support spatial lock**: for floating or suspended scenes, explicitly remove ground, floor, altar, platform, or support plane and describe every major element as suspended.

## 7B. Advanced Video Control Patterns From Training Layer

Use these when a video prompt needs reliable temporal structure:

- **Timecoded shot blocks**: divide the video into exact time ranges and define image, action, camera, sound, and cut/transition for each block.
- **Sound-first opening**: use black screen or offscreen sound to establish space, speed, threat, or anticipation before the first image.
- **Physical cut motivation**: cut on a tactile action peak such as grip, impact, snap, collision, door slam, or fabric tightening.
- **Core camera logic upfront**: state the complete camera transformation before scene details, especially for one-takes and 180-degree turns.
- **Reference-order one-take**: if several reference images define a sequence, state the exact order and ban hard cuts/ordinary transitions.
- **Diegetic occlusion transition**: use fog, smoke, fabric, debris, darkness, water, crowd, or a passing object to cover the lens and reveal the next stage without a cut.
- **Event-threshold camera trigger**: specify what must happen before the camera begins moving, accelerating, turning, or cutting.
- **Character-axis orbit**: use a body, vehicle, tower, altar, or object as the pivot for a camera arc when screen direction must change continuously.
- **Directional proof through background change**: describe how the start background exits and the destination background enters during camera motion.
- **Axis-locked FPV reveal**: keep a subject or structure centered while the camera flies backward/forward/upward to reveal larger scale.
- **Final punctuation beat**: end a video with one precise action and sound event, then hold residual motion instead of cutting away.
- **Audio perspective motion**: sound sources should shift with camera direction and distance.

Useful video phrasings:

```text
Core camera logic: this is not a shot facing one direction throughout. The camera begins facing [A], orbits around [subject/axis], and ends facing [B].
This is not [number] separate shots. It is one continuous [FPV/drone/steadicam] trajectory following [Reference 1] -> [Reference 2] -> [Reference 3].
Camera remains completely fixed until [event threshold]. Do not move before [threshold].
[Occluder] fully covers the lens, then clears to reveal [next space/reference], with no hard cut or dissolve.
Camera locks onto [subject/axis] and flies backward, revealing [larger structure/world] while [foreground/edge elements] streak past with motion blur.
Final beat: camera stops; [object/action] happens once; [sound] cuts through the music; hold for [duration] as residual motion continues.
Sound perspective follows the camera: [source A] shifts behind while [source B] opens ahead.
```

Useful advanced phrasings:

```text
Prioritize clean cinematic composition over excessive detail; use large readable shapes and strong value separation.
Reduce [tiny particles / debris / dust / micro-ornament] by [percentage]; keep clean air pockets around [faces / hands / silhouettes].
[Subject A] is closest and largest in [foreground], [Subject B] is [left/right] midground at about [relative size], [Subject C] is far [left/right/background] and much smaller.
The subjects form a [diagonal triangle / depth wedge / vertical stack] in depth, not a flat row.
Create a value hierarchy: [bright element] as main path/focus, [saturated field] as clean background, [pale forms] as atmospheric depth, [dark area] as calm negative space.
Use fewer, larger background forms pushed into haze; do not create a dense wall of tiny ornaments.
There must be exactly [number] separate [objects], and exactly one [subject] on each [object].
Each [object] is separated by visible gaps of [sky/floor/water/shadow/negative space]; do not merge them into one shared surface.
High-angle oblique [front-left/front-right/rear-left/rear-right] view, not [straight frontal/perfectly centered/top-down] view.
The [glowing material] is [precise hue/material] with internal glow, reflective highlights, luminous edges, and cast light on [nearby surfaces]; not [dull/dirty neighboring material].
The [runes/glyphs/symbols] are abstract decorative marks, not readable language.
Use the reference as [scene/atmosphere/character/color/world/object-style] reference, but create a new composition with a changed spatial relationship.
Foreground: a gigantic [diegetic interface/object] dominates [frame region], close to camera and razor sharp; it is made of [world-native materials], not [modern device].
Display one large readable [number/text] only: "[exact string]"; crisp, centered, sharp, includes [required symbol], no other text or numbers.
[Character/action] is far behind [foreground object], very small, partially hidden, and heavily out of focus.
There is no ground, no floor, no platform, no support surface; everything is suspended in [sky/void/space].
No [wrong text/value], no missing [symbol], no duplicated displays, no particles covering the readable information.
```

## 8. Negative Constraints

Use specific exclusions:

```text
No readable text except [exact short text].
No extra characters.
No modern objects.
No rain.
No fish.
No bridges.
No wide stone paths.
No watermarks.
No blurry faces.
No inconsistent costume.
```

Do not rely only on generic `bad quality` constraints.
