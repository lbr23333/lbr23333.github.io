---
title: "AdS/CFT user guide"
description: "An introduction to Holographic"
ShowToc : true
TocOpen : true
---
{{< progress read="200" total="328" >}}

后面的章节应该不会再看了，除非后面有用到，说实话，看下来的感受是不太相信 AdS/CFT 能够对真实世界进行解释的...不过前面看起来还是很流畅的。总体来说是本好书。

## Introduction
### Overview of AdS/CFT
Namely, the so-called AdS/CFT is 
$$
  \boxed{\small\text{Strongly-Coupled 4-dimensional gauge theory}}
  \\
  \simeq
  \\
  \boxed{\small\text{Gravtational theory in 5-dimensional AdS spacetime}}
$$
不过，AdS/CFT 常称为全息理论 (Holographic theory).在一个四维的理论中 encodes 一个五维的理论。

现在对于强力 (强相互作用力) 的理解是不够充分的，更确切地说，是强耦合难以解析求解。但是通过 AdS/CFT 就可以做到。我们对于 5d 的经典引力是足够理解的，所以可以据此去理解 4d 的 gauge theory.实际上，gauge theory is supposed to 'live' on the 4-dim boundary of 5-dim AdS spacetime.所以常称 gauge theory 为 boundary theory, gravitational theory 为 bulk theory.

所谓的「对偶」(duality),是指两个乍一看下不同的理论之间的等价性。不过，在 duality 中一个强耦合的理论往往对应一个弱耦合的理论。
> 这里的弱耦合是指一个时空曲率比较小的引力理论，而不是说引力理论的耦合常数很小。

这也是前面提到的理解强力，对其解析求解的理论基础。

### Appendix
### 1.Why $D_p-brane \leftrightarrow (p+1)$ gauge theory?
对于端点在 $D_p$-brane 上的开弦，有两中边界条件，
* Neumann boundary: 对切于膜的坐标 $X^i$有
$$
  \partial_\sigma X^i|_{\sigma=0,\pi=0}=0\qquad i=0,\dots,p
$$
* Dirichlet boundary: 对法向坐标 $X^I$ 有
$$
  X^I|_{\sigma=0,\pi}=\mathrm{const.}\qquad I=p+1,\dots,9
$$

开弦振动能量为
$$
  M^2=\frac{n+1}{\alpha}
$$
最轻对事在膜上的无质量场：
* 切向极化
$$
  A_i(x)\qquad i=0,\dots,p
$$
是 $p+1$ Yang-Mills 规范场
* 法向振动
$$
  \phi^I(x)\qquad I=p+1,\dots,9
$$
是 $9-p$ 个 scalar field, 也即是膜在法向的涨落。

对于 $N$ 个 $D_p$-brane, 每个开弦端点分别在 $i,j$ brane 上，记作 $\left| i,j \right >$ ,共 $N^2$ 种，即 $U(N)$ 的伴随表示：
$$
  A_\mu\rightarrow A_\mu^{ij}
$$
Non-Abelian 来自于不同开弦态之间的相互作用。且有
$$
  \left| i,j \right > +\left| j,k \right > \rightarrow \left| i,k \right > 
$$
这就是规范场的自相互作用。

若将弦谱中重的 modes 积去 (取 $\alpha'\rightarrow 0$ 极限), 剩下的就是 $p+1$ 的 $U(N)$ SYM:
$$
  S=-\frac{1}{4g_{YM}^2}\int d^{p+1}x\ \mathrm{tr}(F_{\mu\nu}F^{\mu\nu})+\dots
$$
所以 $D_p$-brane 的开弦低能极限就如 brane 上的 Y-M 理论的场量子。