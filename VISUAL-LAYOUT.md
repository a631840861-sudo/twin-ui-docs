# 通用可视化排版 · V4.7

先确定业务问题、指标口径和主读数。已有八种组合（总览、趋势、构成、比较、排行、状态、目标、事件）中，输入数据和阅读顺序均吻合时直接复用。需要混合内容时，用公共模块搭建所需区域。实验室的选择器仅用于测试。

## 常用图表与信息组合

| 业务问题 | 阅读顺序与组件 | 自由组合的边界 |
|---|---|---|
| 当前有多少、如何变化 | 共享背板中的 TwinSummaryMetric 与同级分项 → 图例与 TwinTrendChart | 分项互斥且覆盖同一时点时可求和。趋势使用独立时间序列，只有一条时只展示一个图例。 |
| 各类别相差多少 | TwinLegend → TwinBarChart | 同单位、同统计周期才并列；长标签优先给分类名称留宽。 |
| 总量由哪些类别组成 | TwinDonutChart → 名称、百分比、绝对值三列 | 图例占满剩余宽度，数值列分别靠右。总量为零展示空态；类别过多时优先用排行或完整明细。 |
| 哪一条记录需要处理 | TwinList appearance="cards" → 一条记录一张背板，名称和 Badge 在首行，编号及条件在次行 | 同一对象的字段靠近，单位和编号保留。状态由真实业务字段映射。长列表以稳定 ID 分页，全部数据可达。 |

适用时沿用现有组合。不相关的数据分开成模块；只有一行的简单属性可以直接用 TwinDataRow。按原型确定阅读顺序，再用当前项目的真实字段替换样例数据。

组件库网页的「孪生组合」示例与安装包共享 `examples/layout-recipes.jsx` 和同目录 CSS。将两个文件复制到业务源码，加载 `@twin/ui/styles.css`，在已有 TwinSurface 和侧栏内使用。样例导出 SnapshotTrend、CategoryBreakdown、RecordCards、ProgressAndEvents，均从复制的本地文件导入。

以下为快照趋势的业务侧调用，单位为辆。其余样例接受 categories 或 records；分类记录包含 id/name/value/fill，明细记录包含 id/name/reference/detail/status/tone，也可传 statusClass 使用项目配色。

```jsx
import {SnapshotTrend} from './layout-recipes'

<SnapshotTrend title="园区车辆动态" caption="在园快照" unit="辆"
  parts={[{id:'waiting',name:'待装卸',value:6},{id:'loading',name:'正在装卸',value:9},{id:'other',name:'其他在园',value:3}]}
  seriesName="在园车辆" history={[{name:'08:00',v:11},{name:'09:00',v:18}]}/>
```

## 指标、内容背板与状态

- **主指标与分项**。先呈现核心读数，再放同口径分项。独立核心指标可用 `TwinSummaryMetric surface="muted"`。主指标和若干分项属于同一信息组时，用一个 `Card surface="muted" size="sm"` 配合 TwinFlow 或 TwinSplit，由指标字号和对齐建立层级。贴近图例或绘图区、用于解释当前数据的汇总可沿用紧凑形式。
- **复杂记录**。使用 TwinDataRow，把名称放主行、编号和说明放次行、数值或状态靠右。独立记录用 `TwinList appearance="cards"`，密集同类记录用 `appearance="divided"`。简单名称与值可用紧凑 TwinDataRow。背板对应一个对象或信息组，优先只用一层。
- **状态语义**。业务保留明确状态文字，并按业务含义映射到 Badge 的 `tone`。可选 neutral、success、info、warning、danger、maintenance。区域用途等分类继续使用项目自己的分类配色。深浅主题自动匹配语义色。
- **列表切换**。TwinSidePanel 内默认紧凑箭头，常规表单或后台页面可选 `navigation="pagination"`。只为可轮换的次要信息选择 `navigation="rotate"`。关键告警常驻在列表上方或另设直接入口。指针、键盘焦点、展开状态和业务弹窗都要保护，应用通过 `rotationPaused` 暂停跨层交互。单页时隐藏切换控件。逐页检查最后一条完整可达，实测切换控件高度与底部距离。

