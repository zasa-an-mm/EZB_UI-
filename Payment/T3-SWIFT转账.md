# T3 · SWIFT 转账

> **状态：待校准。** 标注“预估”的视觉规格为候选值，供逐项校准，不代表设计定值。 当前全部使用合成 Mock 数据；本文保留已记录规格与待确认规则。

本文按页面内容顺序描述；动态样例不作为固定业务值。普通页面导航沿用 [EzbScaffold](../基础组件/EzbScaffold.md) 与 [EzbAppBar](../基础组件/EzbAppBar.md)，不重复定义栏高、返回图标及安全区；各页仅写业务返回、正文标题与专属操作。

正文候选规格：背景 `bgBase`、左右16px；正文大标题28px / w700 / 行高33px / `textPrimary`，距导航操作区底缘14px，说明距标题8px、15px / w400 / 行高20px / `textSecondary`。输入框底 `bgField`、圆角16px、左右16px／上下12px；标签13px / w400 / 行高18px / `textSecondary`，下2px为输入17px / w500 / 行高23px / `textPrimary`，占位 `textTertiary`，字段间12px。主按钮最小高56px、圆角28px、17px / w600 / 行高23px，正常 `brandPrimary`／`textOnBrand`，禁用 `bgDisabled`／`textDisabled`（以上为预估，待校准；逐页有明确属性时以逐页为准）。

## §1 T3-01 银行信息

1. **页面与元素：**返回来源 Payment，标题 Their bank details、副说明、Country、国家相关账户字段、SWIFT／BIC、风险提示、Continue，字段间距12px、说明到首字段24px（预估，待校准）。初始仅 Country，不自动弹输入法。
2. **国家半框：**可搜索国家列表，国家名17px / w500 / 行高23px / `textPrimary`，副文15px / w400 / 行高20px / `textSecondary`，间2px，行内边距16px（预估，待校准）；搜索占位、排序、无结果及禁用国家文案（待校准）。选国家后首个可编辑必填字段聚焦时机（待校准）；初次仅选择器不抢键盘。
3. **银行输入：**账号／IBAN／ABA 按国家配置显示；SWIFT 手输，查询后银行名与城市只读回显，回显15px / w400 / 行高20px / `textSecondary`，前置 `building2`20px / `iconSecondary`、间8px（预估，待校准）。查不到、格式错误、不支持国家逐字段报错，正式验证和文案（待校准）。
4. **既有联系人：**选择后仅回填银行资料，Continue 仍经过收款人页。国家变更的当前 Mock 处理为清依赖银行与地址、废弃旧报价，保留无关金额／用途／Reference；真实字段依赖（待校准）。

5. 标题Their bank details，说明We send in US dollars by SWIFT.；初始只有Country／Choose a country，不预填国家或示例账号。提示Check these with your recipient／Money sent to a wrong account may be hard to get back.。
6. 选国家后按配置显示账户字段：IBAN国家为IBAN，其他国家账号，美国加9位ABA；加拿大transit／institution列为配置需求，完整国家字段和支持范围待提供，不能从示例补全世界规则。SWIFT／BIC保持手输，查到后回显银行名·城市；银行小图标`building2`20px / `iconSecondary`（预估，待校准），真实银行图形资源可用性待确认。
7. 国家选择为可搜索半框，行副标题说明所需字段。无支持国家报Country错误、隐藏下面字段、Continue禁用。IBAN格式错、SWIFT查不到保留输入并就近提示；准确格式规则和错误文案按校准清单及（待校准）项。
8. 账号字段右侧选既有海外联系人，半框规则复用T2；选中回本页，国家、账号／IBAN和SWIFT回填只读，Continue进入T3-02，姓名／地址回填只读，再Continue到金额。不按早期说明跳过收款人页。

### 页面状态

#### EZB · 默认（空）· 先选国家（1959:4572）

1. **Their bank details：**28px / w700 / 行高33px / text/primary。
2. **We send in US dollars by SWIFT.：**15px / w400 / 行高20px / text/secondary。
3. **Country：**13px / w400 / 行高18px / text/tertiary。
4. **Choose a country：**17px / w500 / 行高23px / text/disabled。
5. **Check these with your recipient：**17px / w600 / 行高23px / text/primary。
6. **Money sent to a wrong account may be hard to get back.：**15px / w400 / 行高20px / text/secondary。
7. **Continue：**17px / w600 / 行高23px / text/disabled。

#### EZB · 填好（IBAN 国家）（1754:3904）

1. **United Arab Emirates：**17px / w500 / 行高23px / text/primary。
2. **IBAN：**13px / w400 / 行高18px / text/tertiary。
3. **AE07 0331 2345 6789 0123 456：**17px / w500 / 行高23px / text/primary。
4. **23 characters, starts with AE：**13px / w400 / 行高18px / text/tertiary。
5. **SWIFT / BIC code：**13px / w400 / 行高18px / text/tertiary。
6. **EBILAEAD：**17px / w500 / 行高23px / text/primary。
7. **Emirates NBD · Dubai：**13px / w400 / 行高18px / text/tertiary。
8. **Continue：**17px / w600 / 行高23px / text/on-brand。

#### EZB · 选收款人（快捷入口）（1838:2830）

1. **Your payees：**22px / w600 / 行高28px / text/primary。
2. **AM：**15px / w600 / 行高20px / text/brand。
3. **AL MANSOORI TRADING LLC：**17px / w500 / 行高23px / text/primary。
4. **Emirates NBD ···· 3456：**15px / w400 / 行高20px / text/secondary。
5. **BS：**15px / w600 / 行高20px / text/brand。
6. **BRIGHTLINE SUPPLY INC：**17px / w500 / 行高23px / text/primary。
7. **Bank of America ···· 2259：**15px / w400 / 行高20px / text/secondary。
8. **JS：**15px / w600 / 行高20px / text/brand。
9. **John Smith：**17px / w500 / 行高23px / text/primary。
10. **Bank of America ···· 7781：**15px / w400 / 行高20px / text/secondary。
11. **LW：**15px / w600 / 行高20px / text/brand。
12. **Lim Wei：**17px / w500 / 行高23px / text/primary。
13. **DBS Bank ···· 4521：**15px / w400 / 行高20px / text/secondary。

#### EZB · 选了联系人 · 回到本页回填（只读）（1935:2538）

1. **Country：**13px / w400 / 行高18px / text/disabled。
2. **United Arab Emirates：**17px / w500 / 行高23px / text/disabled。
3. **IBAN：**13px / w400 / 行高18px / text/disabled。
4. **AE07 0331 2345 6789 0123 456：**17px / w500 / 行高23px / text/disabled。
5. **SWIFT / BIC code：**13px / w400 / 行高18px / text/disabled。
6. **EBILAEAD：**17px / w500 / 行高23px / text/disabled。
7. **In your payees：**13px / w400 / 行高18px / text/secondary。

#### EZB · 无 IBAN 的国家（填账号）（1754:3956）

1. **Singapore：**17px / w500 / 行高23px / text/primary。
2. **Account number：**13px / w400 / 行高18px / text/tertiary。
3. **0123 4567 89：**17px / w500 / 行高23px / text/primary。
4. **As shown on their bank statement：**13px / w400 / 行高18px / text/tertiary。
5. **DBSSSGSG：**17px / w500 / 行高23px / text/primary。
6. **DBS Bank · Singapore：**13px / w400 / 行高18px / text/tertiary。

#### EZB · 美国（账号 + ABA）（1756:4028）

1. **United States：**17px / w500 / 行高23px / text/primary。
2. **4831 0076 2259：**17px / w500 / 行高23px / text/primary。
3. **ABA routing number：**13px / w400 / 行高18px / text/tertiary。
4. **026 009 593：**17px / w500 / 行高23px / text/primary。
5. **9 digits · on their cheque or bank app：**13px / w400 / 行高18px / text/tertiary。
6. **BOFAUS3N：**17px / w500 / 行高23px / text/primary。
7. **Bank of America · New York：**13px / w400 / 行高18px / text/tertiary。

#### EZB · SWIFT 查不到（1754:4008）

1. **SWIFT / BIC code：**13px / w400 / 行高18px / `textPrimary`（预估，待校准）。
2. **EBILAEXX：**17px / w500 / 行高23px / text/primary。
3. **We can't find a bank with this code.：**13px / w400 / 行高18px / `textPrimary`（预估，待校准）。

