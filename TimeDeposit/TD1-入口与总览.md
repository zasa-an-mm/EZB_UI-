# TD1 · 入口与总览

> **状态：待校准。** 按页面从上到下、区域内从左到右描述。采用定稿方案 E；金额、利率、存期、日期和存单内容按返回数据展示，Mock 阶段使用合成数据。

## §1 TD1-01 首页定期卡

1. **位置与容器：**位于首页账户卡下24px、管理卡上24px，左右16px；铺满内容宽，底 `bgGlass`、圆角20px、背景模糊13px、内边距16px。首页导航、背景及底部导航沿用宿主页面。
2. **有定存：**卡内行上下内边距16px。左侧圆形容器40×40px、底 `bgField`，内百分号为文本“%”，15px / w600 / 行高20px / `iconPrimary`，居中。右文字组距容器12px；标题“Fixed Deposit”，17px / w500 / 行高23px / `textPrimary`；下0px副文“{数量} fixed deposits”，15px / w400 / 行高20px / `textSecondary`。行右本金合计17px / w500 / 行高23px / `textPrimary`，尾随 `chevronRight`20×20px / `iconTertiary`。点击进入§2。
3. **无定存：**头像、标题与副文排版沿用前项；副文改为“Earn up to {最高年利率} a year”。右侧 Open，底 `bgOnColorSubtle`、圆角19px、左右20px、按钮高38px；文字设计14px / w500 / 行高17px，正式文字档位待校准，文字颜色预估 `textPrimary`（设计使用未入本库色表的 text/on-hero，待校准）。点击进入§2。

## §2 TD1-02 定存主页 · 无定存

