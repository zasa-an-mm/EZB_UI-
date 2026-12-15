# TD3 · 定存详情与到期

> **状态：待校准。** 按页面从上到下、区域内从左到右描述。金额、名称、利率、日期、存单号及状态按返回展示；包含 App 详情、证明预览、PDF 与验真网页。

## §1 TD3-01 进行中详情

1. **页面与顶部图标：**导航沿用 [EzbScaffold](../基础组件/EzbScaffold.md) 与 [EzbAppBar](../基础组件/EzbAppBar.md)，返回来源列表或结果页；底 `bgBase`、正文左右16px。正文顶部居中用途图标26×26px / `iconPrimary`，置于底 `bgSurface1`、圆角28px、内边距15px的容器；距导航操作区底缘约14px（预估，待校准）。未设用途时图标为 `percent`，已设用途时沿用 [用途图标](TD2-开一笔定存.md#§5-td2-03a-用途半框)。
2. **金额与名称：**图形容器下8px为本金，设计36px / w700 / 行高44px / 字距−0.5px / `textPrimary`，居中；下8px“{名称} · {存期}-month fixed deposit”，17px / w500 / 行高22px / `textPrimary`，居中；未设名称时仅显示存期说明。
3. **状态：**名称下8px为 Active，13px / w600 / 行高17px，底 `feedbackSuccessBg`／字 `feedbackSuccess`，左右10px／上下4px、胶囊圆角。摘要底部内边距8px，其后16px为第一资料卡。
4. **第一资料卡：**底 `bgGlass`、圆角20px、背景模糊13px、左右16px／上下4px；依次 Rate、Started、Matures on，值为“{年利率} a year”、起息日、完整到期日。
5. **第二资料卡：**前卡下16px，同样式；依次 At maturity、Interest at maturity、Deposit number。存单号右 `copy`20×20px / `iconTertiary`，距文字14px、垂直居中；点击复制。
6. **资料行：**每行上下内边距14px；标签13px / w400 / 行高18px / `textTertiary`，下2px值17px / w500 / 行高23px / `textPrimary`，行间1px / `borderRow`，不再加组间留白。长值自然换行，不设置行高度。
7. **动作卡：**第二资料卡下16px，底 `bgGlass`、圆角20px、背景模糊13px、左右16px／上下4px。依次 Edit name and icon、Change what happens at maturity、Deposit certificate、Take out early，分别打开§3、§4、§5及 [TD4](TD4-提前取出.md)。
8. **动作行：**每行上下内边距8px；左图标20×20px / `iconPrimary`，置于40×40px、底 `bgField`的圆形容器；从上到下矢量图为 `pencil`、`calendar`、`fileText`、`undo2`。文字组距图形12px，17px / w500 / 行高23px / `textPrimary`；右 `chevronRight`20×20px / `iconTertiary`。正文可滚动，末行避让设备安全区。

## §2 TD3-01a 即将到期

1. **摘要：**沿用§1，状态改为“Active · Ends in {天数} days”，仍使用成功色胶囊；天数按返回展示。
2. **提醒卡：**摘要容器下16px，底 `bgGlass`、圆角16px、内边距16px；左 `clock`20×20px / `iconBrand`，距文字12px。主文“Renews on {到期日}”，17px / w600 / 行高23px / `textPrimary`；下4px说明“{本息} goes into a new {存期}-month deposit at that day's rate. You can change this until then.”，15px / w400 / 行高20px / `textSecondary`。其他到期处理的提醒文案按返回展示，不套用续存说明。
3. **资料卡：**提醒下12px为首卡，依次 Rate、Matures on、At maturity；再下16px为次卡，依次 Interest at maturity、Started、Deposit number。容器、字段及复制沿用§1。该定稿未展示普通详情的动作卡，不自行补齐。

## §3 TD3-01c 编辑名称与图标

1. **容器与标题：**覆盖原详情，底 `bgElevated`、顶部圆角24px、左右16px；顶部5px居中抓手36×5px、圆角约3px、底 `bgTrack`，抓手下20px为标题，遮罩 `bgOverlayScrim`，底部避让安全区。标题“Edit name and icon”，22px / w600 / 行高28px / `textPrimary`（设计27px差异待校准）；下8px说明“Only you see this. Your deposit doesn't change.”，15px / w400 / 行高20px / `textSecondary`。
2. **Name 与图标：**说明下20px为 Name 字段，字段、八项图标网格与选中／未选样式沿用 [开立用途半框](TD2-开一笔定存.md#§5-td2-03a-用途半框)。回填当前名称与图标；点击 Name 编辑。
3. **Save：**图标区下16px为 Save，样式沿用开立用途半框 Done。点击保存并收起，更新详情及列表显示；关闭行为遵循 [半框通用交互](../基础组件/基础页面.md#§7-半框sheet收起交互)。

## §4 TD3-02 修改到期处理

1. **半框：**由详情 Change what happens at maturity 打开，容器、标题“When it matures”、说明、三个选项、选中与未选状态均沿用 [TD2 到期处理半框](TD2-开一笔定存.md#§4-td2-03-到期处理半框)，预选当前指令。
2. **确认：**点击选项后使用系统 Face ID 确认；PIN 兜底复用 [已有验证页](../Payment/T2-行内转账.md#§6-t2-03-验证)。业务成功后更新详情，认证取消时保持原指令；不另加未定稿的成功页。

## §5 TD3-03 存款证明 · App 预览

1. **页面与标题：**导航返回详情，底 `bgBase`、正文左右16px；标题“Deposit certificate”，28px / w700 / 行高33px / `textPrimary`，距导航操作区底缘约14px（预估，待校准）。
2. **PDF 预览：**标题下8px，预览水平居中、保持A4比例；当前稿纸面约278px宽、圆角约4.5px，运行时按可用宽缩放。展示返回的 PDF 文件，纸面内容沿用§6，不把缩略文字字号用于 PDF 正文。
3. **验真指引：**预览下12px，底 `bgGlass`、圆角16px、内边距16px；左 `shield`20×20px / `iconBrand`，距文字12px。主文“Anyone can check it’s genuine”，17px / w600 / 行高23px / `textPrimary`；下4px说明“Go to ezb.com/verify and enter deposit no. {存单号} and code {验证码}. Or scan the QR code on the PDF.”，15px / w400 / 行高20px / `textSecondary`。链接带入本证明资料并打开§7／§8结果；PDF 二维码指向同一验真入口。
4. **底部操作：**固定底栏底 `bgBase`，左右16px、顶部16px、底部安全区加8px；Share PDF 与 Save to Files 纵向排列、间8px，均铺满内容宽、最小高56px、圆角28px、左右内边距24px、17px / w600 / 行高23px。Share PDF 底 `brandPrimary`／字 `textOnBrand`；Save to Files 为品牌文字 `textBrand`、无实底。分别打开系统分享、文件保存，取消后回预览。

## §6 TD3-03 存款证明 PDF

> 本节是独立打印版式，单位为 pt，不套用 App 主题或普通页面字号。覆盖进行中、到期结清、提前取出结清及极限内容版本。

1. **纸张与颜色：**A4竖版210×297mm、595×842pt、固定1页；左右页边距36pt、上33pt、内容宽523pt。主字#0C1B26、次字#5B6B80、辅助#8A97A8、分隔线#E4E9F0，纸底白色。
2. **页眉：**左上 Logo 占位高30pt，右侧“DEPOSIT CERTIFICATE”、标题“Fixed deposit”、存单号及开具时间／语言；Logo 定稿素材待提供。正文中央 Logo 水印高112pt、不透明度4%。字体 Inter，标题15pt / w700，页眉信息7.5pt / w400；未单独标注的行高沿用字体自动行高。
3. **说明与户名：**说明句7.5pt / w400 / 行高11pt；进行中说明“This certifies that, as at the issue date, the fixed deposit below is held with EZB in the name of the account holder.”；结清版本替换为对应状态说明。小标签“ACCOUNT HOLDER”6.5pt / w600／字距6%，户名10pt / w600，最多两行、超出以省略号结束。状态说明完整文案以对应返回证明为准。
4. **字段区标题：**“DEPOSIT DETAILS”，9pt / w700、全大写、字距6%；副说明“Amounts in USD”。字段表依次 Deposit no.、Start date、Maturity date、Interest rate、Principal、Funding account、Status；字段名列135pt、值列填充剩余宽，行内边距左右9pt／上下8pt、1pt描边、圆角4.5pt。字段名7.5pt / w400，值7.5pt / w500，本金7.5pt / w700。
5. **状态与格式：**三种版本保留相同字段，更换说明、状态及开具时间。金额千分位、两位小数、不加币种符号；日期“{日} {月缩写} {年}”、利率“{利率}% p.a.”，活期账号按 IBAN 四位分组。开具时间按客户显示时区并带 UTC 偏移。存单号、账号、验证码及金额不换行、不截断；极限金额预留999,999,999,999.99的宽度。
6. **验真块：**页脚上方27pt固定验真与签章区。左侧二维码63×63pt；旁列“VERIFY THIS CERTIFICATE”、说明、验证码。验真小标签6.5pt / w600、字距6%，说明7pt / w400；验证码8位、显示XXXX-XXXX。二维码带存单号及验证码直达验真结果；不在契约保存真实凭据。
7. **签章与页脚：**右下电子章位直径78pt，配签名线与“Authorised signatory, EZB”，7pt / w400。正式电子章待提供，虚线圈和 BANK STAMP 不出现在正式文件。页脚文字顶缘距底边30pt，6.5pt / w400；左银行法定名称与持牌信息待提供，右“Page 1 of 1”。

## §7 TD3-03b 验真网页 · 输入

1. **页首：**底 `bgBase`，正文左右16px。顶部 Logo 高24px、宽约53px，右侧“Certificate check”，13px / w400 / 自动行高 / `textSecondary`；页首左右16px，Logo 与右文分置两侧、垂直居中。浏览器地址栏与系统栏不属于网页内容。
2. **标题与说明：**页首底缘下16px，标题“Check a deposit certificate”，28px / w700 / 自动行高 / `textPrimary`；下8px说明“Enter the certificate no. and code printed at the bottom of the certificate.”，15px / w400 / 自动行高 / `textSecondary`。
3. **输入字段：**说明下24px为 Certificate no.，下12px为 Verification code；底 `bgField`、圆角16px、左右16px／上下14px。标签13px / w400 / 行高18px / `textTertiary`，下2px输入17px / w500 / 行高23px / `textPrimary`。显示用户输入或链接带入值，不把样例写成默认凭据。
4. **Check：**字段下24px，主按钮最小高56px、圆角28px、左右内边距24px、17px / w600 / 行高23px，底 `brandPrimary`／字 `textOnBrand`；点击查验并显示§8对应结果。下16px说明“Got a QR code? Scan it with your phone camera to skip this step.”，13px / w400 / 自动行高 / `textTertiary`。

## §8 TD3-03b 验真网页 · 结果

1. **页首与结果图形：**页首沿用§7，内容位于页首下16px、水平居中。圆形图标容器设计约64.48×64.48px、内图约29.76×29.76px；真实使用 `circleCheck` / `feedbackSuccess`、底 `feedbackSuccessBg`，不匹配使用 `info` / `feedbackWarning`、底 `feedbackWarningBg`。此处为网页局部尺寸，非 App 结果页规格。
2. **真实标题：**图形下12px“This certificate is genuine”，24px / w700 / 自动行高 / `textPrimary`；下12px“Certificate {编号} · issued {开具日期}”，15px / w400 / 自动行高 / `textSecondary`，均居中。
3. **摘要卡：**说明下20px，底 `bgGlass`、圆角20px、左右16px／上下4px；依次 Account holder、Amount、Dates、Status today。字段行沿用§1资料行。值分别为掩码户名、“{币种} {金额} · {存期} at {年利率} a year”、起止日期、当前状态；卡下12px核对提示“Make sure these match the certificate you were given. We never show balances or full names here.”，13px / w400 / 自动行高 / `textTertiary`。
4. **真实但已结清：**保留 genuine 标题；顶部说明下20px插入提醒卡，底 `bgGlass`、圆角16px、内边距16px，左 `shield`20×20px / `feedbackWarning`，距文字12px。主文“This deposit has ended”，17px / w600 / 行高23px / `textPrimary`；下4px说明“It was taken out early on {日期}. The money is no longer in a fixed deposit.”，15px / w400 / 行高20px / `textSecondary`；到期结清文案按返回展示。提醒下12px接摘要卡，Status today 显示对应 Closed 状态。
5. **不匹配：**图形下12px标题“We can’t match this certificate”，24px / w700 / 自动行高 / `textPrimary`；下12px说明“Check the certificate no. and code and try again. If it still doesn’t match, the certificate may not be genuine.”，15px / w400 / 自动行高 / `textSecondary`、居中。说明下24px主按钮 Try again，回输入；下12px次按钮 Contact EZB，底 `bgSurface2`／字 `textPrimary`，两按钮尺寸沿用§7 Check。联系目的页待确认。
6. **暂停说明：**不匹配页次按钮下16px显示查验暂停说明，13px / w400 / 自动行高 / `textTertiary`；次数与时长按返回配置展示，设计中5次／1小时是示意，不定义为固定规则。

## §9 TD3-01b／e 已结清详情

1. **摘要与动作：**沿用§1摘要布局；顶部显示该存单结清金额，未设用途时图标 `percent`。状态文案为“Closed · Matured”或“Closed · Taken out early”，定稿仍用 `feedbackSuccessBg`／`feedbackSuccess`。资料区后16px只保留 Deposit certificate 动作卡，不显示编辑或提前取出。
2. **到期回活期：**首卡 Started、Matured on、Paid to current account；次卡 Rate、Interest earned、Deposit number；顶部为本息合计。容器与字段沿用§1。
3. **本息续存：**首卡 Started、Matured on、Renewed；次卡 Rate、Interest earned、Deposit number、New deposit。Renewed 展示续入本息，新存单号按返回显示；未定稿编号跳转不绑定点击。
4. **本金续存：**首卡 Started、Matured on、Renewed、Paid to current account；分别展示续存本金及回活期利息，次卡同前项。顶部按返回的结清合计展示。
5. **提前取出：**首卡 Started、Taken out early on、Paid to current account；次卡 Rate、Interest earned、Deposit number。顶部为退回本金，利息显示返回值，样例为0。

## §10 TD3-01f／g 到期未转回

1. **摘要：**布局沿用§1，顶部显示待转金额；胶囊“Overdue · not paid out”，底 `feedbackWarningBg`／字 `feedbackWarning`（设计底使用警示色16%不透明度，与正式背景14%差异待校准），尺寸沿用§1状态标签。显示在 Active 列表中。
2. **活期受限提醒：**摘要容器下16px为提醒卡，底 `bgGlass`、圆角16px、内边距16px。左 `shield`20×20px / `feedbackWarning`、距文字12px；主文“We couldn’t pay this out”，17px / w600 / 行高23px / `textPrimary`；下4px说明“It matured on {到期日}, but your current account can’t receive money right now. The money stays here safely, with no extra interest.”，15px / w400 / 行高20px / `textSecondary`。
3. **活期恢复提醒：**同位置主文“Move your money to your current account”；左 `shield`20×20px / `iconBrand`；说明“Your current account is back to normal. We can’t move it automatically now, so tap below. If it’s still here 6 months after it matured, we’ll handle it as regulations require.”。字号、间距同前项，说明作为页面返回文案展示，不在前端定义处置规则。
4. **资料卡：**提醒下16px为首卡 Rate、Started、Matured on；再下16px为次卡 Waiting to go to、Interest earned、Deposit number。字段及复制样式沿用§1，Waiting to go to 显示本人 USD 活期尾号。
5. **动作卡：**资料卡下16px，容器与行布局沿用§1；依次 Move to current account、Contact us、Deposit certificate。受限时 Move 行禁用，文字 `textDisabled`、图标 `iconSecondary`，下2px说明“Available once your account is back to normal”，15px / w400 / 行高20px / `textSecondary`；恢复后主文“Move {待转金额} to current account”，正常文字 `textPrimary`，点击使用 [TD4 认证](TD4-提前取出.md#§1-td4-01-提前取出确认半框)。三个动作左图依次 `arrowUpRight`、`info`、`download`；Contact us 目的页及转出结果页未定稿，不自行补造。

## §11 TD3-04 续存新存单

1. **摘要：**沿用§1，状态为 Active；金额、年利率、日期及编号显示新存单返回值。
2. **资料：**首卡 Rate、Started、Renewed from、Matures on；次卡 At maturity、Interest at maturity、Deposit number。Renewed from 显示旧存单号，不增加未定稿跳转。
3. **操作：**保留§1四个动作，旧单在 Closed 中显示；新旧存单分别展示各自资料。
