# Apple HIG 设计与交互规范（深度整理）

2026年12月16日 · @Jacky Zhou

## 阅读说明

本文整理自 Apple [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)（HIG）官方原文，覆盖 Foundations、Components、Patterns、Inputs 四大部分中与 iPhone、iPad、Mac 及网页设计相关的设计与交互要求。数值单位 pt 为 Apple 的逻辑点，网页中可近似对应 CSS px。

- **重点覆盖**：跨平台通用的视觉、布局、组件、交互模式和输入方式。

- **简略或略过**：visionOS 空间计算、tvOS 遥控器、watchOS 表冠、游戏手柄、Workouts、CarPlay 等平台专属内容，只在有通用价值时提及。

- **关于网页**：HIG 没有单独的 web 章节，本文最后一节把规范转换成网页设计检查清单；无障碍数值以 WCAG 为准，HIG 本身也引用 WCAG AA。

## 设计原则

HIG 在 2026 年 6 月重新加入八条 [Design principles](https://developer.apple.com/design/human-interface-guidelines/design-principles)，它们是权衡取舍时的判断工具，不是固定公式。

| 原则           | 一句话               | 具体要求                                                                                                       |
|----------------|----------------------|----------------------------------------------------------------------------------------------------------------|
| Purpose        | 做有意义的东西       | 持续追问产品为何存在；聚焦最重要的功能做到极致；不重复造轮子，找到差异点                                       |
| Agency         | 让人按自己的方式做事 | 不挡路，直达任务或内容；不把人锁在固定流程，引导流程可跳过；可撤销、可返回，出错不损失时间或成果               |
| Responsibility | 以用户利益为先       | 一开始就讲清意图；请求权限要给理由；只收集必要数据并说明用途；预判滥用并加保护                                 |
| Familiarity    | 基于用户已知         | 借用现实与其他软件的概念；同一元素外观与行为全局一致；明确反馈：可用状态、内容变化、用系统模式显示提示         |
| Flexibility    | 适应不同情境         | 从一开始就做无障碍；跨平台保持控件位置可预测，用自然动画衔接；支持语音、触控、键盘等多种输入；每个平台同等用心 |
| Simplicity     | 清楚直接             | 简洁不等于极简，只保留必要内容；用最少的字命名控件；用可识别的控件和一致结构建立层级                           |
| Craft          | 在意每个细节         | 视觉、动画、文案、声音都要用心；早做原型、敢于丢弃；发布后持续跟进平台新能力                                   |
| Delight        | 有人情味             | 先确定要唤起的情绪；在按钮、错误提示等时刻注入个性；愉悦不等于装饰，不能妨碍核心任务                           |

**Liquid Glass 时代的三条视觉原则**（见 [Liquid Glass 概览](https://developer.apple.com/documentation/technologyoverviews/liquid-glass)）：

- **Hierarchy**：控件和导航浮在独立的玻璃层上，内容始终是主角。

- **Harmony**：界面形状与圆角硬件呼应，控件呈圆润、悬浮的形态。

- **Consistency**：跨平台统一导航、搜索、图标和操作位置，标准组件自动获得新外观。

## 颜色、Dark Mode 与材质

颜色只用来传递意义，并且每个颜色都要有浅色、深色、增强对比度三套变体。控件层用 Liquid Glass，内容层用标准材质。

### 颜色（[Color](https://developer.apple.com/design/human-interface-guidelines/color)）

- **一色一义**：同一个颜色不能表示两种意思。比如品牌色已经表示"可点击"，就不要再用在不可点击的文字上。

- **每个自定义颜色准备 4 个变体**：浅色、深色，以及两者各自的 Increase Contrast 版本。即使 app 只有一种外观，也要提供浅色和深色，供 Liquid Glass 自适应。

- **使用语义色，不写死数值**：系统色的数值会随版本变化。不要改变语义色的用途，比如不能把 separator 当文字色，也不能把 secondaryLabel 当背景色。

- **不只靠颜色**：状态、可交互性和关键信息都要同时用文字或形状表达。

- **文化差异**：红色在一些文化里代表危险，在另一些文化里是正面含义。Apple 自己的股票 app 在中文环境下用红色表示上涨。

- **测试环境**：在强光和暗光下测试，在 True Tone 屏幕上测试，在 sRGB 和 P3 色彩配置下都要看。

- **广色域**：图片嵌入色彩配置文件；需要时用 Display P3、每通道 16 bit 导出 PNG。相近的 P3 颜色在 sRGB 屏幕上可能分不清，必要时分别提供两个色彩空间的版本。

- **层级背景（iOS）**：primary 用于整个视图，secondary 用于其中的分组，tertiary 用于分组内的再分组。分组列表用 grouped 系列背景，其他界面用 system 系列。

- **文字语义色（iOS）**：label、secondaryLabel、tertiaryLabel、quaternaryLabel 四级，另有 placeholderText、separator / opaqueSeparator、link。

**Liquid Glass 上的颜色**

- 玻璃本身没有颜色，它取色于身后的内容。toolbar、tab bar 上的图标和文字默认单色：背景亮时变深，背景暗时变浅。

- 克制用色。强调主操作时把颜色加在**背景**上，例如 Done 按钮的强调色背景，而不是加在图标或文字上。**不要给多个控件都加彩色背景。**

- 内容本身色彩丰富时，toolbar 和 tab bar 优先单色。内容偏单色时，可以用品牌色作 accent color。

- 内容层在静止状态（比如页面滚动到顶部时）不能与控件撞色，必须保证可读。

**系统色参考值（sRGB，仅设计时参考，开发时用 API）**

| 颜色   | 浅色        | 深色        | 浅色·高对比 | 深色·高对比 |
|--------|-------------|-------------|-------------|-------------|
| Red    | 255,56,60   | 255,66,69   | 233,21,45   | 255,97,101  |
| Orange | 255,141,40  | 255,146,48  | 197,83,0    | 255,160,86  |
| Yellow | 255,204,0   | 255,214,0   | 161,106,0   | 254,223,67  |
| Green  | 52,199,89   | 48,209,88   | 0,137,50    | 74,217,104  |
| Mint   | 0,200,179   | 0,218,195   | 0,133,117   | 84,223,203  |
| Teal   | 0,195,208   | 0,210,224   | 0,129,152   | 59,221,236  |
| Cyan   | 0,192,232   | 60,211,254  | 0,126,174   | 109,217,255 |
| Blue   | 0,136,255   | 0,145,255   | 30,110,244  | 92,184,255  |
| Indigo | 97,85,245   | 109,124,255 | 86,74,222   | 167,170,255 |
| Purple | 203,48,224  | 219,52,242  | 176,47,194  | 234,141,255 |
| Pink   | 255,45,85   | 255,55,95   | 231,18,77   | 255,138,196 |
| Brown  | 172,127,94  | 183,138,102 | 149,109,81  | 219,166,121 |
| Gray   | 142,142,147 | 142,142,147 | 108,108,112 | 174,174,178 |
| Gray 6 | 242,242,247 | 28,28,30    | 235,235,240 | 36,36,38    |

### Dark Mode（[Dark Mode](https://developer.apple.com/design/human-interface-guidelines/dark-mode)）

- **不要在 app 内单独提供外观设置**，直接跟随系统，并支持运行中自动切换（Auto）。

- **对比度**：最低 4.5:1；自定义前景和背景色争取 **7:1**，小字号尤其如此。还要在 Increase Contrast、Reduce Transparency 单独开启和同时开启时测试。

- 深色调色板不是浅色的简单反转：背景更暗，前景更亮。

- 白底图片放在深色界面里要略微压暗，避免"发光"。

- 图标在两种外观下效果不同时，分别出图。比如深色物体在深色背景上需要加一圈浅色描边。

- **iOS 的 base 与 elevated 背景**：前景界面（popover、sheet）自动使用更亮的 elevated 背景，表现层次。所以要用系统背景色，不要自定义。

- 仅在沉浸式媒体类场景（例如 Stocks）考虑只用深色外观。

### 材质（[Materials](https://developer.apple.com/design/human-interface-guidelines/materials)）

- **Liquid Glass 只用于控件和导航层**（tab bar、sidebar、toolbar 等），**不要用在内容层**。例外：slider、toggle 被按下时会临时呈现玻璃效果。

- **自定义控件少用玻璃**，只给最重要的功能元素用。

- **Regular 变体**：会模糊背景并调整亮度，适合文字多的组件，如 alert、sidebar、popover。大多数系统组件用这个。

- **Clear 变体**：高度透明，只用于浮在照片、视频等丰富背景上的组件。背景明亮时，在下面加一层 **35% 不透明度的深色遮罩**；背景本来就暗时不需要。

- **标准材质（内容层）**：iOS 有 ultraThin、thin、regular（默认）、thick 四档。厚材质对比度更好，适合细小文字；薄材质能保留背景上下文。按语义选材质，不要按看起来的颜色选。

- **材质上的文字用 vibrant 色**：label 分四级、fill 分三级、separator 一级。thin 和 ultraThin 上避免用 quaternary 级文字，对比度不够。

## 字体排版与 UX 写作

正文默认 17 pt（iOS）或 13 pt（macOS），字号和层级跟随 Dynamic Type 缩放；文案要短、以动词开头，并且不怪罪用户。

### 排版（[Typography](https://developer.apple.com/design/human-interface-guidelines/typography)）

- **字号**：iOS/iPadOS 默认 17 pt、最小 11 pt；macOS 默认 13 pt、最小 10 pt；visionOS 17/12；watchOS 16/12；tvOS 29/23。

- **字重**：避免 Ultralight、Thin、Light，优先 Regular、Medium、Semibold、Bold。用细字重时要比推荐字号更大。

- **字体数量**：越少越好，太多会打乱层级。系统字体有两套：SF（无衬线，SF Pro、SF Compact、SF Mono 等，含 Rounded 变体）和 New York（衬线），都是可变字体，自带动态光学尺寸。

- **层级**：用字号、字重、颜色区分层级。用户放大字号时，层级关系要保持不变。

- **行距**：宽栏或长段落用 loose leading；空间受限的列表行可以用 tight leading，但**三行及以上不要用 tight**。

- **字距（tracking）**：系统会按字号自动调整。做设计稿时要手动对照 tracking 表，例如 SF Pro 在 17 pt 为 -0.43 pt，12 pt 为 0。

- **自定义字体**：同样要满足最小字号，并实现 Dynamic Type 和 Bold Text。

**Dynamic Type 要求**

- 布局要能适应所有字号，在最大的无障碍字号下也要能读。

- 有意义的图标随字号一起放大（SF Symbols 会自动放大）。

- 尽量少截断：最大无障碍字号下显示的有效信息，应与标准字号中最大档一样多。

- 大字号时，横排元素改成纵向堆叠，多栏改成少栏。

- 主要元素始终放在顶部，不能因为放大而丢失位置。

- 优先放大重要内容，不必每个字都放大。比如 tab 标题不需要跟着变大。

**iOS 默认字号（Large）text styles**

| Style       | 字重     | 字号 / 行高 (pt) |
|-------------|----------|------------------|
| Large Title | Regular  | 34 / 41          |
| Title 1     | Regular  | 28 / 34          |
| Title 2     | Regular  | 22 / 28          |
| Title 3     | Regular  | 20 / 25          |
| Headline    | Semibold | 17 / 22          |
| Body        | Regular  | 17 / 22          |
| Callout     | Regular  | 16 / 21          |
| Subhead     | Regular  | 15 / 20          |
| Footnote    | Regular  | 13 / 18          |
| Caption 1   | Regular  | 12 / 16          |
| Caption 2   | Regular  | 11 / 13          |

macOS 的对应值：Large Title 26/32，Title 1 22/26，Title 2 17/22，Title 3 15/20，Headline 13/16（Bold），Body 13/16，Callout 12/15，Subheadline 11/14，Footnote 和 Caption 均为 10/13。macOS 不支持 Dynamic Type。

### UX 写作（[Writing](https://developer.apple.com/design/human-interface-guidelines/writing)）

- **先定 voice，再按场景调 tone**：维护一份常用术语表；严肃场景（如跌倒检测）直接，庆祝场景轻松。

- **清晰**：能少一个字就少一个字；拿不准时读出来听听。少用术语和带性别的词，写的时候就考虑本地化。

- **以行动为导向**：按钮和链接几乎都用动词。"Send"比"Let's do it!"好。不要写"Click here"，写清链接去哪，例如"Learn more about UX Writing"。

- **大小写规则**：每种元素选定 title case 或 sentence case，然后全局统一。

- **多步流程**：用"Get Started"开始，中间统一用"Continue"或"Next"，用"Done"结束。

- **少用物主代词**："Favorites"比"Your Favorites"更简洁。**不要用"we"**，"Unable to load content"比"We're having trouble…"清楚。

- **按设备写**：触屏写 tap，不写 click。手表和手机屏小，文字要短；电视会被多人看到，也要短。

- **空状态**：给出下一步和对应的按钮或链接，不要在空状态里放关键信息，因为它是暂时的。

- **错误信息**：显示在出错位置旁边，不怪罪用户，告诉对方怎么修。"Choose a password with at least 8 characters"比"That password is too short"好。不要写"oops"。

- **选对通知方式**：按紧急程度在 notification、alert、action sheet 中选。

- **设置项**：标签要直白。只说明打开后会发生什么，关闭的效果用户自己能推断。引导用户去某个设置时，直接给链接或按钮。

- **输入框**：每个输入框都有标签，用占位提示格式，例如 name@example.com。错误提示放在输入框旁边，告诉用户该怎么填。"Use only letters for your name"比"Invalid name"好。

## 布局、间距与自适应

按阅读顺序排列重要性，按实际可用空间（size class）决定布局，空间变化时功能不变，只增减可见的功能（[Layout](https://developer.apple.com/design/human-interface-guidelines/layout)）。

### 视觉层级

- 最重要的内容放在顶部和 leading 侧（从左到右的语言里就是左侧）；用系统组件自动适配从右到左的语言。

- **对齐**让人觉得相关，**缩进**让人觉得从属，两者都要有意识地使用。

- **分组**：用留白、容器形状或分隔线表达哪些元素相关。

- **Progressive disclosure**：用展开三角、菜单、嵌套视图或横向滚动区收起次要内容。

- **控件与内容分离**：控件放在 Liquid Glass 上；不要在控件下垫纯色或半透明底，改用 scroll edge effect。全屏背景要延伸到 sidebar、toolbar、tab bar 下面；被 sidebar 遮挡的背景图可以用 background extension effect（镜像并模糊）延伸过去。

### 自适应

- 需要应对：compact / regular 两种 size class、不同屏幕尺寸与方向、Dynamic Island、外接显示器、可缩放窗口、字号变化、从右到左的语言与本地化文本长度。

- **按 size class 排版，不按设备类型或横竖屏排版。** 要考虑所有组合，包括 iPad 分屏和 Mac 上的 iPhone Mirroring。

- **空间变化时功能保持不变**：可以从 tab bar 换成 sidebar，或把溢出菜单里的功能展开，但不能删减功能，也要保持平台熟悉的样子。

- 字号变大时：横排改纵排，行高增加，单行变多行。

- 测试时优先看最大和最小两种布局。

- 背景图不要改变宽高比，用缩放铺满；窗口可能很宽很矮，背景要能延伸到常规可见区域之外。

- 即使只支持横屏（比如游戏），也要能适应不同窗口大小。

### Safe area 与 layout guide

- **Safe area**：不被硬件（如 Dynamic Island、刘海）或系统栏遮挡的区域，内容和控件必须放在里面。

- **Layout guide**：系统提供标准边距和可读文本宽度，也可以自定义。

- **macOS**：不要把控件或关键信息放在窗口底部，因为用户常把窗口底边拖出屏幕；也不要在顶部摄像头区域后面放内容。

- **tvOS**：上下留 60 pt、左右留 80 pt 安全边距；网格列间距 40 pt、行间距至少 100 pt。

- **watchOS**：一行最多放 3 个图标按钮或 2 个文字按钮。

- **visionOS**：按钮中心至少相距 60 pt。

### 间距（来自 Accessibility 页）

- 带边框（bezel）的控件周围留约 **12 pt**，无边框的控件在可见边缘外留约 **24 pt**，减少误触。

## 图标与 SF Symbols

界面图标只表达一个概念，越简单越好；整个 app 的图标在尺寸、细节程度、线宽、透视上统一，优先用 SF Symbols（[Icons](https://developer.apple.com/design/human-interface-guidelines/icons)、[SF Symbols](https://developer.apple.com/design/human-interface-guidelines/sf-symbols)）。

### 界面图标

- 用熟悉的隐喻，高度简化；所有图标统一尺寸、细节、线宽和透视。视觉重量轻的图标可以略微放大来平衡。

- **图标字重与相邻文字一致**，除非你想刻意强调其中一方。

- **光学居中**：不对称图标（比如下载箭头）几何居中会显得偏低，要加 padding 让它光学居中。

- 在 toolbar、tab bar、按钮等系统组件里，不需要自己做选中态，系统会处理。

- 人物图形保持性别中立，避免只有特定文化能看懂的图像。

- 图标里尽量不放文字；必须放时要本地化，表示一段文本的图标要准备 RTL 镜像版本。

- 自定义图标用矢量格式（PDF / SVG），并提供无障碍描述（alt text）。

- 不要画 Apple 硬件的仿制品。

### 常用操作的标准图标（SF Symbols 名称）

| 操作                    | Symbol                                                                         |
|-------------------------|--------------------------------------------------------------------------------|
| 剪切 / 复制 / 粘贴      | scissors / document.on.document / document.on.clipboard                        |
| 完成、保存 / 取消、关闭 | checkmark / xmark                                                              |
| 删除                    | trash                                                                          |
| 撤销 / 重做             | arrow.uturn.backward / arrow.uturn.forward                                     |
| 新建、撰写 / 重命名     | square.and.pencil / pencil                                                     |
| 复制一份                | plus.square.on.square                                                          |
| 添加 / 更多             | plus / ellipsis                                                                |
| 附件 / 移到文件夹       | paperclip / folder                                                             |
| 选择                    | checkmark.circle                                                               |
| 搜索 / 查找 / 筛选      | magnifyingglass / text.page.badge.magnifyingglass / line.3.horizontal.decrease |
| 分享、导出 / 打印       | square.and.arrow.up / printer                                                  |
| 账户、用户              | person.crop.circle                                                             |
| 喜欢 / 不喜欢           | hand.thumbsup / hand.thumbsdown                                                |
| 归档 / 日历 / 闹钟      | archivebox / calendar / alarm                                                  |

### SF Symbols 用法

- **四种渲染模式**：Monochrome（单色）、Hierarchical（同色不同透明度表现层次）、Palette（每层一种颜色）、Multicolor（固有颜色，比如叶子是绿色）。要在实际尺寸和背景上检查是否清晰。

- **Gradient**（SF Symbols 7 起）：用一个颜色生成线性渐变，大尺寸效果最好。

- **Variable color**：表示随时间变化的量（音量、信号强度等），**不要用来表现层次**，层次用 Hierarchical。

- **字重和比例**：9 种字重与 SF 字体一一对应；small、medium（默认）、large 三种 scale 基于大写字母高度，用来调节图标相对文字的强调程度。

- **变体**：outline 适合 toolbar、列表和与文字并排的位置；fill 更醒目，适合 iOS tab bar、swipe action 和选中态；圆形或方形外框在小尺寸下更清晰；slash 表示不可用。很多时候容器视图会自动选择 outline 或 fill。

- **动画**：Appear、Disappear、Bounce（表示动作发生了）、Scale、Pulse（进行中）、Variable color（进度或连接中）、Replace / Magic Replace（状态切换）、Wiggle（提醒容易忽略的操作）、Breathe（录音等持续活动）、Rotate（处理中）、Draw On / Off（进度、方向）。动画要克制，每个都要有明确目的，并且符合 app 的调性。

- **自定义符号**：从相近的模板改起，保持细节、字重、对齐一致；徽章、外框用组件库生成，不要画进主体；为动画标注好图层；提供 alt text；不能修改代表 Apple 产品的符号。

- **使用限制**：SF Symbols 不能用在 app icon、logo 或商标用途上。

## 动效与触感反馈

动效和触感都只在有目的时使用，要简短、可取消、可关闭，并且不能是传达信息的唯一方式（[Motion](https://developer.apple.com/design/human-interface-guidelines/motion)、[Playing haptics](https://developer.apple.com/design/human-interface-guidelines/playing-haptics)）。

### 动效

- **有目的地添加**：不为动而动，过度动画会分散注意力，甚至让人身体不适。

- **动效可选**：不能只靠动画传达重要信息，要同时配合触感或声音。开启 Reduce Motion 时，减少自动播放和重复的动画（缩放、z 轴深度、模糊进出），用淡入淡出代替位移，收紧弹簧减少回弹。

- **符合手势预期**：从顶部滑下来的视图，应该向上滑回去，不应该向侧边关闭。

- **反馈动画要简短、精确**，与动作严格对应。

- **高频交互不加自定义动画**，系统控件已经自带细微动效。

- **可以中断**：不要让用户等动画播完才能操作，重复出现的动画尤其如此。

- 闪烁和快速移动的动画要谨慎使用，可能诱发癫痫。

- 游戏保持 30–60 fps；visionOS 避免在视野边缘运动，避免约 0.2 Hz 的持续摆动。

- Liquid Glass 的动效会随输入方式变化：直接触摸时反馈更明显，用触控板时更收敛。

### 触感反馈

- **按系统定义的含义使用系统触感**：notification 类（success / warning / error）表示任务结果；impact 类（light / medium / heavy / rigid / soft）配合物体碰撞、吸附；selection 类表示数值正在变化。toggle、slider、picker 自带触感。

- **一致**：同一种触感只对应同一类结果，不要用同一个模式同时表示失败和成功。

- **与视觉、声音协调**：触感的强度和锐度与动画一致。

- **不要滥用**：最好的触感是用户平时意识不到、关掉后会想念的那种。普通 app 只用短触感配合离散事件。

- **可以关闭**：关掉触感后体验仍然完整；还要注意振动不能干扰相机、陀螺仪和麦克风。

- **macOS 触控板**：alignment（拖动对齐时）、level change（压力档位切换）、generic（通用）。

## 无障碍、包容性与品牌

无障碍从一开始就要做：直观、可感知、可适配。品牌要让位于内容，品牌色只用在主操作和状态上。

### 无障碍（[Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility)）

**视觉**

- 文字至少可放大到 **200%**（watchOS 为 140%），支持 Dynamic Type。

- 对比度（WCAG AA）：17 pt 及以下文字 **4.5:1**；18 pt 及以上或粗体 **3:1**。达不到时，至少在 Increase Contrast 开启时提供高对比配色。浅色和深色都要检查。

- 优先用系统色；不只靠颜色区分（红绿、蓝橙是常见的难区分组合），要加形状或图标；图表配色最好允许自定义。

- 为 VoiceOver 描述界面和内容。

**听觉**

- 对白和关键信息不能只靠声音：提供字幕（captions / subtitles）、音频描述和文字稿。

- 声音提示同时配合触感和视觉提示。

**行动**

- 控件尺寸（默认 / 最小）：iOS 44×44 / 28×28 pt；macOS 28×28 / 20×20；visionOS 60×60 / 28×28；watchOS 44×44 / 28×28；tvOS 66×66 / 56×56。

- 控件间距：有边框约 12 pt，无边框约 24 pt。

- 常用操作用最简单的手势，不用多指或双手手势；**每个手势都要有屏幕上的替代方式**（滑动删除之外要有删除按钮）。

- 支持 Voice Control、Siri 与 Shortcuts、Full Keyboard Access、Switch Control、AssistiveTouch。

**语言与键盘**

- 只用键盘也能完成所有操作，**不要覆盖系统快捷键**。

**认知**

- 操作简单、一致，优先用系统手势。

- 少用计时自动消失的元素，改用明确的关闭操作。

- 音视频不要自动播放，或者至少提供显眼的播放 / 暂停控件；响应 Dim Flashing Lights 和 Reduce Motion。

- Assistive Access 模式下：只保留核心功能，每屏只做一件事，难以恢复的操作要确认两次。

### 包容性（[Inclusion](https://developer.apple.com/design/human-interface-guidelines/inclusion)）

- 用 you / your 直接称呼用户，不说"the user"；we / our 只用来指代你的软件或公司。

- 专业术语先定义；不用俚语；幽默要谨慎，因为很难翻译且重复出现会让人厌烦。

- 避免不必要的性别指代；通用人物用无性别图形；必须问性别时，提供 nonbinary、self-identify、decline to state 等选项。

- 人物和场景展现多样性，避免刻板印象；安全问题不要假设每个人都有某种经历（比如上过大学、有过车）。

- 残障是一个谱系，还包括暂时性（比如感染导致的听力下降）和情境性（比如在吵闹的地铁上）的障碍；写到残障人士时以人为先。

- 为本地化做好准备：用通俗语言，用 SF Symbols，注意颜色的文化含义（白色在某些地方代表哀悼）。从右到左的语言要镜像界面和表示方向的图标（详见 [Right to left](https://developer.apple.com/design/human-interface-guidelines/right-to-left)）。

### 品牌（[Branding](https://developer.apple.com/design/human-interface-guidelines/branding)）

- **品牌色克制使用**：只用在主操作和状态上（未读徽章、选中的 tab 图标）。更好的做法是把品牌色放到**内容层**，让它在 Liquid Glass 控件下滚动并被玻璃动态拾取。

- 自定义字体可以用于标题，正文和说明文字用系统字体；自定义字体必须支持 Bold Text 和 Dynamic Type。

- 用熟悉的组件表达品牌；定制外观时保持尺寸、位置和行为不变。

- 品牌让位于内容：**不要到处放 logo**；**不要把启动页当品牌展示位**，品牌内容可以放在欢迎页或 onboarding 里。

- 界面放在用户预期的位置，常用操作用标准图标，导航和模态遵循惯例。

### 隐私

- 只收集必要的数据；请求权限时说明理由；讲清楺收集了什么、怎么用（见设计原则中的 Responsibility）。

## 组件：导航与工具栏

Tab bar 只负责在顶层栏目之间导航，toolbar 负责对当前视图进行操作；两者都浮在 Liquid Glass 上，默认单色。

### Tab bar（[Tab bars](https://developer.apple.com/design/human-interface-guidelines/tab-bars)）

- **只用于导航，不放操作**；操作放在 toolbar 里。

- **始终可见**：切换栏目时不要隐藏。只有模态视图可以盖住它。

- **tab 数量要克制**：避免出现 More 溢出 tab。允许用户自定义时，默认 **5 个或更少**。信息结构复杂时改用 sidebar，或用可以转换成 sidebar 的 tab bar（iPad）。

- **不要禁用或隐藏某个 tab**；栏目为空时，在栏目里说明原因。

- **每个 tab 都要有文字标签**，尽量用单个词；图标用 SF Symbols 的 fill 变体。compact 布局下图标在上、文字在下，regular 布局下两者并排。

- **Badge**（红底白字的数字或感叹号）只用于关键信息。

- 内容色彩丰富时，tab bar 保持单色，不要与内容撞色。

- **iOS**：浮在屏幕底部；带附件（如 Music 的 MiniPlayer）时，向下滚动可以最小化；可以在 trailing 端放一个独立的搜索 tab。**iPadOS**：位于顶部，可与 toolbar 共享一行。

### Toolbar 与导航栏（[Toolbars](https://developer.apple.com/design/human-interface-guidelines/toolbars)）

**内容与外观**

- 内容有三类：视图标题、导航控件（前进、后退、搜索）、操作（按钮、菜单）。

- **不要塞太多**：预先定义窗口变窄时哪些项移入溢出菜单；iPadOS 和 macOS 会自动生成溢出菜单，**不要手动加**。次要操作放进 More 菜单，但只在真正需要时才加。

- **少用自定义背景和彩色控件**，让内容层决定 toolbar 的样子；需要区分时用 scroll edge effect。

- 优先用标准组件，它们的圆角与栏的圆角同心；自定义组件也要保持同心圆角。

- 可以按场景临时隐藏 toolbar，但要提供可靠的恢复方式。

**标题**

- 每个窗口都要有有用的标题，**不要用 app 名做标题**，标题保持在 **15 个字符以内**。

- iOS 用 large title，滚动时变成标准标题，回到顶部时变回大标题。

**导航与操作**

- 用标准的 Back 和 Close 按钮（只用符号，不写"Back"或"Close"文字）。

- 操作含义要一眼看懂：优先用符号，只有 Edit 这类难以用符号表达的操作用文字；用无边框的系统符号，不加圆形外框。

- **主操作**（Done、Submit）用 .prominent 样式，**只能有一个，放在 trailing 侧**。

**分组**

- **Leading**：返回、显示 / 隐藏 sidebar、标题、文档菜单，不可自定义。

- **中间**：常用控件，可自定义，窗口变窄时会折叠。

- **Trailing**：重要操作、inspector 开关、搜索、More 菜单、主操作，始终可见。

- 按功能和使用频率分组，**最多约 3 组**；导航和关键操作各自单独成组。

- 文字按钮要与符号按钮分开，多个文字按钮之间插入固定间距，避免看起来像一个按钮。

- 各平台保持一致的分组和位置。

- **macOS**：每个 toolbar 项都要在菜单栏里有对应命令，因为用户可能会隐藏或自定义 toolbar。

- iPadOS 和 macOS 允许用户自定义 toolbar，适合功能多、使用时间长的 app。

## 组件：按钮与菜单

按钮点击区域至少 44×44 pt，每个视图最多 1–2 个 prominent 按钮；菜单项用动词开头、Title Case，需要进一步输入时加省略号。

### 按钮（[Buttons](https://developer.apple.com/design/human-interface-guidelines/buttons)）

- **点击区域至少 44×44 pt**（visionOS 为 60×60 pt），周围要留足空间；**自定义按钮必须有按下态**，否则会让人觉得没反应。

- **最可能的操作用 prominent 样式**（背景是强调色），**每个视图 1–2 个**。多个选项之间用**样式**区分主次，不要用**尺寸**区分；同一组选项保持同样大小。

- 内容丰富、色彩多的界面里，按钮文字保持默认单色。

- **内容**：熟悉的操作用熟悉的图标（例如 square.and.arrow.up 表示分享）；文字比图标更清楚时用短文字，**动词开头、Title Case**，例如"Add to Cart"。macOS 和 visionOS 悬停时会显示 tooltip。

- **四种角色**：Normal、Primary（默认按钮，使用强调色，回车触发）、Cancel、Destructive（系统红色）。**破坏性操作永远不能设为 Primary**，即使它是最常选的，因为人们常常不看就点主按钮。

- **iOS**：耗时操作在按钮内显示 activity indicator，并可以换成进行时文案，例如"Checkout"变成"Checking out…"。

- **macOS**：打开新窗口或新视图的按钮标题末尾加省略号（…）；help 按钮每个窗口最多一个，放在对话框底部、与关闭按钮相对的角落；图片按钮四周留约 10 px 内边距，标签放在图片下方；square 按钮只放在视图内部，不放在窗口框架上。

- **visionOS**：按钮中心至少相距 60 pt；优先圆形或胶囊形；不要用白底黑字（系统用这个样式表示已开启状态）。

- **watchOS**：主操作用全宽按钮；两个按钮并排时高度相同。

### 菜单（[Menus](https://developer.apple.com/design/human-interface-guidelines/menus)）

**标签**

- 操作类菜单项用动词或动词短语（View、Close、Select），使用 **Title Case**，去掉 a、an、the 等冠词。

- 暂不可用的菜单项**显示为灰色**，但菜单本身要保持可以打开，让用户能看到有哪些命令。

- 还需要用户进一步输入的菜单项，**标签末尾加省略号（…）**。

**图标**

- 克制使用，只给常用操作、关键功能、位置、设备、旋转翻转这类视觉概念加图标；找不到贴切的图标就不加。

- **同一组内要么全部有图标，要么全部没有。**

**组织**

- 重要和常用的项放在最前；逻辑相关的项放在一组，用分隔线隔开。相关命令即使重要性不同也放在一起，例如 Paste 和 Paste and Match Style。

- 菜单过长时拆分成多个菜单或用子菜单；用户生成的动态内容（如历史记录、书签）可以很长并允许滚动。

- **子菜单少用**：只用一层，超过约 5 项就考虑新建一个菜单；用子菜单代替缩进。同一个词在一组里出现超过两次时（如 Sort by…），适合改成子菜单。

**可切换项**

- 用会变化的标签表示状态，例如 Show Map 和 Hide Map 互换；含义不清时加动词，例如 Turn HDR On。

- 用勾号表示已生效的属性；提供一键清除的选项，例如 Plain。

**布局（iOS / iPadOS）**

- Large（默认）为列表。

- Medium：顶部 3 个带图标和短文字的项，适合 3 个最常用的操作。

- Small：顶部 4 个只有图标的项，只用于紧密相关的一组操作，如粗体、斜体、下划线、删除线。

## 组件：Alert 与 Sheet

Alert 只用于必须马上处理的关键信息，最多 3 个按钮；Sheet 用于与当前上下文相关的小任务，一次只显示一个，Done 必须与 Cancel 或 Back 配对。

### Alert（[Alerts](https://developer.apple.com/design/human-interface-guidelines/alerts)）

**什么时候用**

- **少用**，每个 alert 只包含必要信息和有用的操作。

- **纯告知不用 alert**，改在上下文里用指示器说明（如 Mail 的网络状态提示）。

- **常见且可撤销的操作不弹 alert**，即使是删除；只有不常见且不可撤销的破坏性操作才需要确认。

- **启动时不弹 alert**；启动时发现问题（如无网络），就显示缓存或占位数据，再加一个不打扰的说明标签。

- iOS 中，和用户主动操作相关的多个选项（如放弃草稿时选删除、保存、继续编辑）用 **action sheet**，不用 alert。

**文案**

- 语气直接、中立，不指责用户，也不掩盖严重性。

- 标题说清发生了什么、在什么情况下、为什么；**不要写"Error"或错误码**，也不要超过两行。完整句子用 sentence case 并加句末标点；短语用 title case，不加标点。

- 说明文字只在有价值时才加，越短越好；不要解释每个按钮是做什么的。

- 只有必须输入才能解决问题时（如输入密码）才加输入框。iOS 上尽量避免 alert 需要滚动。

**按钮**

- 标题用 1–2 个词描述点击后的结果，例如 View All、Reply、Ignore、Erase、Delete；使用 Title Case，不加标点。

- **"OK"只用于纯告知的 alert**；不要用 Yes / No。取消按钮一律叫 **Cancel**。

- **位置**：默认按钮和最可能选的按钮，横排时放 trailing 侧，纵排时放最上面；Cancel 横排时放 leading 侧，纵排时放最下面。

- **Destructive 样式只用于用户并非主动选择的破坏性操作**。用户主动点了 Empty Trash 后弹出的确认框里，Empty Trash 按钮不用红色。

- 有破坏性操作时必须有 Cancel；Cancel 不能是默认按钮。希望用户认真阅读时，不设任何默认按钮；只有一个按钮时叫 Done，不叫 Cancel。

- 提供其他取消方式：Esc 或 ⌘.（iOS、iPadOS、macOS、visionOS）。

- macOS 的警告符号（exclamationmark.triangle）只在可能意外丢失数据时使用。

### Sheet（[Sheets](https://developer.apple.com/design/human-interface-guidelines/sheets)）

- 用于与当前上下文密切相关的小任务；**复杂或耗时的流程**改用全屏模态、新窗口或全屏模式。

- **一次只显示一个 sheet**；如果要打开新的 sheet，先关掉当前这个。

- 需要一边看结果一边操作时，用非模态视图：iOS 的 nonmodal sheet（如 Notes 的格式面板）、macOS 的 panel、visionOS 的 split view。

- **按钮**：Cancel / Close 关闭且不保存；Done 完成并保存；Back 返回上一步，不用于关闭。**Done 必须与 Cancel 或 Back 配对**，三者不要同时出现。

- **iOS 按钮位置**：Cancel 在顶部工具栏 leading 端，Done 在 trailing 端。多步流程：第一步是 Cancel 加未激活的 Done，中间步骤是 Back 加未激活的 Done，最后一步是 Back 加 Done。

- **Detent**：large 为全高，medium 约为一半。iPhone 上可以用 medium 做 progressive disclosure（如分享面板）；需要创作空间的内容（如写邮件）只用全高。可调高度的 sheet 要显示 **grabber**。

- **支持下滑关闭**；有未保存的修改时，用 action sheet 确认。iPad 优先用 page sheet 或 form sheet 样式。

- **macOS**：sheet 用合适的默认尺寸；不关 sheet 也要能操作同一 app 的其他窗口；需要反复输入并观察结果时改用 panel（如查找替换）。

## 组件：输入与选择

能让用户选的就不让用户打字，能自动获取的就不让用户填；输入中即时校验，必填项未完成时 Next 不可用。

### 录入数据（[Entering data](https://developer.apple.com/design/human-interface-guidelines/entering-data)）

- **尽量从系统获取信息**（设置、经授权的位置和日历），不让用户手动填。

- **说清需要什么**：用提示文字或前置标签，并预填合理的默认值。

- 敏感数据用 secure field；**永远不要预填密码框**，用生物识别或钥匙串代替。

- **用选择代替输入**（picker、菜单）；支持拖放和粘贴。

- **即时校验**，一发现问题就反馈；数字用 number formatter。

- 必填数据未填完时，Next 或 Continue 按钮保持不可用。

### 文本框（[Text fields](https://developer.apple.com/design/human-interface-guidelines/text-fields)）

- 用于少量信息（姓名、邮箱）；大段文字用 text view。

- **占位文字会在输入后消失**，所以另外加一个标签说明用途。

- 输入框宽度与预期内容长度匹配；多个输入框尽量**纵向堆叠、间距均匀、宽度有规律**。

- Tab 键切换焦点的顺序要符合逻辑。

- **校验时机**：邮箱在离开输入框时校验；用户名和密码在离开之前就校验。

- 数字、百分比、货币用格式化器，并按用户所在地区显示。

- 超长文字可以裁切、换行或省略；macOS 上可以用悬停展开的 tooltip 显示全文。

- 按内容类型弹出对应键盘（数字、URL、邮箱等）。

- **iOS**：在 trailing 端放清除按钮；leading 端放表示用途的图标，trailing 端放附加功能。

- tvOS 和 watchOS 尽量避免打字，改用选项列表。

### 开关与选择控件（[Toggles](https://developer.apple.com/design/human-interface-guidelines/toggles)、[Segmented controls](https://developer.apple.com/design/human-interface-guidelines/segmented-controls)）

**Toggle**

- 只用于两个对立状态（开 / 关）。状态差异要明显，**不能只靠颜色**区分。

- **iOS**：switch 只用在列表行里；列表之外用"行为像开关的按钮"（例如电话 app 的筛选按钮，开启时加高亮背景）。默认绿色可以换成 accent color，但要保证对比度。

- **macOS**：switch 用于需要强调的设置或一组设置；checkbox 适合有层级的设置，用对齐和缩进表示依赖，并支持 mixed 状态；radio button 用于 2–5 个互斥选项，超过约 5 个改用 pop-up button；这些控件只放在窗口内容区，不放在 toolbar。

**Segmented control**

- 用于紧密相关、影响同一个对象或视图的选项（如日、周、月、年）。

- 同一个控件里，**要么全是选择状态，要么全是操作**，不要混用。

- **数量**：宽界面不超过约 5–7 段，iPhone 上不超过约 5 段。

- 各段等宽；只用文字或只用图标，不混用；标签用名词、Title Case。

- 切换完全独立的栏目用 tab bar；macOS 主窗口里切换视图用 tab view，segmented control 用在 toolbar 或 inspector 中。

## 组件：列表与表格

文字内容优先用列表或表格，尺寸差异大或图片多的内容用 collection（[Lists and tables](https://developer.apple.com/design/human-interface-guidelines/lists-and-tables)）。

- **选中反馈**：用于层级导航的列表会持续高亮当前行，表明所在路径；选项列表只短暂高亮，然后显示勾号。

- **可编辑**：即使不能增删，用户也希望能重排顺序。iOS 要先进入编辑模式才能多选。

- **行内文字要短**，减少截断和换行；文字量大时只列标题，点进详情页看全文。宽度可变的表格可以在中间省略，保留开头和结尾。

- **列标题**用名词或名词短语、Title Case、不加标点；单列表格没有列标题时，用标签或 header 说明上下文。

- **样式**：iOS 的 grouped 样式用 header、footer 和间距分组；macOS 宽表格用交替行背景色。

- **iOS 行尾配件**：info 按钮只用来显示该行的更多信息；进入下一层用 disclosure indicator（右箭头）。行尾有控件时不要加字母索引，两者都在 trailing 侧，容易误触。

- **macOS**：点击列标题排序，再次点击反向排序；允许调整列宽；层级数据用 outline view（带展开三角）。

- **watchOS**：尽量减少行数，只列最相关的项，再提供"查看更多"入口。

## 组件：进度指示

能用确定型进度就不用不确定型，进度要匀速、一直在动，并尽量允许取消（[Progress indicators](https://developer.apple.com/design/human-interface-guidelines/progress-indicators)）。

- **两类**：确定型（进度条从 leading 填到 trailing，环形顺时针填充）和不确定型（旋转的 activity indicator）。

- **优先用确定型**，帮助用户判断是等待、稍后再来还是放弃；一旦能估算时长，就从不确定型切换到确定型。

- **进度要准确、匀速**：5 秒到 90% 、最后 10% 花 5 分钟，会让人觉得被欺骗。

- **保持动作**，静止的指示器会让人以为卡住了；真的停滞时要说明原因和处理办法。

- **不要在环形和条形之间切换**。

- 需要时加一句简短、准确的说明，避免只写"loading"这类空泛词。

- 指示器放在固定位置。

- **允许取消**：没有副作用时提供 Cancel；取消会丢失进度时同时提供 Pause，并用 alert 确认取消。

- **iOS 下拉刷新**：同时保留自动刷新，不要让用户每次都自己刷新；刷新标题只写有价值的信息（如最后更新时间），不写操作说明。

- **macOS**：后台任务或空间有限时用旋转指示器，不加文字标签。

## 交互模式

反馈的打断程度要与信息的重要程度匹配；模态只在有明确好处时使用；加载时尽快显示内容；引导流程要简短、可跳过；支持多步撤销。

### 反馈（[Feedback](https://developer.apple.com/design/human-interface-guidelines/feedback)）

- **用多种方式反馈**：颜色、文字、声音、触感一起用，静音、没看屏幕或使用 VoiceOver 的人都能收到。

- **状态反馈融入界面**，放在它描述的内容旁边（如 Mail 工具栏上的最近更新时间和未读数）。

- **Alert 只用于关键、最好可以采取行动的信息**。

- **只在意外且不可逆的数据丢失前警告**；删除文件这种预期中的数据丢失不警告。

- 重要任务完成后可以确认（如 Apple Pay 支付成功），但用户默认任务会成功，只需要在失败时知道。

- 命令无法执行时说明原因。

### 模态（[Modality](https://developer.apple.com/design/human-interface-guidelines/modality)）

- **只在有明确好处时使用**：传达关键信息、确认或修改刚做的操作、完成范围明确的小任务、沉浸式体验。

- **模态任务要简单、短**；不要做成"app 里的 app"。如果必须有子视图，只提供一条路径，且不要放容易和关闭按钮混淆的按钮。

- 复杂任务或深度内容（视频、照片编辑）用全屏模态。

- **始终提供明显的关闭方式**：iOS 在顶部工具栏放按钮或支持下滑关闭；macOS 在主内容区放按钮。

- 关闭会丢失用户内容时先确认（iOS 用带保存选项的 action sheet）。

- 用标题说明模态视图的任务。

- **同时只显示一个模态视图**；alert 可以盖在其他模态之上，但不能同时出现两个 alert。

### 加载（[Loading](https://developer.apple.com/design/human-interface-guidelines/loading)）

- **尽快显示内容**：先放占位文字、图形或动画，内容到了再替换，不要显示空白页。

- 后台加载，让用户同时能做别的事；加载很长时给用户看点有用的东西（提示、新功能介绍）。

- 说清正在加载、还要多久，用 progress indicator。

- 大型资源在后台提前下载，缩短安装和启动时间。

### 引导（[Onboarding](https://developer.apple.com/design/human-interface-guidelines/onboarding)）

- 引导在启动完成后才开始，要快、有趣、**可选**。

- **让用户动手学**，比只看说明记得牢。

- 优先用**按场景出现的提示**（TipKit），而不是一次性的长引导；说明放在对应界面区域旁边。

- 教程允许跳过；跳过后不要每次启动都再弹，但要在帮助或设置里能找到。

- 只介绍你的 app，不教怎么用系统或设备。

- splash screen 如果必须有，要简短；不要让大下载挡住引导；不要在引导里放许可协议。

- **非必要的设置推迟**，给合理默认值。

- **权限请求**：app 离不开某权限时放在引导里并解释好处；否则在用户首次使用相关功能时再请求。

- 先让用户体验，再请求评分或付费。

### 撤销与重做（[Undo and redo](https://developer.apple.com/design/human-interface-guidelines/undo-and-redo)）

- **让结果可预测**：菜单标签写明撤销什么，例如 Undo Typing、Redo Bold。

- **展示结果**：撤销影响到屏幕外的内容时，滚动过去让用户看到。

- **支持多次撤销**，不要不必要地限制次数；可以提供批量撤销或恢复到上次保存。

- 优先使用系统入口（Edit 菜单、⌘Z / ⇧⌘Z、摇一摇、三指滑动），不要重新定义这些手势；确实需要按钮时，用标准符号放在 toolbar 里。

### 搜索（[Searching](https://developer.apple.com/design/human-interface-guidelines/searching)）

- 搜索重要时放在主要位置：底部 toolbar或独立的搜索 tab。

- **尽量只有一个全局搜索入口**；栏目明显独立时可以加局部搜索，作为当前视图的筛选。

- **清楚显示搜索范围**（占位文字、scope bar、标题）。

- 提供最近搜索和输入建议；显示搜索历史时考虑隐私，并提供清除历史的方式。

## 输入方式：手势、指针与键盘

标准手势只做标准的事，自定义手势只用来提供捷径；每个功能都要能用其他输入方式完成，不要覆盖系统手势和快捷键。

### 手势（[Gestures](https://developer.apple.com/design/human-interface-guidelines/gestures)）

**标准手势**

| 手势                   | 常见含义                           |
|------------------------|------------------------------------|
| Tap                    | 激活控件、选中项目                 |
| Swipe                  | 显示操作和控件、关闭视图、滚动     |
| Drag                   | 移动元素                           |
| Touch and hold         | 显示更多控件或功能（如上下文菜单） |
| Double tap             | 放大、已放大时缩小                 |
| Zoom（捏合）           | 缩放视图                           |
| Rotate                 | 旋转选中项                         |
| 三指左 / 右滑（iOS）   | 撤销 / 重做                        |
| 三指捏合 / 张开（iOS） | 复制 / 粘贴                        |
| 摇一摇（iOS）          | 撤销 / 重做                        |

**规则**

- **提供多种交互方式**（语音、键盘、Switch Control），不要假设每个人都能做某个手势。

- **符合预期**：不要用 tap、swipe 做 app 独有的操作，也不要用自创手势做点按钮、滚动这类标准操作。

- **即时响应**：手势进行中就给反馈，帮用户预判结果和需要拖动的距离。

- **手势不可用时要有提示**（如锁定的对象、不可用的按钮状态要明显不同）。

- **自定义手势**只用于高频的专门任务（游戏、绘图），并且要：可发现、易操作、与其他手势区分明显、不是重要操作的唯一入口。

- **捷径手势是补充，不是替代**：侧滑返回之外，顶部仍然要有 Back 按钮。

- 不要与调出系统界面的手势冲突。

- **macOS 触屏**：支持触摸时不改变布局和元素尺寸，**放大点击区域而不是放大控件本身**；触摸不能是唯一入口。

### 指针设备（[Pointing devices](https://developer.apple.com/design/human-interface-guidelines/pointing-devices)）

- 对鼠标和触控板手势的响应要一致，**不要重新定义系统级触控板手势**。

- 无论用手势、视线、指针还是键盘，体验都要一致；只在有价值时才区分指针输入和手指输入。

- 自动收起或淡出的控件，要能用指针重新显示。

- 按住修饰键时的行为要一致；自定义视图在需要时支持多选。

- **交互元素周围加 padding**，形成舒适的点击区域；自定义栏按钮的点击区域要连续，不留空隙。

- 优先用系统提供的指针外观和悬停效果；全局一致地使用；不要做多余的指针效果；自定义指针形状要简单；不要在指针旁显示操作说明文字。

- 自定义悬停效果时，综合考虑阴影、缩放和元素间距。

- **macOS 触屏下的隐藏控件**：点击大致位置就显示；显示时保留当前选中；关键的隐藏控件也放进上下文菜单。

### 键盘

- 所有功能都能只用键盘完成（Full Keyboard Access），**不要覆盖系统快捷键**（来自 Accessibility 页）。

- Tab 键的焦点顺序要符合逻辑（来自 Text fields 页）。

- 撤销 / 重做用 ⌘Z / ⇧⌘Z，并放在 Edit 菜单顶部（来自 Undo and redo 页）。

- Alert 用 Esc 或 ⌘. 取消；primary 按钮响应回车键（来自 Alerts、Buttons 页）。

- 完整的标准快捷键表见 [Keyboards](https://developer.apple.com/design/human-interface-guidelines/keyboards)，本文未逐条摘录。

## 数值速查表

以下数值均摘自上文引用的 HIG 原文，单位为 pt（网页上可近似当作 CSS px 使用）。

| 项目                      | iOS / iPadOS                      | macOS                   | 其他                                       |
|---------------------------|-----------------------------------|-------------------------|--------------------------------------------|
| 默认 / 最小字号           | 17 / 11                           | 13 / 10                 | visionOS 17/12，watchOS 16/12，tvOS 29/23  |
| 默认 / 最小控件尺寸       | 44×44 / 28×28                     | 28×28 / 20×20           | visionOS 60×60 / 28×28，tvOS 66×66 / 56×56 |
| 按钮点击区域              | ≥ 44×44                           | ≥ 44×44（通用规则）     | visionOS ≥ 60×60，按钮中心间距 ≥ 60        |
| 控件周围间距              | 有边框 ≈12，无边框 ≈24            | 同左                    | —                                          |
| 文字对比度                | ≤17 pt：4.5:1；≥18 pt 或粗体：3:1 | 同左                    | 自定义颜色争取 7:1                         |
| 文字可放大倍数            | ≥ 200%                            | —                       | watchOS ≥ 140%                             |
| 正文 Body                 | 17 / 行高 22                      | 13 / 行高 16            | —                                          |
| Large Title               | 34 / 41                           | 26 / 32                 | —                                          |
| Clear Liquid Glass 遮罩   | 明亮背景上加 35% 不透明度深色层   | 同左                    | —                                          |
| Tab 数量                  | 用户可自定义时默认 ≤ 5            | —                       | —                                          |
| Segmented control 段数    | iPhone ≤ 约 5                     | 宽界面 ≤ 约 5–7         | —                                          |
| Toolbar 分组              | ≤ 约 3 组                         | ≤ 约 3 组               | —                                          |
| 窗口标题长度              | \< 15 字符                        | \< 15 字符              | —                                          |
| 每个视图的 prominent 按钮 | 1–2 个                            | 1–2 个                  | —                                          |
| Alert 按钮数              | ≤ 3                               | ≤ 3                     | —                                          |
| 子菜单                    | 1 层，约 ≤ 5 项                   | 同左                    | —                                          |
| Radio button              | —                                 | 2–5 个，更多改用 pop-up | —                                          |
| 安全边距                  | 系统 safe area                    | 不在窗口底部放关键控件  | tvOS 上下 60、左右 80                      |
| 游戏帧率                  | 30–60 fps                         | 30–60 fps               | —                                          |

## 落到网页设计的检查清单

HIG 没有 web 专章，下面是把上文规范翻译成网页设计时可以逐项核对的条目；每条都对应前文的某个平台规则，具体做法（如 CSS 写法）是整理者的建议，不是 Apple 原文。

**视觉**

- [ ] 正文 16–17 px，最小不低于 11 px；不用 300 以下的细字重；字体不超过 2 种。

- [ ] 文字对比度达到 4.5:1（大字或粗体 3:1），浅色和深色模式都检查。

- [ ] 用语义化的颜色变量（label、secondary、separator、background 分级），每个变量有浅色、深色和高对比度变体。

- [ ] 跟随系统深色模式（prefers-color-scheme），不另设页内外观开关。

- [ ] 品牌色只用在主操作和状态上；不靠颜色单独传达信息。

- [ ] 所有网页默认用立体化的 soft clay 视觉风格。Apple Liquid Glass、Apple 磨砂玻璃（blur）和 Google 的设计语言只作为备选，使用前要先得到 Jacky 的批准。

- [ ] 风格不只用于 dock 栏和导航栏：每一层级的卡片都要逐层决定是否应用 soft clay，并且层级越高越突出。

- [ ] 配色美观、和谐：主色、强调色和中性色成体系，在浅色和深色模式下都协调。

- [ ] 交互遵照 Apple HIG；每个页面和交互在手机网页与电脑网页上都能完整使用，包括触控、鼠标和键盘。

- [ ] 图标统一线宽和风格，与相邻文字字重一致，使用 SVG，并有 aria-label。

**布局**

- [ ] 重要内容放在左上；用对齐和缩进表达层级；次要内容折叠收起。

- [ ] 按可用宽度（断点）排版，宽屏时可以从底部 tab 变成侧边栏，但功能不增不减。

- [ ] 支持 200% 文字缩放不破版：横排变纵排，文字不被截断。

- [ ] 移动端适配 safe area（刘海、Home 指示条）。

**组件**

- [ ] 可点击区域≥ 44×44 px，控件之间有足够间距；每个按钮有按下、悬停、焦点、禁用状态。

- [ ] 每个页面只有 1–2 个主按钮；破坏性操作不设为默认按钮；按钮文字以动词开头。

- [ ] 底部导航只用于切换栏目（≤5 项，带文字标签，始终可见），操作放在工具栏。

- [ ] 弹窗只用于关键信息：标题具体，按钮用动词，取消按钮叫 Cancel，Esc 可关闭；同时只显示一个模态层。

- [ ] 表单：每个输入框都有可见标签（不只靠 placeholder），即时校验，错误提示放在输入框旁并说明怎么改，必填未完成时提交按钮不可用，用对应的 input type 调出合适键盘。

- [ ] 能选就不让用户输入；不预填密码。

**交互**

- [ ] 加载时先显示骨架屏或占位内容；耗时任务用确定型进度条并可取消。

- [ ] 常见的可撤销操作（如删除）不弹确认框，改为提供撤销；只有不可逆的意外数据丢失才确认。

- [ ] 首次访问不弹窗；权限在首次用到相关功能时再请求；引导可跳过。

- [ ] 动画简短、可中断，响应 prefers-reduced-motion（位移改为淡入淡出）；不自动播放有声视频。

- [ ] 所有功能都能只用键盘操作，焦点顺序合理、焦点框可见；不劫持浏览器和系统快捷键。

- [ ] 触屏手势（如滑动删除）都有可点击的替代按钮。

- [ ] 搜索入口只有一个且位置显眼，显示搜索范围，提供建议和清除历史。

**文案**

- [ ] 链接文字说清去向，不写"点击这里"；触屏写"轻点"而不是"点击"。

- [ ] 报错信息不写错误码、不写"哎呀"、不写"我们"，只说发生了什么和怎么解决。

- [ ] 空状态给出下一步操作按钮；大小写和术语全站统一。

## 配色库：14 套场景配色

每套配色都有浅色和深色两个版本，适配 soft clay 风格，并已用 WCAG 公式逐一核对：主文字和次文字与背景、卡片的对比度都 ≥ 4.5:1，强调色上的文字 ≥ 4.5:1，强调色与卡片 ≥ 3:1。这些配色是我按规范自行设计的，不是 Apple 官方配色。

| \#  | 方案                     | 适用场景                       | 模式 | 背景 bg  | 卡片 card | 主文字   | 次文字   | 强调色 accent | 强调色上的文字 | 辅助色 accent2 |
|-----|--------------------------|--------------------------------|------|----------|-----------|----------|----------|---------------|----------------|----------------|
| 1   | 静谧蓝 Calm Blue         | 学习、效率工具、待办、DDL 追踪 | 浅色 | \#E8EEF6 | \#F3F6FA  | \#1B2A3D | \#4A5B70 | \#2F6FD6      | \#FFFFFF       | \#7FB2F0       |
| 1   |                          |                                | 深色 | \#1A222D | \#222C39  | \#E6EDF6 | \#A9B7C8 | \#6EA8FF      | \#0E1A2B       | \#3C5C8A       |
| 2   | 深海金融 Navy Teal       | 金融数据、早晚报、行情看板     | 浅色 | \#E9EEF2 | \#F4F7F9  | \#14212E | \#4B5967 | \#0F7C83      | \#FFFFFF       | \#1F3A5F       |
| 2   |                          |                                | 深色 | \#121A24 | \#1A2430  | \#E4ECF3 | \#9FB0C0 | \#3CC4C9      | \#06221F       | \#C9A45C       |
| 3   | 薄荷健康 Mint            | 健康、运动、习惯打卡           | 浅色 | \#E7F3EE | \#F3FAF6  | \#173126 | \#4A6358 | \#18845A      | \#FFFFFF       | \#8BD8B5       |
| 3   |                          |                                | 深色 | \#14201B | \#1B2A24  | \#E2F2EA | \#A3BFB2 | \#4FD49A      | \#062217       | \#2E6B52       |
| 4   | 暖桃生活 Warm Peach      | 美食、菜谱、生活方式、购物比价 | 浅色 | \#F7EDE6 | \#FCF6F2  | \#3A2419 | \#6B5246 | \#C2532B      | \#FFFFFF       | \#F2B393       |
| 4   |                          |                                | 深色 | \#231A16 | \#2E231E  | \#F5E8E0 | \#C4AFA4 | \#FF8A5C      | \#2A0F04       | \#8A4A30       |
| 5   | 晴空沙滩 Sky Sand        | 旅行、行程、城市指南           | 浅色 | \#EDF1F4 | \#F8F5EF  | \#1F2B36 | \#55626E | \#1A73A8      | \#FFFFFF       | \#E3C78F       |
| 5   |                          |                                | 深色 | \#161D24 | \#1F2730  | \#E9EEF2 | \#A6B3BF | \#5DB4E8      | \#06202F       | \#9C8452       |
| 6   | 石墨靛蓝 Graphite Indigo | 科技、开发工具、AI 产品        | 浅色 | \#E9EAF0 | \#F4F5F8  | \#1C1E2B | \#50546A | \#4B4FD6      | \#FFFFFF       | \#A3A6F5       |
| 6   |                          |                                | 深色 | \#16171F | \#1F2029  | \#E7E8F0 | \#A8AAC0 | \#8C8FFF      | \#11123A       | \#3D3F7A       |
| 7   | 薰衣草创意 Lavender      | 作品集、创意、个人主页         | 浅色 | \#EFEAF5 | \#F8F5FB  | \#2A1F38 | \#5E5170 | \#7A3FC4      | \#FFFFFF       | \#F0A8C8       |
| 7   |                          |                                | 深色 | \#1C1724 | \#261F30  | \#EEE8F5 | \#B6A9C7 | \#B98CFF      | \#22103D       | \#7A4A6E       |
| 8   | 炭金高端 Charcoal Gold   | 高端品牌、会员、奢侈品展示     | 浅色 | \#ECEAE6 | \#F7F5F1  | \#22201C | \#5A564F | \#8A6A1F      | \#FFFFFF       | \#C9B48A       |
| 8   |                          |                                | 深色 | \#151413 | \#1E1C1A  | \#EEEAE2 | \#B3ACA0 | \#D4AF5A      | \#241A04       | \#5C4A2A       |
| 9   | 阳光童趣 Sunny Coral     | 儿童、教育游戏、活动报名       | 浅色 | \#FBF3E2 | \#FFFAF0  | \#3A2A10 | \#6B5A3E | \#C93D22      | \#FFFFFF       | \#FFC94D       |
| 9   |                          |                                | 深色 | \#221C12 | \#2D2518  | \#FAF0DC | \#C9B897 | \#FF7A5C      | \#2B0A03       | \#B88A1E       |
| 10  | 纸墨阅读 Paper Ink       | 新闻、长文阅读、文档、博客     | 浅色 | \#F1EFEA | \#FAF9F6  | \#1E1D1B | \#55524C | \#9E2B25      | \#FFFFFF       | \#C9C3B6       |
| 10  |                          |                                | 深色 | \#181816 | \#212120  | \#ECEAE4 | \#ABA79E | \#F07A6E      | \#2A0705       | \#4A4740       |
| 11  | 鼠尾草自然 Sage          | 环保、园艺、户外、可持续       | 浅色 | \#ECEFE7 | \#F6F8F2  | \#232B1E | \#56604F | \#4E7A32      | \#FFFFFF       | \#C8B98A       |
| 11  |                          |                                | 深色 | \#171A14 | \#20241C  | \#E8EDE2 | \#AAB3A0 | \#9BCB72      | \#14240A       | \#6B6440       |
| 12  | 朱砂节庆 Cinnabar Ivory  | 中国风、节日、文化活动         | 浅色 | \#F5EFE6 | \#FBF8F2  | \#2E1A14 | \#664D43 | \#B8322A      | \#FFFFFF       | \#D9A94A       |
| 12  |                          |                                | 深色 | \#1E1513 | \#291D1A  | \#F3E9DF | \#C2ADA3 | \#F2665A      | \#2B0603       | \#9C7428       |
| 13  | 岩灰琥珀 Slate Amber     | 安全监控、告警、运维状态       | 浅色 | \#E8EBEE | \#F4F6F8  | \#1A2129 | \#4C5764 | \#B45309      | \#FFFFFF       | \#5B7A99       |
| 13  |                          |                                | 深色 | \#13171C | \#1C2128  | \#E4E9EE | \#A3AEBA | \#F5A524      | \#2A1700       | \#7E9AB8       |
| 14  | 午夜紫影 Midnight Violet | 影音、夜间模式优先、游戏       | 浅色 | \#ECE9F3 | \#F7F5FA  | \#201B2E | \#575069 | \#6D3FD1      | \#FFFFFF       | \#3FC1C9       |
| 14  |                          |                                | 深色 | \#110F1A | \#1A1726  | \#ECE8F7 | \#ADA6C4 | \#A98BFF      | \#1A0B3D       | \#2B8F96       |

**使用规则**

- **角色固定**：bg 用于页面底色；card 用于各级卡片；accent 只用于主操作、链接和选中态；accent2 用于次要强调、图表第二序列和装饰；状态色（成功、警告、错误）统一用前文的 Apple 系统色。

- **比例**：大致按 60% 背景与卡片、30% 文字与中性元素、10% 强调色分配，一个页面只用一套方案。

- **Soft clay 阴影**：用 bg 自身派生，不用纯黑。浅色模式用一对阴影——右下 color-mix(in srgb, bg, \#000 14%)，左上 color-mix(in srgb, bg, \#fff 70%)。深色模式改为右下 color-mix(in srgb, bg, \#000 45%)、左上 color-mix(in srgb, bg, \#fff 6%)。层级越高，阴影偏移和模糊越大。

- **涨跌颜色**：金融类页面按受众选择红涨绿跌或绿涨红跌，并且同时用箭头或正负号表示，不只靠颜色。

- **新方案**：新增的配色同样要满足上面的对比度门槛，并且提供深色版本。

## 来源与覆盖范围

本文全文阅读了以下 33 个 Apple 官方页面（读取时间 2026 年 12 月 16 日）。

- **总览与原则**：[Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)、[Design principles](https://developer.apple.com/design/human-interface-guidelines/design-principles)、[Liquid Glass 概览](https://developer.apple.com/documentation/technologyoverviews/liquid-glass)

- **Foundations**：[Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility)、[Branding](https://developer.apple.com/design/human-interface-guidelines/branding)、[Color](https://developer.apple.com/design/human-interface-guidelines/color)、[Dark Mode](https://developer.apple.com/design/human-interface-guidelines/dark-mode)、[Icons](https://developer.apple.com/design/human-interface-guidelines/icons)、[Inclusion](https://developer.apple.com/design/human-interface-guidelines/inclusion)、[Layout](https://developer.apple.com/design/human-interface-guidelines/layout)、[Materials](https://developer.apple.com/design/human-interface-guidelines/materials)、[Motion](https://developer.apple.com/design/human-interface-guidelines/motion)、[SF Symbols](https://developer.apple.com/design/human-interface-guidelines/sf-symbols)、[Typography](https://developer.apple.com/design/human-interface-guidelines/typography)、[Writing](https://developer.apple.com/design/human-interface-guidelines/writing)

- **Components**：[Alerts](https://developer.apple.com/design/human-interface-guidelines/alerts)、[Buttons](https://developer.apple.com/design/human-interface-guidelines/buttons)、[Lists and tables](https://developer.apple.com/design/human-interface-guidelines/lists-and-tables)、[Menus](https://developer.apple.com/design/human-interface-guidelines/menus)、[Progress indicators](https://developer.apple.com/design/human-interface-guidelines/progress-indicators)、[Segmented controls](https://developer.apple.com/design/human-interface-guidelines/segmented-controls)、[Sheets](https://developer.apple.com/design/human-interface-guidelines/sheets)、[Tab bars](https://developer.apple.com/design/human-interface-guidelines/tab-bars)、[Text fields](https://developer.apple.com/design/human-interface-guidelines/text-fields)、[Toggles](https://developer.apple.com/design/human-interface-guidelines/toggles)、[Toolbars](https://developer.apple.com/design/human-interface-guidelines/toolbars)

- **Patterns**：[Entering data](https://developer.apple.com/design/human-interface-guidelines/entering-data)、[Feedback](https://developer.apple.com/design/human-interface-guidelines/feedback)、[Loading](https://developer.apple.com/design/human-interface-guidelines/loading)、[Modality](https://developer.apple.com/design/human-interface-guidelines/modality)、[Onboarding](https://developer.apple.com/design/human-interface-guidelines/onboarding)、[Playing haptics](https://developer.apple.com/design/human-interface-guidelines/playing-haptics)、[Searching](https://developer.apple.com/design/human-interface-guidelines/searching)、[Undo and redo](https://developer.apple.com/design/human-interface-guidelines/undo-and-redo)

- **Inputs**：[Gestures](https://developer.apple.com/design/human-interface-guidelines/gestures)、[Pointing devices](https://developer.apple.com/design/human-interface-guidelines/pointing-devices)

**尚未逐页精读的通用页面**（如需要可以补充）：Sidebars、Search fields、Popovers、Action sheets、Context menus、Pickers、Sliders、Collections、Scroll views、Settings、Launching、Drag and drop、Notifications、Keyboards、Right to left、Privacy、App icons、Images。visionOS、tvOS、watchOS 专属页面和游戏、Workouts 等专题未纳入。