#### EZB · IBAN 格式不对（1754:4059）

1. **IBAN：**13px / w400 / 行高18px / `textPrimary`（预估，待校准）。
2. **AE07 0331 2345 6789：**17px / w500 / 行高23px / text/primary。
3. **This IBAN doesn't look right. Check the country code and the digits.：**13px / w400 / 行高18px / `textPrimary`（预估，待校准）。

#### EZB · 不支持的国家（1754:4110）

1. **Country：**13px / w400 / 行高18px / `textPrimary`（预估，待校准）。
2. **Iran：**17px / w500 / 行高23px / text/primary。
3. **We can't send money to this country.：**13px / w400 / 行高18px / `textPrimary`（预估，待校准）。

#### EZB · 选国家（1754:4168）

1. **Their bank details：**28px / w500 / 行高33px / `textPrimary`。
2. **We send in US dollars by SWIFT.：**15px / w400 / 行高20px / `textSecondary`。
3. **Country：**13px / w400 / 行高18px / `textTertiary`。
4. **United Arab Emirates：**17px / w500 / 行高23px / `textPrimary`。
5. **IBAN：**13px / w400 / 行高18px / `textTertiary`。
6. **AE07 0331 2345 6789 0123 456：**17px / w500 / 行高23px / `textPrimary`。
7. **23 characters, starts with AE：**13px / w400 / 行高18px / `textTertiary`。
8. **SWIFT / BIC code：**13px / w400 / 行高18px / `textTertiary`。
9. **EBILAEAD：**17px / w500 / 行高23px / `textPrimary`。
10. **Check these with your recipient：**17px / w600 / 行高23px / `textPrimary`。
11. **Money sent to a wrong account may be hard to get back.：**15px / w400 / 行高20px / `textSecondary`。
12. **E：**8px / w500 / 行高23px / `textPrimary`（预估，待校准）。
13. **Continue：**17px / w600 / 行高23px / `textOnBrand`。
14. **Country of their bank：**22px / w500 / 行高28px / `textPrimary`。
15. **Search country：**17px / w500 / 行高23px / `textTertiary`。
16. **United Kingdom：**17px / w500 / 行高23px / `textPrimary`。
17. **United States：**17px / w500 / 行高23px / `textPrimary`。
18. **Account number + ABA：**15px / w400 / 行高20px / `textTertiary`。
19. **Singapore：**17px / w500 / 行高23px / `textPrimary`。
20. **Account number：**15px / w400 / 行高20px / `textTertiary`。
21. **Hong Kong SAR：**17px / w500 / 行高23px / `textPrimary`。

可见文字按上列顺序排布；正文左右16px、字段间12px、分组间24px；标签与值间2px，说明距标题8px（预估，待校准）。交互沿用本节前述规则。

### 待校准的业务边界

- 支持国家、IBAN／ABA／加拿大分支、城市和州字典及地址必填配置；改变国家后清除规则；T4是否同步最新城市Other规则？（待校准）

## §2 T3-02 收款人和地址

1. **页面与标题：**返回银行页；正文标题 Who gets the money? 为28px / w700 / 行高33px / `textPrimary`，距导航操作区底缘14px；下8px说明15px / w400 / 行高20px / `textSecondary`（预估，待校准）。姓名、Their address 分组、国家、城市及条件地址字段依次排列；组标题20px / w600 / 行高25px / `textPrimary`，上距24px、下距12px（预估，待校准）。姓名字段不拆企业／个人。
2. **字段：**姓名、City／City name、街道、邮编、美国州／ZIP 均用标准字段；选择项右箭头，手输项无箭头。Country 与既有联系人资料只读但保留正常字色。国家字段配置、街道／州的准确标签和可选标记（待校准）。
3. **城市半框：**搜索、滚动城市列表、底部固定 Other；无结果显示 Use “{输入}” 和 Enter it as your city。选中 Other 后展开 City name；City name 距前字段12px；无结果主文17px / w500 / 行高23px / `textPrimary`、副文15px / w400 / 行高20px / `textSecondary`，上下间距4px、内边距16px（预估，待校准）。没有字典时直接文本输入，不伪造候选列表。
4. **动作与退出：**长表单避让键盘。Continue 跟随内容。Continue 只进入金额，不保存联系人或单独认证；返回保持本轮普通输入，生产草稿（待校准）。

- 标题Who gets the money?，说明Use the name on their bank account.；Name on their account只一个字段，不区分个人／企业。新建时仅示例占位，不预填企业示例。
- Their address：Country沿用上页只读、City必填；基线Street and building (optional)与Post code (optional)。美国街道、州与ZIP必填，单元选填；其他国家附加要求必须来自确认后的配置。
- 配城市列表的国家：City为可搜索下拉，Other固定半框底部不随列表滚动；搜索模糊匹配，大小写／空格／连字符不敏感。无结果提供Use “{输入}”／Enter it as your city，点击后City=Other、City name预填该输入。选择Other展开City name；完全未配置城市列表时直接文本框、无下拉箭头。
- 当前合成规则清除依赖国家的银行／地址与旧报价，保留无关输入；真实字段依赖（待校准）。缺城市阻断并报错，完整验证规则不从其他国家复制。
- 长表单可滚动；Continue 跟在内容之后。银行资料不可改的既有联系人仍可回前页重选，不能把只读做成禁用灰字。
- Continue进入金额；此时不保存联系人、不要求单独保存PIN。

### 页面状态

#### EZB · 默认（空）（1959:4630）

1. **Who gets the money?：**28px / w700 / 行高33px / text/primary。
2. **Use the name on their bank account.：**15px / w400 / 行高20px / text/secondary。
3. **Name on their account：**13px / w400 / 行高18px / text/tertiary。
4. **Full name or company name：**17px / w500 / 行高23px / text/disabled。
5. **Their address：**20px / w600 / 行高27px / text/primary。
6. **Country：**13px / w400 / 行高18px / `textPrimary`（预估，待校准）。
7. **United Arab Emirates：**17px / w500 / 行高23px / `textPrimary`（预估，待校准）。
8. **City：**13px / w400 / 行高18px / text/primary。
9. **e.g. Dubai：**17px / w500 / 行高23px / text/disabled。
10. **Street and building (optional)：**13px / w400 / 行高18px / text/tertiary。
11. **e.g. Office 1204, Al Moosa Tower：**17px / w500 / 行高23px / text/disabled。
12. **Post code (optional)：**13px / w400 / 行高18px / text/tertiary。
13. **e.g. 00000：**17px / w500 / 行高23px / text/disabled。
14. **Continue：**17px / w600 / 行高23px / text/disabled。

#### EZB · 默认（1754:4202）

1. **AL MANSOORI TRADING LLC：**17px / w500 / 行高23px / text/primary。
2. **City：**13px / w400 / 行高18px / text/tertiary。
3. **Dubai：**17px / w500 / 行高23px / text/primary。
4. **Office 1204, Al Moosa Tower：**17px / w500 / 行高23px / text/primary。
5. **Continue：**17px / w600 / 行高23px / text/on-brand。

#### EZB · 选城市（预设列表 + Other 兜底）（2583:2649）

1. **Search city：**17px / w400 / 行高23px / text/tertiary。
2. **Abu Dhabi：**17px / w500 / 行高23px / text/primary。
3. **Sharjah：**17px / w500 / 行高23px / text/primary。
4. **Ajman：**17px / w500 / 行高23px / text/primary。
5. **Fujairah：**17px / w500 / 行高23px / text/primary。
6. **Ras Al Khaimah：**17px / w500 / 行高23px / text/primary。
7. **Umm Al Quwain：**17px / w500 / 行高23px / text/primary。
8. **Other：**17px / w500 / 行高23px / text/primary。
9. **Not listed? Type the city name：**15px / w400 / 行高20px / text/tertiary。

#### EZB · 搜不到城市 → 用输入的字（3118:2915）

1. **Al Dhaid：**17px / w400 / 行高23px / text/primary。
2. **No city found：**17px / w400 / 行高23px / text/tertiary。
3. **Use “Al Dhaid”：**17px / w500 / 行高23px / text/primary。
4. **Enter it as your city：**15px / w400 / 行高20px / text/tertiary。

#### EZB · 城市选了 Other · 自己填（2583:2769）

