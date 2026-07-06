# 视觉分析与画面诊断

Use when analyzing film frames, storyboards, AI images, AI videos, concept art, reference images, or generated outputs.

## 1. Diagnosis Order

Analyze in this order:

1. Narrative function: what does the frame need to communicate?
2. Viewer attention: where does the eye go first, second, third?
3. Camera: shot size, angle, viewpoint, focal length, depth.
4. Composition: balance, lines, foreground/midground/background, focus.
5. Mise-en-scene: actor blocking, object placement, spatial power.
6. Light: source, direction, quality, contrast, motivated logic.
7. Color: palette, saturation, value, accent, emotional logic.
8. Art direction: costume, prop, material, worldbuilding, consistency.
9. Sound/video rhythm if relevant.
10. AI-specific failures and prompt fixes.

## 2. Frame Diagnosis Questions

- What story information is visible?
- Is the subject readable at thumbnail size?
- Does the frame have a clear hierarchy?
- Does the shot size match the story need?
- Does the angle express the right power/psychology?
- Is the space legible?
- Do props and surfaces prove the world exists?
- Does light have a believable or expressive source?
- Does color have a system, or is it random?
- Are style, material, and cultural signs consistent?
- What would the next shot logically be?

## 3. Common Problems and Fixes

### Problem: Pretty but narratively empty

Fix:

- Add action, relationship, obstacle, or reveal.
- Add one story-specific prop or environmental clue.
- Define whose viewpoint the camera follows.

### Problem: Too many details, no focus

Fix:

- Create one accent color.
- Put key element in brightest/sharpest/highest-contrast area.
- Reduce background detail or move it into soft focus.
- Use foreground framing to guide the eye.

### Problem: Wrong emotional tone

Fix:

- Adjust shot size and angle first.
- Then adjust light contrast and palette.
- Then adjust materials and sound cues.

### Problem: AI image lacks world credibility

Fix:

- Add use traces, weathering, repair, local signage/symbols, practical objects.
- Make object clusters functional, not decorative.
- Define material logic and era/technology level.

### Problem: Character inconsistent

Fix:

- Lock silhouette, hairstyle, costume structure, palette, key prop.
- Allow only state changes: wet/damaged/dusty/tired/bloodied/ceremonial.

### Problem: Shot cannot cut with previous shot

Fix:

- Match screen direction, axis, light direction, color rule, object continuity.
- Use a transition bridge: action, eyeline, color, shape, sound, or empty shot.

## 4. AI Image Diagnosis Checklist

```markdown
## AI 画面诊断
- 必备元素是否完整：
- 主体是否一眼可读：
- 动作/关系是否清楚：
- 景别与角度是否服务叙事：
- 前中后景是否有层次：
- 光源是否合理：
- 色彩是否有主次：
- 材质是否可信：
- 细节是否服务世界观：
- 风格是否统一：
- 负面约束是否需要加强：
- 下一版 prompt 修改：
```

## 5. Video Diagnosis Checklist

```markdown
## AI 视频镜头诊断
- 起始画面是否清楚：
- 结束画面是否有变化：
- 摄影机运动是否有叙事理由：
- 主体动作是否连续：
- 次级运动是否可信：
- 光线/色彩是否跳变：
- 空间方向是否稳定：
- 角色造型是否漂移：
- 节奏是否匹配情绪：
- 声音/动作/画面是否协同：
- 下一版 video prompt 修改：
```

## 6. Prompt Rewrite Method

When rewriting a failed prompt:

1. Preserve user must-have content.
2. Name the failure precisely.
3. Add camera and composition constraints.
4. Add material/light/color hierarchy.
5. Remove non-serving detail.
6. Add specific negative constraints.
7. If video, add start/end frames and motion timing.

## 7. Analysis Output Format

```markdown
**画面诊断**
...

**问题定位**
- 构图：
- 镜头：
- 光线：
- 色彩：
- 美术：
- AI 生成：

**修改方向**
- ...

**改写 Prompt**
```text
...
```
```