组合展示页提供主指标与趋势、区域状态、任务进度和告警样例。随包的 layout-recipes.jsx 使用同一套公共接口。

## 可组合区域

| 区域 | 公共接口 |
|---|---|
| 页面与侧栏 | TwinWorkspace、TwinSidePanel、TwinModuleStack。侧栏的 rows 支持 auto、正数、{min,max}。全屏业务沿用 TwinCanvas。 |
| 标题与操作 | TwinPanel 的 title、action；操作可用 TwinSegment 或 Button。contentLayout="composition" 时，省略标题和操作即可省去整行。长字符串标题保留完整文本和悬停提示。 |
| 内容与分组 | TwinPanelContent、TwinFlow。垂直流为默认；direction="row" 放置同组控件，允许整体子项换行。spacing 取 tight / related / group / section，对应 4 / 8 / 16 / 24px。 |
| 主次组 | TwinSplit 的 primary、secondary 接收节点。minPrimary/minSecondary 是非零有限逻辑像素，默认 180/120。两组最小宽度加 16px 能容纳时并排，多余宽度按 2:1 分配；否则次组移至下一行。 |
| 指标与图例 | 同级指标放 TwinMetricGrid + TwinMetric；单个汇总用 TwinSummaryMetric，其 legend 接收名称和色值的二元组数组。单独图例可用 TwinLegend。 |
| 图表与列表 | TwinTrendChart、TwinBarChart、TwinDonutChart；TwinList 负责分页。TwinDataRow 使用 label、value、可选 detail，共用名称左对齐、值右对齐的行结构，支持状态文字和底部统计。 |
| 内容分隔 | 信息组先用 gap，独立分隔用 TwinDivider。整体面板已自带模块分隔线。 |

## 八项排版判断

| 维度 | 推荐 | 应避免 |
|---|---|---|
| 层级 | 模块标题 16/500，核心指标 24/600，普通数值 20/500；正文 14/400，列表值 14/500，单位和辅助说明 12/400。颜色、单位与角色一致。 | 放大第一张同级卡片；把所有数值都当作核心指标。 |
| 间距 | 数值和单位相隔 4px，同组 8px，独立组 16px，大组 24px。标题至内容固定 12px。用同一个父级管理相邻间距。 | 在父级 gap 外再叠加子项 margin。 |
| 对齐 | 标题行高 28px，操作垂直居中。标题、主要数值、列表和 Y 轴刻度共用内容左边线。数值列靠右。 | 按文字长度逐项加偏移，把同一列数据推到不同位置。 |
| 横向预算 | 384/440px 整体面板扣除两侧各 20px，预算分别为 344/400px。两组需要 200+145+16=361px 时，前者纵排、后者横排。 | 把单位或字号缩小以硬塞两列。 |
| 纵向预算 | 先预留标题 28px、标题间距 12px，再计入实际区域高度和组间距。选 auto 时内容决定高度。 | 把八模块样板的某一行高度用于所有页面。 |
| 图表内部 | 汇总与图例通常成组，图例独占一行，组与绘图区留 16px。趋势只抽样刻度，密集柱图在绘图区内横向滚动；圆环按相邻行组和中心数值确定直径。 | 把长图例塞进画布，删除业务数据点来避免重叠。 |
| 分组 | 将当前值和同口径比较值放在一起；明细结束后可用底部行说明真实统计范围。整体毛玻璃模块间用原有 20+1+20px 分隔。 | 每个区域都加线或卡片；把不同单位的值加总。 |
| 构图与密度 | 先安排回答主要问题的模块，其次放依据、状态、明细。两侧可有不同模块数量。同一观察时间和单位的值使用一致语义。 | 为了填满两侧或追求等高，把趋势图拉伸，把无关指标拼在一起。 |

