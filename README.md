<p align="center"><img src="./docs/images/kkemblem.png" width="68" alt="KKEmblem"></p>

<h1 align="center">KKEmblem</h1>

<p align="center">GBA 火焰纹章转译器 · Windows / Android</p>

<p align="center"><a href="https://github.com/liu13755305/KKEmblem/releases">下载 KKEmblem</a> · <a href="#index">功能目录</a> · <a href="#start">安装与使用</a> · <a href="./docs/Feature-Gallery.md">功能图册</a> · <a href="./README.en.md">English</a></p>

KKEmblem 支持《封印之剑》《烈火之剑》《圣魔之光石》及部分改版。可使用鼠标、触屏、键盘或手柄操作。主要功能包括战场拓展、智能攻击、战场回溯、角色培养和副屏。

3.4.390 Alpha · [版本更新记录](https://github.com/liu13755305/KKEmblem/releases)

<a name="panels"></a>

## 副屏

<p align="center"><img src="./docs/images/gallery/panels.png" width="780" alt="人物数值 · 武器道具"></p>

在「设置 → 屏幕布局」选择副屏。选中角色后，右上方显示武器和道具，右下方显示人物数值。

[**人物数值**](./docs/Feature-Gallery.md#pic-69)　副屏一显示角色的职业、等级、经验、血量和各项能力。选中角色移动时，副屏会一直显示该角色的资料。

[**武器道具**](./docs/Feature-Gallery.md#pic-69)　副屏二列出随身物品、武器耐久和装备后的战斗数值。切换角色时，两块副屏同步更新。

<details>
<summary><strong>副屏布局、帮助和图片</strong> · 7 项</summary>

[**副屏布局**](./docs/Feature-Gallery.md#pic-68)　在「屏幕布局」里，可为两块副屏分别选择无、并排、混合或独立。可以只用一块，也可以同时显示两块。

[**并排与混合**](./docs/Feature-Gallery.md#pic-68)　并排布局让战场与人物资料并列显示。横屏混合布局把两块副屏叠放在战场右侧，上方显示武器道具，下方显示人物数值。

[**横竖屏布局**](./docs/Feature-Gallery.md#pic-68)　安卓分别记住横屏和竖屏布局。竖屏时，可以把战场放在上方，人物数值和武器道具依次排在下方。

[**画面方向与比例**](./docs/Feature-Gallery.md#pic-68)　调整横竖屏、旋转方向和显示比例。安卓可以分别设置启动器和游戏的方向。

[**独立副屏**](./docs/Feature-Gallery.md#pic-68)　Windows 可将副屏放入独立窗口。安卓连接一块外接屏幕时，两块独立副屏可以并排显示在外接屏幕上。

<p align="center"><img src="./docs/images/gallery/pair.png" width="67%" alt="副屏布局 · 并排与混合 · 横竖屏布局 · 画面方向与比例 · 独立副屏 (1/2)"> <img src="./docs/images/gallery/stacked.png" width="29%" alt="副屏布局 · 并排与混合 · 横竖屏布局 · 画面方向与比例 · 独立副屏 (2/2)"></p>

*横屏并排布局下，战场和角色资料各占一半。竖屏时，从上到下依次显示战场、人物数值和武器道具。*

[**副屏帮助**](./docs/Feature-Gallery.md#pic-70)　点击副屏里的能力值、武器或道具，直接查看游戏内说明。主画面保留当前的移动范围和操作菜单。

<p align="center"><img src="./docs/images/gallery/item-help.png" width="49%" alt="副屏帮助 (1/2)"> <img src="./docs/images/gallery/stat-help.png" width="49%" alt="副屏帮助 (2/2)"></p>

[**副屏图片**](./docs/Feature-Gallery.md#pic-71)　没有角色资料时，副屏显示游戏封面。长按游戏封面，选择「副屏图片」，可以为这款游戏单独选图、裁剪或恢复封面。

<p align="center"><img src="./docs/images/gallery/artwork.png" width="780" alt="副屏图片"></p>

[查看大图](./docs/Feature-Gallery.md#panels) · [返回目录](#index)

</details>

<a name="index"></a>

## 功能目录

[副屏](#panels) · [战场显示](#field) · [智能交互与战斗预报](#combat) · [战场回溯与存档](#saves) · [角色培养与支援](#units)

[地图提示](#hints) · [战前整备与菜单](#prep) · [快进与回合跳过](#speed) · [鼠标、触屏与按键](#controls)

[屏幕布局与缩放](#display) · [画面、声音与振动](#effects) · [游戏库](#library) · [游戏设置与金手指](#options)

<a name="field"></a>

## 战场显示

[**战场拓展**](./docs/Feature-Gallery.md#pic-63)　增加同屏显示的行数和列数，角色和地形保持原有比例。

[**小地图**](./docs/Feature-Gallery.md#pic-63)　在战场上按 Start 查看全图。小地图上的取景框会随战场视野大小变化。

<p align="center"><img src="./docs/images/gallery/map.png" width="49%" alt="战场拓展 · 小地图 (1/2)"> <img src="./docs/images/gallery/minimap.png" width="49%" alt="战场拓展 · 小地图 (2/2)"></p>

<details>
<summary><strong>角色头像、血条与敌军攻击范围</strong> · 7 项</summary>

[**战场血条**](./docs/Feature-Gallery.md#pic-35)　在角色脚下显示剩余血量，可选用彩色血条区分血量高低。

[**角色头像**](./docs/Feature-Gallery.md#pic-35)　在地图上显示我方角色、友军和敌方首领的头像。

[**标记单个敌人**](./docs/Feature-Gallery.md#pic-35)　固定显示指定敌人的攻击范围，移开光标后仍保留标记。

[**显示敌军攻击范围**](./docs/Feature-Gallery.md#pic-35)　在地图上同时标出所有可见敌军能攻击到的格子。

<p align="center"><img src="./docs/images/gallery/portraits.png" width="49%" alt="战场血条 · 角色头像 · 标记单个敌人 · 显示敌军攻击范围 (1/2)"> <img src="./docs/images/gallery/enemy-range.png" width="49%" alt="战场血条 · 角色头像 · 标记单个敌人 · 显示敌军攻击范围 (2/2)"></p>

[**移动与攻击范围**](./docs/Feature-Gallery.md#pic-39)　将光标移到角色身上，查看其移动范围和攻击范围。

[**威胁连线**](./docs/Feature-Gallery.md#pic-39)　用连线标出能攻击当前角色的敌人，并提示武器特效和高必杀风险。

[**危险落点提示**](./docs/Feature-Gallery.md#pic-39)　选择移动位置时，敌军攻击范围内的可停留格会显示为紫色。

<p align="center"><img src="./docs/images/gallery/threat.png" width="780" alt="移动与攻击范围 · 威胁连线 · 危险落点提示"></p>

[查看大图](./docs/Feature-Gallery.md#field) · [返回目录](#index)

</details>

<a name="combat"></a>

## 智能交互与战斗预报

[**攻击路线与角色剪影**](./docs/Feature-Gallery.md#pic-28)　选中角色后，将鼠标移到敌人身上。金色箭头显示移动路线，半透明的角色剪影标出攻击位置和朝向。

[**智能攻击**](./docs/Feature-Gallery.md#pic-28)　选中角色后，直接点击攻击目标。角色移动到攻击位置后显示战斗预报，确认后发动攻击。

<p align="center"><img src="./docs/images/gallery/silhouette.png" width="480" alt="攻击路线与角色剪影 · 智能攻击"></p>

*山贼左侧的骑兵剪影标出了亚伦的攻击位置。*

[**现代战斗预报**](./docs/Feature-Gallery.md#pic-33)　并排显示双方的武器、耐久、血量、伤害、命中率和必杀率。有头像的角色还会显示肖像。

[**伤害预览**](./docs/Feature-Gallery.md#pic-33)　血条上闪烁的部分表示攻击命中后预计损失的血量。

[**升级加点预报**](./docs/Feature-Gallery.md#pic-33)　角色即将升级时，在战斗预报中显示预计提升的能力。

<p align="center"><img src="./docs/images/gallery/forecast.png" width="720" alt="现代战斗预报 · 伤害预览 · 升级加点预报"></p>

*上方列出升级时预计提升的能力，血条上的白线标出战斗后的预计血量。*

<details>
<summary><strong>切换目标与武器、用杖、跳舞与奏乐</strong> · 4 项</summary>

[**切换攻击目标**](./docs/Feature-Gallery.md#pic-31)　在战斗预报中直接切换目标，比较攻击不同敌人的结果。

[**切换武器与杖**](./docs/Feature-Gallery.md#pic-31)　在预报中按 L 或 R 切换可用的武器或杖，预报数值随之更新。

<p align="center"><img src="./docs/images/gallery/weapon-zh.png" width="49%" alt="切换攻击目标 · 切换武器与杖 (1/2)"> <img src="./docs/images/gallery/forecast-zh.png" width="49%" alt="切换攻击目标 · 切换武器与杖 (2/2)"></p>

[**快捷用杖**](./docs/Feature-Gallery.md#pic-29)　选中持杖角色，直接点击施法对象。传送等杖可继续选择目的地。

[**跳舞与奏乐**](./docs/Feature-Gallery.md#pic-29)　选中舞者或吟游诗人，点击已行动的队友，使其再次行动。

<p align="center"><img src="./docs/images/gallery/staff.png" width="49%" alt="快捷用杖 · 跳舞与奏乐 (1/2)"> <img src="./docs/images/gallery/dance.png" width="49%" alt="快捷用杖 · 跳舞与奏乐 (2/2)"></p>

[查看大图](./docs/Feature-Gallery.md#combat) · [返回目录](#index)

</details>

<a name="saves"></a>

## 战场回溯与存档

[**战场回溯**](./docs/Feature-Gallery.md#pic-58)　按回合查看行动记录，选中一条记录即可预览当时的地图，确认后回到该时间点。Windows 默认按 F8，安卓在游戏侧栏选择「战场回溯」。

<p align="center"><img src="./docs/images/gallery/history.png" width="720" alt="战场回溯"></p>

<details>
<summary><strong>倒带、即时存档与备份</strong> · 8 项</summary>

[**倒带**](./docs/Feature-Gallery.md#pic-59)　按时间退回到几秒前的游戏画面。Windows 默认快捷键为 F3。

[**倒带预览**](./docs/Feature-Gallery.md#pic-59)　按时间顺序浏览近期画面的缩略图，选中并确认要恢复的时刻。

<p align="center"><img src="./docs/images/gallery/rewind-zh.png" width="780" alt="倒带 · 倒带预览"></p>

[**自动续玩**](./docs/Feature-Gallery.md#pic-53)　正常退出时自动保存进度，下次启动游戏时可从退出的位置继续。

[**即时存档与读档**](./docs/Feature-Gallery.md#pic-53)　在游戏中随时保存和读取进度，可使用多个存档位。

<p align="center"><img src="./docs/images/gallery/slots.png" width="780" alt="自动续玩 · 即时存档与读档"></p>

[**导入与导出存档**](./docs/Feature-Gallery.md#pic-56)　在「文件管理」中导入或导出游戏的 .sav 存档。导入前建议先备份现有存档。

[**单个游戏备份**](./docs/Feature-Gallery.md#pic-56)　在「文件管理」中将游戏文件、存档等数据打包为 ZIP 文件。

<p align="center"><img src="./docs/images/gallery/files.png" width="320" alt="导入与导出存档 · 单个游戏备份"></p>

[**安卓存档同步**](./docs/Feature-Gallery.md#pic-57)　选定外部存档文件夹后，游戏内保存的进度会在后台同步到该文件夹。

[**备份与恢复**](./docs/Feature-Gallery.md#pic-57)　备份游戏库、存档和设置。恢复前可以预览备份内容，选择需要恢复的项目。

<p align="center"><img src="./docs/images/gallery/sync.png" width="49%" alt="安卓存档同步 · 备份与恢复 (1/2)"> <img src="./docs/images/gallery/backup.png" width="49%" alt="安卓存档同步 · 备份与恢复 (2/2)"></p>

[查看大图](./docs/Feature-Gallery.md#saves) · [返回目录](#index)

</details>

<a name="units"></a>

## 角色培养与支援

[**角色培养**](./docs/Feature-Gallery.md#pic-47)　查看已入队角色的职业、当前能力、成长率、能力期望值和上限。

[**转职模拟**](./docs/Feature-Gallery.md#pic-47)　并排比较不同转职路线的能力变化和预期数值。

<p align="center"><img src="./docs/images/gallery/growth.png" width="49%" alt="角色培养 · 转职模拟 (1/2)"> <img src="./docs/images/gallery/promotion.png" width="49%" alt="角色培养 · 转职模拟 (2/2)"></p>

<details>
<summary><strong>战绩与支援关系</strong> · 3 项</summary>

[**角色战绩**](./docs/Feature-Gallery.md#pic-50)　按本章或累计战绩查看战斗、击败敌人和治疗等记录，支持按项目排序。

<p align="center"><img src="./docs/images/gallery/records.png" width="480" alt="角色战绩"></p>

[**支援关系**](./docs/Feature-Gallery.md#pic-51)　查看角色已有的支援关系和可建立支援的队友，以及每对角色的当前和最高支援等级。

[**支援环**](./docs/Feature-Gallery.md#pic-51)　按队伍名单查找能互相支援的多人组合，查看成员之间的关系图。

<p align="center"><img src="./docs/images/gallery/partners.png" width="49%" alt="支援关系 · 支援环 (1/2)"> <img src="./docs/images/gallery/rings.png" width="49%" alt="支援关系 · 支援环 (2/2)"></p>

[查看大图](./docs/Feature-Gallery.md#units) · [返回目录](#index)

</details>

## 更多功能

<a name="hints"></a>

<details>
<summary><strong>地图提示</strong> · 5 项</summary>

[**章节对话**](./docs/Feature-Gallery.md#pic-42)　出击前标出本章有特殊对话的角色。战场上将光标移到我方或敌方角色身上，可交谈的对象头顶会出现气泡。

<p align="center"><img src="./docs/images/gallery/talk.png" width="480" alt="章节对话"></p>

[**支援标记**](./docs/Feature-Gallery.md#pic-43)　在队友身旁显示 C、B、A 支援等级，用颜色区分支援效果是否生效。

[**隐藏道具**](./docs/Feature-Gallery.md#pic-43)　在地图上标出埋有道具的位置。

[**可偷盗道具**](./docs/Feature-Gallery.md#pic-43)　标出携带可偷盗道具的敌人。

[**秘密商店**](./docs/Feature-Gallery.md#pic-43)　在地图上标出秘密商店的位置。

<p align="center"><img src="./docs/images/gallery/support-rank.png" width="49%" alt="支援标记 · 隐藏道具 · 可偷盗道具 · 秘密商店 (1/2)"> <img src="./docs/images/gallery/secret-shop.png" width="49%" alt="支援标记 · 隐藏道具 · 可偷盗道具 · 秘密商店 (2/2)"></p>

*沙漠中，队友身旁的字母表示支援等级，武器和钱袋标出隐藏道具，左侧城堡的敌人身旁有偷盗提示。城内白色飞马下方的金色会员卡标出了秘密商店。*

[查看大图](./docs/Feature-Gallery.md#hints) · [返回目录](#index)

</details>

<a name="prep"></a>

<details>
<summary><strong>战前整备与菜单</strong> · 6 项</summary>

[**出击选人**](./docs/Feature-Gallery.md#pic-22)　在整备画面直接点选出击角色，滚动浏览队员名单。

[**交换站位**](./docs/Feature-Gallery.md#pic-22)　在战前地图上依次点选两个出击位置，确认后交换角色。

<p align="center"><img src="./docs/images/gallery/deploy.png" width="49%" alt="出击选人 · 交换站位 (1/2)"> <img src="./docs/images/gallery/positions.png" width="49%" alt="出击选人 · 交换站位 (2/2)"></p>

[**队员列表与情报**](./docs/Feature-Gallery.md#pic-24)　点选队员查看资料，使用滚轮或上下滑动翻阅名单和情报。

[**菜单操作**](./docs/Feature-Gallery.md#pic-24)　可直接点击行动指令、存档栏位、选项和确认按钮。

<p align="center"><img src="./docs/images/gallery/roster-zh.png" width="49%" alt="队员列表与情报 · 菜单操作 (1/2)"> <img src="./docs/images/gallery/commands-zh.png" width="49%" alt="队员列表与情报 · 菜单操作 (2/2)"></p>

[**运输队**](./docs/Feature-Gallery.md#pic-25)　点击物品分类切换列表，用滚轮或滑动快速浏览库存。

[**商店**](./docs/Feature-Gallery.md#pic-25)　滚动浏览商品，点选武器和道具后确认买卖。

<p align="center"><img src="./docs/images/gallery/convoy.png" width="49%" alt="运输队 · 商店 (1/2)"> <img src="./docs/images/gallery/shop.png" width="49%" alt="运输队 · 商店 (2/2)"></p>

[查看大图](./docs/Feature-Gallery.md#prep) · [返回目录](#index)

</details>

<a name="speed"></a>

<details>
<summary><strong>快进与回合跳过</strong> · 7 项</summary>

[**手动快进**](./docs/Feature-Gallery.md#pic-86)　自定义快进倍率，可选择按住快进或按一次切换。

[**战斗动画加速**](./docs/Feature-Gallery.md#pic-86)　单独调整战斗动画的播放速度。

[**跳过战斗动画**](./docs/Feature-Gallery.md#pic-86)　可跳过全部战斗动画，或只跳过敌军和友军回合的动画。也可用快捷键临时开启动画。

<p align="center"><img src="./docs/images/gallery/battle.png" width="480" alt="手动快进 · 战斗动画加速 · 跳过战斗动画"></p>

[**敌军与友军回合加速**](./docs/Feature-Gallery.md#pic-88)　自动加快敌军和友军的行动，轮到我方时恢复平时的速度。

[**回合跳过**](./docs/Feature-Gallery.md#pic-88)　敌军或友军行动时按一次 Start 快速跳过当前回合，保留升级画面。按 Start 或 B 可取消。

<p align="center"><img src="./docs/images/gallery/phase-skip.png" width="780" alt="敌军与友军回合加速 · 回合跳过"></p>

[**对话自动翻页**](./docs/Feature-Gallery.md#pic-89)　长按 A 连续推进对话，遇到选项时停下。

[**快进时保持音乐原速**](./docs/Feature-Gallery.md#pic-89)　加快游戏速度时，战场背景音乐可以按原速播放。

<p align="center"><img src="./docs/images/gallery/dialogue.png" width="49%" alt="对话自动翻页 · 快进时保持音乐原速 (1/2)"> <img src="./docs/images/gallery/fast-forward.png" width="49%" alt="对话自动翻页 · 快进时保持音乐原速 (2/2)"></p>

[查看大图](./docs/Feature-Gallery.md#speed) · [返回目录](#index)

</details>

<a name="controls"></a>

<details>
<summary><strong>鼠标、触屏与按键</strong> · 10 项</summary>

[**鼠标与触屏操作**](./docs/Feature-Gallery.md#pic-10)　点击角色、地块或目标执行操作。鼠标悬停可预览，左键确认，右键返回。

[**触屏手势**](./docs/Feature-Gallery.md#pic-10)　在菜单中左滑返回，上下滑动浏览列表。双指轻点相当于按 R。

[**地图滚动**](./docs/Feature-Gallery.md#pic-10)　鼠标停在画面边缘时自动滚动地图，触屏可用单指拖动地图。

<p align="center"><img src="./docs/images/gallery/pointer.png" width="780" alt="鼠标与触屏操作 · 触屏手势 · 地图滚动"></p>

[**按键映射**](./docs/Feature-Gallery.md#pic-13)　自定义键盘和手柄上的 GBA 按键以及快进、回溯、存读档等快捷键。

[**按键方案**](./docs/Feature-Gallery.md#pic-13)　保存和切换多套按键布局，手柄可选择十字键或摇杆控制方向。

<p align="center"><img src="./docs/images/gallery/keys.png" width="39%" alt="按键映射 · 按键方案 (1/2)"> <img src="./docs/images/gallery/pad.png" width="39%" alt="按键映射 · 按键方案 (2/2)"></p>

[**虚拟按键**](./docs/Feature-Gallery.md#pic-16)　按需显示或隐藏屏幕按键，并调整大小和透明度。

[**按键布局编辑**](./docs/Feature-Gallery.md#pic-16)　拖动、添加或删除虚拟按键，使用网格对齐按键位置。

[**虚拟方向键**](./docs/Feature-Gallery.md#pic-16)　可选择十字键或圆形方向盘，方向盘支持固定位置或跟随手指。

<p align="center"><img src="./docs/images/gallery/buttons.png" width="29%" alt="虚拟按键 · 按键布局编辑 · 虚拟方向键 (1/2)"> <img src="./docs/images/gallery/layout.png" width="67%" alt="虚拟按键 · 按键布局编辑 · 虚拟方向键 (2/2)"></p>

[**暂停与继续**](./docs/Feature-Gallery.md#pic-19)　Windows 按 Esc 打开游戏菜单，安卓打开游戏侧栏，选择暂停或继续。

[**重置游戏**](./docs/Feature-Gallery.md#pic-19)　从游戏菜单重新启动当前游戏，返回开机画面。

<p align="center"><img src="./docs/images/gallery/drawer.png" width="320" alt="暂停与继续 · 重置游戏"></p>

[查看大图](./docs/Feature-Gallery.md#controls) · [返回目录](#index)

</details>

<a name="display"></a>

<details>
<summary><strong>屏幕布局与缩放</strong> · 3 项</summary>

[**整数缩放**](./docs/Feature-Gallery.md#pic-66)　按原始分辨率的整数倍放大画面，保持像素大小一致。

[**窗口缩放**](./docs/Feature-Gallery.md#pic-66)　Windows 可调整游戏窗口大小，也可锁定宽高比。

<p align="center"><img src="./docs/images/gallery/zh-scale.png" width="720" alt="整数缩放 · 窗口缩放"></p>

*按整数倍放大时，每个像素占用相同大小的方格。锁定宽高比后，调整窗口大小也能保持画面比例。*

[**横屏边框**](./docs/Feature-Gallery.md#pic-72)　安卓使用 3:2 横屏画面时，可在画面两侧添加装饰边框。

<p align="center"><img src="./docs/images/gallery/borders.png" width="780" alt="横屏边框"></p>

[查看大图](./docs/Feature-Gallery.md#display) · [返回目录](#index)

</details>

<a name="effects"></a>

<details>
<summary><strong>画面、声音与振动</strong> · 7 项</summary>

[**像素滤镜**](./docs/Feature-Gallery.md#pic-74)　可选用 HQ2x、Scale2x、xBR 等滤镜，调整放大后的人物和场景轮廓。

[**效果预览**](./docs/Feature-Gallery.md#pic-74)　调整滤镜时可直接对比人物和地形的细节，也可预览屏幕布局和战场标记。

<p align="center"><img src="./docs/images/gallery/filter.png" width="780" alt="像素滤镜 · 效果预览"></p>

[**掌机屏幕模拟**](./docs/Feature-Gallery.md#pic-76)　模拟掌机屏幕的色调、亮度和前光效果。

[**屏幕纹理**](./docs/Feature-Gallery.md#pic-76)　为画面添加扫描线、LCD 网格或 CRT 点阵，可调整纹理强度。

[**副屏画面效果**](./docs/Feature-Gallery.md#pic-76)　副屏沿用主画面的滤镜、色彩和屏幕纹理，独立窗口也会同步更新。

<p align="center"><img src="./docs/images/gallery/handheld.png" width="780" alt="掌机屏幕模拟 · 屏幕纹理 · 副屏画面效果"></p>

[**游戏音量**](./docs/Feature-Gallery.md#pic-82)　在应用内单独调节游戏音量。

[**振动反馈**](./docs/Feature-Gallery.md#pic-82)　安卓可在按下虚拟按键或切换回合时振动。连接支持振动的手柄后优先使用手柄反馈。

<p align="center"><img src="./docs/images/gallery/feedback.png" width="320" alt="游戏音量 · 振动反馈"></p>

[查看大图](./docs/Feature-Gallery.md#effects) · [返回目录](#index)

</details>

<a name="library"></a>

<details>
<summary><strong>游戏库</strong> · 9 项</summary>

[**支持作品**](./docs/Feature-Gallery.md#pic-1)　在 Windows 和安卓上运行《封印之剑》《烈火之剑》《圣魔之光石》及基于这三作的部分改版。

[**搜索与排序**](./docs/Feature-Gallery.md#pic-1)　按名称搜索，按游戏名、最近游玩时间或累计时长排序，可切换列表和网格视图。

[**游玩时长**](./docs/Feature-Gallery.md#pic-1)　查看每款游戏的累计游玩时间，也可手动修正记录。

[**启动上次游戏**](./docs/Feature-Gallery.md#pic-1)　打开 KKEmblem 时可直接启动上次游玩的游戏。

<p align="center"><img src="./docs/images/gallery/resume.png" width="39%" alt="支持作品 · 搜索与排序 · 游玩时长 · 启动上次游戏 (1/2)"> <img src="./docs/images/gallery/playtime.png" width="39%" alt="支持作品 · 搜索与排序 · 游玩时长 · 启动上次游戏 (2/2)"></p>

[**添加游戏**](./docs/Feature-Gallery.md#pic-2)　选择单个 .gba 文件，或添加整个文件夹。新增游戏后可重新扫描文件夹。

[**导入 ZIP**](./docs/Feature-Gallery.md#pic-2)　从 ZIP 压缩包中直接导入游戏。

<p align="center"><img src="./docs/images/gallery/import.png" width="320" alt="添加游戏 · 导入 ZIP"></p>

[**收藏与分组**](./docs/Feature-Gallery.md#pic-5)　自建分组整理游戏，安卓还可在「我的收藏」中集中查看收藏的游戏。

[**自定义封面**](./docs/Feature-Gallery.md#pic-5)　用标题画面、上次退出时的截图或自行选择的图片作为游戏封面。

[**桌面快捷方式**](./docs/Feature-Gallery.md#pic-5)　将游戏添加到 Windows 桌面或安卓主屏幕，点击图标直接启动。

<p align="center"><img src="./docs/images/gallery/groups.png" width="31%" alt="收藏与分组 · 自定义封面 · 桌面快捷方式 (1/3)"> <img src="./docs/images/gallery/cover.png" width="31%" alt="收藏与分组 · 自定义封面 · 桌面快捷方式 (2/3)"> <img src="./docs/images/gallery/shortcut.png" width="31%" alt="收藏与分组 · 自定义封面 · 桌面快捷方式 (3/3)"></p>

[查看大图](./docs/Feature-Gallery.md#library) · [返回目录](#index)

</details>

<a name="options"></a>

<details>
<summary><strong>游戏设置与金手指</strong> · 3 项</summary>

[**单独设置游戏**](./docs/Feature-Gallery.md#pic-92)　可为某款游戏使用独立设置，也可随时恢复使用全局设置。

[**金手指管理**](./docs/Feature-Gallery.md#pic-92)　为每款游戏分别添加、编辑、启用或停用金手指，支持导入和导出代码列表。

[**界面语言**](./docs/Feature-Gallery.md#pic-92)　KKEmblem 界面可切换简体中文和英文。

<p align="center"><img src="./docs/images/gallery/game-menu.png" width="39%" alt="单独设置游戏 · 金手指管理 · 界面语言 (1/2)"> <img src="./docs/images/gallery/english.png" width="39%" alt="单独设置游戏 · 金手指管理 · 界面语言 (2/2)"></p>

[查看大图](./docs/Feature-Gallery.md#options) · [返回目录](#index)

</details>

<a name="start"></a>

## 安装与使用

1. [下载对应平台的安装包](https://github.com/liu13755305/KKEmblem/releases)。Windows x64 用户完整解压 ZIP，运行 `KKEmblem.exe`。安卓用户安装 APK。
2. 打开游戏库，选择「添加游戏」，选取 `.gba` 文件或游戏文件夹。安装包不含游戏，请自行准备合法取得的游戏文件。
3. 点击游戏封面启动游戏。首次启动时，程序会在本地准备游戏资源。

---

[问题反馈](https://github.com/liu13755305/KKEmblem/issues) · [使用与版权说明](https://github.com/liu13755305/KKEmblem/blob/main/NOTICE.txt) · [返回目录](#index)

KKEmblem 是由 ming_li_wu_hua 开发的免费非官方项目，基于 [GBA-Recomp](https://github.com/JRickey/gba-recomp)。
