# 用户自定义画风 `custom`

## 建立画风档案

从用户描述提炼并在视觉确认中展示：

- `name`
- `palette`
- `shape_language`
- `surface_texture`
- `lighting_and_shadow`
- `background_treatment`
- `composition_grammar`
- `motion_grammar`
- `camera_grammar`
- `forbidden_additions`
- `english_style_anchor`

用户只说“自定义”而没有描述时，只追问想要的参考方向、配色或质感。

## 画面设计

- 保留已确认的核心信息、表达方式和场景锚点；只有隐喻模式保留视觉隐喻与实体映射。使用画风档案重新设计构图、材质、动作和运镜。
- 不套用标准 Vox 或其他预设构图；不要把画风名称误当题材。
- 用户提供参考作品、品牌或艺术方向时，只提取可见的配色、轮廓、材质、光影、构图和运动特征，不复制角色、标志或现成场景。
- 若属于纸质媒介，可使用与该媒介匹配的纸层控制；非纸质媒介禁止硬塞剪纸词。

### Google-like MG 的文字／图形决策

当用户选择 Google-like、Material-like、kinetic MG、文字和图表 MG 等方向时，先建立 `typography_grammar`、`motion_grammar` 和可选 `mg_information_logic`，再逐 Shot 设计画面：

- 结论、观点、推荐、产品名、价格和必须记住的数字，用文字做第一信息锚点；文字必须短、可扫读，并严格来自可见文字白名单。
- 关系、流程、比较、因果和跨 Shot 转场，用图形讲清楚；优先使用实心点、路径、线条、图表、网格、简化图标和数据形状。
- 关键词或数字可以变成图形对象：例如数字变实心点、文字变路径、光标变坐标轴、数字变柱状图；这种变化必须服务当前句子的含义。
- 多段视频拼接时，每个 Shot 的结尾都要留下一个明确共享元素，下一 Shot 从同一元素继续变化；不要只靠硬切或背景相似。
- 动作节奏按生成模型可控粒度写，不写过细小数秒：4 秒用 `[0-2s]`、`[2-4s]`；6 秒用 `[0-3s]`、`[3-6s]`；8 秒用 `[0-4s]`、`[4-8s]`。
- 画面冲击力来自文字尺度、遮罩、重排、聚焦、路径流动、图表增长和机位变化；不要用无意义装饰、杂乱背景、纸片、彩纸、阴影面或卡片堆叠制造热闹。

## Prompt 锁定

最终 Prompt 明确复述 `shape_language`、`surface_texture`、`lighting_and_shadow`、`motion_grammar`、`camera_grammar` 和 `forbidden_additions`，并完整满足公共输出合同。

根据画风档案生成独立开头和结尾；追加实际比例、明确时长、文字白名单、不可见 Hex 控制、纯净画面、无水印、无配音、无人声和静音视频。
