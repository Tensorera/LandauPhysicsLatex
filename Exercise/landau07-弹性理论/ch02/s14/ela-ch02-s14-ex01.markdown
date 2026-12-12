## 题面

> [中文第 7 卷 · §14 · 第 1 题 · 原书 PDF 第 74 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s14-problems.tex) / [英文第 7 卷 · §14 · 第 1 题 · 原书 PDF 第 71 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s14-problems.tex)

设板厚为 $h$，板的典型挠度为 $\zeta$。当弯曲使 $\zeta\gg h$ 时，求挠度与作用在板上的横向载荷之间的关系。

## 解答

### 解题思路

板的大挠度会通过中面伸长产生面内应力。先用大挠度方程中的相容条件估计面内应力，再比较它和弯曲刚度对横向平衡的贡献，即可确定哪一项控制载荷与挠度的关系。

### 比较弯曲和面内伸长的作用

设 $w(x,y)$ 是横向位移，典型幅值为 $\zeta$，并设变形在板的典型面内尺度 $l$ 上变化。$E$ 为杨氏模量，$\nu$ 为泊松比，$P$ 为单位面积横向载荷的典型值。以 $\chi$ 表示按应力定义的艾里应力函数，例如 $\sigma_{xx}=\partial_y^2\chi$。在薄板小斜率的大挠度理论中，定义

$$
[f,g]=f_{,xx}g_{,yy}+f_{,yy}g_{,xx}-2f_{,xy}g_{,xy},
\qquad
D=\frac{Eh^3}{12(1-\nu^2)}.
$$

其中逗号后的下标表示偏导数，$D$ 是弯曲刚度。相容方程和横向平衡方程可写为

$$
\Delta^2\chi=-\frac E2[w,w],
\qquad
D\Delta^2 w-h[\chi,w]=P.
$$

当变形在两个面内方向上都有典型曲率，且曲率乘积项在量级上没有抵消时，相容方程给出 $\chi/l^4\sim E\zeta^2/l^4$，即 $\chi\sim E\zeta^2$。于是横向平衡中的两项分别为

$$
|D\Delta^2w|\sim \frac{Eh^3\zeta}{l^4},
\qquad
|h[\chi,w]|\sim\frac{Eh\zeta^3}{l^4}.
$$

二者之比为 $h^2/\zeta^2$ 的量级。对于 $\zeta\gg h$，且面内应力主要由挠曲诱发的伸长产生时，横向载荷主要由后一项平衡。因此

$$
\zeta\sim\left(\frac{l^4P}{Eh}\right)^{1/3}.
$$

$P$ 的量纲为力除以面积，所以根号内的量纲为长度的三次方。若载荷以固定空间分布施加在尺度为 $l$ 的板上，且以总力 $F_{\mathrm{tot}}\sim Pl^2$ 表示，则 $\zeta\sim(F_{\mathrm{tot}}l^2/Eh)^{1/3}$。该关系给出立方根标度，具体系数取决于几何、载荷分布和支承条件。推导同时要求典型斜率 $\zeta/l$ 小，并且中面确实发生相应量级的伸长。可近似等距弯曲的情形，或由预张力主导的情形，不能单凭 $\zeta\gg h$ 得到这一标度。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. An estimate of the terms in equation (14.7) shows that $\chi \sim E\zeta^2$ . For $\zeta \gg h$ , the first term in (14.6) is small compared with the second, which is of the order of magnitude $h\zeta \chi / l^4 \sim Eh\zeta^3 / l^4$ ( $l$ being the dimension of the plate). If this is comparable with the external

force $P$ , we have $\zeta \sim (l^4 P / Eh)^{\ddagger}$ . Hence, in particular, we see that $\zeta$ is proportional to the cube root of the force.

---
