# Preset: Training Arena（浅色专业型移动培训风）

Best for mobile training arenas, roleplay sparring, scored practice modules, learner-facing course maps, and progress/report flows. This is the finalized house style for training products (benchmark: 管理者 AI 演练场）, chosen for scannable structure, clear status, and friendly professionalism. Soft Flat large-card task flow; kin to iOS/Material 3 card language and Duolingo-style task clarity, toned down for enterprise training.

## Tokens

- Canvas: `#EEF1F6` light gray-blue; cards `#FFFFFF` with `#D3DBE7` hairline borders, radius `14px-20px`, no heavy shadow, no gradients
- Ink: `#0B1220` primary, `#5B6B82` secondary metadata, `#162B49` navy for headline weight
- Action: teal `#0891B2` solid full-width primary CTA (height `48px-52px`, radius `12px-14px`); secondary actions white with hairline border
- Signature accents: green / amber / blue / orange used only as small pastel icon tiles and a thin four-color strip; amber/gold reserved for merit/gold-case
- Type: system sans with CJK support; headline `25px-27px` bold one-judgment title, module titles `16px` bold, body `14px-16px`, metadata `12px-13px`, `tabular-nums` for scores and progress

## Component Patterns

- Header: small eyebrow label, one-judgment headline, one gray supporting line, thin four-color strip.
- Progress card: one large rounded card holding progress `x/N`, average score, progress bar, and the next session; always real data, honest empty state, never sample progress.
- Module header row: bold module name + gray one-line positioning + right-aligned completion count.
- Module list: one rounded group card per module containing clean single-column list rows — card as container, list as content. Each row: pastel icon tile, item name + one-line description, status pill, chevron; `1px` hairline dividers; whole row tappable (touch target at least `44px`).
- Status pills: not-started gray, in-progress amber, done/score green.
- Featured entries may use the large task card (icon tile, title row, two-line description, meta line, primary + secondary buttons), but a full catalog must not be 18 large cards — compress with list rows.
- Bottom: one full-width primary continue button (in-progress first, else next not-started, else report/records).

## Rules

- Keep glass effects, gradients, heavy shadows, and emoji functional icons off; clarity and status legibility outrank decoration.
- Color ratio: neutrals ~90%, action teal ~8%, signature accents ~2%. Where the teal appears is where the user should look.
- Report pages lead with conclusion: total score and distribution first, then strengths, improvements, and per-round detail.
- Verify with real rendered screenshots (mobile + desktop) against the benchmark before shipping.

## Prompt Snippet

`浅色专业型移动培训界面，Soft Flat大卡片任务流，底#EEF1F6白卡圆角16细边框无重阴影无渐变，行动青#0891B2全宽主按钮，四色浅底图标色块小面积点缀，模块标题+灰色定位+右侧进度，分组大卡内嵌简洁列表行，状态胶囊未开始灰/进行中黄/已完成绿，系统字体，留白充足，不要emoji图标`
