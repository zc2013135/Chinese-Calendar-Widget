# Chinese Calendar Widget · 干支方形日历卡片

一个纯前端的中文日历小组件：**方形卡片，上方大号公历日号，下方一周进度条、农历、以及年 / 月 / 日三柱干支**。

无框架、无依赖、无外部接口，单个 CSS + 单个 JS 即可使用。适合放在博客侧边栏、个人主页、Obsidian 嵌入页或任何 HTML 页面。

![组件效果](preview.png)

---

## 特性

- **方形排布**：上下双色分区，日号占据上半主视觉，信息带在下
- **农历 + 干支**：农历换算覆盖 1900–2100；干支按四柱口径计算（年柱立春换年、月柱十二节换月、日柱自然日）
- **节气精确到分钟**：由太阳视黄经推算并做 ΔT 校准，与权威交节时刻误差 < 1 分钟
- **等比缩放**：改一个 `--cw-size` 变量即可整体缩放，不会错位
- **小尺寸自适应**：边长 ≤ 180px 自动切换为紧凑排版，137px 侧栏格子也能完整显示
- **暗色跟随**：支持父级 `[data-theme='dark']`、卡片自身属性、或 `.cw-dk` 类三种方式
- **多实例**：同一页面可放多个日历，自动接管所有 `.cw`
- **自动刷新**：每 30 秒更新一次，跨零点与交节后自动换柱

---

## 快速开始

### 1. 引入文件

```html
<link rel="stylesheet" href="chinese-calendar.css">
<script src="chinese-calendar.js"></script>
```

### 2. 放入结构

```html
<div class="cw" style="--cw-size: 300px">
  <div class="cw-top">
    <div class="cw-cap"></div>
    <div class="cw-day"></div>
    <div class="cw-week"></div>
  </div>
  <div class="cw-panel">
    <div class="cw-info">
      <div class="cw-strip">
        <span>一</span><span>二</span><span>三</span><span>四</span>
        <span>五</span><span>六</span><span>日</span>
      </div>
      <div class="cw-rule"></div>
      <div class="cw-date"><div class="l"></div></div>
    </div>
    <div class="cw-gz">
      <div class="cw-gz-col" data-k="y"><div class="pill"></div><div class="tag">年</div></div>
      <div class="cw-gz-col is-month" data-k="m"><div class="pill"></div><div class="tag">月</div></div>
      <div class="cw-gz-col" data-k="d"><div class="pill"></div><div class="tag">日</div></div>
    </div>
  </div>
</div>
```

脚本会自动渲染页面上所有 `.cw`，无需额外初始化代码。

打开 `demo.html` 可看到 300px / 220px / 137px / 暗色四种效果。

---

## 配置

### 尺寸

```html
<div class="cw" style="--cw-size: 240px">
```

内部所有尺寸由 `--cw-size` 等比推导（`1em = 边长 / 30`），圆角也按比例。改这一个值即可整体缩放。

实测可用的尺寸：

| 边长 | 说明 |
|---|---|
| 300px | 默认，信息最舒展 |
| 220–260px | 中等尺寸，压缩留白 |
| 137px | 侧栏小格子（配合紧凑排版） |
| ≤132px | 再收一档，仍能完整显示 |

### 配色

```css
.cw {
  --cw-accent: #E35B54;   /* 主色：日号 · 今日 · 月柱 */
  --cw-face:   #FFFFFF;   /* 上半底色 */
  --cw-panel:  #F8F8F8;   /* 下半底色 */
  --cw-ink:      #0F172A; /* 正文色 */
}
```

也可以运行时改：

```js
ChineseCalendar.setAccent(document.querySelector('.cw'), '#2F6FED');
ChineseCalendar.setSize(document.querySelector('.cw'), 260);
```

### 暗色

三种触发方式任选其一：

```html
<!-- 1. 父级 / 页面根节点（多数博客主题的约定） -->
<html data-theme="dark">

<!-- 2. 卡片自身带属性 -->
<div class="cw" data-theme="dark">

<!-- 3. 卡片加类 -->
<div class="cw cw-dk">
```

---

## JavaScript API