## 空间不足的处理顺序

1. 横向先复核单位、标签和两组的最小可读宽度，允许主次组换行、长名称自然换行。密集柱图局部横滚。
2. 图表默认安排明确逻辑高度。宽度驱动时使用 sizing="auto"、aspectRatio、minHeight、maxHeight；只有父级已经分配确定高度时才使用 fill。
3. 模块居于自适应轨道时使用默认 sizing="auto"。需要固定预算时配对例如 rows={[280]} 和 sizing="fixed" height={280}。有限弹性配对例如 rows={[{min:240,max:360}]} 和 sizing="flex" minHeight={240} maxHeight={360}，侧栏须有明确可用高度。模块正文承接预算内溢出。
4. 根据数据密度调整明细的可见行数，分页保留全部记录。达到弹性下限后仍超出时，按项目配置报告超限、连续滚动或对列表分页。调整分辨率不得触发模块分组翻页。

## 底部对齐验收

整体毛玻璃面板的 20px 内边距先计入预算。项目要求分页操作或末项与底部内容边界对齐时，单独测量末项。等待字体加载和图表稳定，在同一视口读取面板与最后一个可见控件的 getBoundingClientRect()。对等比画布，逻辑距离 =（面板 bottom − 控件 bottom）÷ 实际画布缩放比例。分页时量按钮边框，无分页时量实际末项；同时检查侧栏滚动量，排除裁切。建议验收容差为 0.5 个逻辑像素。

首屏、逐页前进、末页、返回、展开和收起都要验证。固定间距保持原值；列表优先显示完整行并保留访问其余记录的入口。差额由允许增高的内容吸收，空间不足时允许其回落到下限。若所有弹性内容达到上下限，按项目策略报告未满足的对齐目标或溢出量；自然排布的短侧栏可以保留空白。

安装包中的 `examples/paged-sidebar.jsx` 用 TwinChartFrame 和 TwinList 组合出可预算的条形图与分页列表。单行示例按真实的 30px 记录高度预算，只分配行间空间；长标签换行时应重算实际行高。这些高度只适用于该示例。冷库监测曾出现内边距为 20px、按钮到底边为 43.86px，两者相差的 23.86px 是未分配余量。

## 真实接入示例

下面的模块放入 TwinSurface → TwinWorkspace → TwinSidePanel 即可。records 的每项是 {name, v, prev}，图例顺序对应本期 v、对照期 prev。

```jsx
import {TwinPanel, TwinSummaryMetric, TwinTrendChart, TwinSplit, TwinDataRow} from '@twin/ui'
import '@twin/ui/styles.css'

export function SampleReceipts({records}) {
  const received = records.reduce((n,r) => n + r.v, 0)
  return <TwinPanel title="样品交接" contentLayout="composition">
    <TwinSummaryMetric name="累计收样" value={received} unit="件"
      legend={ [['本期','var(--chart-2)'],['对照期','var(--chart-1)']] }/>
    <TwinTrendChart data={records} labels={['本期','对照期']}
      sizing="auto" aspectRatio={2} minHeight={160} maxHeight={190}/>
    <TwinSplit minPrimary={200} minSecondary={145}
      primary={<TwinDataRow label="收样" value={received+' 件'}/>}
      secondary={<TwinDataRow label="时段" value={records.length}/>} />
  </TwinPanel>
}
```

独立示例还支持 budget=fixed（明细模块高 228px）和 budget=bounded（200–300px），均可与宽度、侧栏和数据量参数合用。

展示站入口为 `#patterns/composition-lab`。独立工程 `examples/consumer/visual-layout.html` 从本地安装包导入，无业务布局样式。参数支持 width=384/440、sides=left/both、density=low（3 条，默认 36 条）。

### 名称与值的网格

在 TwinMetricGrid 内直接排列 TwinDataRow 时，每行按实际内容定高。单行最少 28px，多行名称和说明可以增高。指标卡或混合内容继续沿用卡片网格的 102px 最小行高。

