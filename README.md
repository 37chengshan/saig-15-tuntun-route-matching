<p align="center"><img src="docs/icon.svg" width="64" alt=""></p>
<h1 align="center">豚豚顺路匹配</h1>

想请人帮忙，不必在群里喊一遍。先问最顺路的几位，没人接再决定要不要多问一轮。

[▶ 在线体验](https://tuntun.citygenius.top/studio?agent=11&order=15) · [🏠 数命平台总站](https://hub.citygenius.top/) · 演示视频：待补

## 对照赛题

### #15 · 要做什么

| 要求 | 实现方式 | 状态 |
| --- | --- | :---: |
| 按距离、空闲时间、意愿、信用给候选人排序 | 先排除拉黑、时间不合、积分不足的候选人，再按四项得分降序排列。 | ✅ |
| 每次最多问 3 个豚豚，没人接再扩大 | `invite` 只取前 3 名；本轮全部拒绝后，主人重新同意公开交接点才能扩圈。 | ✅ |
| 解释为什么选了这几个人 | `explain` 列出米数、空闲分钟、意愿与信用，`rankFactors` 给出分项。 | ✅ |

### 验收标准

| 标准 | 分值 | 实测证据 |
| --- | ---: | --- |
| 导师现场发 10 条求助，平均 3 轮内有人接 | 35 | 内置 10 单按 `simulateBatch10()` 的模拟应答平均 1.9 轮；不代表导师现场出题结果。 |
| 每轮不超过 3 人 | 25 | `npm test` 覆盖每轮人数上限、未答完禁止扩圈、第二轮不重复询问。 |
| 排序理由可读 | 20 | 测试逐人检查 4 项理由和保留 1 位小数的总分。 |
| 说明完整 | 20 | 8 项测试通过；下面给出公式及单独复算命令。 |

### 复算排序

`总分 = 35 × (1 − 距离米数 / 800) + 3 × min(空闲小时, 5) + 0.3 × 意愿 + 0.2 × 信用`。品类合意时意愿加 15，最高 100。

```bash
node --input-type=module -e 'import {simulateBatch10} from "./agents/11-tuntun-mutual/engine.js"; console.log(simulateBatch10().avgRounds)'
```

## 架构

![豚豚顺路匹配架构图](docs/architecture.png)

- 前端：React 19 + Vite，`src/Studio.jsx` 负责会话，`agents/11-tuntun-mutual/Canvas.jsx` 展示顺路匹配。
- 后端：Node.js + Hono，`server/main.mjs` 接收 `POST /api/hub/agents/11/chat`；`engine.js` 的互助规则在浏览器执行。
- 存储：画布和会话保存在当前浏览器的 `localStorage`，不是跨设备共享账户。
- 模型：OpenDesign 的 `deepseek-v4.1-flash-eco` 可辅助理解求助并填写任务卡，不替主人授权、接单或结算。

[下载交互架构图](docs/architecture.html)（保存后用浏览器打开）

## 快速开始

使用 Node.js 24 和 npm，在仓库根目录执行：

```bash
npm install --no-audit --no-fund
npm run build
npm test
bash start.sh
```

打开 [本地工作台](http://127.0.0.1:4180/studio?agent=11&order=15)。端口可用 `PORT` 调整。

环境变量见 [.env.example](.env.example)。在启动前通过终端设置 `OPENDESIGN_API_KEY` 才能使用在线对话；不配置也能操作本地画布。

## 目录结构

<details>
<summary>展开两层源码目录（省略依赖、缓存和构建产物）</summary>

```text
.
├── .env.example
├── .gitignore
├── Kubai-LICENSE
├── README.md
├── agents/
│   └── 11-tuntun-mutual/
├── docs/
│   ├── architecture.html
│   ├── architecture.png
│   └── icon.svg
├── env.example
├── hub/
│   └── portal.manifest.json
├── index.html
├── package.json
├── public/
│   ├── mascot/
│   └── photos/
├── server/
│   ├── guard.mjs
│   ├── main.mjs
│   ├── portal.mjs
│   ├── provider.mjs
│   ├── review.mjs
│   └── runtime.mjs
├── src/
│   ├── KubaiIcon.tsx
│   ├── Machine.jsx
│   ├── Mascot.jsx
│   ├── ObjectIcon.jsx
│   ├── Penguin.jsx
│   ├── Portal.jsx
│   ├── Resizer.jsx
│   ├── Sidebar.jsx
│   ├── StepsCard.jsx
│   ├── Studio.jsx
│   ├── Think.jsx
│   ├── Welcome.jsx
│   ├── clean-orb.jsx
│   ├── common.jsx
│   ├── data/
│   ├── hub.css
│   ├── icons.jsx
│   ├── kubai-data.ts
│   ├── main.jsx
│   ├── portal.css
│   ├── privacy.mjs
│   ├── sidebar.css
│   ├── single.jsx
│   ├── steps.css
│   ├── studio.css
│   ├── think.css
│   └── welcome.css
├── start.sh
├── test/
│   └── tuntun-11to16.test.mjs
└── vite.config.mjs
```

</details>

## 合规与红线

- **不使用任何真实学生信息**：24 位角色均为虚构；距离按模拟楼栋换算，不读取定位、联系人或真实课表。

## 截图

当前仓库未收录演示截图。可按上面的步骤在本地工作台复现。
