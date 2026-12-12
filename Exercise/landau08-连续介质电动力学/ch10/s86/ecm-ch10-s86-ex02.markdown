## 题面

> [中文第 8 卷 · §86 · 第 2 题 · 原书 PDF 第 384 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s86-problems.tex) / [英文第 8 卷 · §86 · 第 2 题 · 原书 PDF 第 312 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s86-problems.tex)

光从真空几乎沿物体表面掠射入射。物体的相对介电常量 $\varepsilon$ 接近 $1$。在本节的非磁性近似 $\mu=1$ 下，求两种线偏振的反射系数。

## 解答

### 解题思路

掠射时，入射波的法向波数很小。折射波法向波数的平方同时含有掠射角的平方和 $\varepsilon-1$，因此应保留这两项，再比较两种偏振的菲涅耳振幅。

### 掠射极限下的反射系数

设 $\theta_0$ 为入射波矢与界面法线的夹角，$\varphi_0=\pi/2-\theta_0$ 为掠射角。切向波数在界面两侧相同，所以，以真空波数 $\omega/c$ 为单位，入射波与透射波的法向波数分别为

$$
u=\cos\theta_0=\sin\varphi_0,\qquad
q=\sqrt{\varepsilon-\sin^2\theta_0}
=\sqrt{u^2+\varepsilon-1}.
$$

平方根取向介质内部传播或衰减的分支。由切向电场和磁场连续，取垂直偏振的 $E$ 振幅和平行偏振的 $H$ 振幅，菲涅耳反射振幅为

$$
r_\perp=\frac{u-q}{u+q},\qquad
r_\parallel=\frac{\varepsilon u-q}{\varepsilon u+q}.
$$

反射波与入射波都在真空中，故 $R_\perp=|r_\perp|^2$，$R_\parallel=|r_\parallel|^2$。当 $\varepsilon\ne 1$ 时，将两个振幅的分子分别有理化，可得

$$
\frac{r_\parallel}{r_\perp}
=\bigl[1-(\varepsilon+1)u^2\bigr]
\left(\frac{u+q}{\varepsilon u+q}\right)^2.
$$

右边在 $u\ll1$、$|\varepsilon-1|\ll1$ 时趋于 $1$。这个比较也适用于 $u-q$ 很小的情形。再把 $u$ 取到首阶 $\varphi_0$，得到

$$
\boxed{
R_\perp\simeq R_\parallel\simeq
\left|
\frac{\varphi_0-\sqrt{\varphi_0^2+\varepsilon-1}}
     {\varphi_0+\sqrt{\varphi_0^2+\varepsilon-1}}
\right|^2 .
}
$$

当 $\varepsilon$ 为实数、根号内非负且 $\varepsilon\ne 1$ 时，利用两因子之积
$(\varphi_0-q)(\varphi_0+q)\simeq-(\varepsilon-1)$，可写成

$$
R_\perp\simeq R_\parallel\simeq
\frac{\bigl(\varphi_0-\sqrt{\varphi_0^2+\varepsilon-1}\bigr)^4}
     {(\varepsilon-1)^2}.
$$

若实数 $\varepsilon<1$ 且 $\sin^2\varphi_0<1-\varepsilon$，透射波沿法向衰减，两个精确振幅的模都等于 $1$。题给的无模号四次方形式适用于根号为实数的情形，复数根应使用模平方形式。若入射角非常接近临界角，可直接用 $\sin^2\varphi_0+\varepsilon-1$ 判定是否全反射。对于 $\varepsilon=1$，任意非零掠射角下都有 $R=0$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Formulae (86.10) give the same reflection coefficient:

$$
R _ {\perp} \cong R _ {1} \cong [ \phi_ {0} - \sqrt {(\phi_ {0} ^ {2} + \varepsilon - 1)} ] ^ {4} / (\varepsilon - 1) ^ {2},
$$

where $\phi_{0}=\frac{1}{2}\pi-\theta_{0}$

---