1. **Who gets the money?：**28px / w500 / 行高33px / `textPrimary`。
2. **Use the name on their bank account.：**15px / w400 / 行高20px / `textSecondary`。
3. **Name on their account：**13px / w400 / 行高18px / `textTertiary`。
4. **AL MANSOORI TRADING LLC：**17px / w500 / 行高23px / `textPrimary`。
5. **Their address：**20px / w600 / 行高27px / `textPrimary`。
6. **Country：**13px / w400 / 行高18px / `textSecondary`（预估，待校准）。
7. **United Arab Emirates：**17px / w500 / 行高23px / `textPrimary`（预估，待校准）。
8. **City：**13px / w400 / 行高18px / `textTertiary`。
9. **Other：**17px / w500 / 行高23px / `textPrimary`。
10. **City name：**13px / w400 / 行高18px / `textBrand`。
11. **Al Dhaid：**17px / w500 / 行高23px / `textPrimary`。
12. **Street and building (optional)：**13px / w400 / 行高18px / `textTertiary`。
13. **Office 1204, Al Moosa Tower：**17px / w500 / 行高23px / `textPrimary`。
14. **Post code (optional)：**13px / w400 / 行高18px / `textTertiary`。
15. **​：**17px / w500 / 行高23px / `textPrimary`。
16. **Continue：**17px / w600 / 行高23px / `textOnBrand`。

可见文字按上列顺序排布；正文左右16px、字段间12px、分组间24px；标签与值间2px，说明距标题8px（预估，待校准）。交互沿用本节前述规则。

#### EZB · 国家没配城市列表 → 文本框（2874:2538）

1. **Who gets the money?：**28px / w500 / 行高33px / `textPrimary`。
2. **Use the name on their bank account.：**15px / w400 / 行高20px / `textSecondary`。
3. **Name on their account：**13px / w400 / 行高18px / `textTertiary`。
4. **AL MANSOORI TRADING LLC：**17px / w500 / 行高23px / `textPrimary`。
5. **Their address：**20px / w600 / 行高27px / `textPrimary`。
6. **Country：**13px / w400 / 行高18px / `textSecondary`（预估，待校准）。
7. **United Arab Emirates：**17px / w500 / 行高23px / `textPrimary`（预估，待校准）。
8. **City：**13px / w400 / 行高18px / `textBrand`。
9. **Dubai：**17px / w500 / 行高23px / `textPrimary`。
10. **Street and building (optional)：**13px / w400 / 行高18px / `textTertiary`。
11. **Office 1204, Al Moosa Tower：**17px / w500 / 行高23px / `textPrimary`。
12. **Post code (optional)：**13px / w400 / 行高18px / `textTertiary`。
13. **​：**17px / w500 / 行高23px / `textPrimary`。
14. **Continue：**17px / w600 / 行高23px / `textOnBrand`。

可见文字按上列顺序排布；正文左右16px、字段间12px、分组间24px；标签与值间2px，说明距标题8px（预估，待校准）。交互沿用本节前述规则。

#### EZB · 选了联系人 · 姓名与地址只读（1939:22765）

1. **Who gets the money?：**28px / w500 / 行高33px / `textPrimary`。
2. **Saved with this payee. To change it, add them again.：**15px / w400 / 行高20px / `textSecondary`。
3. **Name on their account：**13px / w400 / 行高18px / `textSecondary`（预估，待校准）。
4. **AL MANSOORI TRADING LLC：**17px / w500 / 行高23px / `textPrimary`（预估，待校准）。
5. **Their address：**20px / w600 / 行高27px / `textPrimary`。
6. **Country：**13px / w400 / 行高18px / `textSecondary`（预估，待校准）。
7. **United Arab Emirates：**17px / w500 / 行高23px / `textPrimary`（预估，待校准）。
8. **City：**13px / w400 / 行高18px / `textSecondary`（预估，待校准）。
9. **Dubai：**17px / w500 / 行高23px / `textPrimary`（预估，待校准）。
10. **Street and building (optional)：**13px / w400 / 行高18px / `textSecondary`（预估，待校准）。
11. **Office 1204, Al Moosa Tower：**17px / w500 / 行高23px / `textPrimary`（预估，待校准）。
12. **Post code (optional)：**13px / w400 / 行高18px / `textSecondary`（预估，待校准）。
13. **​：**17px / w500 / 行高23px / `textPrimary`（预估，待校准）。
14. **Continue：**17px / w600 / 行高23px / `textOnBrand`。

可见文字按上列顺序排布；正文左右16px、字段间12px、分组间24px；标签与值间2px，说明距标题8px（预估，待校准）。交互沿用本节前述规则。

#### EZB · 美国地址（州 + ZIP）（1756:4089）

1. **Who gets the money?：**28px / w500 / 行高33px / `textPrimary`。
2. **Use the name on their bank account.：**15px / w400 / 行高20px / `textSecondary`。
3. **Name on their account：**13px / w400 / 行高18px / `textTertiary`。
4. **John Smith：**17px / w500 / 行高23px / `textPrimary`。
5. **Their address：**20px / w600 / 行高27px / `textPrimary`。
6. **Country：**13px / w400 / 行高18px / `textSecondary`（预估，待校准）。
7. **United States：**17px / w500 / 行高23px / `textPrimary`（预估，待校准）。
8. **Street address：**13px / w400 / 行高18px / `textTertiary`。
9. **350 Fifth Avenue：**17px / w500 / 行高23px / `textPrimary`。
10. **Apt, suite or floor (optional)：**13px / w400 / 行高18px / `textTertiary`。
11. **Suite 4200：**17px / w500 / 行高23px / `textPrimary`。
12. **City：**13px / w400 / 行高18px / `textTertiary`。
13. **New York：**17px / w500 / 行高23px / `textPrimary`。
14. **State：**13px / w400 / 行高18px / `textTertiary`。
15. **ZIP code：**13px / w400 / 行高18px / `textTertiary`。
16. **10118：**17px / w500 / 行高23px / `textPrimary`。
17. **5 digits, or ZIP+4：**13px / w400 / 行高18px / `textTertiary`。
18. **Continue：**17px / w600 / 行高23px / `textOnBrand`。

可见文字按上列顺序排布；正文左右16px、字段间12px、分组间24px；标签与值间2px，说明距标题8px（预估，待校准）。交互沿用本节前述规则。

#### EZB · 缺城市（1754:4302）

1. **City：**13px / w400 / 行高18px / `textPrimary`（预估，待校准）。
2. **Enter the city.：**13px / w400 / 行高18px / `textPrimary`（预估，待校准）。

## §3 T3-03 金额、费用与用途

1. **页面与布局：**返回地址页；标题及收款人副文、金额、Available／International limit left、费用卡、用途、Continue。金额及焦点沿用行内规格，费用卡距前项24px，底 `bgSurfaceRaised`、圆角20px、内边距16px，组间12px（预估，待校准）。
2. **费用卡：**Who pays fees 为可选行；Fee 为只读行。标签和值分别使用 `textSecondary`／`textPrimary`，均15px / w500 / 行高20px，行间12px，不加分隔线（预估，待校准）。优惠原价划线，新价或 Free 与说明 label／info 同行，空间不足自然换行；原价划线 `textTertiary`；标签底 `bgBrandSelected`、字 `textBrand`，13px / w500 / 行高18px、圆角13px、左右8px／上下4px（预估，待校准）。
3. **用途：**必选下拉，空占位、已选值与就近 Choose a purpose. 错误态；条目精确排序和最终字典（待校准）。当前 UI 金额有效且非试算中时可点 Continue 校验用途；金额无效或报价加载中阻断。用途仅属本笔交易。
4. **数据一致：**当前 OUR 用合成固定总价，SHA／BEN／优惠为独立快照；正式计价（待校准）。金额或费用变化使旧报价失效；试算失败提示、重试与按钮恢复（待校准），不能显示旧价却提交新价。

标题How much to send?，副文To {姓名} · {银行}；金额、余额、额度和系统小数键盘参照T2金额规格，明确国际限额为International limit left。金额不是余额展示组件，不套用52→30缩放。

