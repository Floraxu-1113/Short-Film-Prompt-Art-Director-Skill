# Training Sample Layer

Use this file when comparing or evolving prompt-writing methods from user-provided `训练素材`. These samples are iterative evidence, not permanent foundation rules. They may be merged, corrected, or superseded by later training samples, but they must not overwrite the foundation knowledge layer or foundation prompt layer.

## T1 Low-Angle Folk Deity Under Giant Void Wreath

Type: `训练素材`

Core structure:

- Reference roles are sharply separated: one image supplies scene/content composition; another supplies character identity.
- The prompt explicitly says what not to inherit from the scene reference: color grade, scale, fire feeling, flat layering.
- Shot is defined as horizontal 16:9, monumental low-angle medium close-up.
- Character identity is locked with age, face, hair, glasses, hat, apron, blouse, body shape, and expression.
- Composition is arranged by vertical pressure: character low in frame, giant ritual/void object above, ring cropped by top edge.
- Color is controlled through affirmative target colors and extensive exclusions for neighboring unwanted hues.
- Physical connection is specified: golden banners attach visibly to waist/apron and are pulled upward into the void.
- Motion is contradictory: petals and banners rise upward while snow falls downward.
- Layering is named explicitly: foreground petals/fabric, midground character, background snow/shrine fragments, top-layer giant wreath.
- Negative constraints target scale, color drift, wrong camera, identity drift, attachment errors, and unwanted genre leakage.

Transferable methods:

- **Reference inheritance control**: when a reference has useful content but wrong color/scale/style, explicitly state what to inherit and what not to inherit.
- **Dominant overhead threat**: place an oversized object above the subject, cropped by the frame, to create sacred pressure and oppressive scale.
- **Visible physical attachment**: if an object must relate to the character, describe attachment points, tension, folds, and direction of force.
- **Color corridor locking**: define the desired hue with several positive synonyms, then exclude adjacent failure hues.
- **Opposite-motion atmosphere**: snow falling downward + petals/fabric pulled upward creates dreamlike ritual physics.
- **Tender-oppressive contrast**: combine benevolent face/expression with overwhelming sacred structure.

Prompt grammar additions:

```text
Use Image A only for [content/composition], not for [color/style/scale].
Use Image B as strict character identity reference; preserve [identity lock list].
[Oversized ritual object] spans [percentage] of frame width, cropped by [edge], physically pressing toward [subject].
[Material element] is visibly attached to [body part/clothing point], pulled toward [force source], with folds, tension, frayed edges, and pressure.
Desired color: [precise hue synonyms]. Avoid: [neighboring hue failures].
```

## T2 High-Angle Close-Up Climbing on Suspended Prayer Banner

Type: `训练素材`

Core structure:

- Reference roles are split into primary character identity and material/world reference.
- Shot is horizontal 16:9 cinematic close-up, high-angle from above at 45-60 degrees.
- The prompt defines what the shot is and is not: face-focused climbing close-up, not full body.
- The action is physically specific: character crawls upward along a suspended fabric path high above the world.
- Character identity is locked through creature body, face, glasses, hair, headdress, horns, decorations, paws, and personality.
- Anatomy constraints are extremely precise: paws are rounded creature paws, not human hands, not claws.
- Material interaction is described through grip pressure, fabric buckling, wrinkles, tension, pulled threads, frost, and macro detail.
- Space is proven through a vast drop below: clouds, mist, white temple fragments, palace forms far beneath.
- Composition uses diagonal banner as both action path and visual line.
- Layering is explicit: foreground paw/fibers/petals/snow, midground face and upper torso, lower background clouds/temples, upper red sky.
- Negative constraints target anatomy drift, camera drift, shot-size drift, support-surface mistakes, expression drift, and missing hands.

Transferable methods:

- **Action-path object**: make one prop serve as both physical path, diagonal composition line, and story danger.
- **Anatomy lock through negation**: for stylized characters, describe correct anatomy and exclude common AI substitutions in detail.
- **Material pressure realism**: show force through deformation: buckling cloth, pressure marks, wrinkles, tension, pulled fibers.
- **Altitude proof**: make height legible by showing distant clouds/architecture below, not merely saying "high in the sky."
- **Face plus hand/paw close-up**: combine emotional face focus with tactile gripping detail to make action and psychology read together.
- **Dangerous blessing tone**: sacred beauty and physical danger can coexist through red sky, gold fabric, white temple fragments, snow, and determined expression.

