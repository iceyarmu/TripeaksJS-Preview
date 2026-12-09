# 基础美术资源说明

资源为 Web 可用的 png/jpg。不要把 Unity `.meta` 或无法直接显示的原始图集文件放进此目录。

特殊牌叠加图标包括 PSPlusCard、PSVarNum、PSHunterAndPreyCard、PSAreaLock、PSPuzzleCard，不是大厅 / 大地图 / 活动资源。

原作卡面不是 52 张整图，而是由牌面底、花色、点数拼起来。本目录同时保留零件，并提供已拼好的 52 张卡面。

## 目录

| 路径 | 说明 |
| --- | --- |
| `background/table.jpg` | 牌局桌面背景（原 `BackGround/gamebg_tmpt.jpg`） |
| `cards/back.png` | 卡牌背面（原 `CommonCard/PokerBack.Png`，蓝底厨师帽） |
| `cards/front-blank.png` | 空白牌面底（原 `PokerFront.Png`，154×232） |
| `cards/shadow.png` | 卡牌阴影（170×248） |
| `cards/wild.png` | 万能牌外观（原 `PokerBack5.Png`，金色 WILD） |
| `cards/random.png` | 随机牌占位图 |
| `cards/faces/{suit}-{rank}.png` | 已合成的 52 张牌面，suit=`hearts/diamonds/clubs/spades`，rank=`A,2-10,J,Q,K` |
| `cards/suits/*.png` | 花色零件：红桃 / 方片 / 梅花 / 黑桃 |
| `cards/ranks/red/*.png`、`cards/ranks/black/*.png` | 点数零件（含 `_s` 小字） |
| `cards/parts/front.png` | 合成用空白底，与 `front-blank.png` 相同 |
| `ui/undo.png` | 撤回按钮 |
| `ui/undo-infinity.png` | 无限撤回 |
| `ui/add5.png`、`ui/add3.png` | 加牌按钮 |
| `ui/streak-*.png`、`ui/streak-coin.png` | 连胜条相关 |
| `ui/back-map.png` | 返回/地图按钮类图标 |
| `ui/gold-bar.png` | 顶部金币条背景 |
| `special/plus/num-{1-5}.png` | 加牌数值徽章（原 `plus_card_num1–5.png`） |
| `special/plus/icon.png`、`icon-a.png` | 加牌相关装饰（完整绿牌外观 / 紫色菱形，预览默认只用 num） |
| `special/number-change/arrow-red.png`、`arrow-black.png` | 变点数箭头（原 `card_variant_red/black`；`step < 0` 时垂直翻转） |
| `special/hunter-prey/prey.png` | 猎物图标（奶酪，原 `HunterAndPreyCard_Prey`） |
| `special/hunter-prey/hunter-item.png` | 猎手静帧装饰（原 `HunterAndPreyCard_CardBackitem`；猎手角色本身是 Spine，未导出动画） |
| `special/hunter-prey/card-back.png` | 猎手/猎物主题卡背（原 `HunterAndPreyCard_CardBack`，预览默认不替换牌面） |
| `special/area-lock/color-red.png`、`color-black.png` | 区域锁·颜色（`lockType=2`，`lockSolution` 1=红、2=黑） |
| `special/area-lock/suit-{hearts,diamonds,clubs,spades}.png` | 区域锁·花色（`lockType=1`，`lockSolution` 为 `EPokerSuit`） |
| `special/area-lock/num-{1-13}.png` | 区域锁·点数（`lockType=0`，图标序号 = `lockSolution+1`） |
| `special/area-lock/fog.png`、`fog-2.png`、`top.png` | 区域锁雾气与顶部装饰（原 `AreaLock_yanwu*`、`AreaLock_Top`） |
| `special/puzzle/frames/frame-{1x2,2x1,2x2}.png` | 拼图外框底板 |
| `special/puzzle/pieces/{layout}-{color}-{n}.png` | 拼图块描边，color=`green/purple/yellow`（对应 FrameId 1/2/3，暂定） |
| `special/puzzle/patterns/{food}/{pieceId}.png` | 食物图案，food=`cake/hotdog/icecream/parfait/steak/taco`，pieceId 已按块号 1–N 重命名 |

卡牌尺寸：宽 **154**、高 **232**（与原作 `PokerFront` / `PokerBack` 一致）。拼图卡使用 JSON 里的 `special.width` / `special.height`；区域锁雾区使用 `special.lockAreaSize`。

花色与原作 `EPokerSuit` 对应：Hearts=1，Diamonds=2，Clubs=4，Spades=8。

未搬入：大厅、大地图、活动、结算动画、FAQ/下注弹窗、猎手 Spine 动画帧等。

重新合成卡面：在仓库根目录运行 `python3 scripts/compose_cards.py`。
