<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b3d2e,50:14532d,100:1f6f5c&height=210&section=header&text=Gavin%20Zhu&fontSize=56&fontColor=ffffff&fontAlignY=36&desc=PhD%20Research%20%C2%B7%20AI%20for%20Science%20%7C%20Founder,%20Guoke%20Zhifei&descAlignY=58&descSize=17&animation=fadeIn" width="100%"/>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=19&pause=1400&color=2E8B57&center=true&vCenter=true&width=700&lines=Distilling+expert+judgment+into+verifiable+systems;Decoding+RNA+splicing+regulation+in+Arabidopsis;3D+chloroplast+counting+from+confocal+Z-stacks;Applied+AI+workflows+for+small+%26+midsize+businesses" alt="Typing SVG"/>
</p>

<p align="center">
  <a href="mailto:zhumingxiong23@mails.ucas.ac.cn"><img src="https://img.shields.io/badge/UCAS-zhumingxiong23%40mails.ucas.ac.cn-14532d?style=flat-square&logo=maildotru&logoColor=white"/></a>
  <a href="mailto:gavincoder@163.com"><img src="https://img.shields.io/badge/Email-gavincoder%40163.com-1f6f5c?style=flat-square&logo=maildotru&logoColor=white"/></a>
  <a href="https://www.guokezhifei.com/"><img src="https://img.shields.io/badge/%E5%9B%BD%E7%A7%91%E6%99%BA%E9%A3%9E-guokezhifei.com-0b3d2e?style=flat-square"/></a>
  <img src="https://komarev.com/ghpvc/?username=gavincoder-china&style=flat-square&color=2e8b57&label=Profile+views"/>
</p>

# Gavin Zhu · 朱明雄

**PhD Research · AI for Science**  
University of Chinese Academy of Sciences (UCAS) · Chinese Academy of Sciences & Shanghai Normal University  
中国科学院大学（UCAS）· 中国科学院 · 上海师范大学  
**Founder, [Guoke Zhifei](https://www.guokezhifei.com/)**

I work on one question across two settings: how expert judgment — which data to trust, which method fits, why a result fails — can be made explicit, tested, and reused. In the lab, I distill how scientists reason about data into models and reproducible workflows. In small and midsize businesses, I turn manual operational checks into systems built on the software and data they already use.

## 一分钟了解我的工作

我关注的核心问题是：**如何把专家的经验判断，变成可执行、可检验、可复用的系统。**

- **科研场景：** 把科学家处理真实数据时的判断依据显式化，让流程既能自动跑，又能定位误差来源。
- **产业场景：** 在不替换中小企业原有系统的前提下，把日常人工核对改造成自动分析与异常预警。

两条线指向同一个目标：**让关键经验沉淀为组织可持续使用的能力，而不是绑定在某一个人身上。**

## AI for Science｜蒸馏科学家

科研中最难自动化的往往不是计算，而是判断：什么样的数据值得分析？同一问题有多种算法，如何取舍？结果出现冲突时，是数据有问题，还是方法不适用？这些判断来自科学家处理真实样本的经验，也决定了自动化结果是否可信。

「蒸馏科学家」是我围绕这个问题展开的研究方向。针对具体任务，我将专家的判断拆解为三层：

- **稳定的规则** → 写入流程
- **需要从数据中学习的规律** → 建成模型
- **存在歧义的样本** → 交回专家复核

随后用新数据持续检验：这些规则与模型在哪些条件下成立，又在哪些条件下失效。

**BioClaw** 是这条路线的工程实践——面向课题组本地部署，完整保留原始数据、分析版本、质检与复核记录，让结果可追溯、可重跑。

**当前以植物科学为研究入口：**

- **拟南芥 RNA 剪接调控：** 从 RNA-seq 数据中识别内含子保留事件，分析内含子及邻近区域的序列特征与位置效应，筛选值得实验验证的调控靶点。
- **植物显微图像定量：** 基于共聚焦 Z-stack 实现叶片原生质体叶绿体的三维计数，并结合图像分析开展根系染色定量。同一颗叶绿体常跨越多个焦平面，相邻两颗又容易被误合并；我关注的不仅是最终计数偏差，更是误差出在哪个环节——读图、识别，还是跨层匹配。

这两个课题代表两类典型检验：前者从测序数据中提出可验证的科学假设，后者把专家看得准、却难以批量处理的图像交给算法。植物科学是起点，我长期关心的是这套方法能否迁移到更广泛的科研任务中。

## Applied AI｜中小企业的流程改造

[国科智飞](https://www.guokezhifei.com/)专注于通用产品难以覆盖的业务 AI 落地。许多中小企业已有自己的软件和数据，但系统之间的衔接仍靠人工，异常也往往滞后发现。每家企业的业务规则都不一样，大厂难以标准化；而对企业来说，只要打通一个关键环节，就能省去每天一轮重复核对。

以一个进销存项目为例：我们保留客户原有业务系统，在其上接入数据分析与异常预警，并将结果直接推送到企业微信。交付是否有效，回到业务现场用三个问题检验：

- 异常是否比过去更早被发现？
- 预警能否直达责任人并形成闭环？
- 原本每天的人工核对，现在还剩多少？

我的做法是先做深、再抽象：把单个企业的真实问题彻底解决，再从交付中沉淀出可复用组件。业务规则留在客户自己的流程里，经验真正成为企业的资产。

## Selected Work

- [FileFlow](https://github.com/gavincoder-china/fileflow) · 基于 Swift 的 macOS 文件组织与检索工具
- [LLM Learning Database](https://github.com/gavincoder-china/LLM_Learning_Database) · 中文大语言模型学习资料（400+ Stars）
- [Research Automation Notes](https://www.guokezhifei.com/knowledge/research-automation-open-source-projects) · 科研自动化开源工具及其适用边界的梳理

### 即将开源

| Project | Description | Status |
|---|---|---|
| **arasplice** | 拟南芥剪接调控预测库：识别哪些因子通过哪些顺式元件决定内含子去留 | In preparation |
| **plant-katmap** | 拟南芥与跨物种植物可变剪接位置活性图谱与 Motif 数据库 | In preparation |
| **chloroplast-3d** | 基于共聚焦 Z-stack 的拟南芥叶绿体三维原位计数与跨层追踪 | In preparation |
| **bioagent** | 专家方法提炼与科研 Agent 协作（BioClaw 工程实践） | In preparation |

## Contact

[zhumingxiong23@mails.ucas.ac.cn](mailto:zhumingxiong23@mails.ucas.ac.cn) · [gavincoder@163.com](mailto:gavincoder@163.com) · [国科智飞](https://www.guokezhifei.com/)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1f6f5c,50:14532d,100:0b3d2e&height=110&section=footer" width="100%"/>
