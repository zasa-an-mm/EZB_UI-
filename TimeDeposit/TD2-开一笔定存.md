# TD2 · 开一笔定存

> **状态：待校准。** 按页面从上到下、区域内从左到右描述。金额、存期、用途、日期及结果按返回展示；不将样例金额与利率写成固定业务规则。

## §1 TD2-02 金额与试算

1. **页面与标题：**导航沿用 [EzbScaffold](../基础组件/EzbScaffold.md) 与 [EzbAppBar](../基础组件/EzbAppBar.md)，返回定存主页；底 `bgBase`、正文左右16px。标题“How much to put in?”，28px / w700 / 行高33px / `textPrimary`，距导航操作区底缘约14px（预估，待校准）。
2. **金额输入：**标题下16px，底 `bgSurfaceRaised`、设计圆角14px（与正式16px档位差异待校准）、左右16px／上下14px。左币种符号与金额均34px / w700 / 行高40px，符号 `textSecondary`、金额 `textPrimary`，间4px。预填主页金额并全选，首次进入自动聚焦，使用系统小数键盘；存期与用途同时带入。
3. **余额说明：**金额框下8px显示“Available {可用余额} · Minimum {起存额}”，13px / w400 / 行高18px / `textSecondary`。
4. **资料卡：**余额说明下20px，底 `bgGlass`、圆角20px、背景模糊13px、左右16px／上下6px；卡内从上到下为 Term、Saving for、At maturity、Interest at maturity、Back on {到期日}。各行上下内边距12px、行间0px，标签左对齐15px / w400 / 行高20px / `textSecondary`；值右对齐15px / w600 / 行高20px / `textPrimary`，距标签至少12px。
5. **可编辑行：**Term 值“{存期} · {年利率}”，Saving for 值为用途名、未选时“Add · Optional”，At maturity 值为当前到期处理，初始“Renew with interest”。三行尾随 `chevronRight`16×16px / `iconTertiary`，距值12px；分别点击打开§3、§5、§4，选择后回填原页。末两行只展示到期利息与本息合计，无箭头。
6. **Continue：**固定在系统键盘上方约12px、左右16px（间距预估，待校准），按钮铺满内容宽、最小高56px、圆角28px、左右内边距24px，17px / w600 / 行高23px。正常底 `brandPrimary`／字 `textOnBrand`，金额无效时底 `bgDisabled`／字 `textDisabled`、不可点击；点击进入§6，正文可滚动且避让键盘与按钮。

## §2 TD2-02a／b 金额状态差异

1. **低于起存额：**金额下8px原余额说明位置显示“The minimum is {起存额}.”，13px / w400 / 行高18px / `feedbackError`；金额保留，Continue 禁用，其余资料卡沿用正常态。
2. **超过余额：**同位置显示“More than your available {余额}.”，13px / w400 / 行高18px / `feedbackError`；同排右6px显示“Use {余额}”，13px / w600 / 行高18px / `textBrand`。点击 Use 回填可用余额并更新试算，输入无效时 Continue 禁用。
3. **可用余额低于起存额：**补救操作显示 Add money；目的页尚未定稿，保留入口视觉，不补充充值页面或跳转结果。

## §3 TD2-01 选存期半框