Prompt grammar additions:

```text
This is a [face-focused/action-focused] close-up, not [full body/distant/portrait].
[Prop/path] stretches diagonally from [foreground] to [background], suspended in open air, bending under [character]'s weight.
[Character anatomy] must be [correct stylized anatomy], with [specific parts]; no [common anatomy failures].
[Grip/contact] deforms [material] with pressure marks, wrinkles, buckling, tension, frost, and pulled fibers.
Show a vast drop below: [clouds/mist/distant architecture/debris] far beneath [subject].
```

## T3 High-Angle Ensemble Chase on Diverging Suspended Fabric Paths

Type: `训练素材`

Core structure:

- Reference roles are separated into strict character-design references and world/material references.
- Shot is defined as horizontal 16:9 surreal cinematic fantasy action wide / medium-long shot.
- Camera is highly specific: high-angle overhead chase-camera, above and slightly in front of the characters, looking down at 55-70 degrees while flying backward.
- The prompt first blocks a likely wrong composition: no central portal/vortex, and the path ends must not converge into one point.
- Composition prioritizes clarity over detail: large readable shapes, strong value separation, and reduced particle density.
- Multi-character staging is arranged by extreme apparent-size hierarchy: nearest/large foreground figure, smaller left midground figure, much smaller far-background figure.
- A diagonal depth triangle replaces a flat row, turning the ensemble into spatial choreography.
- Value hierarchy is stated as a map: bright path objects, saturated sky field, pale depth layer, dark far-below negative-space mass.
- Material paths are scaled by distance: cropped macro foreground fabric, narrower midground fabric, thinner far fabric in atmospheric haze.
- Each character has individual identity/material locks while sharing a group anatomy lock.
- Background architecture is deliberately simplified: fewer, larger, farther, hazier forms instead of a dense ornament wall.
- Atmospheric motion is directional and selective: particles move upward/diagonal, foreground particles can blur, but faces and silhouettes must remain clear.

Transferable methods:

- **Ensemble depth choreography**: define each character's frame position, distance, apparent size, and role in the depth triangle so a group action does not become a flat lineup.
- **Clean complexity budget**: when a scene is inherently ornate, explicitly reduce small particles/debris and protect air pockets around faces, hands, and silhouettes.
- **Divergent path control**: if multiple paths should imply escape, pursuit, or separation, state that they fan toward different destinations and do not converge into a single vanishing object.
- **Value hierarchy map**: assign each major layer a value/color function before adding details: main bright paths, clean saturated background, pale haze layer, dark negative-space depth mass.
- **Distance-scaled material detail**: foreground receives macro texture and cropping; midground keeps readable structure; far elements thin into haze.
- **Character-specific locks inside group locks**: give each ensemble member a unique identity/material/expression lock, then add one shared anatomy/proportion rule for the whole group.
- **Background simplification by scale**: replace many tiny decorative forms with fewer larger silhouettes pushed into haze when the main action needs clarity.
- **Action camera simulation**: describe the camera's implied movement and pressure even in a still image, so the frame feels like a captured moment from a chase.

Prompt grammar additions:

```text
High-angle overhead chase-camera view, camera above and slightly in front of [group], looking down at [degree range], as if flying backward at high speed.
The [multiple paths] fan outward toward separate distant destinations: [destination A], [destination B], [destination C]. They do not converge into one point.
Prioritize clean cinematic composition over excessive detail: reduce [particles/debris] by [percentage], keep clear air pockets around [faces/hands/silhouettes].
[Character A] is closest/largest in [foreground position]; [Character B] is [side] midground at about [relative size]; [Character C] is [side] far midground/background, much smaller.
Create a value hierarchy: [bright layer] as main paths, [saturated color field] as clean background, [pale layer] as atmospheric depth, [dark layer] as negative-space mass far below.
Foreground [material/path] is massive and cropped with macro texture; midground [material/path] is narrower; far [material/path] thins into atmospheric haze.
Use fewer, larger [background forms], pushed farther into haze; do not create a dense wall of tiny ornaments behind the subjects.
```

## T4 Oblique Ensemble Chase With One-to-One Glowing Path Assignment

Type: `训练素材`

Relationship to earlier training samples: this is a precision refinement of T3. It keeps the high-angle ensemble chase structure, but strengthens count control, path separation, camera-side bias, emissive material language, and one-to-one character/path mapping.

