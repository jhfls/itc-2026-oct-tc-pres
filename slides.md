---
theme: '@jhfls/slidev-theme-itc'
title: ITC 2026 国庆创客集训
layout: section
---

# ITC 2026 国庆创客集训

<Link to="day1">10.2</Link> / <Link to="day2">10.3</Link> / <Link to="day3">10.4</Link>

---
routeAlias: day1
layout: section
---

# Day 1

---

# 自我介绍

Code is cheap, show me the proof.

<Qr class="absolute top-6 right-12 bg-white w-35" content="https://typed-sigterm.me" />

胡梓晗（<span class="inline-flex align-bottom"><img class="w-6" src="/typed-sigterm.png">Typed SIGTERM</span>），高二 6 班，ITC 指导委员会成员，<span class="opacity-50">ITC 现成员中最老的</span>

全栈工程师 / ex-OIer / 开源贡献者 / 汇智卓创 staff / 音游人 / <span class="opacity-50">术 / 二 / independent AI researcher</span>

项目经历：[Project AIRI](https://airi.moeru.ai/docs/zh-Hans/) / [纸片化学](https://www.paperchemis.com) / [maimai annual](https://maimai-2025.by-ts.top) / [OI Runner++](https://marketplace.visualstudio.com/items?itemName=typed-sigterm.oi-runner-2) / [Gavity](https://github.com/gavity-team/gavity) / [ExCaller](https://ex-caller.by-ts.top) / [ExMatcher](https://ex-matcher.by-ts.top) / [Karotte oder Nein](https://karotte-oder-nein.by-ts.top) / [logic bingo](https://logic-bingo.by-ts.top) / 其他小项目

获奖经历：[CSP-S NOIP](https://oier.baoshuo.dev/oier/169943) / [Adventure X 2025 飞书赛道一等奖](https://gallery.adventure-x.cn/projects/6a1ac31f-9670-4711-8699-29389582ad65) / FLL 2025 亚锦赛创新项目奖 / 学生数字素养提升实践活动市一等奖、省三等奖 / 其他小奖

<div class="grid grid-cols-3 gap-4 h-40">
<img src="/airi.avif">
<img src="/paper-chemis.avif">
<img src="/karotte-oder-nein.avif">
</div>

---

# 工程的基本概念

工程是解决实际问题的过程。

关键概念：抽象、约束、取舍、迭代

---

# 挖掘 idea

一个项目从一个 idea 开始。

从生活中寻找真实的 idea，从痛点出发，大胆想。

考虑这两个问题：

- 至少你和你身边 3 个人遇到过
- 能用一句话描述“给谁解决什么”

举例：

- 食堂排队不知道去哪？
- 忘记值日？
- 懒得写课表？

---

# 经典模型：冯·诺依曼结构

解决的问题：怎么告诉计算机要做什么？计算机怎么做？

```mermaid
flowchart LR
  IO[输入 / 输出] <--> M[存储器]
  M <--> CU[控制器]
  M <--> ALU[运算器]
  CU --- ALU
```

| 部件 | 描述 | 对应实物 |
| :--: | :----: | :------: |
| 存储器 | 程序和数据都存成 0/1 | 内存 / Flash |
| 控制器 | 取指令、译码、指挥 | CPU 控制单元 |
| 运算器 | 计算和逻辑 | ALU |
| 输入输出 | 跟世界交换 | 键盘 / 屏幕 / 传感器 |

---

# 经典模型：TCP/IP

| 层 | 描述 | 举例 |
| :-: | :----: | :---: |
| 应用层 | 人用的协议 | HTTP / WebSocket / MQTT |
| 传输层 | 端到端、丢了重传 | TCP / UDP |
| 网络层 | 找地址、跨网转发 | IP / 路由 |
| 链路层 | 同一根线 / 同一片 Wi-Fi | Wi-Fi / 以太网 |

分层的好处：每层只跟对面同层操心，上面的不用管下面怎么送。

---

# 描述一个实际问题

举例“社团报名统计”：

- 现状：微信群接龙 + Excel 手工抄，抄错 1 个就全乱
- 抽象后：输入 = N 条报名（姓名/电话/意向），输出 = 去重名单 + 人数统计
- 约束：移动端，不断网就能用，负责人 1 分钟学会

抽象 = 输入 + 输出 + 约束

---

# 描述一个算法

算法不用先写代码，先写三行：

- **输入**：给我什么？
- **输出**：交出什么？
- **约束**：多快？多大？错了行不行？

例：给食堂窗口排序

- 输入：各窗口当前排队人数（每 30 秒更新）
- 输出：排队最短的前 3 个窗口
- 约束：人数可能不准，宁可保守，不能瞎指

代码只是最后一步。**三行写不清，代码一定写不清。**

---

# 尝试把你 idea 的抽象成三行

拿出刚才写的 idea，3 分钟改写：

- 输入：___
- 输出：___
- 约束：___

接下来的两天，我们将借助 AI 从 idea 开始从零做一个项目。

---
layout: intro
---

# 自我介绍 · 長魚 Mentōr

<p>
  <a href="/day1-cli-intro.pptx" target="_blank">
  （点击下载现场使用的原 PPT）
  </a>
</p>

2024 Apple Student Challenge 参赛者 / ITC 现任负责人 / Apple Developer / LLM 研究者 · AGI Bar 成员 / AdventureX 2026 参赛者 / 平面设计 / UI / UX 设计师

项目经历：Gavity / Visor Design / Velum / Vates / SUZURAN

---

# 命令行：从历史到实践

命令行的世界——从 NT 与 Unix，到 CMD / PowerShell / Bash（ZSH）的使用

1. **历史**——从电传打字机到终端：命令行从哪里来
2. **两条血脉**——Unix 与 NT：两种操作系统哲学
3. **三款 Shell 实战**——CMD · PowerShell · Bash / ZSH 怎么用
4. **对照与动手**——一张对照表 + 你的第一个脚本

---

# 命令行从哪里来

| 年份 | 事件 | 说明 |
| :--: | :--: | :--: |
| 1969 | Unix 诞生 | 贝尔实验室，Ken Thompson / Dennis Ritchie |
| 1977 | Bourne Shell | sh：第一个广泛使用的 Shell |
| 1981 | MS-DOS | COMMAND.COM，PC 进入命令行时代 |
| 1989 | Bash | Bourne Again Shell，开源世界标配 |
| 1993 | Windows NT | 微软另起炉灶，CMD 登场 |
| 2006 | PowerShell | 面向对象管道，动词-名词命令 |
| 2015 | ZSH 流行 | Oh My Zsh，macOS 默认 Shell |
| 2016 | WSL | Windows 里跑原生 Linux |

---

# 两条血脉：Unix × NT

| | UNIX | WINDOWS NT |
| :--: | :-- | :-- |
| 哲学 | 一切皆文件 · 小工具组合 · 文本流 | 图形优先 · 兼容并包 · 对象管道 |
| Shell | sh → bash → zsh，一脉相承，脚本处处可跑 | COMMAND.COM → CMD，为兼容而生，语法自成一派 |
| 管道 | `grep \| awk \| sed`，把小工具串成流水线 | PowerShell 登场，传的是对象，不只是文本 |
| 今天 | macOS / Linux，依然是 Unix 哲学的天下 | WSL 缝合两界，一个终端里同时跑两套世界 |

---

# Shell 是什么

```mermaid
flowchart LR
  U[你<br/>发出意图] --> S[Shell<br/>翻译命令]
  S --> K[内核<br/>调度资源]
  K --> H[硬件<br/>执行任务]
```

- **交互模式**：敲一行、回车、看结果——日常排错与探索
- **脚本模式**：把命令存成文件，一键重复执行——自动化的起点

---

# CMD：够用、到处都有

```cmd
C:\> cd Documents
C:\Documents> dir /w
C:\Documents> copy 报告.docx 备份\
C:\Documents> ipconfig
```

- `dir / cd`：列目录、换目录，`/w` `/p` 让输出更好读
- `copy · move · del`：文件三件套，注意 `del` 不进回收站
- `ipconfig / ping`：查 IP、测连通，网络排错第一步
- `tab` + 上下键：补全路径、翻历史，效率翻倍

提醒：`help` + 命令名可查用法；批处理 `.bat` 就是 CMD 脚本。

---

# PowerShell：传的是对象

```powershell
PS> Get-Process | Sort-Object CPU -Descending | Select-Object -First 3
PS> Get-ChildItem *.png | Where-Object Length -gt 1MB
# 动词-名词命名，一看就懂；管道里流动的是 .NET 对象
```

示例：找最吃 CPU 的 3 个进程 · 筛出大于 1MB 的图片

- `Get / Set / New / Remove`：动词固定搭配名词，一通百通
- `Get-Help / Get-Command`：不会就查，命令自带完整文档，比搜索引擎更快

---

# Bash / ZSH：管道即超能力

```bash
$ cd ~/Projects && ls -la
$ cat log.txt | grep ERROR | wc -l
$ chmod +x deploy.sh && ./deploy.sh
$ alias gs="git status"
```

- `ls -la / cd -`：看全文件、回上次目录，小连字符大用处
- `| grep 关键字`：从海量输出里捞出你想要的那一行
- `chmod +x`：给脚本可执行权限，然后 `./run.sh` 跑起来
- `.zshrc` + 插件：主题、补全、别名，终端越用越顺手

提醒：`rm -rf` 前先 `pwd + ls`；`sudo` 意味着你要负责。

---

# 一张表：同一个动作，三种说法

| 想做什么 | CMD | PowerShell | Bash / ZSH |
| :--: | :--: | :--: | :--: |
| 列出文件 | `dir` | `Get-ChildItem` | `ls` |
| 换目录 | `cd` | `Set-Location` | `cd` |
| 看文件内容 | `type` | `Get-Content` | `cat` |
| 搜索文本 | `findstr` | `Select-String` | `grep` |
| 清屏 | `cls` | `Clear-Host` | `clear` |

怎么记：PowerShell 给几乎每个命令都留了别名（`ls`、`cat` 照样能用）；先记住动作，再查对应说法。

---

# 打开终端，敲下第一行

1. `pwd → ls → cd`——先知道自己在哪，再看有什么，再走进去
2. `man` + 命令名——每个命令都自带说明书：`man ls`
3. 写一个 `.sh`——把三行命令存下来，你就写了第一个脚本

---
layout: intro
---

# 尝试使用 AI 编程

---
routeAlias: day2
layout: section
---

# Day 2

---

# 正确的迭代方法

| 错误迭代 | 正确迭代 |
| -------- | -------- |
| 闷头做两天，最后一天集成爆炸 | 每天都能跑起来，烂但是能运行 |
| 一上来追求完美架构 | 先做 MVP，再补好看和好用 |
| 改需求，推翻重来 | 改需求 = 换最小的一块 |

循环只有四步：

```mermaid
flowchart LR
  A[想法] --> B[最简单的原型]
  B --> C[评价反馈]
  C --> D[小步改进]
  D --> B
```

---

# 关于网络的一些注意事项

噔噔咚

为了避免网络中心的一些问题，我们用的 `Cudy-8FB4-5G` WiFi 用的是移动数据。

然而，昨天一天就用掉了 <span class="text-red-500 font-bold">36GB</span> 的流量，我们无法继续承担这样的费用。

请大家避免下载更新 app 等高网络占用行为。

---

# 开始第一个项目

Let's go!

自由组队，从 idea 出发，用 AI 从零做出一个能运行的小项目。

建议的时间表：

- 今天 13:00 – 13:30：确定 idea，找共同目标的队友，明确项目的价值，列出输入、输出、约束
- 今天 13:30 – 14:30：做出能跑通一次主流程的 demo
- 今天 14:30 – 14:50：队伍间交流，互相找 bug，提建议
- 今天 14:50 – 16:00：迭代改进
- 明天 13:00 – 13:40：整理材料，准备展示
- 明天 13:40 – 14:00：预演，提交

过程中每个项目<span class="text-red-500">每小时</span>需要[提交进度](https://jhfls-itc.feishu.cn/share/base/form/shrcnd9TsHQcwcduyJgLWBZvudh)。

可点击上面的链接，或打开飞书集训群“Pin 消息”找到“进度收集表”，或扫描右侧二维码。

<Qr class="w-30 bg-white absolute right-10 bottom-4" content="https://jhfls-itc.feishu.cn/share/base/form/shrcnd9TsHQcwcduyJgLWBZvudh" />

---

# 一些规则

- 1-3 人一组，自由组队
- 打开 LocalSend，显示的设备名称定为队名，项目名自定
- 多用 AI，多问同学
- 如遇问题，可在飞书集训群中发消息求助学长

所有人都要填写[项目信息表](https://jhfls-itc.feishu.cn/share/base/form/shrcntmKlNkw91uJz8YdgbYeQUc)。

可点击上面的链接，或打开飞书集训群“Pin 消息”找到“组队信息表”，或扫描左下二维码。

<Qr class="w-30 bg-white absolute left-14" content="https://jhfls-itc.feishu.cn/share/base/form/shrcntmKlNkw91uJz8YdgbYeQUc" />

---

# 借助 AI 做项目的正确姿势

把 AI 当队友，不是许愿机：

1. **先说三行，再要代码**：把“输入 / 输出 / 约束”粘给 AI，让它先复述理解
2. **小步要代码**：一次只让它做一件事（“先做报名表单 + 本地保存”），跑通再要下一步
3. **报错直接贴**：报错截图或终端日志全文复制给 AI，别让 AI 自己猜，别只说“报错了”
4. **让人做决定**：人来决定功能取舍、UI 风格，AI 只负责执行和给选项

---

# 明天怎么评：评审标准

| 维度 | 占比 | 说明 |
| :--: | :--: | :----- |
| 解决真问题 | 30% | 是不是身边真实痛点？一句话讲得清吗？ |
| 能运行 | 30% | 现场 demo 是否能运行？异常输入会不会崩？ |
| 迭代思路 | 20% | 迭代过程讲得清吗？做了什么、为什么？ |
| 展示表达 | 20% | 5 分钟内讲完故事 + 演示 + 分工，全员都参与了吗？ |

不要求做完善，但要体现项目成员的在这些维度上的思维。

加分项：

- 现场找人试用过、有真实反馈
- 设计或细节让人记住
- 进度提交完整

---
routeAlias: day3
layout: section
---

# Day 3

---
layout: intro
class: text-center
---

<span class="text-3xl">距开始演示还有</span>

<span class="text-8xl font-bold font-mono">
  <Countdown :target="1791093600000" :warn="1791093000000" />
</span>

---
layout: intro
---

<DemoPage />

---
layout: intro
---

# 总结