```jsx
<TwinMetricGrid>
  {facts.map(({label,value}) => <TwinDataRow key={label} label={label} value={value}/>)}
</TwinMetricGrid>
```

### 公共侧栏空间预算（1.6.1）

固定预算包括工作区和面板内边距、标题行 28px、标题至正文 12px、图例组至图表 16px、指标卡间距 8px、字号和控件尺寸。整体毛玻璃模块间固定 20+1+20px（标准方案），实色与轻透沿用卡片内边距 16px 和卡片间 12px。项目已显式设置的设计值同样不随空间变化。

先按内容排版。纯文字行保留内容高度，空标题省去标题行；每个间距只由一层负责。以下为 sizing="auto" 的收缩契约；允许增高的主图采用后文 1.6.2 的 bounded 模式。自然偏好高度由图宽、aspectRatio 和 minHeight/maxHeight 决定。算法实测真实行轨道，在可用范围内保留最大的图表高度；达到下限时报告剩余缺口。固定图、圆环、fill 和业务显式轨道保留各自尺寸契约。auto 图在空间有余时保留自然高度。

在 TwinSidePanel 设置 overflowPolicy。默认 report，通过 onBudgetChange 回调（或 twin-budget-change DOM 事件）返回 {available, preferred, required, deficit, policy}，单位为逻辑 CSS px；缺少回调时未解超限会输出控制台诊断。report 在面板边界裁切超出区域，并将缺口交给宿主处理。scroll 是项目显式选择的侧栏连续滚动兜底。paginate 配合 listPageSize 和 TwinList，按配置的每页记录上限浏览全量数据，保留模块顺序；仍超限时继续报告。已有业务 CSS 显式设置的溢出行为由业务负责。示例：

```jsx
<TwinSidePanel overflowPolicy="paginate" listPageSize={4} onBudgetChange={trackBudget}>
  <TwinPanel title="设备记录"><TwinList items={records} renderItem={renderRecord}/></TwinPanel>
</TwinSidePanel>
```

### 有余量的主图与密集明细（1.6.2）

自由侧栏先预留规范间距。吞吐柱图等主要绘图区使用 sizing="bounded"，height 表示首选高度，minHeight 和 maxHeight 限定缩放范围。优先保留完整内容，空间富余时将余量分给已有上下界的主图。多个主图按各自剩余弹性范围分配；全部达到上限后保留合理底部空白。固定高度继续使用 fixed，按宽度确定自然高度继续使用 auto。

在 TwinList 上同时指定 pageSize 和 minPageSize 可让普通列表、横向条形排行按实测行高分页。侧栏先尝试缩小图表；若仍超限，再调节页内行数，计入分页按钮自身高度。分页带来的余量可回到主图。分页以记录偏移定位，全部记录可前后浏览。没有可调区域或已到下限时，使用侧栏已选的超限策略。

```jsx
<TwinBarChart data={throughput} sizing="bounded" height={128} minHeight={96} maxHeight={220}/>
<TwinList items={ranks} pageSize={6} minPageSize={2} getKey={r=>r.id}
  renderItem={r=><TwinProgressRow label={r.name} value={r.percent} detail={r.detail}/>}/>
```

## 开发验收：从现象定位到实现