1. **页面与标题：**导航沿用 [EzbScaffold](../基础组件/EzbScaffold.md) 与 [EzbAppBar](../基础组件/EzbAppBar.md)，返回来源页；底 `bgBase`、正文左右16px。标题“Fixed deposits”，28px / w700 / 行高33px / `textPrimary`，距导航操作区底缘约14px（预估，待校准）。
2. **计算器卡：**标题下16px，铺满内容宽，底 `bgGlass`、圆角20px、背景模糊13px、内边距16px。标题“See what you'd earn”，15px / w500 / 行高20px / `textSecondary`；标题下留8px，再接金额区域顶部8px内边距。
3. **试算金额：**标签“If you put in”，13px / w400 / 行高18px / `textSecondary`；下2px金额“{币种符号}{金额}”，符号与数值均34px / w700 / 行高40px / `textPrimary`。金额右8px显示 `pencil`18×18px / `iconSecondary`，垂直居中；点击金额或图标进入§3。
4. **滑杆：**金额行底缘下12px，轨道6px、圆角3px，已填充 `brandPrimary`、未填充 `bgTrack`；手柄24×24px、圆形、`textStaticLight`。滑杆下左右分别显示起存额与试算上限，13px / w400 / 行高18px / `textTertiary`。拖动更新金额与收益；超过滑杆范围时数字保留，手柄停在对应端点，主页不显示金额错误。
5. **存期柱：**范围文字下留8px，柱区顶部内边距8px、底部12px；按返回的4／3／2档等分列宽、列间12px，柱底对齐。每列从上到下为利率、柱形、存期，间距均8px；利率15px / w600 / 行高20px，存期13px / w400 / 行高18px。选中柱底 `brandPrimary`、文字 `textPrimary`；未选柱底 `bgBrandSubtle`、文字 `textSecondary`；柱圆角12px。四档样例柱形分别60／80／90／100px，仅表示该稿图形尺寸，不定义利率比例算法。点击存期更新收益与 Continue 文案。
6. **收益行：**接柱区，无额外组间距；行上下内边距8px。左圆形标记40×40px、底 `bgField`，内“{存期缩写}”15px / w600 / 行高20px / `textSecondary`。右文字组距标记12px；主文“You'd earn {利息}”，17px / w500 / 行高23px / `textPrimary`；下0px副文“Get {本息} back on {到期日}”，15px / w400 / 行高20px / `textSecondary`。金额与日期显示当前试算结果。
7. **用途卡与说明：**计算器卡下16px，底 `bgGlass`、圆角20px、背景模糊13px，上下内边距16px。标题组左右16px；左“Save it for something”，15px / w500 / 行高20px / `textSecondary`，右“Optional”，13px / w400 / 行高18px / `textSecondary`；标题下8px说明“Pick a goal. You can name it and change the icon later.”，13px / w400 / 行高18px / `textSecondary`。
8. **用途选项：**说明下8px为横向滚动胶囊，首尾留16px、项间8px；圆角20px、左14px／右16px／上下10px，文字15px / w500 / 行高20px / `textPrimary`。左图标20×20px / `iconPrimary`，距文字8px；Travel、Home、Car、Education、Rainy day 分别为 `plane`、`house`、`car`、`graduationCap`、`umbrella`。未选底 `bgField`；选中外观预估用 `bgBrandSelected`（待校准），点击带入当前用途。
9. **Continue：**固定底部，左右16px、下方避让设备安全区；按钮铺满内容宽、最小高56px、圆角28px、左右内边距24px，17px / w600 / 行高23px，底 `brandPrimary`／字 `textOnBrand`。文案“Continue with {存期}”，点击将金额、存期及已选用途带入 [TD2 金额页](TD2-开一笔定存.md#§1-td2-02-金额与试算)。

## §3 TD1-02c 直接输入试算金额

1. **输入状态：**沿用§2布局，金额区域直接编辑，显示系统小数键盘；金额文字样式沿用§2，不另开弹层。输入时滑杆、收益同步更新，主页不显示起存额、余额及单笔上限错误。
2. **Done：**键盘上方显示 Done，主按钮规格沿用§2 Continue；点击收起键盘，恢复 Continue with {存期}，不创建存单。进入主页不自动弹键盘。

## §4 TD1-02 有进行中／只有已结清

1. **My deposits 标题：**有进行中存单时，页面标题下24px显示卡外分区标题“My deposits”，20px / w600 / 行高27px / `textPrimary`；右侧 `chevronRight`20×20px / `iconPrimary`，紧随文字2px。标题组左右内边距4px、底部10px。点击进入§5 Active。
2. **存单卡：**接分区标题组，底 `bgGlass`、圆角20px、背景模糊13px、内边距16px。卡头“{数量} active · {本金合计}”，15px / w500 / 行高20px / `textSecondary`；卡头底部留8px，接最多3条存单行。
3. **存单行：**行上下内边距8px；左用途图标20×20px / `iconPrimary`，置于40×40px、底 `bgField`的圆形容器，具体资源沿用该存单用途。右文字组距容器12px；名称17px / w500 / 行高23px / `textPrimary`，下0px副文“{利率} · to {到期月年}”或“{利率} · {天数} days left”，15px / w400 / 行高20px / `textSecondary`。右本金17px / w500 / 行高23px / `textPrimary`，尾随 `chevronRight`20×20px / `iconTertiary`；图文与右侧金额的间距约12px（预估，待校准）。点击进入 [TD3 详情](TD3-定存详情与到期.md)。
4. **Open a new one：**存单卡下28px显示卡外标题，20px / w600 / 行高27px / `textPrimary`，左右4px、底部10px；接§2计算器卡，移除卡内“See what you'd earn”标题，保留金额、滑杆、存期柱和收益行。下方用途卡及底部 Continue 沿用§2。
5. **只有已结清：**保留§2计算器和用途卡，不显示进行中存单卡。右上角文字操作“My deposits”，15px / w500 / 行高20px / `textPrimary`，点击进入§5 Closed。

## §5 TD1-03 我的定存

1. **页面与标题：**导航返回定存主页；底 `bgBase`、左右16px，标题“My deposits”，28px / w700 / 行高33px / `textPrimary`，标题位置沿用§2。
2. **分段：**标题下16px为 Active／Closed，项间8px；胶囊圆角、左右16px／上下11px，15px / w500 / 行高20px。选中底 `brandPrimary`／字 `textOnBrand`，未选底 `bgSurface2`／字 `textPrimary`。点击切换对应列表。
3. **Active 列表：**分段下20px为列表卡，容器、卡头与存单行沿用§4；卡头显示数量及本金合计。即将到期仍归 Active；逾期项展示在前，具体内容和顺序按返回数据展示。
4. **Closed 列表：**沿用 Active 卡与行结构；副文为“Matured {结清日}”或“Taken out early {结清日}”，允许换行；右侧显示实际拿回金额。点击进入对应已结清详情。