| 项目 | 行为与文案 |
| --- | --- |
| Who pays fees | 默认Shared (SHA)，可点击进入T3-04 |
| Fee | 只读费用；不进入未采用的Fee details页面 |
| SHA | 图示$15.00，仅展示占位，不作为定价规则 |
| OUR | 图示固定总价，旧注释存在后补扣与不补扣冲突，（待校准） |
| BEN | Paid by them，不估算对方收到金额 |
| 优惠 | Fee后带可点label与信息图标；原价划线＋Free／新价，覆盖减价、免费次数、首笔免费；活动说明半框。条件、活动结束时间和文案由确认配置决定，不能用设计示例当正式活动 |
| Purpose of transfer | 每笔必选，不保存到联系人。空值点Continue显示Choose a purpose.；清单尚为占位，不视为最终业务选项 |

设计占位用途依次Payment for goods／Payment for services／Family support／Salary or wages／Investment／Other。独立T3-05用途页不做。当前金额有效且非试算中允许 Continue 校验用途，金额无效／试算中阻断；生产完整状态矩阵（待校准）。

### 页面状态

#### EZB · 默认 SHA（822:3818）

1. **How much to send?：**28px / w700 / 行高33px / text/primary。
2. **To AL MANSOORI TRADING LLC · Emirates NBD：**15px / w400 / 行高20px / text/secondary。
3. **8,500：**34px / w700 / 行高40px / `textPrimary`（预估，待校准）。
4. **Who pays fees：**15px / w400 / 行高20px / text/secondary。
5. **Shared (SHA)：**15px / w600 / 行高20px / text/primary。
6. **Fee：**15px / w400 / 行高20px / text/secondary。
7. **$15.00：**15px / w600 / 行高20px / text/primary。
8. **Available $128,450.20 · International limit left $45,000.00：**13px / w400 / 行高18px / text/secondary。
9. **Purpose of transfer：**13px / w400 / 行高18px / text/tertiary。
10. **Payment for services：**17px / w500 / 行高23px / text/primary。
11. **Continue：**17px / w600 / 行高23px / text/on-brand。

#### EZB · 选汇款用途（底部弹层）（2878:3107）

1. **Payment for goods：**17px / w500 / 行高23px / text/primary。
2. **Family support：**17px / w500 / 行高23px / text/primary。
3. **Salary or wages：**17px / w500 / 行高23px / text/primary。
4. **Investment：**17px / w500 / 行高23px / text/primary。
5. **Other：**17px / w500 / 行高23px / text/primary。

#### EZB · 没选用途点 Continue（2878:3316）

1. **How much to send?：**28px / w500 / 行高33px / `textPrimary`。
2. **To AL MANSOORI TRADING LLC · Emirates NBD：**15px / w400 / 行高20px / `textSecondary`。
3. **$：**17px / w500 / 行高23px / `textSecondary`（预估，待校准）。
4. **8,500：**17px / w500 / 行高23px / `textPrimary`（预估，待校准）。
5. **Who pays fees：**15px / w400 / 行高20px / `textSecondary`。
6. **Shared (SHA)：**15px / w600 / 行高20px / `textPrimary`。
7. **Fee：**15px / w400 / 行高20px / `textSecondary`。
8. **$15.00：**15px / w600 / 行高20px / `textPrimary`。
9. **Available $128,450.20 · International limit left $45,000.00：**13px / w400 / 行高18px / `textSecondary`。
10. **Purpose of transfer：**13px / w400 / 行高18px / `feedbackError`。
11. **​：**17px / w500 / 行高23px / `textPrimary`。
12. **Choose a purpose.：**13px / w400 / 行高18px / `feedbackError`。
13. **Continue：**17px / w600 / 行高23px / `textOnBrand`。

可见文字按上列顺序排布；正文左右16px、字段间12px、分组间24px；标签与值间2px，说明距标题8px（预估，待校准）。交互沿用本节前述规则。

#### EZB · 手续费优惠（定稿 · 行内 label）· 金额页（2019:2713）

1. **How much to send?：**28px / w500 / 行高33px / `textPrimary`。
2. **To AL MANSOORI TRADING LLC · Emirates NBD：**15px / w400 / 行高20px / `textSecondary`。
3. **$：**17px / w500 / 行高23px / `textSecondary`（预估，待校准）。
4. **8,500：**17px / w500 / 行高23px / `textPrimary`（预估，待校准）。
5. **Who pays fees：**15px / w400 / 行高20px / `textSecondary`。
6. **Shared (SHA)：**15px / w600 / 行高20px / `textPrimary`。
7. **Fee：**15px / w400 / 行高20px / `textSecondary`。
8. **Limited offer：**13px / w500 / 行高18px / `feedback/success`。
9. **Available $128,450.20 · International limit left $45,000.00：**13px / w400 / 行高18px / `textSecondary`。
10. **Purpose of transfer：**13px / w400 / 行高18px / `textTertiary`。
11. **Payment for services：**17px / w500 / 行高23px / `textPrimary`。
12. **Continue：**17px / w600 / 行高23px / `textOnBrand`。

可见文字按上列顺序排布；正文左右16px、字段间12px、分组间24px；标签与值间2px，说明距标题8px（预估，待校准）。交互沿用本节前述规则。

#### EZB · 手续费优惠（定稿） B 减价 · 金额页（2048:11124）

1. **How much to send?：**28px / w500 / 行高33px / `textPrimary`。
2. **To AL MANSOORI TRADING LLC · Emirates NBD：**15px / w400 / 行高20px / `textSecondary`。
3. **$：**17px / w500 / 行高23px / `textSecondary`（预估，待校准）。
4. **8,500：**17px / w500 / 行高23px / `textPrimary`（预估，待校准）。
5. **Who pays fees：**15px / w400 / 行高20px / `textSecondary`。
6. **Shared (SHA)：**15px / w600 / 行高20px / `textPrimary`。
7. **Fee：**15px / w400 / 行高20px / `textSecondary`。
8. **Save $5：**13px / w500 / 行高18px / `feedback/success`。
9. **Available $128,450.20 · International limit left $45,000.00：**13px / w400 / 行高18px / `textSecondary`。
10. **Purpose of transfer：**13px / w400 / 行高18px / `textTertiary`。
11. **Payment for services：**17px / w500 / 行高23px / `textPrimary`。
12. **Continue：**17px / w600 / 行高23px / `textOnBrand`。

可见文字按上列顺序排布；正文左右16px、字段间12px、分组间24px；标签与值间2px，说明距标题8px（预估，待校准）。交互沿用本节前述规则。

#### EZB · 手续费优惠（定稿） C 免费次数 · 金额页（2048:11174）

1. **How much to send?：**28px / w500 / 行高33px / `textPrimary`。
2. **To AL MANSOORI TRADING LLC · Emirates NBD：**15px / w400 / 行高20px / `textSecondary`。
3. **$：**17px / w500 / 行高23px / `textSecondary`（预估，待校准）。
4. **8,500：**17px / w500 / 行高23px / `textPrimary`（预估，待校准）。
5. **Who pays fees：**15px / w400 / 行高20px / `textSecondary`。
6. **Shared (SHA)：**15px / w600 / 行高20px / `textPrimary`。
7. **Fee：**15px / w400 / 行高20px / `textSecondary`。
8. **3 free left：**13px / w500 / 行高18px / `feedback/success`。
9. **Available $128,450.20 · International limit left $45,000.00：**13px / w400 / 行高18px / `textSecondary`。
10. **Purpose of transfer：**13px / w400 / 行高18px / `textTertiary`。
11. **Payment for services：**17px / w500 / 行高23px / `textPrimary`。
12. **Continue：**17px / w600 / 行高23px / `textOnBrand`。

可见文字按上列顺序排布；正文左右16px、字段间12px、分组间24px；标签与值间2px，说明距标题8px（预估，待校准）。交互沿用本节前述规则。

#### EZB · 手续费优惠（定稿） D 首笔免费 · 金额页（2048:11224）

1. **How much to send?：**28px / w500 / 行高33px / `textPrimary`。
2. **To AL MANSOORI TRADING LLC · Emirates NBD：**15px / w400 / 行高20px / `textSecondary`。
3. **$：**17px / w500 / 行高23px / `textSecondary`（预估，待校准）。
4. **8,500：**17px / w500 / 行高23px / `textPrimary`（预估，待校准）。
5. **Who pays fees：**15px / w400 / 行高20px / `textSecondary`。
6. **Shared (SHA)：**15px / w600 / 行高20px / `textPrimary`。
7. **Fee：**15px / w400 / 行高20px / `textSecondary`。
8. **First one free：**13px / w500 / 行高18px / `feedback/success`。
9. **Available $128,450.20 · International limit left $45,000.00：**13px / w400 / 行高18px / `textSecondary`。
10. **Purpose of transfer：**13px / w400 / 行高18px / `textTertiary`。
11. **Payment for services：**17px / w500 / 行高23px / `textPrimary`。
12. **Continue：**17px / w600 / 行高23px / `textOnBrand`。