Core structure:

- Reference roles remain split between strict character-design references and world/material references.
- Shot is horizontal 16:9 surreal cinematic fantasy action wide / medium-long shot.
- Camera is no longer only "high-angle"; it is an oblique overhead chase-camera from the characters' front-left side.
- The prompt uses negative camera constraints to prevent drift: not straight frontal, not perfectly centered overhead.
- Exact quantity and assignment are stated early: exactly three separate paths, exactly one character on each path.
- Each character/path relationship is named individually: foreground center path, left midground path, right far path.
- Separation is proven through visible gaps of sky, cloud, ocean, or ruins between paths.
- Merge failures are explicitly blocked: do not merge paths into one road, do not place two characters on one path.
- The gold material is controlled through positive luminous vocabulary and negative color/material exclusions.
- Decorative symbols are allowed as abstract glowing marks, but forbidden as readable language.
- The path prop becomes a graphic light source: glowing paths are the brightest shapes and reflect warm light onto characters.
- Existing T3 rules remain: diverging destinations, clean complexity, depth triangle, stylized anatomy locks, altitude proof, and far-below negative-space ocean.

Transferable methods:

- **Exact count mapping**: when AI tends to merge repeated objects, state exact counts and one-to-one assignments near the beginning of the prompt.
- **Visible separation proof**: prove object separation by describing negative gaps between them, not just by saying "separate."
- **Merge-prevention constraints**: explicitly forbid common merge errors such as multiple characters sharing one path or several paths becoming one wide road.
- **Oblique camera bias**: if the angle must not become generic, define the camera's side/front relationship and negate nearby wrong views.
- **Emissive material lock**: for glowing objects, define hue, reflectivity, internal glow, highlight behavior, and what dull/dirty neighboring materials to avoid.
- **Abstract symbol control**: when using runes, glyphs, signage, or marks, state whether they are readable language or non-readable decorative symbols.
- **Prop-as-light-source**: turn a major object into motivated lighting by saying it is the brightest graphic path and casts colored reflections onto nearby bodies and surfaces.

Prompt grammar additions:

```text
There must be exactly [number] separate [objects], and exactly one [subject] on each [object].
[Subject A] is alone on [object A]; [Subject B] is alone on [object B]; [Subject C] is alone on [object C].
Each [object] is its own separate path, with visible gaps of [sky/cloud/water/architecture/negative space] between them.
Do not merge the [objects] into one wide [road/surface]; do not place two [subjects] on one [object].
High-angle oblique overhead chase-camera from the [front-left/front-right/rear-left] side; not [wrong adjacent view], not [wrong centered view].
The [material] is [precise luminous hue/material], with [internal glow/highlights/reflective thread]. It is not [dull neighboring material/color failures].
The [symbols/runes/glyphs] are abstract decorative marks, not readable language.
[Glowing object] is the brightest graphic shape in the image, casting [warm/cool/color] reflections onto [nearby subjects/surfaces].
```

## T5 Sacred Interface Foreground With Tiny Defocused Figure

Type: `训练素材`

Core structure:

- A single uploaded image is assigned multiple reference roles: scene, atmosphere, character, color, world, and object-design style.
- The prompt explicitly asks for a new composition and changed spatial relationship rather than copying the reference layout.
- Shot is horizontal 16:9, cinematic very wide, low-angle, floating in midair.
- Spatial rule is established early: no ground, floor, altar, platform, or support plane; everything is suspended.
- Foreground is dominated by one huge diegetic interface object that occupies the lower half / center foreground.
- The foreground object is built through material specificity: transparent beveled crystal, frosted edges, internal refraction, cracks, snow crystals, antique-gold filigree.
- The object is defined by genre translation: sacred ritual technology, not a modern screen.
- A single exact readable number is the sharpest visual priority, with exact string, symbol requirement, typography, glow, center placement, and no other text/numbers.
- The character is intentionally small, partially hidden, and out of focus behind the foreground object.
- Background action remains narratively active: the small blurred figure is being pulled toward an upper void by visible banners and atmospheric debris.
- Depth hierarchy is extreme: razor-sharp foreground interface and text; soft character, void, banners, particles, ruins, and clouds.
- Lower background fragments are tightly limited in size and function: prove altitude and scale without becoming a ground plane.
- Negative constraints target support-surface errors, wrong focus, wrong scale, modern-device drift, text/number mistakes, duplicated displays, and obscured digits.

