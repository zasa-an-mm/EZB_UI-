# T3 · SWIFT 转账

> **状态：待校准。** 按页面及弹层从上到下描述，列表复用一条行结构。预估视觉规格就地标注；国家配置、费用、金额、日期和状态直接展示返回数据，Mock 阶段使用合成数据。

## §1 T3-01 银行信息

1. **页面与标题：**导航沿用 [EzbScaffold](../基础组件/EzbScaffold.md) 与 [EzbAppBar](../基础组件/EzbAppBar.md)，返回 Payment；底 `bgBase`、正文左右16px。标题“Their bank details”，28px / w700 / 行高33px / `textPrimary`，距导航操作区底缘14px（预估，待校准）。下8px说明“We send in US dollars by SWIFT.”，15px / w400 / 行高20px / `textSecondary`。
2. **Country：**说明下24px，底 `bgSurfaceRaised`、圆角16px、左右16px／上下14px；标签“Country”，13px / w400 / 行高18px / `textTertiary`，下2px值17px / w500 / 行高23px / `textPrimary`；空占位“Choose a country”、`textTertiary`。右 `chevronDown`20×20px / `iconSecondary`，距文字12px（预估，待校准）。初始仅显示此字段，不预填国家；点击打开§2。
3. **账号字段：**选择国家后，在 Country 下12px显示 IBAN 或 Account number；底色、圆角、内边距、标签和值样式沿用 Country，手输项无下拉箭头。右 `userCheck`20×20px / `iconSecondary`，点击打开已有海外联系人半框（预估，待校准）。字段下4px显示返回的格式说明，13px / w400 / 行高18px / `textSecondary`，例如 IBAN 长度／国家前缀或“As shown on their bank statement”。
4. **美国 ABA：**美国分支在账号下12px增加“ABA routing number”，样式沿用账号字段；下4px辅助说明“9 digits · on their cheque or bank app”，13px / w400 / 行高18px / `textSecondary`（间距预估，待校准）。其他国家附加字段按返回配置展示，不从样例自行补字段。
5. **SWIFT：**前字段下12px，标签“SWIFT / BIC code”，样式沿用账号字段，手动输入。查到银行后，字段字段内辅助行回显“{银行名} · {城市}”，13px / w400 / 行高18px / `textTertiary`；左银行标志14×14px、圆角4px，使用返回素材，设计为示意资产，资源可用性待确认。
6. **核对提醒：**字段组下16px，底 `bgGlass`、圆角16px、内边距16px，左 `info`20×20px / `iconSecondary`，距文字12px；主文“Check these with your recipient”，17px / w600 / 行高23px / `textPrimary`，下4px说明“Money sent to a wrong account may be hard to get back.”，15px / w400 / 行高20px / `textSecondary`（预估，待校准）。
7. **Continue：**提醒下24px，主按钮最小高56px、圆角28px，17px / w600 / 行高23px，正常 `brandPrimary`／`textOnBrand`，禁用 `bgDisabled`／`textDisabled`，左右内边距16px（预估，待校准）。资料不完整时禁用，点击进入§3。

### 银行页状态差异