可见文字按上列顺序排布；正文左右16px、字段间12px、分组间24px；标签与值间2px，说明距标题8px（预估，待校准）。交互沿用本节前述规则。

#### EZB · 手续费优惠（定稿）· 点 label 弹说明（2108:11167）

1. **How much to send?：**28px / w500 / 行高33px / `textPrimary`。
2. **To AL MANSOORI TRADING LLC · Emirates NBD：**15px / w400 / 行高20px / `textSecondary`。
3. **$：**17px / w500 / 行高23px / `textSecondary`（预估，待校准）。
4. **8,500：**17px / w500 / 行高23px / `textPrimary`（预估，待校准）。
5. **Who pays fees：**15px / w400 / 行高20px / `textSecondary`。
6. **Shared (SHA)：**15px / w600 / 行高20px / `textPrimary`。
7. **Fee：**15px / w400 / 行高20px / `textSecondary`。
8. **Limited offer：**13px / w500 / 行高18px / `feedback/success`。
9. **Available $128,450.20 · International limit left $45,000.00：**13px / w400 / 行高18px / `textSecondary`。
10. **Purpose of transfer：**13px / w400 / 行高18px / `textTertiary`。
11. **Payment for services：**17px / w500 / 行高23px / `textPrimary`。
12. **Continue：**17px / w600 / 行高23px / `textOnBrand`。
13. **Our SWIFT fee is waived：**17px / w600 / 行高23px / `textPrimary`（预估，待校准）。
14. **Limited offer · until 31 Dec 2026：**15px / w400 / 行高20px / `textSecondary`。
15. **We won’t charge our $15 fee on SWIFT transfers until 31 Dec 2026. Other banks along the way may still charge theirs.：**17px / w500 / 行高23px / `textSecondary`（预估，待校准）。
16. **Offer terms：**17px / w500 / 行高23px / `textBrand`（预估，待校准）。
17. **Got it：**17px / w600 / 行高23px / `textOnBrand`。

可见文字按上列顺序排布；正文左右16px、字段间12px、分组间24px；标签与值间2px，说明距标题8px（预估，待校准）。交互沿用本节前述规则。

#### EZB · 选了 OUR（822:3905）

1. **How much to send?：**28px / w500 / 行高33px / `textPrimary`。
2. **To AL MANSOORI TRADING LLC · Emirates NBD：**15px / w400 / 行高20px / `textSecondary`。
3. **$：**17px / w500 / 行高23px / `textSecondary`（预估，待校准）。
4. **8,500：**17px / w500 / 行高23px / `textPrimary`（预估，待校准）。
5. **Who pays fees：**15px / w400 / 行高20px / `textSecondary`。
6. **You pay all (OUR)：**15px / w600 / 行高20px / `textPrimary`。
7. **Fee：**15px / w400 / 行高20px / `textSecondary`。
8. **$45.00：**15px / w600 / 行高20px / `textPrimary`。
9. **Available $128,450.20 · International limit left $45,000.00：**13px / w400 / 行高18px / `textSecondary`。
10. **Purpose of transfer：**13px / w400 / 行高18px / `textTertiary`。
11. **Payment for services：**17px / w500 / 行高23px / `textPrimary`。
12. **Continue：**17px / w600 / 行高23px / `textOnBrand`。

可见文字按上列顺序排布；正文左右16px、字段间12px、分组间24px；标签与值间2px，说明距标题8px（预估，待校准）。交互沿用本节前述规则。

#### EZB · 选了 BEN（1314:2588）

1. **How much to send?：**28px / w500 / 行高33px / `textPrimary`。
2. **To AL MANSOORI TRADING LLC · Emirates NBD：**15px / w400 / 行高20px / `textSecondary`。
3. **$：**17px / w500 / 行高23px / `textSecondary`（预估，待校准）。
4. **8,500：**17px / w500 / 行高23px / `textPrimary`（预估，待校准）。
5. **Who pays fees：**15px / w400 / 行高20px / `textSecondary`。
6. **They pay all (BEN)：**15px / w600 / 行高20px / `textPrimary`。
7. **Fee：**15px / w400 / 行高20px / `textSecondary`。
8. **Paid by them：**15px / w600 / 行高20px / `textPrimary`。
9. **Available $128,450.20 · International limit left $45,000.00：**13px / w400 / 行高18px / `textSecondary`。
10. **Purpose of transfer：**13px / w400 / 行高18px / `textTertiary`。
11. **Payment for services：**17px / w500 / 行高23px / `textPrimary`。
12. **Continue：**17px / w600 / 行高23px / `textOnBrand`。

可见文字按上列顺序排布；正文左右16px、字段间12px、分组间24px；标签与值间2px，说明距标题8px（预估，待校准）。交互沿用本节前述规则。

#### EZB · 超国际限额（复用 CA3-05）（822:3928）

1. **How much to send?：**28px / w500 / 行高33px / `textPrimary`。
2. **To AL MANSOORI TRADING LLC · Emirates NBD：**15px / w400 / 行高20px / `textSecondary`。
3. **$：**17px / w500 / 行高23px / `textSecondary`（预估，待校准）。
4. **50,000：**17px / w500 / 行高23px / `textPrimary`（预估，待校准）。
5. **Over your international limit — $45,000.00 left today.：**17px / w500 / 行高23px / `feedbackError`（预估，待校准）。
6. **Change limit：**17px / w600 / 行高23px / `textBrand`（预估，待校准）。
7. **Available $128,450.20 · International limit left $45,000.00：**13px / w400 / 行高17px / `textSecondary`。
8. **Purpose of transfer：**13px / w400 / 行高18px / `textTertiary`。
9. **Payment for services：**17px / w500 / 行高23px / `textPrimary`。
10. **Continue：**17px / w600 / 行高23px / `textDisabled`。

可见文字按上列顺序排布；正文左右16px、字段间12px、分组间24px；标签与值间2px，说明距标题8px（预估，待校准）。交互沿用本节前述规则。

### 待校准的业务边界

- OUR采用固定总价不再补扣，还是旧说明“他行费后补扣”？SHA／OUR示例$15／$45都不能直接变正式定价。BEN扣费展示口径也需确认。（待校准）
- Purpose占位清单的正式选项与空值验证；用途是每笔必选但未选时Continue是否可点触发错误？（待校准）

## §4 T3-04 谁付费用半框

1. **结构：**标题 Who pays the fees?，SHA／OUR／BEN 三个单选项，SHA 带推荐标识。选项标题17px / w500 / 行高23px / `textPrimary`，下4px说明15px / w400 / 行高20px / `textSecondary`；右费用17px / w600 / 行高23px / `textPrimary`，选中勾20px / `iconBrand`；行底 `bgSurfaceRaised`、圆角16px、内边距16px、行间12px（预估，待校准）；不引入未采用的优惠 banner。
2. **选择与取消：**选中立即收起并刷新费用；外点／下滑／系统返回取消时维持原选项，最终关闭行为（待校准）。刷新失败如何恢复选项和报价（待校准）。当前 OUR 固定总价仅为 Mock，BEN 不预估收款金额。

标题Who pays the fees?；依次SHA（推荐）、OUR、BEN，单选，选后自动收起并刷新费用。BEN只解释费用从对方收款扣；OUR按最终确认规则写固定价。各项文案见下文；推荐标签13px / w500 / 行高18px / `textBrand`，底 `bgBrandSelected`、圆角9px、左右8px，选中勾20px / `iconBrand`（预估，待校准）；取消行为待确认，不额外塞入未采用的优惠banner。

### 页面状态

#### EZB · 费用选项（822:4070）

