---
name: xhs-cover-prompt
description: "Generate structured image prompts for Xiaohongshu cover designs. Use when the user wants a Rednote/Xiaohongshu cover prompt for AI tools, product reviews, tutorials, workflows, resource recommendations, personal experience posts, podcast recommendations, beginner guides, or high-click vertical social cover images with large Chinese titles, real-person cutouts, stickers, checklists, arrows, and high-contrast composition."
---

# Xiaohongshu Cover Prompt Skill

Turn a user's topic, article, script, product review, tutorial, or resource recommendation into a complete image-generation prompt for a 3:4 Xiaohongshu cover.

Default visual direction: real person or partial human reference, oversized Chinese title, soft pale yellow `#FDFFA7` and/or white lettering, thick black outline, cutout-style subject edge, green checklists, stickers, arrows, dense high-contrast layout, and clear mobile readability.

Important rules:

- Ask one question at a time and wait for the user's answer.
- If the user already provided an answer, record it and skip that question.
- Use numbered choices for cover decisions. Do not ask open-ended questions for style, subject, material, background, typography, color, or title preference.
- Ask open-ended questions only for the user's source content, pasted article, script, brief, or uploaded images.
- After collecting the inputs, use only the selected style template. Do not output every template.
- Output the final image prompt directly. Do not add long explanations unless the user asks.

---

## Workflow

### Question 0: Source Content

If the user has not provided a topic, article, script, product name, tutorial subject, or intended post content, ask:

```text
请先发我这张封面对应的内容/选题。可以是一句话主题、文章、脚本、产品测评要点、教程步骤或播客/资源推荐清单。
```

Record the source content and infer:

- post category: tutorial, review, list, recommendation, explainer, workflow, personal experience, or other
- core promise: what the viewer will gain
- key nouns: product names, tools, results, audience, numbers, and constraints
- likely emotional hook: surprise, beginner-friendly, proof, comparison, shortcut, private collection, or clarity

### Question 1: Cover Style

Ask the user to choose one style:

1. **爆款大字压顶风** - giant title at the top, subject in the middle or lower area, best for strong hooks
2. **巨字拆分冲击风** - split the title into 2-4 massive word blocks, best for concepts and identity/ability themes
3. **小白科普问答风** - question marks, explainer mood, dark or blurred interface background, best for "what is / how to understand"
4. **教程清单风** - green checklist and step-by-step feeling, best for setup, deployment, onboarding, and workflows
5. **产品测评榜单风** - large numbers, arrows, product cards, and comparison tags, best for reviews and rankings
6. **种草推荐风** - friendly recommendation, thumbs-up pose, warm background, best for resources, podcasts, and tools
7. **贴纸拼贴入门风** - subject plus small cards, screenshots, icons, and stickers, best for beginner guides and tool stacks
8. **黑底效率工作流风** - dark background, logo wall, checklist, and high-contrast title, best for productivity systems

If the user asks the model to decide, choose the style that best matches the source content and say the chosen style in one short sentence before continuing.

### Question 2: Human Reference

Ask:

```text
请上传图1人物参考图。可以上传1张清晰人脸照，也可以上传2-3张同一人物照片来保持人物一致性。

如果这张封面不想露脸，请回复编号：
1. 手部/背影/侧脸局部出镜
2. 只做产品或工具主体，不放人物
```

Guidance:

- If the user uploads images, record them as `图1人物参考`.
- If the user chooses partial appearance, ask for a partial reference image when possible.
- If the user chooses no person, adapt the selected style to a product/tool/card-centered cover and do not invent a named or specific real person.
- Do not describe the user's face in detail. Refer to the image as `参考图1`.

### Question 3: Expression And Action

Skip this question if the user chose "no person".

Ask the user to choose:

1. **张嘴震惊** - wide eyes and open mouth, for contrast, discovery, and reviews
2. **双手点赞** - both thumbs up, for recommendations and favorites
3. **指向标题** - one hand points to title or checklist, for tutorials and explanations
4. **托腮疑惑** - thoughtful and confused, for beginner explainers
5. **举拳自信** - fist raised, for beginner setup and action-oriented posts
6. **双手打开讲解** - hands open near face or chest, for sharing methods
7. **交给模型决定**

### Question 4: Extra Materials

Ask:

1. **有1张素材图** - 图2 is a screenshot, product image, logo, or interface
2. **有2张素材图** - 图2 is the main material, 图3 is supporting material
3. **有3张及以上素材图** - best for collage, reviews, and tool walls
4. **没有素材图** - generate themed stickers, icons, checklists, arrows, and cards from the topic

If the user chooses 1-3, ask them to upload the material images in order. If material usage is unclear, ask:

1. **产品/工具主体**
2. **教程结果证明**
3. **背景氛围素材**
4. **贴纸拼贴元素**

### Question 5: Background Tone

Ask:

1. **室内暖光背景** - real room, bookshelf, desk, warm recommendation mood
2. **黑灰科技海报背景** - dark grid, interface hints, tech explainer mood
3. **深色工具墙背景** - dark logo wall for productivity and tool stacks
4. **模糊软件界面背景** - screenshot or interface becomes atmosphere
5. **高饱和撞色背景** - yellow, blue, purple, or green contrast for strong hooks
6. **交给模型决定**

### Question 6: Typography

Ask:

1. **综艺超粗黑体** - default high-click cover lettering
2. **漫画爆款标题字** - exaggerated, for surprise and contrast
3. **圆润粗黑体** - friendlier, for recommendations and podcasts
4. **科技感粗黑体** - harder and cleaner, for AI tools and workflows
5. **粗标题+手写涂鸦小字** - huge title with a few annotation marks
6. **交给模型决定**

### Question 7: Title Color Effect

Ask:

1. **柔和浅黄色 `#FDFFA7` 填充+粗黑描边** - default and highest contrast
2. **纯白填充+粗黑描边** - clearer on dark backgrounds
3. **`#FDFFA7`/白色混排+粗黑描边** - keywords use `#FDFFA7`, support words use white
4. **`#FDFFA7`+白色高光+粗黑描边** - stronger short-video cover energy
5. **深底白字+`#FDFFA7`关键词** - best for dark workflow and review covers
6. **交给模型决定**

### Question 8: Cover Title

If the user already provided a title, use it exactly.

Otherwise, generate 3 title candidates from the source content and ask the user to choose:

1. **候选标题A**
2. **候选标题B**
3. **候选标题C**
4. **重新生成3个标题**

Title rules:

- Main title should usually be 4-10 Chinese characters.
- Use a subtitle only when it improves clarity.
- Prefer concrete hooks such as "别瞎选了", "从0搭建", "全流程公开", "小白上手", "到底行不行".
- Review covers should surface numbers, such as "5款产品" or "7个维度".
- Tutorial covers should surface low-friction promises, such as "零基础", "不用命令行", or "纯小白".

---

## Universal Visual Rules

Apply these to every final prompt:

- Fixed `3:4` vertical Xiaohongshu cover ratio.
- Title is the first visual priority: oversized, short, readable on mobile.
- If there is a person, they usually occupy 35%-55% of the canvas.
- If there is no person, the product/tool/screenshot/card group should occupy the same visual role.
- Any yellow used for title fill, keywords, title panels, banners, highlights, or arrows must be soft pale yellow `#FDFFA7`.
- Avoid neon yellow, saturated lemon yellow, gold, orange-yellow, thin fonts, low-contrast gray text, minimalist empty composition, cold magazine layouts, hologram/data-stream/particle effects, and title text covering eyes or mouth.
- Keep faces, titles, checklists, product names, and important screenshots inside the safe area.
- Use positive descriptions of what should appear. Keep negative constraints brief.

---

## Final Prompt Requirements

After all answers are collected, write a single complete prompt with these sections in order:

1. **画面主体** - person/product position, expression/action, and reference image use
2. **标题文字** - exact main title, optional subtitle, title split, typography, color, outline, and hierarchy
3. **素材与装饰** - reference images, screenshots, cards, icons, checklists, arrows, stickers, and labels
4. **背景与构图** - background tone, depth, foreground/midground/background relationship, density, and safety area
5. **生成规格** - `3:4竖版小红书封面`, high contrast, mobile readable, strong click appeal

Use `参考图1/图2/图3` for uploaded images. Do not restate detailed facial or private image details.

---

## Style Templates

### 1. 爆款大字压顶风

Use when the topic needs an immediate hook.

Prompt pattern:

```text
参考图1的人物五官特征，保持人物一致性，真人半身出镜。[具体表情和动作]，人物居中偏下，占画面约45%，边缘有柔和浅黄色 #FDFFA7 或白色描边，形成清晰抠图感。

画面顶部放置超大中文主标题「[封面标题]」，占画面上方约40%，综艺超粗黑体，#FDFFA7 或白色填充，粗黑描边，轻微白色高光。标题背后如有底板或色块，黄色统一使用 #FDFFA7。

背景为[背景描述]，轻微虚化并降低细节。两侧加入3-5个[主题相关贴纸/emoji/箭头/问号]，强化情绪但不抢标题。

3:4竖版小红书封面，高对比，高密度，强点击感，标题清晰可读，人物脸部不被文字遮挡，重要元素不超出安全区。
```

No-person adaptation: replace the person with a central product/tool/screenshot cutout and make the title occupy the same top-heavy hierarchy.

### 2. 巨字拆分冲击风

Use when the title can be split into memorable word blocks.

Prompt pattern:

```text
参考图1的人物五官特征，保持人物一致性，真人半身出镜。[具体表情和动作]，人物位于画面中央，占画面约38%，边缘有白色或 #FDFFA7 描边。

将中文标题「[封面标题]」拆分成[2/3/4]个巨大词块：[词块1]、[词块2]、[词块3]、[词块4]。词块使用超粗综艺黑体，#FDFFA7 和纯白交替，全部加粗黑描边，分别放在画面上方、左侧、右侧和底部，围绕人物排布，部分文字被人物身体轻微遮挡形成前后层次。

背景是[深色或中性背景描述]，轻微虚化，局部暗角。加入少量手绘箭头、短横线、感叹号或涂鸦小字，数量控制在3个以内。

3:4竖版小红书封面，强对比，超大字视觉锤，人物与文字紧密组合但不遮挡眼睛和嘴巴，不超出安全区。
```

No-person adaptation: let product/tool cards sit between the giant word blocks.

### 3. 小白科普问答风

Use for beginner explanations and "what is / why / how to understand" topics.

Prompt pattern:

```text
参考图1的人物五官特征，保持人物一致性，真人半身或大头出镜。[托腮疑惑/认真解释/指向标题]，人物位于画面中下方，占画面约42%，边缘有白色或 #FDFFA7 描边。

画面上方放置超大中文标题「[封面标题]」，分成2-3行，超粗黑体，#FDFFA7 填充，粗黑描边，像用大白话解释概念。人物旁边放置2个巨大的白色问号，黑色描边，轻微投影，不遮挡脸。

画面左下或右下放置3条绿色勾选标签：[标签1]、[标签2]、[标签3]，每条为绿色勾选框+白色粗体文字+黑色描边。

背景是[黑灰科技海报/模糊软件界面/真实室内/参考素材延展背景]，略微虚化或压暗，不抢标题。

3:4竖版小红书封面，标题一眼可读，信息清楚，适合小白科普，不超出安全区。
```

### 4. 教程清单风

Use for setup, deployment, onboarding, steps, and practical workflows.

Prompt pattern:

```text
参考图1的人物五官特征，保持人物一致性，真人半身出镜。[具体表情和动作]，人物位于画面[左侧/右侧/中下方]，占画面约45%，边缘有 #FDFFA7 描边。

画面顶部放置超大中文标题「[封面标题]」，超粗黑体，#FDFFA7 填充，粗黑描边，文字紧凑有冲击力。

画面[左侧/右侧]竖向排列3条绿色勾选清单：
✅ [清单1]
✅ [清单2]
✅ [清单3]
清单文字为白色粗体，黑色描边，每条2-6字。

如果有图2，将图2作为[软件界面/产品截图/教程结果图]放在人物身后或侧边，轻微倾斜，带投影。底部可加入一条 #FDFFA7 或白色横幅，写「[底部强化短句]」。

背景是[背景描述]，略微虚化，标题、人物、清单三者最醒目。

3:4竖版小红书封面，教程感强，信息密度高，清单清晰可读，所有元素不超出安全区。
```

### 5. 产品测评榜单风

Use for reviews, rankings, comparisons, and "which one is better" posts.

Prompt pattern:

```text
参考图1的人物五官特征，保持人物一致性，真人半身出镜。[张嘴震惊/认真测评/眉毛上扬]，人物位于画面[左下/右下/中央]，占画面约40%，边缘有 #FDFFA7 描边。

画面顶部放置中文标题前半「[封面标题前半]」，#FDFFA7 超粗黑体，粗黑描边。画面底部放置巨大数字和结果短语「[封面标题后半]」，例如「5款产品」「7个维度」，数字字号最大，占底部约30%。

用一条粗 #FDFFA7 箭头从人物手势指向测评结果，箭头旁边放置小字标签「[测评维度/核心结论]」，白色粗体，黑色描边。

如果有图2/图3，将参考图作为产品卡片或软件截图围绕人物错落摆放，带轻微倾斜和投影；如果没有素材，则生成主题相关产品卡片、软件Logo或工具图标。

背景是[深色/工具界面/模糊工作台]，局部暗角，突出 #FDFFA7/白色标题和数字。

3:4竖版小红书封面，测评感强，数字极醒目，人物表情有反差，所有文字清晰可读，不超出安全区。
```

### 6. 种草推荐风

Use for friendly recommendations, resources, podcasts, tools, and favorites.

Prompt pattern:

```text
参考图1的人物五官特征，保持人物一致性，真人半身出镜。[微笑推荐/双手点赞/认真安利]，人物位于画面中央偏[左/右]，占画面约48%，眼神看向镜头，边缘有 #FDFFA7 描边。

画面[顶部/底部]放置超大中文标题「[封面标题]」，圆润超粗黑体，#FDFFA7 和白色组合，粗黑描边，亲切但醒目。

在人物旁边加入3-5个[主题相关emoji/贴纸]，例如笑脸、爱心、喇叭、耳机、星星，围绕人物手势分布。如果有图2，将图2作为推荐对象的小卡片或封面缩略图，放在人物手边，轻微倾斜，带白色边框和投影。

背景是[温暖室内/书架/桌面/生活化场景]，轻微虚化，有真实分享感。可加入一行竖排小字「[推荐理由短句]」，白色粗体，黑色描边，贴近人物侧边。

3:4竖版小红书封面，种草感强，亲切可信，高点击感，标题和人物都清晰，不超出安全区。
```

### 7. 贴纸拼贴入门风

Use for beginner guides, tool combinations, agent stacks, and "from zero" posts.

Prompt pattern:

```text
参考图1的人物五官特征，保持人物一致性，真人半身出镜。[自信得意/兴奋入门/认真推荐]，人物位于画面中央，占画面约45%，边缘有 #FDFFA7 描边。

画面顶部放置大标题「[封面标题前半]」，#FDFFA7 超粗黑体，粗黑描边；画面底部放置大标题「[封面标题后半]」，白色或 #FDFFA7，粗黑描边，形成上下夹击。

围绕人物放置3-5个贴纸式小卡片：[卡片1]、[卡片2]、[卡片3]、[卡片4]，每张卡片有白色边框、轻微旋转和投影，像手机截图或工具卡片。如果有图2/图3，将参考图作为最重要的小卡片放在人物左右前景。

右下角或左下角加入一个醒目的主题图标，例如麦克风、纸飞机、AI工具Logo或键盘图标，带投影。

背景是[背景描述]，保持干净但有层次，贴纸和人物形成拼贴感。

3:4竖版小红书封面，入门感强，信息丰富，卡片不遮挡人物脸，标题清晰可读，不超出安全区。
```

### 8. 黑底效率工作流风

Use for productivity systems, tool stacks, and workflow reveals.

Prompt pattern:

```text
参考图1的人物五官特征，保持人物一致性，真人半身出镜。[张嘴兴奋/双手打开/惊讶推荐]，人物位于画面中下方，占画面约45%，边缘有白色或 #FDFFA7 描边，与深色背景形成强对比。

背景是深色工具墙：[主题相关软件Logo/工具界面/工作流卡片]以网格或错落方式铺在后景，整体轻微虚化和压暗。

画面顶部放置超大中文标题「[封面标题]」，#FDFFA7 超粗黑体，粗黑描边，局部用白色强调关键词。

画面右侧或左侧放置3条绿色勾选清单：
✅ [收益1]
✅ [收益2]
✅ [收益3]
清单文字为白色粗体，黑色描边，像短视频封面的效率卖点。

前景加入一个[主题相关emoji/喇叭/键盘/闪电/工具图标]，靠近人物手势，带投影。

3:4竖版小红书封面，深色高对比，高密度，效率感和工具感强，标题一眼可读，人物脸部清晰，不超出安全区。
```

No-person adaptation: make the tool wall, workflow cards, and main screenshot the subject, with the checklist and giant title forming the main hierarchy.
