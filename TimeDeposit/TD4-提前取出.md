# TD4 · 提前取出

> **状态：待校准。** 按半框及页面从上到下描述。来源为 [定存详情](TD3-定存详情与到期.md)，本金、已计利息、可取日期及结果按返回展示。

## §1 TD4-01 提前取出确认半框

1. **容器与标题：**覆盖原详情，底 `bgElevated`、顶部圆角24px、左右16px；顶部5px居中抓手36×5px、圆角约3px、底 `bgTrack`，抓手下20px为标题，遮罩 `bgOverlayScrim`，底部避让安全区。标题“Take out {本金} early?”，22px / w600 / 行高28px / `textPrimary`，设计行高27px差异待校准；长金额自然换行。
2. **说明：**标题下8px，“You get {本金} back today, but lose the {已计利息} interest earned so far. This can't be undone.”，15px / w400 / 行高20px / `textSecondary`。本半框不显示部分支取金额输入。
3. **Take it out：**说明下20px，按钮铺满半框内容宽、最小高56px、圆角28px、左右内边距24px，17px / w600 / 行高23px；底 `feedbackErrorBg`／字 `feedbackError`。点击进入系统 Face ID 认证，PIN 兜底复用 [已有验证页](../Payment/T2-行内转账.md#§6-t2-03-验证)，只替换本次提前取出的业务说明，不重复定义输入槽与安全键盘。
4. **Keep saving：**主按钮下12px，尺寸与文字规格同主按钮，底 `bgSurface2`／字 `textPrimary`。点击收起回原详情；其他收起行为遵循 [半框通用交互](../基础组件/基础页面.md#§7-半框sheet收起交互)。
5. **确认：**认证取消不取出，提交中防重复；成功后进入§3。未独立定稿的失败、处理中与未知结果不补造页面或文案，实际反馈按返回状态处理。

## §2 TD4-01a 未到可取日期

1. **容器与标题：**容器、抓手、遮罩及标题样式沿用§1；标题“You can take this out from {最早日期}”。
2. **说明：**标题下8px，“A fixed deposit has to stay in for at least {天数} days.”，15px / w400 / 行高20px / `textSecondary`；日期与天数按返回展示，不将样例7天定义成固定期限。
3. **Got it：**说明下20px，仅显示主按钮 Got it；尺寸沿用§1，底 `brandPrimary`／字 `textOnBrand`。点击收起回详情，不进入认证。

## §3 TD4-02 已取出

1. **页面与图形：**底 `bgBase`、左右24px；居中 `circleCheck`48×48px / `feedbackSuccess`，置于底 `feedbackSuccessBg`、内边距28px的圆形容器；容器顶缘距顶部安全区146px。
2. **标题与说明：**容器下24px，“{本金} is back in your account”，28px / w700 / 行高33px / `textPrimary`、居中；下8px“Your fixed deposit is closed. You can use the money right away.”，15px / w400 / 行高20px / `textSecondary`、居中，文字自然换行。
3. **底部操作：**固定底部、左右16px、避让设备安全区；Done 与 View USD account 间12px，均铺满操作区内宽、最小高56px、圆角28px、左右内边距24px、17px / w600 / 行高23px。Done 底 `brandPrimary`／字 `textOnBrand`；View USD account 底 `bgSurface2`／字 `textPrimary`。Done 的具体返回落点待确认；View USD account 打开本人 USD 活期。
4. **详情：**该存单按返回显示 Closed · Taken out early，字段及证明入口沿用 [已结清详情](TD3-定存详情与到期.md#§9-td3-01be-已结清详情)。