1. **How much to send?：**28px / w500 / 行高33px / `textPrimary`。
2. **To AL MANSOORI TRADING LLC · Emirates NBD：**15px / w400 / 行高20px / `textSecondary`。
3. **$：**17px / w500 / 行高23px / `textSecondary`（预估，待校准）。
4. **8,500：**17px / w500 / 行高23px / `textPrimary`（预估，待校准）。
5. **Who pays fees：**15px / w400 / 行高20px / `textSecondary`。
6. **Shared (SHA)：**15px / w600 / 行高20px / `textPrimary`。
7. **Fee：**15px / w400 / 行高20px / `textSecondary`。
8. **$15.00：**15px / w600 / 行高20px / `textPrimary`。
9. **Available $128,450.20 · International limit left $45,000.00：**13px / w400 / 行高18px / `textSecondary`。
10. **Purpose of transfer：**13px / w400 / 行高18px / `textTertiary`。
11. **Payment for services：**17px / w500 / 行高23px / `textPrimary`。
12. **Continue：**17px / w600 / 行高23px / `textOnBrand`。
13. **Who pays the fees?：**17px / w600 / 行高23px / `textPrimary`（预估，待校准）。
14. **Banks along the way may charge their own fees.：**15px / w400 / 行高20px / `textSecondary`。
15. **Shared (SHA) · Recommended：**17px / w500 / 行高23px / `textPrimary`。
16. **You pay our $15 fee. Other banks may deduct theirs from what they receive.：**15px / w400 / 行高20px / `textSecondary`。
17. **You pay all (OUR)：**17px / w500 / 行高23px / `textPrimary`。
18. **You pay $45.00 in total, including other banks’ fees. They get the full amount.：**15px / w400 / 行高20px / `textTertiary`。
19. **They pay all (BEN)：**17px / w500 / 行高23px / `textPrimary`。
20. **All fees come out of what they receive. We can’t tell how much in advance.：**15px / w400 / 行高20px / `textTertiary`。

可见文字按上列顺序排布；正文左右16px、字段间12px、分组间24px；标签与值间2px，说明距标题8px（预估，待校准）。交互沿用本节前述规则。

## §5 T3-06 复核与Reference

1. **页面与顺序：**返回金额页，标题 Check and send；防诈提示、收付款信息、Reference／Purpose、费用与合计、截止／锁价说明、认证按钮。下文列出的字段顺序为已读依据；组间24px、组内行间12px，编辑入口位于 Reference 行右侧（预估，待校准）。
2. **Reference 半框：**pencil 为独立操作，`pencil`20×20px / `iconSecondary`（预估，待校准）。标准选填输入，最多35字符；保存更新，Cancel／返回不改原值。标题与占位见下文；计数13px / w400 / 行高18px / `textSecondary`，置于输入框下4px、右对齐（预估，待校准）；空值展示与允许字符待业务确认。
3. **金额与优惠：**You send／Our fee／You pay 取同份确认快照；金额当前用正式34px，其他字段按本流程正文语义。字段文案见下文；原价15px / w400 / 行高20px / `textTertiary`、划线，新价15px / w600 / 行高20px / `textPrimary`、距原价8px，节省说明13px / w400 / 行高18px / `textBrand`、下距8px（预估，待校准）。BEN 不推算对方实收。
4. **锁价与过期：**展示当前报价及倒计时；到期禁止旧价提交，重取后弹新价确认，同意后重新认证；取消、编辑 Reference 均不能绕过新价同意。倒计时13px / w500 / 行高18px / `textSecondary`，过期用 `feedbackWarning`；过期半框文案与操作见下文状态（预估，待校准）；有效期、前后台重新取价及失败策略（待校准）。
5. **确认与退出：**认证复用 T2，操作对应当前报价快照；处理中防重复。返回保留本轮普通输入，不保存认证结果；截止日、时区、节假日与发出日期（待校准），不自行承诺到账日。

标题Check and send；顶部提醒Do you know and trust this business?／EZB will never ask you to move money to keep it safe.，为可配置防诈／公告位。按顺序To、From、Reference、Purpose、Who pays fees、You send、Our fee、You pay；有优惠同金额页显示，不重复计算出另一份金额。

Reference右侧pencil，点击半框编辑，选填最多35字符，可展示在收款人银行流水；取消不改原值；空值展示及生产允许字符（待校准）。其余字段是否可点回编辑（待校准）。

不承诺到账日；过截止时间只写哪天发出。截止时区、节假日和日期来源（待校准）。用户已确认定稿可见UI与交互纳入：换汇锁价、有效倒计时、过期重确认按设计状态展示并使用Mock；有效期与重新确认交互仍逐项校准，不接真实汇率服务。Confirm with Face ID及指纹、PIN、FV异常复用T2认证能力，不能跳过当前操作的安全上下文。

### 页面状态

#### EZB · 常规（822:4313）

1. **Check and send：**28px / w700 / 行高33px / text/primary。
2. **Do you know and trust this business?：**17px / w600 / 行高23px / text/primary。
3. **EZB will never ask you to move money to keep it safe.：**15px / w400 / 行高20px / text/secondary。
4. **To：**13px / w400 / 行高18px / text/tertiary。
5. **AL MANSOORI TRADING LLC · Emirates NBD · AE07 ···· 3456：**17px / w500 / 行高23px / text/primary。
6. **From：**13px / w400 / 行高18px / text/tertiary。
7. **USD Current account · ···· 4821：**17px / w500 / 行高23px / text/primary。
8. **Reference：**13px / w400 / 行高18px / text/tertiary。
9. **INV-2026-0918：**17px / w500 / 行高23px / text/primary。
10. **Purpose：**13px / w400 / 行高18px / text/tertiary。
11. **Payment for services：**17px / w500 / 行高23px / text/primary。
12. **Who pays fees：**13px / w400 / 行高18px / text/tertiary。
13. **Shared (SHA)：**17px / w500 / 行高23px / text/primary。
14. **You send：**15px / w400 / 行高20px / text/secondary。
15. **$8,500.00：**15px / w600 / 行高20px / text/primary。
16. **Our fee：**15px / w400 / 行高20px / text/secondary。
17. **$15.00：**15px / w600 / 行高20px / text/primary。
18. **You pay：**15px / w400 / 行高20px / text/secondary。
19. **$8,515.00：**17px / w600 / 行高23px / text/primary。
20. **Other banks may deduct a fee from what they receive. We'll show it once the money arrives.：**13px / w400 / 行高18px / text/secondary。
21. **Confirm with Face ID：**17px / w600 / 行高23px / text/on-brand。

#### EZB · 手续费优惠（定稿 · 行内 label）· 复核页（2019:2794）

1. **Check and send：**28px / w500 / 行高33px / `textPrimary`。
2. **Do you know and trust this business?：**17px / w600 / 行高23px / `textPrimary`。
3. **EZB will never ask you to move money to keep it safe.：**15px / w400 / 行高20px / `textSecondary`。
4. **To：**13px / w400 / 行高18px / `textTertiary`。
5. **AL MANSOORI TRADING LLC · Emirates NBD · AE07 ···· 3456：**17px / w500 / 行高23px / `textPrimary`。
6. **From：**13px / w400 / 行高18px / `textTertiary`。
7. **USD Current account · ···· 4821：**17px / w500 / 行高23px / `textPrimary`。
8. **Reference：**13px / w400 / 行高18px / `textTertiary`。
9. **INV-2026-0918：**17px / w500 / 行高23px / `textPrimary`。
10. **Purpose：**13px / w400 / 行高18px / `textTertiary`。
11. **Payment for services：**17px / w500 / 行高23px / `textPrimary`。
12. **Who pays fees：**13px / w400 / 行高18px / `textTertiary`。
13. **Shared (SHA)：**17px / w500 / 行高23px / `textPrimary`。
14. **You send：**15px / w400 / 行高20px / `textSecondary`。
15. **$8,500.00：**15px / w600 / 行高20px / `textPrimary`。
16. **Our fee：**15px / w400 / 行高20px / `textSecondary`。
17. **Limited offer：**13px / w500 / 行高18px / `feedback/success`。
18. **You pay：**15px / w400 / 行高20px / `textSecondary`。
19. **You save：**15px / w400 / 行高20px / `feedback/success`。
20. **$15.00：**15px / w600 / 行高20px / `feedback/success`。
21. **Other banks may still deduct a fee from what they receive.：**13px / w400 / 行高18px / `textSecondary`。
22. **Confirm with Face ID：**17px / w600 / 行高23px / `textOnBrand`。

