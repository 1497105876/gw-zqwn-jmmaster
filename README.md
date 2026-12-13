# 解码大师 · 我来猜你的数字

一个纯前端的猜数字小游戏：你心里想一个四位数，AI 来猜，你只负责按真实情况给反馈。

本页面可用于手游《最强蜗牛》中的「解码大师」小游戏。

**在线试玩**：<https://1497105876.github.io/gw-zqwn-jmmaster/>

<p align="center">
  <img src="preview.png" alt="浅色主题" width="49%">
  <img src="preview-dark.png" alt="深色主题" width="49%">
</p>

## 特性

- **浅色 / 深色两套主题**：点右上角的太阳/月亮，或按 `T` 切换；选择会用 `localStorage` 记住，也会跟随系统初始主题。
- **全键盘可玩**：`0–4` 填反馈、`Backspace` 退格、`Enter` 确认；`U` 撤销、`R` 重开、`H` 规则、`T` 主题。
- **焦点管理**：弹层里 `Tab` 循环，`Enter` 触发主按钮；胜利后按 `Enter` 直接再来一局。
- 单文件、零依赖，手机和桌面都能玩。

## 玩法

- 你想一个 **4 位数**，每一位都是 `1`–`4`，可以重复（比如 `2323`、`1111`），不用告诉任何人。
- AI 每轮给出一个猜测，你只需要告诉它两个数字：**数字对但位置不对** 有几个，**数字和位置都对** 有几个。
- AI 据此排除不可能的答案，继续猜，直到只剩一个候选，直接把答案报给你。

反馈写作 `(错位, 归位)`。以答案是 `2143` 为例：

| 猜测 | 反馈 | 含义 |
| --- | --- | --- |
| `1234` | `40` | 4 个数字都在答案里，位置全不对 |
| `2413` | `22` | 2 个数字对且位置也对，另 2 个数字对但位置不对 |
| `2233` | `02` | 只有 2 个数字和位置都对 |

`1111`–`4444` 一共 **256** 种可能。实测最少 1 次、最多 4 次、平均 3.58 次。

## 算法

每一步都在全部 256 个猜法里选一个，使最坏反馈分支剩下的候选最少（一步极小化极大，Knuth 解 Mastermind 的经典思路）。

- 首猜固定为 `1123`，把 256 个答案分成 14 组，最大一组 46 个。
- 4 色 4 位只有 14 种有效反馈（`(1,3)` 不可能出现）。
- 最坏 4 次是理论下界：任一猜法都会留下至少 46 个候选；第二步最多分 14 组，必有一组 ≥ 4 个，最后一步无法保证猜中。本实现正好 4 次，所以是最坏情况最优。
- 平均 3.578 次；换成熵最大策略可到 3.563 次，但每步计算更慢。

## 运行

单文件、零依赖、无构建，直接双击 `index.html` 就能玩。也可以起个本地服务器：

```bash
python -m http.server 8000
# 打开 http://localhost:8000
```

## 部署

已部署在 GitHub Pages：

- 站点：<https://1497105876.github.io/gw-zqwn-jmmaster/>
- 仓库：<https://github.com/1497105876/gw-zqwn-jmmaster>
- 配置：公开仓库，`main` 分支根目录，Pages 为 Deploy from a branch，无需构建。

想自己部署一份，步骤是：新建公开仓库（名字用英文），把 `index.html`、`README.md`、`preview.png`、`preview-dark.png` 放到仓库根目录，再到 **Settings → Pages** 选 **Deploy from a branch**、`main` / `/ (root)`，一两分钟后即可访问。

命令行方式：

```bash
cd Z:\small\zqwn解码大师
git init
git add index.html README.md preview.png preview-dark.png
git commit -m "feat: 解码大师"
git branch -M main
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```

## 技术

HTML + CSS + 原生 JavaScript，全部内联；主题用 CSS 变量切换，偏好存 `localStorage`。反馈表预计算为 256×256 的 `Uint8Array`，单步决策约 0.15 ms。没有外部字体、CDN、图片请求，断网也能玩。