| 现场现象 | 先量什么 | 对应实现与复测 |
|---|---|---|
| 同宽面板看起来一大一小、画框外还能看到场景 | 读 CSS 逻辑宽与 getBoundingClientRect 显示宽，核对显示宽 ÷ 逻辑宽及祖先缩放次数；检查画框四边、场景投影和浮层 | TwinCanvas 是全屏 UI 的缩放所有者。复测 tools/verify-v16-screen.mjs、verify-proportional-adaptation.mjs、verify-scene-frame.mjs。 |
| 图表传入高度与画面不同 | 同时量模块、图框、实际 SVG；把显示值除以画布 scale。检查当前是 fixed、fill、auto 还是 bounded，以及父级是否给 fill 明确可用高度 | src/patterns/twin/chart-frame.jsx、charts.jsx；检查独立 React 和原生挂载的真实包，见 tools/verify-v15-consumer.mjs。 |
| 两行事实占了两张指标卡的高度 | 检查 TwinMetricGrid 的直接子项是否为 TwinDataRow；混合卡片网格有不同的最小轨道 | visual-layout.css；先去除重复容器和空占位，再测文本换行。禁止局部负 margin 补偿。 |
| 分隔线过近、底部空白大 | 量实际分隔线前后、末模块盒及末行字形；判断空白在图内还是模块外。检查主图是否被显式 fixed 锁住 | tools/side-budget/verify.cjs、overview.cjs。用可调主图消化余量，达到上限后保留剩余空间。 |
| 加几条记录就滚动或丢数据 | 在固定间距下计入图表下限、完整行高和分页导航占高；逐页核对记录标识，包括最后一页 | src/patterns/twin/side-budget.js、layout.jsx。长横条排行可用 TwinList 包装 TwinProgressRow；分组柱图保持柱宽，分类过密时保留横向访问。 |

对自由组合记录实际可用高度、首选总高、分配后总高、缺口、实际 SVG、末项可见边界与滚动位置。临界用例覆盖刚好容纳、差 1/19/43px、严重超限、内容稀疏、重排及切换宽度。字体加载和布局稳定后再截图。全库回归包含三质感、双主题与双宽度；业务页只跑所选方案和实际交互。

历史依据分别见 [侧栏固定间距复现](V1.6-SIDE-BUDGET-VERIFICATION.md) 和 [园区总览实测](V1.6.2-OVERVIEW-BUDGET.md)。其中 128→155px、末模块底边 47→20px 等数值用于复现原案例，不能作为其他页面的图高或验收结论。

## 状态标签

当用户需要快速区分设备、任务或记录的状态时，优先使用 Twin UI 的彩色 `Badge`，在明细和列表中都显示完整状态文字。密集列表优先使用展示页中的浅底深字配色。同一状态在概览、详情和列表中沿用同一种颜色，语义相同的状态可以共用颜色。项目已有状态色约定时沿用该约定。

设备场景示例中，「正常」「运行」「在线」共用绿色，「维护中」用紫色，「计划」用蓝色。业务未定义含义的状态保留原文，可用中性徽标。告警颜色按业务已定义的严重程度使用。

```jsx
import { Badge } from '@twin/ui/ui/badge'
import { TwinDataRow } from '@twin/ui'

<TwinDataRow label="制冷机组-01" detail="A/B 温区"
  value={<Badge tone="success">运行</Badge>} />
```

## 分析图表与入场动效

在「组合示例」查看图表。瀑布流按可用宽度分列，验收须覆盖实际列宽以及 384 / 440px 两档参考面板。使用包根导出，挂在 TwinSurface 内。组件调用页及 API.md 提供逐图调用。双系列图将 TwinLegend 放在 TwinPanel（contentLayout="chart"）中、主图上方独立成行，按系列顺序标注本期和上期。图表使用当前主题的色阶，只有明确的告警阈值才启用警告和危险语义色。

