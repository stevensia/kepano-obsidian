My personal [Obsidian](https://obsidian.md/) vault template. A bottom-up approach to note-taking and organizing things I am interested in. It is in no way dogmatic, just one example of how you can use Obsidian. Take the parts you like and tailor them to your needs.

See the article [How I use Obsidian](https://stephango.com/vault) on my site for a detailed explanation of this vault structure.

## Get started

1. [Download this vault](https://github.com/kepano/kepano-obsidian/archive/refs/heads/main.zip)
2. Unzip the .zip file to a folder of your choosing
3. Open Obsidian and create a new vault pointing to that folder


# Kepano Obsidian Vault 使用指南

## 一、目录结构

| 文件夹              | 用途             | 说明                   |
| ---------------- | -------------- | -------------------- |
| Templates/       | 53 个笔记模板       | 新建笔记时套用，自动填充属性       |
| Templates/Bases/ | 31 个 Base 视图配置 | 定义过滤规则，自动聚合笔记        |
| Categories/      | 22 个分类页面       | 嵌入 Base 视图，展示分类下所有笔记 |
| Daily/           | 每日笔记           | 自动生成，聚合当天相关笔记        |
| Notes/           | 你的笔记           | 默认新建位置（可自定义）         |
| References/      | 外部参考           | 书、电影、人物、地点等          |
| Clippings/       | 网页剪藏           | 别人写的文章、摘录            |
| Attachments/     | 附件             | 图片、PDF、音频等           |
| .obsidian/       | 配置文件           | 插件、主题、属性类型定义         |

## 二、文件之间如何关联

### 关联机制总览

| 关联方式     | 怎么做                                        | 效果                          |
| -------- | ------------------------------------------ | --------------------------- |
| 属性关联（自动） | frontmatter 中写 `categories: ["[[Books]]"]` | Base 自动聚合，出现在对应 Category 页面 |
| 正文链接（显式） | 正文中写 `[[奥卡姆剃刀]]`                           | 出现在对方的反向链接(backlinks)中      |
| 标签关联（自动） | 加 `tags: thinking-model`                   | 可通过标签搜索和过滤                  |
| 日期关联（自动） | `created: 2026-04-21`                      | 自动出现在当天的 Daily Note 中       |

### 三层关联全景图

```
┌─────────────────────────────────────────────────────────────┐
│  第1层：Template（模具）                                     │
│                                                             │
│  Templates/Thinking Model Template.md                       │
│  ┌────────────────────────────────────────────────────┐     │
│  │  ---                                               │     │
│  │  created: {{date}}            ← 模板自动填日期      │     │
│  │  categories:                                       │     │
│  │    - "[[Thinking Models]]"    ← 🔑 关键！分类属性   │     │
│  │  tags:                                             │     │
│  │    - thinking-model                                │     │
│  │  ---                                               │     │
│  └────────────────────────────────────────────────────┘     │
│                          │                                  │
│                          ▼ 套用模板后生成                    │
│                                                             │
│  models/奥卡姆剃刀.md                                       │
│  ┌────────────────────────────────────────────────────┐     │
│  │  ---                                               │     │
│  │  created: 2026-04-21                               │     │
│  │  categories:                                       │     │
│  │    - "[[Thinking Models]]"   ← Base 靠这个找到它    │     │
│  │  tags:                                             │     │
│  │    - thinking-model                                │     │
│  │  ---                                               │     │
│  │  如无必要，勿增实体。                                │     │
│  │  参见 [[查理·芒格]] 的多元思维模型...                 │     │
│  └────────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────┘
                           │
            categories 包含 "[[Thinking Models]]"
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│  第2层：Base（筛选器）                                       │
│                                                             │
│  Templates/Bases/Thinking Models.base                       │
│  ┌────────────────────────────────────────────────────┐     │
│  │  filters:                                          │     │
│  │    and:                                            │     │
│  │      - categories.contains(link("Thinking Models"))│     │
│  │                 ↑                                  │     │
│  │    只要笔记的 categories 含 [[Thinking Models]]     │     │
│  │    无论文件在哪个文件夹，都会被自动捞出来             │     │
│  └────────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────┘
                           │
                           │ 被嵌入 ![[Thinking Models.base]]
                           ▼
┌─────────────────────────────────────────────────────────────┐
│  第3层：Category（展示柜）                                   │
│                                                             │
│  Categories/Thinking Models.md                              │
│  ┌────────────────────────────────────────────────────┐     │
│  │  思维模型是跨学科的思考工具...                        │     │
│  │                                                    │     │
│  │  ![[Thinking Models.base]]   ← 嵌入 Base 视图      │     │
│  │                                                    │     │
│  │  ┌──────────────────────────────────────────┐      │     │
│  │  │ Name       │ Created    │ Topics         │      │     │
│  │  │────────────│────────────│────────────────│      │     │
│  │  │ 奥卡姆剃刀  │ 2026-04-21 │ 哲学           │      │     │
│  │  │ 第一性原理  │ 2026-04-22 │ 物理, 创业      │      │     │
│  │  │ 逆向思维    │ 2026-04-23 │ 投资           │      │     │
│  │  └──────────────────────────────────────────┘      │     │
│  └────────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────┘
```

### 三层关联示例（以思维模型为例）

**第 1 层：Template（模具）**

Template 定义了笔记的属性结构。你套用模板后，笔记自动带上 `categories` 等属性。

```yaml
# Templates/Thinking Model Template.md
---
created: {{date}}
categories:
  - "[[Thinking Models]]"
tags:
  - thinking-model
---
```

**第 2 层：Base（筛选器）**

Base 定义过滤规则。它会自动扫描 vault 中所有笔记，找出 `categories` 含 `[[Thinking Models]]` 的笔记。

```yaml
# Templates/Bases/Thinking Models.base
filters:
  and:
    - categories.contains(link("Thinking Models"))
    - '!file.name.contains("Template")'
```

**第 3 层：Category（展示柜）**

Category 页面嵌入 Base 视图，展示过滤结果。你打开这个页面就能看到所有思维模型笔记的表格。

```markdown
# Categories/Thinking Models.md
---
tags:
  - categories
---
思维模型是跨学科的思考工具。

![[Thinking Models.base]]
```

**最终效果：**

| Name | Created | Topics |
|------|---------|--------|
| 奥卡姆剃刀 | 2026-04-21 | 哲学 |
| 第一性原理 | 2026-04-22 | 物理, 创业 |
| 逆向思维 | 2026-04-23 | 投资 |

### 一句话总结

```
Template 定义属性 → 笔记带上属性 → Base 按属性过滤 → Category 展示结果
   （模具）           （产品）         （筛选器）          （展示柜）
```

你唯一要做的就是：套模板。剩下全自动。

## 三、新建文件夹不需要额外操作的原因

Base 的过滤规则 **只看 frontmatter 属性，不看文件路径**。

例如 `Books.base` 的过滤条件是：

```yaml
categories.contains(link("Books"))
```

它的意思是：只要笔记的 `categories` 属性中包含 `[[Books]]`，无论这个笔记在哪个文件夹，都会被筛选出来。

所以你可以随意创建文件夹：

| 文件夹 | 放什么 | 影响分类吗 |
|--------|--------|-----------|
| books/ | 读书笔记 | 不影响，靠 `categories: ["[[Books]]"]` 自动归类 |
| models/ | 思维模型 | 不影响，靠 `categories: ["[[Thinking Models]]"]` 自动归类 |
| 0_notes/ | 日常笔记 | 不影响，靠各自的 categories 自动归类 |

**文件夹 = 你自己看着整洁的收纳盒（纯视觉组织）**

**属性/标签 = 真正驱动分类和关联的引擎（Base 只看这个）**

## 四、日常使用场景

### 场景一：记录（每天）

脑子里冒出想法 → `Ctrl+N` → 套模板 → 写 → 完。

| 我要记... | 用什么模板 | 文件名示例 |
|----------|-----------|-----------|
| 今天的想法/流水账 | Journal Template | 开始理解第一性原理 |
| 读完一本书 | Book Template | 穷查理宝典 |
| 一个思维模型 | Thinking Model Template | 奥卡姆剃刀 |
| 看到好文章 | Clipping Template | 芒格的多元思维 |
| 一个持久的想法 | Evergreen Template | 简单比复杂更难 |

写的时候随手 `[[`，提到什么链什么。

### 场景二：查找和回顾（需要时）

| 我想... | 怎么做 |
|--------|--------|
| 看所有思维模型 | 打开 `Categories/Thinking Models` |
| 看所有读书笔记 | 打开 `Categories/Books` |
| 看某天做了什么 | 打开 `Daily/2026-04-21`（自动聚合当天所有笔记） |
| 看某个概念被哪些笔记提到 | 打开那个笔记 → 看右侧 Backlinks（反向链接） |
| 快速找任何东西 | `Ctrl+O`（快速切换器）输入关键词 |

这就是 Base 自动化的价值：你从不需要手动整理，打开分类页就是最新的。

### 场景三：回顾和连接（每周/每月）

这是 kepano 的"分形日志"（Fractal Journaling）方法：

| 频率 | 做什么 |
|------|--------|
| 每天 | 写零散笔记（自动归入当天 Daily Note） |
| 每周 | 浏览本周 Daily Notes，提炼有价值的想法为 Evergreen 笔记 |
| 每月 | 回顾 Evergreen 笔记和各 Category 页面，发现新连接 |
| 偶尔 | `Ctrl+P` → Random note，随机漫游，补 `[[链接]]` |

### 最精简的习惯

> 新建 → 套模板 → 写的时候多打 `[[` → 其他全自动

不需要整理文件夹，不需要维护目录，不需要手动分类。时间花在写和链接上，系统会替你组织一切。

## 五、如何新建一个自定义分类

以新建 "Thinking Models"（思维模型）分类为例，需要创建 3 个文件：

### 第 1 步：创建 Base 视图

文件路径：`Templates/Bases/Thinking Models.base`

```yaml
filters:
  and:
    - categories.contains(link("Thinking Models"))
    - '!file.name.contains("Template")'
properties:
  file.name:
    displayName: Name
  note.created:
    displayName: Created
  note.source:
    displayName: Source
  note.topics:
    displayName: Topics
views:
  - type: table
    name: All Models
    order:
      - file.name
      - created
      - source
      - topics
    sort:
      - property: file.name
        direction: ASC
```

**要点：**

- `filters` 中的 `link("Thinking Models")` 必须和你的分类名完全一致
- `properties` 定义表格显示哪些列
- `views` 定义视图类型和排序方式

### 第 2 步：创建 Category 页面

文件路径：`Categories/Thinking Models.md`

```markdown
---
tags:
  - categories
---
思维模型是跨学科的思考工具。

![[Thinking Models.base]]
```

**要点：**

- `tags: categories` 标记这是一个分类页面
- `![[Thinking Models.base]]` 嵌入第 1 步创建的 Base 视图
- 上面可以写分类的描述文字

### 第 3 步：创建 Template 模板

文件路径：`Templates/Thinking Model Template.md`

```yaml
---
created: {{date}}
categories:
  - "[[Thinking Models]]"
source:
  - 
topics:
  - 
tags:
  - note
  - thinking-model
---
## 核心思想



## 应用场景



## 相关模型

```

**要点：**

- `categories: ["[[Thinking Models]]"]` 必须和 Base 中的 `link("Thinking Models")` 一致
- `{{date}}` 由 Templater 插件自动替换为当天日期
- 模板名建议用单数（Thinking Model Template），分类名用复数（Thinking Models）

### 通用公式

新建任何分类，都是这 3 个文件：

| 文件 | 路径 | 作用 |
|------|------|------|
| Base | `Templates/Bases/你的分类名.base` | 定义过滤规则和显示列 |
| Category | `Categories/你的分类名.md` | 嵌入 Base，作为分类入口页 |
| Template | `Templates/你的分类名 Template.md` | 新建笔记时套用，自动设置 categories |

三个文件中的分类名必须完全一致（如都是 `Thinking Models`），这是它们之间关联的唯一纽带。

## 六、AI 提示词：一键创建新分类

将以下提示词复制到任何 LLM 新会话中使用。只需替换 `【分类名】` 和 `【描述】` 即可。

---

````
你是 Obsidian vault 助手。我使用 kepano 风格的 vault 结构，请严格按以下规则帮我创建一个新分类。

## 输入信息

- 分类名（复数，英文）：【例如：Thinking Models】
- 分类描述（中文）：【例如：跨学科的思维工具，如奥卡姆剃刀、第一性原理等】
- 笔记需要记录的属性字段：【例如：source（来源）, topics（主题）】

## 规则（必须严格遵守）

1. 分类名在所有文件中必须**完全一致**，大小写和空格都不能差
2. Template 文件名用**单数**（如 Thinking Model Template），分类名用**复数**（如 Thinking Models）
3. `{{date}}` 保持原样，不要替换为实际日期（这是 Templater 插件变量）
4. Base 文件没有 YAML frontmatter（没有 `---`），直接以 `filters:` 开头
5. Category 和 Template 文件有 YAML frontmatter（有 `---`）
6. 属性值中的链接格式必须是 `"[[Name]]"`（双引号包裹双方括号）

## 输出要求

请输出以下 3 个文件的**完整内容**，标明文件路径：

### 文件 1：Base 视图
路径：`Templates/Bases/【分类名复数】.base`

```yaml
filters:
  and:
    - categories.contains(link("【分类名复数】"))
    - '!file.name.contains("Template")'
properties:
  file.name:
    displayName: Name
  note.created:
    displayName: Created
  【其他属性，格式为 note.字段名: displayName: 显示名】
views:
  - type: table
    name: All
    order:
      - file.name
      - created
      - 【其他字段名】
    sort:
      - property: file.name
        direction: ASC
```

### 文件 2：Category 页面
路径：`Categories/【分类名复数】.md`

```markdown
---
tags:
  - categories
---
【分类描述】

![[【分类名复数】.base]]
```

### 文件 3：Template 模板
路径：`Templates/【分类名单数】 Template.md`

```yaml
---
created: {{date}}
categories:
  - "[[【分类名复数】]]"
【其他属性字段，每个默认值为空】
tags:
  - note
  - 【分类名小写连字符形式，如 thinking-model】
---
```

## 最终检查清单

输出前请逐项确认：
- [ ] 三个文件中的分类名完全一致
- [ ] Base 文件没有 `---` frontmatter
- [ ] Category 文件嵌入语法是 `![[分类名.base]]`
- [ ] Template 中 `{{date}}` 未被替换
- [ ] 所有链接格式为 `"[[Name]]"`
````

---

**使用方法：** 复制上面 ```` 内的全部内容到新 LLM 会话，然后告诉它你要创建的分类名和描述即可。

## 七、参考资料

- [How I use Obsidian — Steph Ango](https://stephango.com/vault)
- [Obsidian Bases 官方文档](https://help.obsidian.md/bases)
- [GitHub 模板仓库](https://github.com/kepano/kepano-obsidian)
