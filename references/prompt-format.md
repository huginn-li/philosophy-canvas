# 提示词输出格式规范

最终交付物的格式标准。用户拿到后可直接丢进AI绘图工具使用。

## 一、语言

英文写画面描述，中文文案（标题、标注、标签）直接嵌入英文提示词中。
原因：主流绘图工具对英文描述理解更强，但中文文案需直接写入才能正确渲染。

## 二、整体结构（五部分，顺序不可打乱）

### 第一部分：风格声明（固定模板，逐字使用，放开头）

```
Simple black-and-white stick figure comic, minimal doodle
style with yellow accent color only, white background,
hand-drawn aesthetic, vertical layout, aspect ratio 3:4
```

### 第二部分：结构声明

两栏对比：
```
two-panel vertical layout with a thin horizontal
dividing line between panels
```

多栏并列（四栏为例）：
```
four-panel vertical layout, each panel separated by
thin horizontal dividing lines, with a main title at
the top
```

### 第三部分：总标题（仅多栏并列结构需要）

```
MAIN TITLE top center in bold handwritten Chinese:
"[中文总标题]"
```

### 第四部分：逐栏画面描述（核心）

每栏按顺序包含：
1. 栏位标识与栏标题
2. 人物描述（姿态、位置、朝向、面部表情）
3. 物件与环境描述（隐喻意象、空间关系）
4. 黄色元素说明
5. 文字标注说明

示例：
```
TOP PANEL - titled "你以为的自由" in bold handwritten
Chinese at top center:
A stick figure running excitedly with arms wide open,
surrounded by scattered doodle icons (shopping bag,
airplane, cake, party hat) drawn in black lines. The
figure is trailing several tags tied to its body by
strings, labeled "欲望", "情绪", "别人的评价". Annotation
text on the right side: "想做什么就做什么"

BOTTOM PANEL - titled "实际上的自由" in bold handwritten
Chinese at top center:
A stick figure standing calmly and peacefully in a small
yellow glowing circle on the ground. The same tags "欲望",
"情绪", "别人的评价" are lying on the ground around the
figure with strings cut and broken. The figure has a
gentle smile, hands naturally at sides. Annotation text
on the right side: "不被欲望、情绪和别人的评价牵着走"
```

### 第五部分：风格强调（固定模板，逐字使用，放末尾）

```
Style: ultra-minimal, cute, clean, doodle comic, black
ink lines, yellow highlight color only, no other colors,
hand-drawn feel, white background, no gradients, no
shadows, no realistic rendering
```

## 三、逐栏描述书写规则

### 规则一：具体可执行
- ❌ 一个人看起来很焦虑
- ✅ A stick figure sitting on the ground with both hands clutching its head, knees pulled up to chest
- ❌ 画面要表达孤独感
- ✅ A single stick figure standing in the center of the panel with large empty white space surrounding it

### 规则二：先人物后环境
顺序：人物（谁、做什么、什么姿态）→ 环境物件 → 文字标注位置。不跳着写。

### 规则三：明确空间关系
位置必须写清：left/right/above/below/behind/center/far/near。不让绘图工具猜。
- ❌ 旁边有一扇门
- ✅ On the right side of the figure, a small yellow door stands open

### 规则四：黄色必须显式标注
每个黄色元素都写明 "yellow" 或 "highlighted in yellow"。
- ❌ a glowing circle on the ground
- ✅ a yellow glowing circle on the ground

### 规则五：中文文案三要素（内容+位置+样式）
- 标题：`titled "XXX" in bold handwritten Chinese at top center`
- 标注：`Annotation text on the [位置]: "XXX"`
- 标签：`labeled "XXX" in small handwritten Chinese`
- 对话气泡：`A speech bubble near the figure says "XXX"`
- 思维气泡：`A thought bubble above the figure's head contains "XXX"`

### 规则六：不写情绪形容词
用具体视觉元素传达情绪，不告诉工具"应该让人觉得温暖/孤独"。
- ❌ The overall mood is warm and hopeful
- ✅ The figure stands in a small yellow glowing circle, with gentle short radiating lines around it

### 规则七：每栏描述50-100个英文单词
过短→工具自由发挥失控；过长→顾此失彼丢关键元素。超过100个单词=元素太多，回"每栏≤3个元素"规则精简。

## 四、完整模板

### 两栏对比结构

```
Simple black-and-white stick figure comic, minimal doodle
style with yellow accent color only, white background,
hand-drawn aesthetic, vertical layout, aspect ratio 3:4

Two-panel vertical layout with a thin horizontal dividing
line between panels.

TOP PANEL - titled "[上栏中文标题]" in bold handwritten
Chinese at top center:
[人物描述]. [物件与环境描述]. [黄色元素说明].
[Annotation text on the [位置]: "[标注内容]"]

BOTTOM PANEL - titled "[下栏中文标题]" in bold handwritten
Chinese at top center:
[人物描述]. [物件与环境描述]. [黄色元素说明].
[Annotation text on the [位置]: "[标注内容]"]

Style: ultra-minimal, cute, clean, doodle comic, black
ink lines, yellow highlight color only, no other colors,
hand-drawn feel, white background, no gradients, no
shadows, no realistic rendering
```

### 多栏并列结构

```
Simple black-and-white stick figure comic, minimal doodle
style with yellow accent color only, white background,
hand-drawn aesthetic, vertical layout, aspect ratio 3:4

[N]-panel vertical layout, each panel separated by thin
horizontal dividing lines, with a main title at the top.

MAIN TITLE top center in bold handwritten Chinese:
"[中文总标题]"

PANEL 1 - yellow tag label "[角色/类型名]" at top left:
[人物描述]. [物件与环境描述]. [黄色元素说明].
[Annotation text on the [位置]: "[标注内容]"]

PANEL 2 - yellow tag label "[角色/类型名]" at top left:
[同上结构]

（每栏重复，最多4栏）

Style: ultra-minimal, cute, clean, doodle comic, black
ink lines, yellow highlight color only, no other colors,
hand-drawn feel, white background, no gradients, no
shadows, no realistic rendering
```

## 五、交付前快速检查

1. 风格声明在开头？用了固定模板？
2. 风格强调在末尾？用了固定模板？
3. 每栏都写明了栏标题中文内容？
4. 每个黄色元素都显式标注了"yellow"？
5. 每条中文文案都有内容、位置、样式三要素？
6. 每栏描述在50-100个英文单词之间？
7. 空间关系都写清了？
8. 避免了情绪形容词、全部用具体视觉元素？