| 阅读任务 | 组件与数据 |
| --- | --- |
| 同单位的柱线对照、逐期查看两列原值 | TwinComparisonChart 的 data 为 {name,v,prev}[]。variant="combo" 本期柱、上期线，"band" 双线间填充并逐列显示两个值。labels 为 [本期,上期]，domain 默认 [0,'auto']。 |
| 横向点位、单值排名、成对变化 | TwinPointChart 的 variant 为 dot、lollipop 或 slope。data 为 {name,v}[]，slope 还需 prev，左为上期、右为本期。domain 为两端数值，默认 [0,100]，unit 默认 %。非零起点需呈现范围，棒棒糖按零基线比较。 |
| 按类别及日期交叉查次数 | TwinMatrixChart 的 columns 是列名数组，data 为 {name,values}[]。每行非负次数按列对应，零值为小点，缺值显示 —。可选 threshold 为进入危险等级的下限，设置时附图例。 |
| 整体构成 | TwinWaffleChart 的 data 为 {name,value}[]，非负原值以累计边界舍入为 100 个点。图例保留原数和实际占比。需要连续精确分段时用 TwinCompositionBar，排名用 TwinRankingPanel。 |
| 单一完成率及多目标比较 | TwinRadialChart 的 ring、gauge 传百分数 value、短 label 和可选明细 data（{name,value}[]，unit 为明细单位）。mini 和 concentric 用同结构 data 表示多个独立百分数。环厚沿用环图参数，小型进度环和多层进度环沿用进度厚度。过多目标分组展示。 |
| 多维度得分 | TwinRadarChart 的 data 为至少三项 {name,value}，使用同一百分制，建议 3–6 项短标签。所有百分数传 0–100 的数值。 |

比较图、点图、矩阵和雷达图沿用 TwinChartFrame 的 height、sizing、minHeight、maxHeight、aspectRatio。折线、面积、柱线组合和双线差异带等趋势图必须适配容器，不得出现滚动条。保留所有数据点和提示框，按等步长抽样横轴标签，允许省略尾标。差异带下方明细过密时等距显示，完整值可通过提示框查看。仅密集分类柱图、点图和矩阵等非趋势图可在图内滚动。紧凑环组和百点图按内容自然排版。不要为塞入卡片缩小轴文字或挤压间距。

标准样板和分析图表挂载时播放一次，图表库样例首次进入视区播放。按需以业务周期作为 React key 重播，不使用实时时间作为 key。系统开启减少动态效果时直接呈现最终状态。验收时检查动画起止、主题切换、缩放、明细对齐以及两档宽度下的溢出和可达性。

按项目方案的 primaryColor 和 chartPalette 统一设置 TwinSurface 或 TwinViewport。默认同色梯度，彩色模式以主色、辅助色、浅主色、深主色约 6∶3∶2∶1 的视觉权重组织页面。此比例仅指导用色，不能改变数值、排序、扇区和进度比例。单系列默认用主色，次要指标可显式指定辅助色，同期对比用 --chart-2 和 --chart-1。多分类依次使用 --chart-2、3、1、4，第五类用辅助色深阶 --chart-5。默认蓝配青，全页只引入一种辅助色。维修、预警等有明确业务语义时才额外引入橙色，不给普通分类随机分配状态色。图例与数据标记共用变量。同一连续序列保持同色，预警、危险、成功等业务语义色独立。验收切换主题及配色后的实际填充、描边、图例和浮层。

### 聚焦趋势与分格占比

- 单系列以最新值为重点时用 `TwinFocusChart`。传入按时间顺序排列的 `data={[{name:'周一',value:168},{name:'周二',value:216}]}`、`label` 和 `unit`。用 `variant="bar"` 看规模，`variant="line"` 看变化。虚线取全部点的算术平均值。悬停或用左右键、Home、End 检视数据，离开后回到末项。刻度等距抽样，不删点。
- 用 `variant="range"` 展示区间，数据格式为 `{name:'周一',low:19,value:24}`。上界不得低于下界，区间不绘制均值。需要精确读轴或同期对比时，沿用带坐标轴的标准图表。
- 默认 `tone="primary"`，少数次要指标可用 `tone="accent"`。蓝色搭青，紫色搭天蓝，青绿搭蓝，暖橙搭钴蓝，玫红搭紫。单套方案只选一组。异常、预警、维修和成功状态继续使用语义色。
- `TwinCompositionBar variant="ticks"` 适合用分格纹理对照少量分类的数量和占比。图例显示精确数量，分格仅作纹理。占比很小或需要比较细微差异时沿用连续条。