1. **已有联系人：**选择半框的搜索、头像、姓名与银行尾号行结构沿用 [T2 选择联系人半框](T2-行内转账.md#§2-选择已有联系人半框)。选中后关闭半框，回填国家、账号与 SWIFT，只读但保留正常字色；字段下显示“In your payees”，13px / w400 / 行高18px / `textSecondary`。可再次点击联系人图标重选；Continue 仍先进入收款人信息页。
2. **SWIFT 未找到：**SWIFT 字段下4px显示“We can't find a bank with this code.”，13px / w400 / 行高18px / `feedbackError`，保留输入（预估，待校准）。
3. **IBAN 错误：**IBAN 字段同位置显示“This IBAN doesn't look right. Check the country code and the digits.”，样式沿用 SWIFT 错误。
4. **不支持国家：**Country 字段下显示“We can't send money to this country.”，样式沿用 SWIFT 错误；隐藏后续账户字段，Continue 禁用。

## §2 银行国家选择半框

1. **容器与标题：**底 `bgElevated`、顶部圆角24px、左右16px、顶部5px；抓手36×5px、圆角3px、底 `bgTrack`，抓手下20px为标题，遮罩 `bgOverlayScrim`、底部避让安全区（预估，待校准）。标题“Country of their bank”，22px / w600 / 行高28px / `textPrimary`。
2. **搜索：**标题下16px，底 `bgSurfaceRaised`、圆角16px、左右16px／上下14px；占位“Search country”，17px / w500 / 行高23px / `textTertiary`，左 `search`20×20px / `iconSecondary`、距文字12px（预估，待校准）。输入筛选国家。
3. **国家行：**搜索下16px，行上下内边距12px；国家名17px / w500 / 行高23px / `textPrimary`，有字段说明时下2px显示15px / w400 / 行高20px / `textSecondary`，例如“IBAN”“Account number”“Account number + ABA”；选中勾 `check`20×20px / `iconBrand`在行右侧，距文字12px（预估，待校准）。选项与顺序按返回展示；点击回填国家并关闭半框。

## §3 T3-02 收款人和地址

1. **页面与标题：**导航沿用基础组件，返回银行信息页；底 `bgBase`、左右16px。标题“Who gets the money?”，28px / w700 / 行高33px / `textPrimary`，距导航操作区底缘14px；下8px说明“Use the name on their bank account.”，15px / w400 / 行高20px / `textSecondary`（间距预估，待校准）。
2. **姓名：**说明下24px，标签“Name on their account”，13px / w400 / 行高18px / `textSecondary`；下2px输入17px / w500 / 行高23px / `textPrimary`，占位“Full name or company name”、`textTertiary`。底 `bgSurfaceRaised`、圆角16px、左右16px／上下14px（预估，待校准）。不分企业／个人输入组。
3. **地址组标题：**姓名下24px“Their address”，20px / w600 / 行高27px / `textPrimary`；下12px开始字段组（预估，待校准）。
4. **Country：**沿用上页国家，只读；字段视觉沿用姓名，正常文字色，不显示为禁用灰字。
5. **City：**Country 下12px，标签“City”，占位“e.g. Dubai”，字段视觉沿用姓名；有城市列表时右侧 `chevronDown`20×20px / `iconSecondary`，点击打开§4。没有城市列表时直接手输，无箭头。
6. **街道与邮编：**City 下依次“Street and building (optional)”“Post code (optional)”，字段间12px，视觉沿用姓名；示例占位分别“e.g. Office 1204, Al Moosa Tower”“e.g. 00000”，不作为输入默认值。
7. **美国地址：**Country 后依次 Street address、Apt, suite or floor (optional)、City、State、ZIP code，字段间12px。手输项沿用姓名字段，State 右侧 `chevronDown`20×20px / `iconSecondary`；ZIP 下4px说明“5 digits, or ZIP+4”，13px / w400 / 行高18px / `textSecondary`（视觉预估，待校准）。必填与附加字段按返回的国家配置处理。
8. **Continue：**跟随内容，最后字段下24px；样式沿用§1，进入§5，不在此页增加保存联系人认证。长表单可滚动，输入避让键盘。

### 收款人页状态差异

1. **已有联系人：**姓名与地址回填只读；说明改为“Saved with this payee. To change it, add them again.”，样式不变。Continue 进入金额页；返回上页可重选联系人。
2. **缺少城市：**City 字段下4px显示“Enter the city.”，13px / w400 / 行高18px / `feedbackError`，保留其他输入（预估，待校准）。

## §4 城市选择半框

1. **容器与搜索：**底 `bgElevated`、顶部圆角24px、左右16px；顶部5px居中抓手36×5px、圆角3px、底 `bgTrack`，抓手下20px为标题或内容，遮罩 `bgOverlayScrim`、底部避让安全区；搜索框底 `bgSurfaceRaised`、圆角16px、左右16px／上下14px，占位“Search city”，17px / w500 / 行高23px / `textTertiary`，左 `search`20×20px / `iconSecondary`、距文字12px（预估，待校准）。
2. **城市列表：**搜索下16px，城市名17px / w500 / 行高23px / `textPrimary`，上下内边距16px；选中勾 `check`20×20px / `iconBrand`在右侧（预估，待校准）。城市按返回列表展示，选中回填并关闭。
3. **Other：**固定在半框底部，不随城市列表滚动；主文“Other”，17px / w500 / 行高23px / `textPrimary`，下2px说明“Not listed? Type the city name”，15px / w400 / 行高20px / `textSecondary`，上下内边距16px（预估，待校准）。选择后回表单，City 显示 Other，下12px增加 City name 输入，字段样式沿用姓名。
4. **搜索无结果：**列表区域显示“No city found”，15px / w400 / 行高20px / `textSecondary`，下16px可选行“Use ‘{输入}’”，17px / w500 / 行高23px / `textPrimary`；下2px“Enter it as your city”，15px / w400 / 行高20px / `textSecondary`（预估，待校准）。点击回表单，City 为 Other，City name 回填输入内容。

## §5 T3-03 金额、费用与用途

1. **标题与对象：**导航沿用基础组件，返回收款人信息页；底 `bgBase`、左右16px。标题“How much to send?”，28px / w700 / 行高33px / `textPrimary`；下8px“To {姓名} · {银行}”，15px / w400 / 行高20px / `textSecondary`。
2. **金额：**对象说明下24px，底 `bgField`、圆角16px、左右16px／上下14px；货币符号与金额间4px，金额34px / w700 / 行高40px / `textPrimary`，符号 `textSecondary`（预估，待校准）。使用系统数字键盘。
3. **费用卡：**金额下12px，底 `bgGlass`、圆角20px、左右16px／上下6px；首行 Who pays fees、次行 Fee，各行上下内边距12px。
4. **余额与额度：**费用卡下8px，“Available {余额} · International limit left {剩余额度}”，13px / w400 / 行高18px / `textSecondary`。
5. **费用行内容：**首行左“Who pays fees”、右当前方式及 `chevronRight`16×16px / `iconTertiary`；次行左“Fee”、右费用。标签15px / w400 / 行高20px / `textSecondary`，值15px / w600 / 行高20px / `textPrimary`；值到箭头12px。仅首行可点击，打开§6；Fee 只读。
6. **用途：**余额说明下12px，标签“Purpose of transfer”，13px / w400 / 行高18px / `textSecondary`；下2px选中值17px / w500 / 行高23px / `textPrimary`，空时不预选。底 `bgSurfaceRaised`、圆角16px、左右16px／上下14px，右 `chevronDown`20×20px / `iconSecondary`（预估，待校准）。点击打开用途半框。
7. **用途半框：**底 `bgElevated`、顶部圆角24px、左右16px；顶部5px居中抓手36×5px、圆角3px、底 `bgTrack`，抓手下20px为标题或内容，遮罩 `bgOverlayScrim`、底部避让安全区；选项上下内边距16px，17px / w500 / 行高23px / `textPrimary`，选中勾 `check`20×20px / `iconBrand`在右侧（预估，待校准）。选项显示返回字典；设计样例为 Payment for goods、Payment for services、Family support、Salary or wages、Investment、Other。选择回填当前交易用途并关闭，不另开独立用途页。
8. **Continue：**用途下24px，样式沿用§1；金额无效或费用加载中禁用，点击校验后进入§7。未选用途时在字段下4px显示“Choose a purpose.”，13px / w400 / 行高18px / `feedbackError`（预估，待校准）。

### 金额与费用状态差异

1. **费用方式：**SHA 显示“Shared (SHA)”和返回费用；OUR 显示“You pay all (OUR)”和返回总费用；BEN 显示“They pay all (BEN)”，Fee 显示“Paid by them”。页面不自行推算费用或对方实收。
2. **费用优惠：**Fee 右侧原价15px / w400 / 行高20px / `textTertiary`、划线，右8px显示 Free／新价15px / w600 / 行高20px / `textPrimary`。同行优惠标签底 `bgBrandSelected`、圆角13px、左右8px／上下4px，13px / w500 / 行高18px / `textBrand`；右信息图标 `info`14×14px / `iconBrand`、距文字4px（预估，待校准）。标签可显示 Limited offer、Save {优惠额}、{次数} free left、First one free，按返回活动展示。
3. **优惠说明半框：**点击标签打开，底 `bgElevated`、顶部圆角24px、左右16px；顶部5px居中抓手36×5px、圆角3px、底 `bgTrack`，抓手下20px为标题或内容，遮罩 `bgOverlayScrim`、底部避让安全区；标题“Our SWIFT fee is waived”，22px / w600 / 行高28px / `textPrimary`；下8px活动时效13px / w400 / 行高18px / `textSecondary`，下16px活动正文15px / w400 / 行高20px / `textSecondary`，下16px Offer terms，15px / w500 / 行高20px / `textBrand`，下24px Got it 主按钮（预估，待校准）。内容按返回展示，Got it 关闭；条款目的页待确认。
4. **超国际额度：**金额下4px显示“Over your international limit — {剩余额度} left today.”，13px / w400 / 行高18px / `feedbackError`；下8px Change limit，15px / w500 / 行高20px / `textBrand`（预估，待校准）。Continue 禁用，限额页正文不在本文展开。

## §6 T3-04 谁付费用半框

1. **容器与标题：**底 `bgElevated`、顶部圆角24px、左右16px；顶部5px居中抓手36×5px、圆角3px、底 `bgTrack`，抓手下20px为标题或内容，遮罩 `bgOverlayScrim`、底部避让安全区，标题“Who pays the fees?”，22px / w600 / 行高28px / `textPrimary`；下8px“Banks along the way may charge their own fees.”，15px / w400 / 行高20px / `textSecondary`（容器预估，待校准）。
2. **选项行：**说明下16px，依次 SHA、OUR、BEN，行底 `bgSurfaceRaised`、圆角16px、内边距16px，行间12px。主文17px / w500 / 行高23px / `textPrimary`，下4px说明15px / w400 / 行高20px / `textSecondary`；右选中勾 `check`20×20px / `iconBrand`，距文字12px（预估，待校准）。
3. **SHA：**主文“Shared (SHA)”，同行 Recommended 标签13px / w500 / 行高18px / `textBrand`，底 `bgBrandSelected`、左右8px、圆角9px（预估，待校准）；说明“You pay our {费用} fee. Other banks may deduct theirs from what they receive.”。
4. **OUR：**主文“You pay all (OUR)”；说明“You pay {总费用} in total, including other banks’ fees. They get the full amount.”。
5. **BEN：**主文“They pay all (BEN)”；说明“All fees come out of what they receive. We can’t tell how much in advance.”。
6. **选择：**按当前返回方式显示选中项；点击更新选择并关闭，金额页刷新费用。取消关闭的具体手势行为待确认，不新增优惠 banner 或费用详情页。

## §7 T3-06 复核

1. **页面与标题：**导航沿用基础组件，返回金额页；底 `bgBase`、左右16px。正文标题“Check and send”，28px / w700 / 行高33px / `textPrimary`，距导航操作区底缘14px（预估，待校准）。
2. **提醒卡：**标题下24px，底 `bgGlass`、圆角16px、内边距16px；左 `info`20×20px / `iconSecondary`、距文字12px（预估，待校准）。主文“Do you know and trust this business?”，17px / w600 / 行高23px / `textPrimary`，下4px说明“EZB will never ask you to move money to keep it safe.”，15px / w400 / 行高20px / `textSecondary`；配置有公告时展示返回文案。
3. **资料组：**提醒下24px，依次 To、From、Reference、Purpose、Who pays fees。标签13px / w400 / 行高18px / `textTertiary`，下2px值17px / w500 / 行高23px / `textPrimary`，资料分两张卡：To／From 为首卡，Reference／Purpose／Who pays fees 为次卡；卡间16px，底 `bgGlass`、圆角20px、左右16px／上下4px，每行上下14px，行间1px / `borderRow`。To 为姓名、银行与账号尾号，From 为付款账户及尾号，其余显示本次已选内容。
4. **Reference 编辑入口：**Reference 行右侧 `pencil`20×20px / `iconSecondary`，距值12px（预估，待校准）；点击打开§8，其余资料保持只读。
5. **金额组：**资料组下24px，依次 You send、Our fee、You pay，标签左对齐15px / w400 / 行高20px / `textSecondary`、值右对齐15px / w600 / 行高20px / `textPrimary`，金额卡底 `bgGlass`、圆角20px、左右16px／上下6px，每行上下16px；You pay 值17px / w600 / 行高23px（预估，待校准）。有优惠时 Our fee 沿用§5划价及标签样式，金额直接显示本次返回值。
6. **费用说明：**金额组下16px，13px / w400 / 行高18px / `textSecondary`。SHA 说明“Other banks may deduct a fee from what they receive. We'll show it once the money arrives.”；OUR、BEN 按对应返回说明展示。
7. **确认：**说明下24px Confirm with Face ID，沿用§1主按钮；设备能力对应的指纹、PIN及人脸核验见 [T2 验证](T2-行内转账.md#§6-t2-03-验证)。处理中防重复，按结果进入§10。
8. **过截止时间：**费用说明位置显示返回的发出日期，不增加预计到账日期；说明样式不变。

## §8 Reference 编辑半框

1. **容器与标题：**底 `bgElevated`、顶部圆角24px、左右16px；顶部5px居中抓手36×5px、圆角3px、底 `bgTrack`，抓手下20px为标题或内容，遮罩 `bgOverlayScrim`、底部避让安全区；标题“Reference (optional)”，22px / w600 / 行高28px / `textPrimary`（容器预估，待校准）。
2. **输入：**标题下16px，回填当前 Reference，底 `bgSurfaceRaised`、圆角16px、左右16px／上下14px，文字17px / w500 / 行高23px / `textPrimary`（预估，待校准）。
3. **说明：**输入下4px“They’ll see this on their bank statement. Up to 35 characters.”，13px / w400 / 行高18px / `textSecondary`；右侧计数13px / w400 / 行高18px / `textSecondary`（位置预估，待校准）。
4. **操作：**说明下24px Save 主按钮，沿用§1；下12px Cancel，17px / w600 / 行高23px / `textPrimary`、上下内边距16px（预估，待校准）。Save 更新并关闭，Cancel／返回关闭不改原值；字符计数方式按已确认的字段规则处理。

## §9 换汇锁价与过期

1. **锁价状态：**复核金额组在 You send 后增加 Exchange rate、They get；标签和值沿用§7金额组。汇率值下4px“Locked for {倒计时}”，13px / w500 / 行高18px / `textSecondary`（预估，待校准）。汇率、倒计时和对方金额按报价返回展示。
2. **过期半框：**底 `bgElevated`、顶部圆角24px、左右16px；顶部5px居中抓手36×5px、圆角3px、底 `bgTrack`，抓手下20px为标题或内容，遮罩 `bgOverlayScrim`、底部避让安全区；标题“The rate has changed”，22px / w600 / 行高28px / `textPrimary`；下8px说明“New rate {新汇率}. They will get {新金额}.”，15px / w400 / 行高20px / `textSecondary`（容器预估，待校准）。
3. **操作：**说明下24px Send at the new rate 主按钮，下12px Go back 次操作，文字与样式沿用§8。确认新价后重新认证；Go back 返回复核，不以过期报价直接提交。

## §10 T3-07 已提交

1. **页面与图形：**底 `bgBase`、左右24px；居中图形 `clock`80×80px / `iconBrand`，距顶部安全区160px（预估，待校准）。
2. **标题与说明：**图形下24px“Transfer submitted”，28px / w700 / 行高33px / `textPrimary`；下8px“{金额} to {姓名} is on its way. We’ll let you know when it leaves EZB and when it arrives.”，17px / w400 / 行高23px / `textSecondary`，均居中。保存联系人说明仅在返回结果包含该信息时展示，不在页面规定保存时点。
3. **操作：**底部 Done 主按钮回 Payment，View details 次操作进入§11；按钮样式与间距沿用 [T2 结果页](T2-行内转账.md#§7-t2-04-结果页)。其他失败、复核及未知结果复用该节对应状态，未知结果不提供重复付款操作。

## §11 T3-08 进度与退回详情

1. **页面与金额：**导航沿用基础组件，返回来源页；底 `bgBase`、左右16px。顶部金额34px / w700 / 行高40px / `textPrimary`；下8px“To {姓名}”，17px / w500 / 行高23px / `textPrimary`；下8px状态13px / w600 / 行高18px / `textSecondary`（预估，待校准）。
2. **交易资料：**状态下24px展示日期、银行及账号、Reference、用途、费用和交易编号，字段按返回内容显示；标签13px / w400 / 行高18px / `textTertiary`，下2px值17px / w500 / 行高23px / `textPrimary`，字段间12px；卡底 `bgSurfaceRaised`、圆角20px、内边距16px（预估，待校准）。字段精确顺序保留待校准，候选顺序为 Date、To、Bank、Account／IBAN、Reference、Purpose、Fee、Transaction ID。
3. **进度：**资料组下24px，按返回顺序展示步骤。左节点 `矢量图名待补`20×20px，完成 `iconBrand`、当前 `iconPrimary`、未完成 `iconTertiary`；节点间连接线1px / `borderSubtle`。右文字距节点12px，步骤名17px / w500 / 行高23px / `textPrimary`，下4px时间13px / w400 / 行高18px / `textSecondary`，步骤间24px（预估，待校准）。
4. **退回：**状态改为返回的退回状态；进度下16px显示退回原因与退款说明，15px / w400 / 行高20px / `textSecondary`，卡底 `bgSurfaceRaised`、圆角16px、内边距16px（预估，待校准）。退款金额与时间按返回显示，不自行承诺到账时点；关联帮助操作按定稿入口展示，不新增未确认跳转。