可见文字按上列顺序排布；正文左右16px、字段间12px、分组间24px；标签与值间2px，说明距标题8px（预估，待校准）。交互沿用本节前述规则。

#### EZB · 点 Reference 编辑（1968:10555）

1. **Check and send：**28px / w500 / 行高33px / `textPrimary`。
2. **Do you know and trust this business?：**17px / w600 / 行高23px / `textPrimary`。
3. **EZB will never ask you to move money to keep it safe.：**15px / w400 / 行高20px / `textSecondary`。
4. **To：**13px / w400 / 行高18px / `textTertiary`。
5. **AL MANSOORI TRADING LLC · Emirates NBD · AE07 ···· 3456：**17px / w500 / 行高23px / `textPrimary`。
6. **From：**13px / w400 / 行高18px / `textTertiary`。
7. **USD Current account · ···· 4821：**17px / w500 / 行高23px / `textPrimary`。
8. **Reference：**13px / w400 / 行高18px / `textTertiary`。
9. **INV-2026-0918：**17px / w500 / 行高23px / `textPrimary`。
10. **Purpose：**13px / w400 / 行高18px / `textTertiary`。
11. **Payment for services：**17px / w500 / 行高23px / `textPrimary`。
12. **Who pays fees：**13px / w400 / 行高18px / `textTertiary`。
13. **Shared (SHA)：**17px / w500 / 行高23px / `textPrimary`。
14. **You send：**15px / w400 / 行高20px / `textSecondary`。
15. **$8,500.00：**15px / w600 / 行高20px / `textPrimary`。
16. **Our fee：**15px / w400 / 行高20px / `textSecondary`。
17. **$15.00：**15px / w600 / 行高20px / `textPrimary`。
18. **You pay：**15px / w400 / 行高20px / `textSecondary`。
19. **$8,515.00：**17px / w600 / 行高23px / `textPrimary`。
20. **Reference (optional)：**13px / w400 / 行高18px / `textBrand`。
21. **They’ll see this on their bank statement. Up to 35 characters.：**13px / w400 / 行高18px / `textTertiary`。
22. **Save：**17px / w600 / 行高23px / `textOnBrand`。
23. **Cancel：**17px / w600 / 行高23px / `textPrimary`。

可见文字按上列顺序排布；正文左右16px、字段间12px、分组间24px；标签与值间2px，说明距标题8px（预估，待校准）。交互沿用本节前述规则。

#### EZB · 选了 OUR（1963:24272）

1. **Check and send：**28px / w500 / 行高33px / `textPrimary`。
2. **Do you know and trust this business?：**17px / w600 / 行高23px / `textPrimary`。
3. **EZB will never ask you to move money to keep it safe.：**15px / w400 / 行高20px / `textSecondary`。
4. **To：**13px / w400 / 行高18px / `textTertiary`。
5. **AL MANSOORI TRADING LLC · Emirates NBD · AE07 ···· 3456：**17px / w500 / 行高23px / `textPrimary`。
6. **From：**13px / w400 / 行高18px / `textTertiary`。
7. **USD Current account · ···· 4821：**17px / w500 / 行高23px / `textPrimary`。
8. **Reference：**13px / w400 / 行高18px / `textTertiary`。
9. **INV-2026-0918：**17px / w500 / 行高23px / `textPrimary`。
10. **Purpose：**13px / w400 / 行高18px / `textTertiary`。
11. **Payment for services：**17px / w500 / 行高23px / `textPrimary`。
12. **Who pays fees：**13px / w400 / 行高18px / `textTertiary`。
13. **You pay all (OUR)：**17px / w500 / 行高23px / `textPrimary`。
14. **You send：**15px / w400 / 行高20px / `textSecondary`。
15. **$8,500.00：**15px / w600 / 行高20px / `textPrimary`。
16. **Fees (incl. other banks’)：**15px / w400 / 行高20px / `textSecondary`。
17. **$45.00：**15px / w600 / 行高20px / `textPrimary`。
18. **They receive：**15px / w400 / 行高20px / `textSecondary`。
19. **You pay：**15px / w400 / 行高20px / `textSecondary`。
20. **$8,545.00：**17px / w600 / 行高23px / `textPrimary`。
21. **No extra fees later — other banks’ fees are included. They get the full $8,500.00.：**13px / w400 / 行高18px / `textSecondary`。
22. **Confirm with Face ID：**17px / w600 / 行高23px / `textOnBrand`。

可见文字按上列顺序排布；正文左右16px、字段间12px、分组间24px；标签与值间2px，说明距标题8px（预估，待校准）。交互沿用本节前述规则。

#### EZB · 选了 BEN（1314:2674）

1. **Check and send：**28px / w500 / 行高33px / `textPrimary`。
2. **Do you know and trust this business?：**17px / w600 / 行高23px / `textPrimary`。
3. **EZB will never ask you to move money to keep it safe.：**15px / w400 / 行高20px / `textSecondary`。
4. **To：**13px / w400 / 行高18px / `textTertiary`。
5. **AL MANSOORI TRADING LLC · Emirates NBD · AE07 ···· 3456：**17px / w500 / 行高23px / `textPrimary`。
6. **From：**13px / w400 / 行高18px / `textTertiary`。
7. **USD Current account · ···· 4821：**17px / w500 / 行高23px / `textPrimary`。
8. **Reference：**13px / w400 / 行高18px / `textTertiary`。
9. **INV-2026-0918：**17px / w500 / 行高23px / `textPrimary`。
10. **Purpose：**13px / w400 / 行高18px / `textTertiary`。
11. **Payment for services：**17px / w500 / 行高23px / `textPrimary`。
12. **Who pays fees：**13px / w400 / 行高18px / `textTertiary`。
13. **They pay all (BEN)：**17px / w500 / 行高23px / `textPrimary`。
14. **You pay：**15px / w400 / 行高20px / `textSecondary`。
15. **$8,500.00：**15px / w600 / 行高20px / `textPrimary`。
16. **Our fee：**15px / w400 / 行高20px / `textSecondary`。
17. **−$15.00：**15px / w600 / 行高20px / `textPrimary`。
18. **They get up to：**15px / w400 / 行高20px / `textSecondary`。
19. **$8,485.00：**17px / w600 / 行高23px / `textPrimary`。
20. **All fees come out of what they receive. We can’t tell other banks’ fees in advance — we’ll show them once the money arrives.：**13px / w400 / 行高18px / `textSecondary`。
21. **Confirm with Face ID：**17px / w600 / 行高23px / `textOnBrand`。

可见文字按上列顺序排布；正文左右16px、字段间12px、分组间24px；标签与值间2px，说明距标题8px（预估，待校准）。交互沿用本节前述规则。

#### EZB · 过了截止时间（822:4392）

1. **Check and send：**28px / w500 / 行高33px / `textPrimary`。
2. **It will go out on Mon, 5 Oct：**17px / w600 / 行高23px / `textPrimary`。
3. **It’s past today’s 3:00 pm cut-off, so it goes out on the next business day.：**15px / w400 / 行高20px / `textSecondary`。
4. **To：**13px / w400 / 行高18px / `textTertiary`。
5. **AL MANSOORI TRADING LLC · Emirates NBD · AE07 ···· 3456：**17px / w500 / 行高23px / `textPrimary`。
6. **From：**13px / w400 / 行高18px / `textTertiary`。
7. **USD Current account · ···· 4821：**17px / w500 / 行高23px / `textPrimary`。
8. **Reference：**13px / w400 / 行高18px / `textTertiary`。
9. **INV-2026-0918：**17px / w500 / 行高23px / `textPrimary`。
10. **Purpose：**13px / w400 / 行高18px / `textTertiary`。
11. **Payment for services：**17px / w500 / 行高23px / `textPrimary`。
12. **Who pays fees：**13px / w400 / 行高18px / `textTertiary`。
13. **Shared (SHA)：**17px / w500 / 行高23px / `textPrimary`。
14. **You send：**15px / w400 / 行高20px / `textSecondary`。
15. **$8,500.00：**15px / w600 / 行高20px / `textPrimary`。
16. **Our fee：**15px / w400 / 行高20px / `textSecondary`。
17. **$15.00：**15px / w600 / 行高20px / `textPrimary`。
18. **You pay：**15px / w400 / 行高20px / `textSecondary`。
19. **$8,515.00：**17px / w600 / 行高23px / `textPrimary`。
20. **Confirm with Face ID：**17px / w600 / 行高23px / `textOnBrand`。

