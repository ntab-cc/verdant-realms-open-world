# 翠境传说 · Verdant Realms

[![make.fun](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
![rank](https://make.fun/badge/best-open-world-game-20261224-0000/ntab-cc/verdant-realms-open-world/rank.svg)
![reward](https://make.fun/badge/best-open-world-game-20261224-0000/ntab-cc/verdant-realms-open-world/reward.svg)

一款开放世界冒险游戏：程序生成的辽阔大陆、村庄与村民、四章主线任务链、
敌人 AI、昼夜循环与天气系统，全部装在 `game/index.html` 里，零外部依赖。
为 make.fun「Make the best open world game」悬赏构建。

## 运行方式

任选其一：

1. **直接打开**：双击 `game/index.html`，用任意现代浏览器即可游玩。
2. **本地静态服务器**（推荐，存档更稳定）：

   ```bash
   node serve.ts
   # 浏览器打开 http://localhost:8080
   ```

无需安装任何东西，无需联网。交付打包：`mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`，
把 `game/` 与 `screenshots/` 复制到 `out/` 并生成 `out/dossier.json`。

## 玩法

你扮演游侠艾琳，在溪谷村醒来。完成四章主线，让翠境重归安宁：

1. **重建家园** — 采集 8 份木材修补村庄围栏
2. **驱散魔物** — 击败 6 只荒野魔物
3. **远古地标** — 探访晨星塔、湖心神社、远古遗迹（跟随小地图 ★ 与屏幕边缘箭头）
4. **酋长格鲁克** — 击败现身村庄北方的哥布林酋长（会冲锋，小心！）

胜利后可选择继续自由探索。

### 世界系统

- **程序生成地形**：每局随机种子生成 110×110 瓦片大陆，含深海、湖泊、沙滩、
  草原、森林、沙漠、山地、雪原八种生物群系（值噪声 FBM + 岛屿边缘沉降）
- **采集与资源**：砍树得木材、敲岩石得石头（偶得宝石）、摘浆果/苹果/仙人掌得食物；
  资源点会随时间再生
- **敌人 AI**：史莱姆、哥布林、荒原狼、骷髅兵四种魔物（按生物群系与昼夜分布），
  含巡逻、追击、攻击、击退与分离行为；夜里与雨天更活跃、更强；魔物不会进入村庄
- **NPC 村庄**：溪谷村有村长、铁匠、药师、牧童四位村民，会散步、夜里回家，
  走近按 E 交谈获取提示；篝火旁可消耗木材+石头打造护甲并回血
- **昼夜与天气**：4 分钟一天，清晨/黄昏暖光、夜晚光晕与萤火虫、随机降雨与雾天
- **成长**：经验升级提升生命/体力/攻击；击败魔物掉落金币、食物、宝石（磁吸拾取）
- **存档**：自动保存到 `localStorage`，开始界面可「继续存档」

## 操作

| 按键 | 作用 |
|---|---|
| W A S D / 方向键 | 移动 |
| Shift | 冲刺（消耗体力） |
| 空格 / 鼠标点击（可按住） | 攻击 / 采集（朝鼠标方向） |
| E | 与村民交谈、使用篝火、查看地标 |
| F | 吃食物恢复生命 |
| P / Esc | 暂停（自动存档） |
| M | 静音 |

触屏设备自动显示虚拟摇杆与攻击/互动/进食按钮。

## 技术说明

- 纯 Canvas 2D + 原生 JavaScript，单文件内联 CSS/JS，无任何外部资源
- 全部美术为代码绘制（渐变、阴影、动画），音效为 WebAudio 实时合成
- `requestAnimationFrame` 主循环，视口裁剪 + Y 轴排序伪 2.5D 遮挡，窗口自适应
- 小地图预渲染地形，标注村庄、地标、Boss、附近敌人与玩家朝向

## 许可

MIT License，见 [LICENSE](LICENSE)。
