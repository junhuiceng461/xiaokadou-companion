# Xiaokadou | Minecraft Add-ons, Web AI, and Game Trailers

I’m Junhui Zeng (MC XiaoKa), a Software Technology student and Minecraft creator. I build companion experiences for the NetEase edition of Minecraft Bedrock and share game demos on Bilibili and Douyin.

## Xiaokadou Companion 2.0

**Development completed; submitted to NetEase for review.** This is a portfolio showcase, not an announcement that the add-on is already available.

Xiaokadou starts as a companion players can summon and interact with. Version 2.0 takes that relationship into the air: players can unlock riding and flight, change flight speed, dive and pull up, and use short bursts or braking to control their route. Flying low over water and returning to land are distinct parts of the experience.

- **Companion design:** Players learn what the companion is doing through its expressions and responses, rather than having to read a long tutorial.
- **Flight design:** Riding and takeoff are only the start. Speed changes, dives, recovery, and landing give the player reasons to fly deliberately.
- **Testing:** Separate test worlds were used for existing-save and multiplayer checks. Multiplayer cases included whether visitors can interact without taking ownership of another player's companion.

## XiaoKadou AI

[Visit the XiaoKadou AI website](https://xiaokadou.top)

A separate web companion for Minecraft players. It supports text chat and voice calls. The website is not the downloadable mod and does not replace the in-game companion.

- **Interaction design:** A chat interface and a mascot that reacts to interactions.
- **Voice engineering:** Speaking, listening, interruption, and hanging up are treated as parts of one flow. Voice setup is designed to retry failed download segments and reuse finished segments when reconnecting on the same page.
- **Testing approach:** Weak-network behavior, closing a call while the microphone or decoder is still starting, and reconnecting without carrying over the previous call were tested separately. Experimental voice changes are not presented here as already shipped to all users.

## XiaoKadou AI films

- [**Hello, World!**](./ai-hello-world.mp4) (34 seconds) — the website launch film. A product-focused introduction with a staged call sequence and separate landscape and portrait cuts. The voice-over is synthesized.
- [**A Space for You (给你留一格)**](./ai-a-space-for-you.mp4) (2 minutes 8 seconds) — a separate brand film about taking the feeling of an in-game companion beyond the game. The portfolio distinguishes cinematic and AI-assisted material from real product footage.

## Minecraft gameplay and trailers

| Version | Material | What it shows |
|---|---|---|
| 2.0 | [32-second gameplay capture](./companion-2-gameplay.mp4) | In-game riding and flight; separate from the cinematic trailer. |
| 2.0 | [30-second cinematic trailer](./companion-2-cinematic.mp4), produced in Blender | A four-part sequence with a short gameplay segment near the end. The rendered scenes are not gameplay. |
| 1.2 | [15-second gameplay demo](./小卡豆伙伴_1.2.0_实机展示_XKD12_SHOWCASE_RECORD_1205.mp4) | Summon Xiaokadou, pet it, and see its reaction in the game. |
| 1.2 | [59-second AI-animated trailer](./xiaokadou-1.2-ai-trailer-1080p.mp4) | Promotional animation, not actual gameplay. |

For the 2.0 trailer, I used Blender for the cinematic scenes and prepared separate covers for Bilibili and Douyin. I kept the gameplay segment distinct so viewers can tell what is playable and what was rendered.

This repository does not provide the add-on source code, resource packs, or installation downloads. Check the NetEase creator platform for official availability.

---

## 中文：小卡豆伙伴 1.2 历史展示

**给网易版《我的世界》做的一只可召唤、可互动的伙伴。**

[▶ 观看 15 秒游戏实录 / Watch the 15-second gameplay demo](./小卡豆伙伴_1.2.0_实机展示_XKD12_SHOWCASE_RECORD_1205.mp4)

召唤 → 摸摸头 → 小卡豆露出笑脸。录自 1.2 送审版。

[▶ 观看 AI 动画宣传片（59 秒） / Watch the AI-animated trailer](./xiaokadou-1.2-ai-trailer-1080p.mp4)

这是 1.2 的宣传短片，不是上面的游戏实录。

小卡豆会陪玩家一起冒险。召唤后，玩家可以靠近互动，比如摸摸它的头。我想做的不是再加一个功能菜单，而是让玩家第一次见到小卡豆，就能看懂怎么和它玩。

### 项目重点

- **互动好懂**：让动作容易找到，用小卡豆的表情和反馈告诉玩家发生了什么。
- **体验稳定**：在网易版测试环境检查召唤和日常互动，使用独立测试存档，不覆盖原档。

本节介绍已送审的 1.2，不提供模组源码、资源包或模组下载。正式上线状态以网易版创作者平台为准。