可见文字按上列顺序排布；正文左右16px、字段间12px、分组间24px；标签与值间2px，说明距标题8px（预估，待校准）。交互沿用本节前述规则。

#### 一期 · 换汇锁定汇率（822:4468）

1. **Check and send：**28px / w500 / 行高33px / `textPrimary`。
2. **Do you know and trust this business?：**17px / w600 / 行高23px / `textPrimary`。
3. **EZB will never ask you to move money to keep it safe.：**15px / w400 / 行高20px / `textSecondary`。
4. **To：**13px / w400 / 行高18px / `textTertiary`。
5. **AL MANSOORI TRADING LLC · Emirates NBD · AE07 ···· 3456：**17px / w500 / 行高23px / `textPrimary`。
6. **From：**13px / w400 / 行高18px / `textTertiary`。
7. **USD Current account · ···· 4821：**17px / w500 / 行高23px / `textPrimary`。
8. **Reference：**13px / w400 / 行高18px / `textTertiary`。
9. **INV-2026-0918：**17px / w500 / 行高23px / `textPrimary`。
10. **Who pays fees：**13px / w400 / 行高18px / `textTertiary`。
11. **Shared (SHA)：**17px / w500 / 行高23px / `textPrimary`。
12. **You send：**15px / w400 / 行高20px / `textSecondary`。
13. **$8,500.00：**15px / w600 / 行高20px / `textPrimary`。
14. **Exchange rate：**15px / w400 / 行高20px / `textSecondary`。
15. **1 USD = 3.6725 AED：**15px / w600 / 行高20px / `textPrimary`。
16. **Locked for 0:28：**13px / w400 / 行高18px / `feedback/warning`。
17. **They get：**15px / w400 / 行高20px / `textSecondary`。
18. **AED 31,216.25：**15px / w600 / 行高20px / `textPrimary`。
19. **Our fee：**15px / w400 / 行高20px / `textSecondary`。
20. **$15.00：**15px / w600 / 行高20px / `textPrimary`。
21. **You pay：**15px / w400 / 行高20px / `textSecondary`。
22. **$8,515.00：**17px / w600 / 行高23px / `textPrimary`。
23. **Confirm with Face ID：**17px / w600 / 行高23px / `textOnBrand`。

可见文字按上列顺序排布；正文左右16px、字段间12px、分组间24px；标签与值间2px，说明距标题8px（预估，待校准）。交互沿用本节前述规则。

#### 一期 · 汇率过期（822:4564）

1. **Check and send：**28px / w500 / 行高33px / `textPrimary`。
2. **Do you know and trust this business?：**17px / w600 / 行高23px / `textPrimary`。
3. **EZB will never ask you to move money to keep it safe.：**15px / w400 / 行高20px / `textSecondary`。
4. **To：**13px / w400 / 行高18px / `textTertiary`。
5. **AL MANSOORI TRADING LLC · Emirates NBD · AE07 ···· 3456：**17px / w500 / 行高23px / `textPrimary`。
6. **From：**13px / w400 / 行高18px / `textTertiary`。
7. **USD Current account · ···· 4821：**17px / w500 / 行高23px / `textPrimary`。
8. **Reference：**13px / w400 / 行高18px / `textTertiary`。
9. **INV-2026-0918：**17px / w500 / 行高23px / `textPrimary`。
10. **Who pays fees：**13px / w400 / 行高18px / `textTertiary`。
11. **Shared (SHA)：**17px / w500 / 行高23px / `textPrimary`。
12. **You send：**15px / w400 / 行高20px / `textSecondary`。
13. **$8,500.00：**15px / w600 / 行高20px / `textPrimary`。
14. **Our fee：**15px / w400 / 行高20px / `textSecondary`。
15. **$15.00：**15px / w600 / 行高20px / `textPrimary`。
16. **You pay：**15px / w400 / 行高20px / `textSecondary`。
17. **$8,515.00：**17px / w600 / 行高23px / `textPrimary`。
18. **Confirm with Face ID：**17px / w600 / 行高23px / `textOnBrand`。
19. **The rate has changed：**17px / w600 / 行高23px / `textPrimary`（预估，待校准）。
20. **New rate 1 USD = 3.6710 AED. They will get AED 31,203.50.：**15px / w400 / 行高20px / `textSecondary`。
21. **Send at the new rate：**17px / w600 / 行高23px / `textOnBrand`。
22. **Go back：**17px / w600 / 行高23px / `textPrimary`。

可见文字按上列顺序排布；正文左右16px、字段间12px、分组间24px；标签与值间2px，说明距标题8px（预估，待校准）。交互沿用本节前述规则。

### 待校准的业务边界

- 截止时间时区、节假日、发出日期、锁价过期及前后台重新取价；优惠资格、次数、结束时间及说明内容？（待校准）

## §6 T3-07／08 结果、进度和退回

1. **已提交结果页：**状态图形、标题、说明、Done、View details；采用 T2 结果页排版，标题“Transfer submitted”28px / w700 / 行高33px / `textPrimary`，上距80px提交图形24px、下距说明8px；图形`clock` / `iconBrand`（预估，待校准）。默认仅表示已提交；Done 回 Payment，详情显示同笔交易，不生成另一笔。
2. **进度详情：**显示本笔金额、对象、银行与账号、费用和进度；字段与步骤文案见下文；步骤标题17px / w500 / 行高23px / `textPrimary`，下4px时间13px / w400 / 行高18px / `textSecondary`；节点20px，已完成 `iconBrand`、当前 `iconPrimary`、未完成 `iconTertiary`，连接线1px / `borderSubtle`、行间24px（预估，待校准）。他行费未确认时不伪造实收，最终补充时点（待校准）。
3. **退回与异常：**处理中、复核、失败、未知、退回分别展示；退回原因、退款状态、Help／查询动作及返回（待校准）。未知只查同笔交易，不重复付款。对账完成后再写回余额，不承诺即时退款。
4. **联系人与通知：**当前默认已提交不自动保存新联系人；真实成功保存与列表排序（待校准）。到账后通知仅作说明，最终渠道与文案（待校准），不接旧短信服务。

- 默认已提交，不称到账成功；Done回T1，View details进T3-08。人工复核、失败、网络未知复用T2对应状态的结构与返回规则，具体SWIFT差异（待校准）。
- 不写具体到账日期，只说明到账后通知。UI期只模拟通知相关状态，不接真实通知服务。
- 详情复用活期结构，覆盖处理中和退回；实际他行费用到账后补充展示，不提前伪造。退款须对账完成后回余额，不承诺即时。
- 设计旧注释提到退回短信＋推送，与本轮不接真实服务及短信删除背景不同，通知渠道须明确；不从旧代码自动接短信。
- 自动存联系人以“转出成功”说明为候选，已提交／Processing即更新T1展示的规则与此存在边界问题，集中（待校准）。

### 页面状态

#### EZB · 已提交（822:4620）

1. **Transfer submitted：**28px / w500 / 行高33px / `textPrimary`。
2. **$8,500.00 to AL MANSOORI TRADING LLC is on its way. We’ll let you know when it leaves EZB and when it arrives. AL MANSOORI TRADING LLC is now saved to your payees.：**17px / w500 / 行高23px / `textSecondary`。
3. **Done：**17px / w600 / 行高23px / `textOnBrand`。
4. **View details：**17px / w600 / 行高23px / `textPrimary`。

可见文字按上列顺序排布；正文左右16px、字段间12px、分组间24px；标签与值间2px，说明距标题8px（预估，待校准）。交互沿用本节前述规则。

### 页面状态

#### EZB · 处理中（复用活期详情）（822:4706）



可见文字按上列顺序排布；正文左右16px、字段间12px、分组间24px；标签与值间2px，说明距标题8px（预估，待校准）。交互沿用本节前述规则。

#### EZB · 被退回（复用活期详情）（822:4771）



可见文字按上列顺序排布；正文左右16px、字段间12px、分组间24px；标签与值间2px，说明距标题8px（预估，待校准）。交互沿用本节前述规则。

### 待校准的业务边界

- 结果、退回通知最终渠道；真实消息服务另期，本期只Mock；不依据旧短信注释接入服务。（待校准）
