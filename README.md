# 空岛大树 · 种子与飘絮

> 把一座岛，种在浏览器里。

一个单文件 HTML 的治愈系浮岛小站。动漫风格、昼夜四季、种子成长、图鉴收集、天气特效，零依赖零安装。

**在线体验**

- GitHub Pages：https://wanghj-it.github.io/kongdao/
- 备用地址：https://37luhfxcncpqwxhxg5i.traesite.cn

---

## 特性

### 视觉与氛围
- 新海诚式配色：高饱和、发光边缘、体积光、烟囱冒烟
- 昼夜循环 + 四季过渡（春夏秋冬，树冠颜色随季节平滑变化）
- 5 种天气：晴 / 花期 / 细雨 / 流星 / 夜萤（每种天气都有独特粒子特效）
- 云海层次 + 瀑布水雾粒子 + 气根板根细节

### 玩法纵深
- **五阶段成长**：发芽 → 幼苗 → 抽枝 → 含苞 → 将熟（每个阶段形态不同）
- **8 种模具种子**：不同图标、成长速率、稀有度（普通 / 罕见 / 传说）
- **暴击系统**：浇水有 12% 概率触发 3 倍生长
- **图鉴收集**：成熟花朵永久入图鉴，集齐 8 种模具解锁称号「空岛园丁」
- **大树成长**：随收集数量整体放大，可直观看到岛的繁荣
- **离线成长**：离开期间种子自然生长，超过 30 分钟触发回归摘要

### 音效（Web Audio API 程序化生成，0 音频文件）
- 浇水：水滴声
- 种植：五声音阶随机音
- 暴击：闪亮三音
- 开花：五声音阶上行（借鉴 [LANTERN REEF](https://dev.to/yousemite1226/)）
- 图鉴解锁：三和弦
- 全局音效开关（dock 右侧 🔔 按钮）

### 分享与冥想
- **URL hash 分享**：生成 `#island=...` 链接，朋友打开就能看到你的图鉴快照（只读，不影响本地存档）
- **冥想模式**：双击空白处隐藏所有 UI，纯观赏；Esc 或再次双击退出
- **访客模式**：打开他人分享链接时进入只读参观状态，右上角显示徽章

### 单文件工程
- 所有 CSS、JS、图形全部内联在一个 `index.html`
- 零外部依赖、零构建步骤、零 CDN
- localStorage 本地存档（种子、图鉴、解锁、任务）
- 内置"飘絮"机制：种子成熟后飘出源码，可下载或在线编辑自己的版本

---

## 快速开始

```bash
# 直接用浏览器打开
start index.html

# 或部署到任意静态托管
# GitHub Pages / Netlify Drop / Vercel / Trae Deployment 均可
```

---

## 操作

| 操作 | 效果 |
|-|-|
| 点「挂种子」 | 选择模具 → 起名 → 挂到树上 |
| 点「浇水」 | 全部种子 +12% 生长（受天气和稀有度加成）|
| 点种子列表项 | 单颗种子 +8% 生长（可触发暴击）|
| 点「图鉴」 | 查看已收集、模具进度、本季目标、解锁称号 |
| 点「分享」 | 生成带图鉴快照的分享链接 |
| 点 🔔 | 切换音效开关 |
| 双击画面空白 | 进入冥想模式（隐藏 UI）|
| Esc | 退出冥想模式 |
| 点飘絮 | 下载或在线编辑这颗种子的源码 |

### 调试快捷键
- `T`：时间 +3 小时
- `Y`：跳到下一季
- `N`：切换昼夜

---

## 技术要点

- **Canvas 2D 渲染**：所有视觉（空岛、树、种子、天气、粒子）用原生 Canvas API 绘制
- **确定性随机**：`mulberry32(seed)` 固定种子，避免每帧抖动
- **季节权重插值**：`seasonWeights()` 在过渡窗口内线性混合两季颜色
- **Web Audio API**：懒初始化 + 用户首次点击解锁，避开浏览器自动播放限制
- **localStorage 版本化存档**：`kongdao/seeds`、`kongdao/codex`、`kongdao/unlocks`、`kongdao/quest`、`kongdao/sound`、`kongdao/lastSeen`
- **URL hash 状态编码**：Base64(JSON)，用于分享图鉴快照

---

## 灵感来源

本项目参考了 GitHub 上的优秀经验：

- **治愈游戏设计**：[Project Horseshoe 2017 报告](https://www.projecthorseshoe.com/reports/featured/ph17r3.htm)——安全/丰盈/柔和三支柱
- **音效设计**：[LANTERN REEF](https://dev.to/yousemite1226/)——点灯式五声音阶上行
- **Idle 游戏经典**：[Antimatter Dimensions](https://github.com/IvarK/AntimatterDimensionsSourceCode)、[Idle Goldmine](https://slicker.me/javascript/gold/goldmine.htm)
- **Canvas 2D 优化**：[MDN Optimizing Canvas](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Optimizing_canvas)
- **单文件分享**：[Zero Day: Infiltration](https://dev.to/planchest/how-i-packed-a-100-sector-retro-stealth-rpg-into-a-single-offline-html-file-with-zero-dependencies-377i)

---

## 路线图

- [x] 昼夜四季系统
- [x] 五阶段成长可视化
- [x] 图鉴收集与稀有度
- [x] 天气系统
- [x] Web Audio 音效
- [x] URL 分享与访客模式
- [x] 冥想模式
- [ ] 移动端触摸优化
- [ ] 云端存档同步
- [ ] 多岛屿切换

---

## License

MIT · 随意使用、修改、分享。如果这座岛给你带来了一点宁静，那就够了。