Transferable methods:

- **Diegetic interface foreground**: make an information display feel native to the world by translating it into local materials, ornament, light, and ritual logic instead of using a modern screen.
- **Exact readable text lock**: for numbers or short text, specify the exact string, sharpness, centered placement, symbol inclusion, and "no other text/numbers."
- **Focus hierarchy as story hierarchy**: decide what the viewer must read first, then force all secondary narrative elements into softer focus.
- **Foreground information / background fate split**: put the objective system/result in sharp foreground while the character's body and danger remain small, blurred, and behind it.
- **Scale by area percentage**: control a character's importance or vulnerability by limiting their frame area, not just saying "small."
- **No-support spatial lock**: for suspended/floating worlds, repeat the absence of ground/floor/platform and describe all elements as floating.
- **Reference recomposition**: use a source image for world and atmosphere while explicitly changing the spatial relationship.
- **Text protection constraints**: block particles, petals, snow, haze, extra displays, wrong symbols, and neighboring wrong values from interfering with readable information.

Prompt grammar additions:

```text
Use the reference as [scene/atmosphere/character/color/world/object-style] reference, but create a new composition with a changed spatial relationship.
There is no ground, no floor, no platform, no support surface; every major element is suspended in [sky/void/water/space].
Foreground: a gigantic [diegetic interface/object] dominates [frame region], occupying [percentage/half] of the image, close to camera and razor sharp.
It is made of [world-native materials], with [edges/refraction/ornament/wear/light behavior]; it should feel like [local ritual/industrial/organic technology], not [modern device].
Display one large readable [number/text] only: "[exact string]". It is crisp, centered, sharp, includes [required symbol], and no other text or numbers appear.
[Character] is far behind [foreground object], very small, occupying only [percentage] of the frame, heavily out of focus and partially hidden.
The image should clearly read as: [sharp foreground information object] in front, [tiny blurred character/action] behind, [force/threat/world element] above or beyond.
No [wrong text/value], no missing [symbol], no extra text, no duplicated displays, no particles covering the readable information.
```

## Current Training-Layer Rules Added From T1-T5

These are provisional but useful until contradicted by later training samples:

- Use **positive inheritance + negative inheritance** when a reference image is useful in one dimension but harmful in another.
- Lock difficult colors with a **target hue corridor**: desired hue family plus explicit exclusions of nearby failure hues.
- For stylized recurring characters, use **identity lock lists** and **anatomy lock lists**.
- Make invisible forces visible through **attachment, tension, deformation, pull direction, and material response**.
- Use **explicit layer maps** when the prompt requires complex depth and motion.
- To show scale, define measurable dominance: frame percentage, cropping, relative position, and distance relationship.
- To show altitude, include ground/cloud/architecture far below.
- Use negative constraints to prevent the model from solving an action incorrectly, such as attaching a suspended object to a wall or replacing stylized paws with human hands.
- For ensemble action, use **depth choreography**: specify each character's position, apparent size, distance, and group geometry.
- Protect readability with a **clean complexity budget**: reduce noisy particles, simplify background ornaments, and preserve clear air around faces/hands/silhouettes.
- Use **value hierarchy maps** before detail lists so major shapes read first.
- For multiple paths, use **divergent path control** when the intended story is separation/escape rather than convergence into one destination.
- Scale material description by distance: macro/cropped foreground, readable midground, hazy far layer.
- When repeated subjects/objects are likely to merge, use **exact count mapping** plus one-to-one assignments.
- Prove separation with **visible negative gaps** between repeated forms.
- Define difficult camera angles with **positive side-bias + negative adjacent views**.
- For glowing props or paths, use **emissive material locks** and make them motivated light sources.
- For runes/glyphs/text-like marks, specify **abstract non-readable symbols** unless readable text is required.
- Use **diegetic interface foregrounds** when a prompt needs readable information without breaking the world style.
- For readable numbers/text, use **exact text locks**: exact string, required symbol, one display only, sharp focus, no extra text.
- Use **focus hierarchy as story hierarchy**: foreground information can be sharp while the character/story danger remains small and blurred behind it.
- For floating/suspended scenes, use **no-support spatial locks** and limit background fragments so they prove altitude without becoming a ground plane.
