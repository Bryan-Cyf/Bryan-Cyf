<p align="center">
  <img src="./assets/bryan.png" width="100%" alt="Hi, I’m Bryan · AI Agent Development &amp; Research · Guangzhou">
</p>

<p align="center">
  <a href="#开源项目"><b>开源项目</b></a>　·　
  <a href="#研究笔记"><b>研究笔记</b></a>　·　
  <a href="#交流与合作"><b>交流与合作</b></a>　·　
  <a href="https://chenyuefeng.blog.csdn.net/"><b>老陈聊架构 ↗</b></a>
</p>

## 你好，我是 Bryan 👋

我在广州，专注于 **AI Agent 开发与研究**。我的开源项目常常从一个日常问题开始。忙完一天，怎么快速看懂群里聊了什么？面对一张打了马赛克的截图，模型猜出的字到底有多少依据？

做这两个项目时，我反复问自己，**一项任务里，哪些判断交给模型，哪些步骤可以用代码验证？** 我把这些尝试做成开源工具和可复用的 Agent Skills，也把容易出错的地方写进示例和测试里。

## 开源项目

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Bryan-Cyf/WeChatDaily"><img src="./assets/daily.png" width="100%" alt="WeChatDaily 流程示意图，从群聊消息到可视化日报"></a>
      <h3><a href="https://github.com/Bryan-Cyf/WeChatDaily">WeChatDaily</a></h3>
      <b>把一天的群聊整理成一份日报</b>
      <p>本地工具按群和日期导出消息，Agent 归纳话题，把穿插在不同时间的讨论串起来。渲染脚本再把分析结果排成网页或长图。</p>
      <p><code>Python</code> <code>Agent Skill</code> <code>HTML / PNG</code></p>
      <a href="https://github.com/Bryan-Cyf/WeChatDaily/blob/master/docs/assets/report-preview.png">看匿名日报</a> · <a href="https://github.com/Bryan-Cyf/WeChatDaily/blob/master/skills/wechat-group-daily-report/SKILL.md">读 Skill</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Bryan-Cyf/mosaic-text-inference"><img src="./assets/glyphs.png" width="100%" alt="字形匹配示意图，对比像素色块与候选汉字"></a>
      <h3><a href="https://github.com/Bryan-Cyf/mosaic-text-inference">Mosaic Text Inference</a></h3>
      <b>用像素证据检验候选汉字</b>
      <p>在自有或获授权的图片上，用本地程序比对字形、色块和残留笔画。Agent 结合上下文解释候选读法，标出仍有歧义的字。</p>
      <p><code>Python</code> <code>Agent Skill</code> <code>CLI</code></p>
      <a href="https://github.com/Bryan-Cyf/mosaic-text-inference/blob/main/README.zh-CN.md">看中文示例</a> · <a href="https://github.com/Bryan-Cyf/mosaic-text-inference/blob/main/skills/mosaic-text-inference/SKILL.md">读 Skill</a>
    </td>
  </tr>
</table>

## 研究笔记

### 我怎样给模型和工具分工

拿群聊日报来说，统计消息条数时，一段脚本就能给出准确答案。判断上午的提议和晚上的回复是不是在聊同一件事，则需要读懂上下文。把这两步拆开，日报出错时就更容易找到原因。

| 我关注的问题 | 我会怎么验证 |
| :--- | :--- |
| **上下文** · 长对话该保留什么？ | 在一段讨论里插入无关话题，看看 Agent 能否把后续回复接回原来的问题。 |
| **工具调用** · 工具返回空结果怎么办？ | 分别模拟当天没有消息、日期选错、导出失败，检查 Agent 能否区分三种情况。 |
| **结果评估** · 怎么发现模型猜过了头？ | 给出两个字形相近的候选字，检查回答是否保留歧义，并说明各自的依据。 |
| **工作流** · 哪一步值得单独重跑？ | 固定同一份分析结果，分别生成网页和长图。调整排版时，直接重新渲染。 |

<details>
<summary><b>展开实验记录 · 误差只有 0.242，能说模型认对了吗？</b></summary>

在 Mosaic Text Inference 的公开样例里，我用一张有原文可对照的活动日程表做测试。下面三个字段各采样了 22 个色块。

| 字段 | 匹配候选 | 平均绝对误差（MAE） |
| :--- | :--- | ---: |
| 主题 | 城市摄影分享会 | 0.242 |
| 地点 | 市图书馆报告厅 | 0.217 |
| 时间 | 周六下午两点半 | 0.312 |

**只看这个数字，还不能下结论。** 0.242 表示在当前字体、位置和采样条件下，候选字形与图片在红色通道上的平均色阶差。另一个字也可能产生相近的色块。

这次有原图，可以逐项核对。遇到没有原图的任务，我希望 Agent 把看得见的内容、工具支持的推断和纯语境猜测分开写，让读者知道哪些地方还需要确认。

[查看测试图](https://github.com/Bryan-Cyf/mosaic-text-inference/blob/main/examples/schedule.png) · [对照原图](https://github.com/Bryan-Cyf/mosaic-text-inference/blob/main/examples/schedule-clear.png) · [查看误差计算与输出规则](https://github.com/Bryan-Cyf/mosaic-text-inference/blob/main/skills/mosaic-text-inference/references/output.md)

</details>

## 交流与合作

我很想听听你在开发 Agent 时遇到的具体问题。比如，一次看似成功的工具调用，最后为什么给出了错误答案？

欢迎在项目里分享**脱敏后的最小示例、预期结果和实际输出**，也可以来博客聊聊系统设计和工程实践。

<p align="center">
  <a href="https://github.com/Bryan-Cyf/WeChatDaily/issues">WeChatDaily Issues</a>　·　
  <a href="https://github.com/Bryan-Cyf/mosaic-text-inference/issues">Mosaic Issues</a>　·　
  <a href="https://github.com/Bryan-Cyf?tab=repositories">全部仓库</a>　·　
  <a href="https://chenyuefeng.blog.csdn.net/">老陈聊架构</a>
</p>
