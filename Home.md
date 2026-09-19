> [在线阅读版](https://caciniep.github.io/pure-mathematics-primer/) · [源仓库](https://github.com/CacinieP/pure-mathematics-primer) · [Wiki 首页](https://github.com/CacinieP/pure-mathematics-primer/wiki/Home)

<a name="section-64f80aeb6ca376862063"></a>

# 纯数学入门：分支地图、逻辑与范畴论

[在线阅读](https://github.com/CacinieP/pure-mathematics-primer/wiki/Home) · [GitHub Wiki](https://github.com/CacinieP/pure-mathematics-primer/wiki) · [审核报告](https://github.com/CacinieP/pure-mathematics-primer/wiki/docs--%E5%AE%A1%E6%A0%B8%E6%8A%A5%E5%91%8A-2026-09-19)

这是一份中文纯数学入门书。它从“这个分支研究什么问题”开始，给出精确定义、可核验的例题、常见误解和继续阅读的路线，重点展开数理逻辑与范畴论。

数学分支没有唯一、封闭的完整清单。本书用主要问题群组织内容，并提供细分方向的检索入口；它不声称用几十章讲完全部数学。范畴论是研究对象与映射的广泛语言，也是独立研究领域，不能简单等同于数理逻辑；二者的联系会通过具体构造说明。

<a name="section-dcb4ff4d707ef1d84075"></a>

## 从哪里开始

如果刚从高中数学进入大学证明，先读[数学全景地图](https://github.com/CacinieP/pure-mathematics-primer/wiki/00-%E5%AF%BC%E8%AF%BB--01-%E6%95%B0%E5%AD%A6%E5%85%A8%E6%99%AF%E5%9C%B0%E5%9B%BE)和[证明与学习方法](https://github.com/CacinieP/pure-mathematics-primer/wiki/00-%E5%AF%BC%E8%AF%BB--02-%E8%AF%81%E6%98%8E%E4%B8%8E%E5%AD%A6%E4%B9%A0%E6%96%B9%E6%B3%95)，再从数论、离散数学或命题逻辑进入。分析、几何和数学物理章节会标出所需的微积分知识。

如果主要想学范畴论，建议按“函数与证明 → 群与同态等具体例子 → 对象与态射 → 函子 → 自然变换 → 泛性质 → 伴随 → Yoneda”阅读。读到不熟悉的对象时返回对应分支，不必先学完全部数学。

如果关心数理逻辑，按“命题逻辑 → 谓词与量词 → 集合与无穷 → 模型与证明 → 可计算性与不完备性”推进。始终区分某个模型中为真、所有模型中有效、某个理论中可证明。

<a name="section-956aefb19beaca6cfb04"></a>

## 全部章节

<a name="section-c6e7bd914ce9e1fde22c"></a>

### 导读

- [数学全景地图](https://github.com/CacinieP/pure-mathematics-primer/wiki/00-%E5%AF%BC%E8%AF%BB--01-%E6%95%B0%E5%AD%A6%E5%85%A8%E6%99%AF%E5%9C%B0%E5%9B%BE)：主要问题群、交叉关系与更细分支。
- [证明与学习方法](https://github.com/CacinieP/pure-mathematics-primer/wiki/00-%E5%AF%BC%E8%AF%BB--02-%E8%AF%81%E6%98%8E%E4%B8%8E%E5%AD%A6%E4%B9%A0%E6%96%B9%E6%B3%95)：定义、量词、反例与完整证明。
- [数学分支索引](https://github.com/CacinieP/pure-mathematics-primer/wiki/00-%E5%AF%BC%E8%AF%BB--03-%E6%95%B0%E5%AD%A6%E5%88%86%E6%94%AF%E7%B4%A2%E5%BC%95)：MSC2020 全部 63 个两位主题的中文问题导读与学习入口。

<a name="section-3063b240d4af1e6e2ceb"></a>

### 主要分支

| 章节 | 从一个具体问题出发 |
| --- | --- |
| [代数](https://github.com/CacinieP/pure-mathematics-primer/wiki/01-%E4%B8%BB%E8%A6%81%E5%88%86%E6%94%AF--01-%E4%BB%A3%E6%95%B0) | 模 5 和模 6 的算术为什么不同？ |
| [数论](https://github.com/CacinieP/pure-mathematics-primer/wiki/01-%E4%B8%BB%E8%A6%81%E5%88%86%E6%94%AF--02-%E6%95%B0%E8%AE%BA) | 如何求模逆元，证明素数无限多？ |
| [几何](https://github.com/CacinieP/pure-mathematics-primer/wiki/01-%E4%B8%BB%E8%A6%81%E5%88%86%E6%94%AF--03-%E5%87%A0%E4%BD%95) | 如何定义距离和圆的曲率？ |
| [拓扑](https://github.com/CacinieP/pure-mathematics-primer/wiki/01-%E4%B8%BB%E8%A6%81%E5%88%86%E6%94%AF--04-%E6%8B%93%E6%89%91) | 开区间为何与实线同胚？ |
| [实分析](https://github.com/CacinieP/pure-mathematics-primer/wiki/01-%E4%B8%BB%E8%A6%81%E5%88%86%E6%94%AF--05-%E5%AE%9E%E5%88%86%E6%9E%90) | 连续函数的极限为何可能不连续？ |
| [复分析](https://github.com/CacinieP/pure-mathematics-primer/wiki/01-%E4%B8%BB%E8%A6%81%E5%88%86%E6%94%AF--06-%E5%A4%8D%E5%88%86%E6%9E%90) | 绕原点一圈的积分为什么不是零？ |
| [泛函分析](https://github.com/CacinieP/pure-mathematics-primer/wiki/01-%E4%B8%BB%E8%A6%81%E5%88%86%E6%94%AF--07-%E6%B3%9B%E5%87%BD%E5%88%86%E6%9E%90) | 如何用一条直线最佳逼近一个函数？ |
| [离散与组合](https://github.com/CacinieP/pure-mathematics-primer/wiki/01-%E4%B8%BB%E8%A6%81%E5%88%86%E6%94%AF--08-%E7%A6%BB%E6%95%A3%E4%B8%8E%E7%BB%84%E5%90%88) | 无相邻 1 的二进制串有多少？ |
| [概率](https://github.com/CacinieP/pure-mathematics-primer/wiki/01-%E4%B8%BB%E8%A6%81%E5%88%86%E6%94%AF--09-%E6%A6%82%E7%8E%87) | 独立、条件概率和期望怎样区别？ |
| [动力系统](https://github.com/CacinieP/pure-mathematics-primer/wiki/01-%E4%B8%BB%E8%A6%81%E5%88%86%E6%94%AF--10-%E5%8A%A8%E5%8A%9B%E7%B3%BB%E7%BB%9F) | 反复迭代何时稳定，何时趋于一点？ |
| [优化与变分](https://github.com/CacinieP/pure-mathematics-primer/wiki/01-%E4%B8%BB%E8%A6%81%E5%88%86%E6%94%AF--11-%E4%BC%98%E5%8C%96%E4%B8%8E%E5%8F%98%E5%88%86) | 如何证明候选点是全局最优？ |
| [数学物理](https://github.com/CacinieP/pure-mathematics-primer/wiki/01-%E4%B8%BB%E8%A6%81%E5%88%86%E6%94%AF--12-%E6%95%B0%E5%AD%A6%E7%89%A9%E7%90%86) | 怎样从方程推出能量守恒？ |
| [计算与数学交界](https://github.com/CacinieP/pure-mathematics-primer/wiki/01-%E4%B8%BB%E8%A6%81%E5%88%86%E6%94%AF--13-%E8%AE%A1%E7%AE%97%E4%B8%8E%E6%95%B0%E5%AD%A6%E4%BA%A4%E7%95%8C) | 怎样证明一个算法对任意输入正确？ |

<a name="section-b8ed44ad88fdd39473dd"></a>

### 逻辑与基础

- [命题逻辑与证明](https://github.com/CacinieP/pure-mathematics-primer/wiki/02-%E9%80%BB%E8%BE%91%E4%B8%8E%E5%9F%BA%E7%A1%80--01-%E5%91%BD%E9%A2%98%E9%80%BB%E8%BE%91%E4%B8%8E%E8%AF%81%E6%98%8E)
- [谓词、量词与形式系统](https://github.com/CacinieP/pure-mathematics-primer/wiki/02-%E9%80%BB%E8%BE%91%E4%B8%8E%E5%9F%BA%E7%A1%80--02-%E8%B0%93%E8%AF%8D%E9%87%8F%E8%AF%8D%E4%B8%8E%E5%BD%A2%E5%BC%8F%E7%B3%BB%E7%BB%9F)
- [集合与 ZFC 的边界](https://github.com/CacinieP/pure-mathematics-primer/wiki/02-%E9%80%BB%E8%BE%91%E4%B8%8E%E5%9F%BA%E7%A1%80--03-%E9%9B%86%E5%90%88%E4%B8%8EZFC%E7%9A%84%E8%BE%B9%E7%95%8C)
- [可数性与无穷](https://github.com/CacinieP/pure-mathematics-primer/wiki/02-%E9%80%BB%E8%BE%91%E4%B8%8E%E5%9F%BA%E7%A1%80--04-%E5%8F%AF%E6%95%B0%E6%80%A7%E4%B8%8E%E6%97%A0%E7%A9%B7)
- [模型、完备性与紧致性](https://github.com/CacinieP/pure-mathematics-primer/wiki/02-%E9%80%BB%E8%BE%91%E4%B8%8E%E5%9F%BA%E7%A1%80--05-%E6%A8%A1%E5%9E%8B%E5%AE%8C%E5%A4%87%E6%80%A7%E4%B8%8E%E7%B4%A7%E8%87%B4%E6%80%A7)
- [可计算性与不完备性](https://github.com/CacinieP/pure-mathematics-primer/wiki/02-%E9%80%BB%E8%BE%91%E4%B8%8E%E5%9F%BA%E7%A1%80--06-%E5%8F%AF%E8%AE%A1%E7%AE%97%E6%80%A7%E4%B8%8E%E4%B8%8D%E5%AE%8C%E5%A4%87%E6%80%A7)

<a name="section-cd58ff69b8be2f3ef404"></a>

### 范畴论

- [对象、态射与范畴](https://github.com/CacinieP/pure-mathematics-primer/wiki/03-%E8%8C%83%E7%95%B4%E8%AE%BA--01-%E5%AF%B9%E8%B1%A1%E6%80%81%E5%B0%84%E4%B8%8E%E8%8C%83%E7%95%B4)
- [函子与结构保持](https://github.com/CacinieP/pure-mathematics-primer/wiki/03-%E8%8C%83%E7%95%B4%E8%AE%BA--02-%E5%87%BD%E5%AD%90%E4%B8%8E%E7%BB%93%E6%9E%84%E4%BF%9D%E6%8C%81)
- [自然变换](https://github.com/CacinieP/pure-mathematics-primer/wiki/03-%E8%8C%83%E7%95%B4%E8%AE%BA--03-%E8%87%AA%E7%84%B6%E5%8F%98%E6%8D%A2)
- [泛性质与积、余积](https://github.com/CacinieP/pure-mathematics-primer/wiki/03-%E8%8C%83%E7%95%B4%E8%AE%BA--04-%E6%B3%9B%E6%80%A7%E8%B4%A8%E4%B8%8E%E7%A7%AF%E4%BD%99%E7%A7%AF)
- [极限与余极限](https://github.com/CacinieP/pure-mathematics-primer/wiki/03-%E8%8C%83%E7%95%B4%E8%AE%BA--05-%E6%9E%81%E9%99%90%E4%B8%8E%E4%BD%99%E6%9E%81%E9%99%90)
- [伴随与自由构造](https://github.com/CacinieP/pure-mathematics-primer/wiki/03-%E8%8C%83%E7%95%B4%E8%AE%BA--06-%E4%BC%B4%E9%9A%8F%E4%B8%8E%E8%87%AA%E7%94%B1%E6%9E%84%E9%80%A0)
- [Yoneda 引理与逻辑联系](https://github.com/CacinieP/pure-mathematics-primer/wiki/03-%E8%8C%83%E7%95%B4%E8%AE%BA--07-Yoneda%E5%BC%95%E7%90%86%E4%B8%8E%E9%80%BB%E8%BE%91%E8%81%94%E7%B3%BB)

<a name="section-3d846010b9ddcf1195f6"></a>

## 阅读约定

除非另有说明，采用经典逻辑；集合论背景及其限制见[集合与 ZFC 的边界](https://github.com/CacinieP/pure-mathematics-primer/wiki/02-%E9%80%BB%E8%BE%91%E4%B8%8E%E5%9F%BA%E7%A1%80--03-%E9%9B%86%E5%90%88%E4%B8%8EZFC%E7%9A%84%E8%BE%B9%E7%95%8C)。自然数记为 $`\mathbb N=\{0,1,2,\ldots\}`$，只取正整数时会明确说明。函数 $`f:A\to B`$ 的定义域与陪域都属于数据；复合 $`g\circ f`$ 表示先做 $`f`$ 再做 $`g`$。

定理的假设属于定理本身。“直观”“例子”和“证明”承担不同职责：例子帮助理解和检验，完整证明才覆盖其明确声明的范围。章节引用作者开放教材、大学讲义或机构资料作为进一步阅读与核查入口；正文不把外部教材整体复制进来。

<a name="section-edfba47bb9989b921d81"></a>

## 与已有知识库配合

- [Mathematics-Universe](https://github.com/CacinieP/Mathematics-Universe)：基础、微积分、线性代数、概率及专题练习，可补充本书的计算先修。
- [math-to-deep-learning](https://github.com/CacinieP/math-to-deep-learning)：连接数学与机器学习、深度学习；可在理解本书的结构和证明之后追踪应用。

这些链接是配套资源，本书的核心定义和例题可以独立阅读。若发现错误，反馈时请附所在章节、具体命题、缺失条件或反例；这比只标记“这一段不对”更便于核验与修订。

<a name="section-0fc23fff0701e1d52469"></a>

## 维护与许可

构建、修订和发布方式见[贡献指南](https://github.com/CacinieP/pure-mathematics-primer/wiki/CONTRIBUTING)，版本变化见[更新记录](https://github.com/CacinieP/pure-mathematics-primer/wiki/CHANGELOG)。正文采用 [CC BY-SA 4.0](https://github.com/CacinieP/pure-mathematics-primer/blob/main/LICENSE) 共享；外部资料与第三方依赖保留各自许可。
