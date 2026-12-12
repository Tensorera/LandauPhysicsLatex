## 题面

> [中文第 7 卷 · §12 · 第 6 题 · 原书 PDF 第 64 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s12-problems.tex) / [英文第 7 卷 · §12 · 第 6 题 · 原书 PDF 第 62 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s12-problems.tex)

外力克服分离面上的表面张力，从物体上撕开一层厚度为 $h$ 的薄层。在给定外力下，撕开的面积和薄层形状均达到平衡，如图 5 所示。试导出表面张力系数与撕开薄层形状之间的关系。

① 奥布列伊莫夫（И. В. Обреимов，1930 年）在提出测定云母表面张力的方法时首先讨论了这个问题。他用这一方法完成了对固体表面张力的首次直接测量。

![原书图 5](<../../../../ConvertedLatex(CN)/07Theory of Elasticity/images/p0065-1109.jpg>)

## 解答

### 解题思路

把分离线看作薄层的可移动固支边。让分离线前进一小段，既要计入新生表面的能量，也要计入弯曲区改变带来的机械势能变化，两者的一阶变化之和在平衡时为零。

### 求分离线前进时的机械势能变化

取 $x$ 沿原表面垂直于分离线，指向尚未撕开的一侧。设分离线位于 $x=a$，撕开的薄层在 $x<a$，其小挠度为 $\zeta$。以下各能量变化均按分离线的单位长度计算。把仍贴合的部分视为平直固定，则在分离线上 $\zeta=0$，板的斜率也为零。沿分离线对这些条件微分，可知切向曲率和扭曲项均为零。设撕开一侧紧靠分离线的法向曲率为 $\kappa$，则

$$
\kappa=\left.\frac{\partial^2\zeta}{\partial x^2}\right|_{a^-},
\qquad
D=\frac{Eh^3}{12(1-\sigma^2)}.
$$

这里 $E$ 为杨氏模量，$\sigma$ 为泊松比。分离线处单位面积弯曲能为 $D\kappa^2/2$，与法向转角共轭的弯矩边界项系数为 $D\kappa$。

令分离线前进 $\delta a$。把新挠度写成 $\zeta+\delta\zeta$，在 $x=a+\delta a$ 对新的固支条件作一阶展开。由旧边上的 $\partial_x\zeta=0$，挠度条件给出 $\delta\zeta(a)=0$ 到一阶精度。斜率条件则给出

$$
\partial_x\delta\zeta(a)=-\kappa\,\delta a.
$$

在外力保持给定的条件下，机械势能是弯曲能减去外力所做的功。对原先已撕开的区域取一阶变分，板内项由平衡方程消去，外载荷处的项与外力功抵消，分离线处留下弯矩项 $D\kappa\,\partial_x\delta\zeta(a)$。与边界挠度变化相乘的横向力项在一阶为零。与此同时，弯曲区增加了宽度为 $\delta a$ 的一段，贡献 $D\kappa^2\delta a/2$。两项合起来给出

$$
\delta\Pi_{\rm 机械}
=D\kappa\,\partial_x\delta\zeta(a)+\frac{D}{2}\kappa^2\delta a
=-\frac{D}{2}\kappa^2\delta a.
$$

### 平衡机械势能与表面能

每前进 $\delta a$，分离线每单位长度产生两个面积均为 $\delta a$ 的自由表面。若每个表面的单位面积表面能为 $\alpha$，则表面能增加 $2\alpha\,\delta a$。平衡条件为

$$
\left(2\alpha-\frac D2\kappa^2\right)\delta a=0.
$$

因此

$$
\boxed{
\alpha=\frac D4
\left(\left.\frac{\partial^2\zeta}{\partial x^2}\right|_{a^-}\right)^2
=\frac{Eh^3}{48(1-\sigma^2)}
\left(\left.\frac{\partial^2\zeta}{\partial x^2}\right|_{a^-}\right)^2.
}
$$

给定英文解答把大小为 $D\kappa^2\delta a$ 的弯矩项直接与表面能增量相等，遗漏了新增弯曲区储存的 $D\kappa^2\delta a/2$，因此得到的系数大了一倍。上式适用于小挠度、线弹性且分离可逆的薄层模型。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The layer removed can be regarded as a plate with one edge (the line of separation) clamped. The bending moment on the layer is given by formula (12.10). The work done by this moment when the length of the separated surface increases by $\delta x$ is

$$
M \partial \delta \zeta / \partial x = M \delta x \partial^ {2} \zeta / \partial x ^ {2}
$$

(the work of the bending force $F$ itself is a second-order quantity). The equilibrium condition is that this work should be equal to the change in the surface energy, i.e. to $2\alpha \delta x$ , where $\alpha$ is the surface-tension coefficient, the factor 2 allowing for the creation of two free surfaces by the separation. Thus

† This problem was discussed by I. V. OBREIMOV (1930) in connection with a method which he developed for measuring the surface tension of mica. The measurements which he made by this method were the first direct measurements of the surface tension of solids.

$$
\alpha = \frac {E h ^ {3}}{2 4 (1 - \sigma^ {2})} \left(\frac {\partial^ {2} \zeta}{\partial x ^ {2}}\right) ^ {2}.
$$

---