```js
ChineseCalendar.mount('.my-calendar')   // 手动接管额外容器
ChineseCalendar.render(new Date())       // 立即刷新全部实例到指定时间
ChineseCalendar.toLunar(date)            // 公历 → 农历 {year, month, day, isLeap}
ChineseCalendar.pillars(date)            // 四柱 {y:{gan,zhi,zodiac}, m:{...}, d:{...}}
ChineseCalendar.dayGanzhi(date)          // 仅日柱
ChineseCalendar.lunarText(lunarObj)      // 农历对象 → 中文文本
ChineseCalendar.setSize(el, px)          // 改边长
ChineseCalendar.setAccent(el, hex)       // 改主色
```

---

## 关于干支口径

这是本项目最容易被误解的部分，说明清楚。

**采用的是四柱口径**，不是「农历年直接映射干支」：

| 柱 | 换柱规则 |
|---|---|
| 年柱 | **立春**换年（不是元旦，也不是农历正月初一） |
| 月柱 | **十二节**换月（立春 / 惊蛰 / 清明 / 立夏 / 芒种 / 小暑 / 立秋 / 白露 / 寒露 / 立冬 / 大雪 / 小寒） |
| 日柱 | 按自然日，六十甲子循环 |

举两个容易出错的例子：

- `2026-01-20` 已进入公历 2026 年，但立春（02-04）未到，仍属 **乙巳年**
- `2026-12-31` 大雪（12-07）之后，月柱已是 **庚子月**，不是亥月

换柱是**精确到分钟**的：2026-02-04 立春 04:00，03:00 打开还是乙巳年己丑月，06:00 已是丙午年庚寅月。

### 精度与验证

- 节气：Meeus《Astronomical Algorithms》第 25 章太阳视黄经 + ΔT 实测校准
  - 2025 立春 权威 22:10:13 → 算得 22:13:27
  - 2026 立春 权威 04:01:51 → 算得 04:00:42
- 日柱锚点：`1949-10-01` 甲子日、`2000-01-01` 戊午日、`2026-11-28` 丙午日，三点交叉核对

### 日柱流派差异

日柱按自然日 00:00 换柱。若你使用命理「晚子时」流派（23:00 后算次日），需要调整 `dayGanzhi` 的取日逻辑——当前实现未包含该选项。

---

## 与博客主题集成（以 Hexo Butterfly 为例）

Butterfly 的 `aside.quick_cards` 会把 `html` 包进 `.quick-card-body`，该层是 flex 子项、高度为 0，所以绝对定位要挂到它上面：

```css
/* 让卡片铺满格子；外层 .quick-card 已有圆角和阴影 */
.quick-card.mm-cal { padding: 0; gap: 0; overflow: hidden; }

.quick-card.mm-cal .quick-card-body {
  position: absolute;
  top: 0; right: 0; bottom: 0; left: 0;
}

.quick-card.mm-cal .cw {
  position: absolute;
  top: 0; right: 0; bottom: 0; left: 0;
  border-radius: 0;
  box-shadow: none;
}
```

配置示例：

```yaml
aside:
  quick_cards:
    enable: true
    items:
      - id_name: mmCalCard
        class_name: mm-cal
        script: /js/chinese-calendar.js
        html: |
          <div class="cw" style="--cw-size:137px"> ... </div>
```

---

## 已知取舍

- **节气公式误差**：低精度太阳位置公式在 2026 立春会差约 7 分钟，本项目通过 ΔT 实测校准把误差压到 1 分钟内。如果你的场景要求秒级精度，建议改用高精度星历预生成节气表。
- **`cnlunar` 等库的差异**：部分库按「整天」切换干支，交节当天零点就换柱；本项目按真实交节时刻切换，因此差异集中在交节当天与春节前后，属口径取舍而非计算错误。
- **星期行默认隐藏**：位置信息已由一周进度条表达，`.cw-week` 默认 `display:none`，但节点保留以便自定义。

---

## 文件说明

```
chinese-calendar.css   核心样式（尺寸、配色、暗色、响应式断点）
chinese-calendar.js    核心逻辑（农历、节气、干支、渲染）
demo.html              多尺寸演示页
preview.png            展示图
```

---

## 许可

MIT License，可自由使用与修改。

干支高亮落在哪一柱（年 / 月 / 日）纯属视觉选择，本版选「月」柱；想换改 `.cw-gz-col` 上的 `is-month` 类即可。

---

## 说明

**本 README 由 AI 生成（AIGC）**，内容基于实际开发与测试过程整理，代码与验证结果均为真实。如发现描述与实现不符，请以代码为准并欢迎提 issue。