1. **容器与标题：**覆盖金额页，底 `bgElevated`、顶部圆角24px、左右16px；顶部5px居中抓手36×5px、圆角约3px、底 `bgTrack`，抓手下20px为标题。遮罩 `bgOverlayScrim`，底部避让设备安全区。标题“Choose a term”，22px / w600 / 行高28px / `textPrimary`；下8px说明“The rate is fixed for the whole term.”，15px / w400 / 行高20px / `textSecondary`。设计标题行高27px与正式28px冲突，待校准。
2. **选项：**说明底缘下20px为首个选项容器，项间8px；圆角16px、内边距16px。主文“{存期} · {年利率} a year”，17px / w500 / 行高23px / `textPrimary`；下2px说明“Ends {到期日}”，15px / w400 / 行高20px。右单选圆22×22px、距文字14px；未选项底 `bgSurfaceRaised`、副文 `textTertiary`，单选圆底 `bgControlOff`、2px / `borderControl` 描边；选中项底 `bgBrandSelected`、副文 `textSecondary`，单选圆底 `iconBrand`、内 `check`14×14px / `textOnBrand`。左侧 `calendar`22×22px / `iconPrimary`，距文字组14px。
3. **选择：**带入当前存期，列表展示返回的可售存期；点击选项即回填、更新试算并收起，不另设必经选存期整页。收起遵循 [半框通用交互](../基础组件/基础页面.md#§7-半框sheet收起交互)。

## §4 TD2-03 到期处理半框

1. **容器与标题：**容器、抓手、遮罩、内边距及标题样式沿用§3；标题“When it matures”，下8px说明“You can change this any time before it matures.”，15px / w400 / 行高20px / `textSecondary`。
2. **选项布局：**说明下20px为首项容器，项间8px；每项圆角16px、内边距16px。左图标22×22px / `iconPrimary`，距文字组14px；主文17px / w500 / 行高23px / `textPrimary`，下2px副文15px / w400 / 行高20px。右侧单选圆、选中／未选底色与副文字色沿用§3。
3. **Renew with interest：**左 `percent`；主文“Renew with interest · Recommended”，Recommended 与主文同样式；副文“{本息} goes into a new {存期}-month deposit at that day's rate.”。
4. **Renew, pay interest out：**左 `wallet`；副文“{本金} renews. {利息} goes to your USD account.”。
5. **Pay it all out：**左 `undo2`；副文“{本息} goes back to your USD account.”。
6. **选择：**预选当前指令，点击即回填并收起。金额页与复核页均在原页更新 At maturity，不另开整页。修改已开存单时的认证见 [TD3 修改到期处理](TD3-定存详情与到期.md#§4-td3-02-修改到期处理)。

## §5 TD2-03a 用途半框

1. **容器与标题：**容器、抓手与遮罩沿用§3；标题“What are you saving for?”，22px / w600 / 行高28px / `textPrimary`（设计27px差异待校准）。下8px说明“Optional. You can change the name and icon any time.”，15px / w400 / 行高20px / `textSecondary`。
2. **Name：**说明下20px，底 `bgField`、圆角16px、左右16px／上下14px；标签“Name”，13px / w400 / 行高18px / `textTertiary`，下2px名称17px / w500 / 行高23px / `textPrimary`。回填已有名称，点击输入框编辑，不自动弹键盘。
3. **图标区：**字段下16px为图标区，区内顶部10px、底部8px；两行四列等分，行间16px。圆形容器56×56px、内图24×24px，容器下8px为标签，13px / w400 / 行高18px / `textPrimary`、居中。未选底 `bgField`／图标 `iconPrimary`，选中底 `brandPrimary`／图标 `iconOnBrand`。
4. **图标内容：**按行从左到右：Travel／Home／Education／Car，Family／Gift／Rainy day／Just grow；矢量图分别 `plane`／`house`／`graduationCap`／`car`／`baby`／`gift`／`umbrella`／`trendingUp`。点击切换当前用途图标。
5. **Done：**图标区下16px，按钮铺满半框内容宽，最小高56px、圆角28px、左右内边距24px，17px / w600 / 行高23px，底 `brandPrimary`／字 `textOnBrand`。点击将名称与图标带回来源页并收起；通用关闭行为引用§3。

## §6 TD2-04 复核与认证

1. **页面与标题：**导航返回金额页，底 `bgBase`、左右16px；标题“Check and confirm”，28px / w700 / 行高33px / `textPrimary`，位置沿用§1。正文可滚动，底部确认操作独立。
2. **锁定提醒：**标题下24px，底 `bgGlass`、圆角16px、内边距16px；左 `shield`20×20px / `iconBrand`，距文字12px。主文“Your money is locked for {存期}”，17px / w600 / 行高23px / `textPrimary`；下4px副文“Need it early? You get your {本金} back, but no interest.”，15px / w400 / 行高20px / `textSecondary`。
3. **第一资料卡：**提醒卡下16px，底 `bgGlass`、圆角20px、左右16px／上下4px、背景模糊13px；依次 Deposit、Saving for、From，值为“{存期}-month fixed deposit · {年利率} a year”、用途名称、“USD Current account · ···· {尾号}”。From 行左侧 `idCard`20×20px / `iconSecondary`，距文字组14px；该行只读，无更换账户操作。
4. **第二资料卡：**前卡下16px，同样式；依次 At maturity、Starts、Matures on。At maturity 行右 `chevronRight`20×20px / `iconTertiary`，距文字14px，点击打开§4并原地更新；其余无箭头。
5. **资料行：**卡内每行上下内边距14px；标签13px / w400 / 行高18px / `textTertiary`，下2px值17px / w500 / 行高23px / `textPrimary`，行间1px / `borderRow`。不额外叠加行间留白，长值自然换行。
6. **合计卡：**第二资料卡下12px，底 `bgGlass`、圆角20px、左右16px／上下6px；依次 You put in、Interest、You'll get back。行上下内边距16px，标签左对齐15px / w400 / 行高20px / `textSecondary`，前两值右对齐15px / w600 / 行高20px / `textPrimary`，合计值17px / w600 / 行高23px / `textPrimary`；标签与值间12px，后两行顶部1px / `borderRow`。
7. **条款：**合计卡下8px，“The rate is fixed for the whole term. By confirming, you agree to the Fixed Deposit terms.”，13px / w400 / 行高18px / `textSecondary`。条款具体链接范围及目的页待确认，不增加勾选框。
8. **确认：**底部固定 Confirm with Face ID，按钮沿用§1主按钮；左 `scanFace`24×24px / `iconOnBrand`，距按钮左缘20px、文字居中。设备认证与已有 PIN 验证页复用 [Payment 验证](../Payment/T2-行内转账.md#§6-t2-03-验证) 中的系统认证与 PIN 输入；PIN 业务说明按本次开立定存展示，不重复定义输入槽、安全键盘或 Forgot PIN。
9. **结果：**确认后防重复提交，按返回状态进入§7；取消认证不提交。没有定稿的加载、错误或中断结果不自行补造。

## §7 TD2-05 结果页

1. **页面与图形：**底 `bgBase`、正文左右24px；状态图形居中，圆形容器内边距28px、内图标48×48px，容器顶缘距顶部安全区146px。成功 `circleCheck` / `feedbackSuccess`、容器底 `feedbackSuccessBg`；处理中 `hourglass` / `iconBrand`、底 `bgBrandSubtle`；失败 `circleAlert` / `feedbackWarning`、底 `feedbackWarningBg`；未知 `wifiOff` / `iconSecondary`、底 `bgSurface2`。
2. **标题与说明：**图形容器下24px为标题，28px / w700 / 行高33px / `textPrimary`、居中；下8px说明15px / w400 / 行高20px / `textSecondary`、居中。文字自然换行，不固定高度。
3. **底部操作：**左右16px、底部避让设备安全区；主次按钮间12px，均铺满操作区内宽、最小高56px、圆角28px、左右内边距24px、17px / w600 / 行高23px。主按钮底 `brandPrimary`／字 `textOnBrand`，次按钮底 `bgSurface2`／字 `textPrimary`。

### 状态差异

1. **已开立：**标题“Your {本金} is now saving”；说明“It earns {年利率} a year until {到期日}. We'll remind you a week before it matures.”。Done 返回定存主页；View deposit 打开 [本次存单详情](TD3-定存详情与到期.md)。
2. **处理中：**标题“We're opening your deposit”；说明“This usually takes a few minutes. Your {本金} is on hold until then, and we'll let you know when it's done.”。操作沿用成功态，页面按返回展示状态。
3. **失败：**标题“Deposit not opened”；说明“We couldn't open this deposit. No money has left your account.”。主操作 Back to Fixed deposits 回主页，次操作 Go to Help Centre；帮助目的页待确认。
4. **结果未知：**标题“We're still confirming”；说明“Your connection dropped before we heard back. Please don't try again — check Fixed deposits in a minute.”。仅显示主按钮 View Fixed deposits 回主页，不提供重复开立按钮。
