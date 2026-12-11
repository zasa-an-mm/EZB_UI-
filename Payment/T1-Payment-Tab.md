# T1 · Payment Tab

> **状态：UI 校准完成。** 本文按页面从上到下、区域内从左到右描述。主方案为一张卡两行；空联系人时显示转账入口卡与 Add a payee。

可点击 SVG 的布局与点击区域遵循[基础页面 §6](../基础组件/基础页面.md#§6-svg-图标与点击区域)；尺寸、间距及点击行为按下文各处标注。

## §1 Payments 首页（T1-01）

1. **页面与背景：**底 `bgBase`，正文左右16px；背景与首页使用同套顶部背景图和 Logo 资产。背景图顶部裁切显示，底部渐隐至 `bgBase`；上方黑色遮罩从18%不透明度渐变到0。背景图上另有主题遮罩层，当前深色设计为 `rgba(10,22,32,0)`（全透明，不改变背景图颜色）；浅色暂按全透明处理。顶部位置按安全区与基础页面组合，不固定绝对 y 坐标；设计外围黄色框不属于应用 UI。容器规则见[基础页面](../基础组件/基础页面.md)。
2. **顶部 Logo 与标题：**导航容器与安全区沿用 [EzbAppBar](../基础组件/EzbAppBar.md)，本页显示 Logo 与“Payments”。Logo 34×34px、垂直居中；标题在 Logo 右侧约12px，垂直居中。标题22px / w600 / 行高24px / `textPrimary`。
3. **转账入口卡：**铺满内容列，底 `bgSurfaceRaised`、圆角20px、背景模糊13px；左右内边距16px、上下4px。距顶栏底缘20px。卡内从上到下为行内转账、海外转账两行。
4. **行内转账行：**上下内边距16px；左侧图形容器底 `bgField`、圆角20px、内边距10px；内置图标 `userCheck`，20×20px / `iconBrand`。右侧文字组距图形12px：主文“Send to an EZB account”，17px / w500 / 行高23px / `textPrimary`；副文“Free · Arrives instantly”，15px / w400 / 行高20px / `textSecondary`，主副文间距0px。尾随箭头20px，`chevronRight` / `iconTertiary`。点击进入[T2-00 账号／邮箱页](T2-行内转账.md)。
5. **海外转账行：**位于行内转账下方，沿用前行布局；左侧图标 `globe`，20×20px / `iconBrand`，容器样式与前行相同。主文“Send to another bank”，副文“SWIFT · USD”，文字属性同前行。点击进入[T3-01 银行信息页](T3-SWIFT转账.md)。两行间距0px，不加分隔线。
6. **Payees 卡与标题：**位于转账入口卡下16px，铺满内容列、圆角20px，左右及顶部内边距16px；底部内边距0px，底 `bgSurfaceRaised`、模糊13。标题“Payees”，15px / w500 / 行高20px / `textSecondary`；标题底缘距首行8px。
7. **联系人行：**最多3条，每行上下内边距16px。左侧首字母头像40px，字母15px / w600 / 行高20px / `textPrimary`，头像底 `bgField`、圆角20px；右侧文字组距头像12px。姓名或昵称17px / w500 / 行高23px / `textPrimary`；副文15px / w400 / 行高20px / `textSecondary`，显示“Last sent {金额} · {日期}”或“SWIFT · {金额} · In progress”，主副文间距0px。右侧星标为独立操作，chevron 表示转账去向，`chevronRight`20×20px / `iconTertiary`；星标`star`20×20px，已星标 `iconBrand`、未星标 `iconSecondary`，距箭头12px。点击星标不触发行点击。
   > 点击联系人进入对应的[行内金额页](T2-行内转账.md)或[海外金额页](T3-SWIFT转账.md)。姓名、尾号、最近交易金额与状态按接口返回展示；Mock 阶段使用合成数据。
8. **See all：**位于联系人行下方，上下内边距14px，文字17px / w500 / 行高23px / `textBrand`，文字水平居中，与联系人行间距0px、底距0px。至少有1个联系人即显示，点击进入[T4.1 联系人列表](T4-转账联系人.md)。
9. **Cards：**加卡后在 Payees 卡下方显示，具体内容见§3。

## §2 首页状态（T1-01）

### 空联系人（1802:2822）

1. **顶部与转账入口：**沿用§1，两条转账入口保留。
2. **Add a payee 卡：**替换 Payees 卡，主文“Add a payee”，17px / w500 / 行高23px / `textPrimary`；副文“Save someone now, pay them later”，15px / w400 / 行高20px / `textSecondary`。底 `bgSurfaceRaised`、圆角20px、左右16px、上下4px；左 `userCheck`20px / `iconBrand`置于40px `bgField`圆形底，距文字12px；主副文间距0px，右 `chevronRight`20px / `iconTertiary`。点击打开[T4 新增类型半框](T4-转账联系人.md)；不增加空态插画或替换转账入口。

### 首笔转出后（1802:2882）

1. **联系人区域：**接口返回一条联系人时，显示该联系人与 See all，其余布局沿用§1。

### 有余额、有联系人（1802:2746）

1. **联系人区域：**沿用§1，最多展示3条；联系人顺序、金额和交易状态按接口返回展示；Mock 阶段使用合成数据。

### 只收不付（1802:2958）

1. **限制提示：**显示“Sending money is paused on this account”，17px / w600 / 行高23px / `textPrimary`；说明“You can still receive money. Open Help Centre to see why and what to do next.”，15px / w400 / 行高20px / `textSecondary`。提示置于顶栏下20px、入口卡上16px，底 `bgSurfaceRaised`、圆角20px、内边距16px；左 `ban`20px / `iconSecondary`，距右文字12px，主副文间4px；帮助入口交互待确认。
2. **转账入口：**图标、文字、背景与布局沿用§1；整张转账入口卡以40%不透明度呈现禁用效果，包含卡片表面及内部两行内容。两行均不可点击，不进入转账流程；不替换图标或单独改为禁用色。

## §3 加卡后 Cards 区域（1802:3122）

1. **区域与标题：**位于 Payees 卡下方，共用内容列；沿用首页卡片表面、圆角与行组件。距上卡16px，底 `bgSurfaceRaised`、圆角20px、左右内边距16px。标题“Cards”，15px / w500 / 行高20px / `textSecondary`，距卡顶16px、距首行8px。
2. **Virtual card 行：**上下内边距16px；左侧图形容器底 `bgField`、圆角20px、内边距10px；图标 `wallet`，20×20px / `iconBrand`。右侧文字组距图形12px，主文“Virtual card ···· {尾号}”，17px / w500 / 行高23px / `textPrimary`；副文“{卡组织} · Available {可用金额}”，15px / w400 / 行高20px / `textSecondary`。右侧 chevron 20px，`chevronRight` / `iconTertiary`。尾号、卡组织与余额使用合成 Mock；没有对应定稿目的页交互，当前仅展示。
3. **Freeze card 行：**位于 Virtual card 行下方，沿用前行布局；左侧图标 `lock`，20×20px / `iconPrimary`；右侧 `chevronRight`，20×20px / `iconTertiary`（。主文“Freeze card”，副文“Turn it back on any time”，文字属性同前行。没有对应定稿冻结确认、冻结或解冻状态，当前仅展示，不绑定点击或改变状态。
4. **Manage cards：**位于卡底，文字居中、使用 `textBrand`；17px / w500 / 行高23px，上下内边距14px，与前行间距0px、底距0px。没有对应定稿目的页交互，当前仅展示。

## §4 页面适配与业务边界

1. **适配：**语义颜色按[颜色契约](../Color/AppColor.md)映射明暗主题；长文自然换行，纯文本不设固定高度。安全区分别避让。
2. **可访问性：**装饰图标不重复朗读；可交互图标有可读名称。Cards 仅展示的三项无可点击语义。
3. **页面范围：**不展示账户流水和我的收款信息入口。未定稿交互遵循[Payment 索引](README.md#已确认的未定稿交互处理)。
