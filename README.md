# 喵博士语录馆

这是“喵博士语录”的 GitHub Pages 静态站点仓库。

## 目录约定

- `index.html`：语录馆首页
- `notes/<slug>/index.html`：每篇语录的页面
- `notes/<slug>/assets/`：每篇语录自己的图片资源

## 首页分类

先问「下次再找这篇，会记得自己当时在问什么？」每篇只选一个入口，不按答案里出现的词归类。比如同样是泡在水里，问手指为什么皱，找身体；问水怎么把人托起来，找液体。

| 首页入口 | 卡片的 `data-topic` | 例子 |
| --- | --- | --- |
| 物品和发明 | `things` | 铁铃生锈、手机发光、空气大炮、聊天 AI |
| 身体和动作 | `body` | 呼气、换牙、听自己的声音、用身体学动作 |
| 液体和自然 | `nature` | 水托住人、结冰、气味散开、乌云、台风里的秋葵 |

若多次从另一个入口寻找同一篇，先考虑调整归属，不急着加新类。

新增卡片时，在首页的 `<a class="note-card">` 上写一个 `data-topic`，保留原来的文章路径。按钮篇数和卡片上的分类名自动生成。“全部”只用于取消筛选。发布前点进对应分类找一次新文章，核对三类篇数相加等于总篇数。

## 当前文章

- `notes/why-ears-turn-red-in-heat-and-cold/`：小猫解释万物：冷热明明相反，为什么耳朵根都会红？
- `notes/why-breath-looks-white-in-the-cold/`：小猫解释万物：天冷了，为什么会吐出“白烟”？
- `notes/why-iron-and-copper-corrode/`：小猫解释万物：铁和铜为什么都会生锈？
- `notes/where-do-held-in-farts-go/`：小猫解释万物：屁从哪儿来，憋住了去哪儿？
- `notes/how-chat-ai-works/`：小猫解释万物：AI 是怎么工作的？
- `notes/why-my-recorded-voice-sounds-different/`：小猫解释万物：录音里的我，怎么听着不一样？
- `notes/air-cannon-invisible-push/`：小猫解释万物：空气大炮，是谁推倒了杯子？
- `notes/water-in-a-towel/`：小猫解释万物：水小猫住进浴巾以后，兔兔的三个浴室问号
- `notes/digestion/`：小猫解释万物：消化，吞下去就算吃完了吗？
- `notes/why-penis-inflammation/`：小猫解释万物：小鸡鸡为什么会发炎
- `notes/water-wrinkled-fingers/`：小猫解释万物：手放在水里泡太久为什么会发皱
- `notes/rabbit-action-verbs/`：小猫解释万物：兔兔的三个动作英文
- `notes/bathroom-biofilm/`：小猫解释万物：浴室里黏黏滑滑的绿膜是什么
- `notes/limescale-formation-hazards/`：小猫解释万物：水垢是怎么产生的，有什么危害
- `notes/why-extract-baby-teeth/`：小猫解释万物：为什么要拔乳牙
- `notes/phone-glow/`：小猫解释万物：手机为什么会发光
- `notes/swimming-float/`：小猫解释万物：游泳为什么能浮在水上不沉下去
- `notes/smell-diffusion/`：小猫解释万物：味道为什么会自己跑出来
- `notes/grandpa-wine-smell/`：小猫解释万物：爷爷的酒味为什么会跑遍整个房间
- `notes/tallest-okra-falls-after-typhoon/`：小猫解释万物：台风天之后，最高的秋葵为什么倒了
- `notes/gua-sha-stomach-pain/`：小猫解释万物：明明刮的是皮肤，肚子里的痛为什么跟着屁跑掉了
- `notes/gua-sha-red-to-purple/`：小猫解释万物：刮痧后，皮肤为什么会从红变紫
- `notes/water-freezes-in-freezer/`：小猫解释万物：冰箱里的水为什么会冻成冰块
- `notes/why-dark-clouds-look-dark/`：小猫解释万物：乌云为什么是乌的
- `notes/what-is-in-an-electric-wire/`：小猫解释万物：电线里面有没有电

## 发布

GitHub Pages 从 `main` 分支根目录发布。
