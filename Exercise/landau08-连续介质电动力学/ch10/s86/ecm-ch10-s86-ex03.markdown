## 题面

> [中文第 8 卷 · §86 · 第 3 题 · 原书 PDF 第 385 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s86-problems.tex) / [英文第 8 卷 · §86 · 第 3 题 · 原书 PDF 第 312 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s86-problems.tex)

平面电磁波从真空入射到一个均匀、各向同性的介质表面。介质的相对介电常量 $\varepsilon$ 和相对磁导率 $\mu$ 均异于 $1$。求电场垂直于入射面和平行于入射面时的反射系数。

## 解答

### 解题思路

用切向波数守恒求出透射波的法向波数。垂直偏振取切向电场为振幅，平行偏振取切向磁场为振幅，这样两组边界方程分别只需引入 $k_z/\mu$ 和 $k_z/\varepsilon$。

### 法向波数与边界条件

取界面为 $z=0$，介质位于 $z>0$，入射面为 $xz$ 平面。采用时间因子 $e^{-\mathrm{i}\omega t}$，记 $k_0=\omega/c$，$\theta_0$ 为相对于法线的入射角。由切向波数守恒和介质中的色散关系，

$$
k_x=k_0\sin\theta_0,\qquad
k_{1z}=k_0u,\qquad k_{2z}=k_0q,\qquad
u=\cos\theta_0,\qquad q=\sqrt{\varepsilon\mu-\sin^2\theta_0}.
$$

这里 $k_{1z}$ 是入射波的法向波数，反射波的法向波数为 $-k_{1z}$。$q$ 取满足透射侧辐射条件的分支。对被动介质，衰减波要求 $\operatorname{Im}q>0$，无耗散的传播波则要求平均能流指向介质内部。

### 两种偏振的反射振幅

对垂直偏振，电场只有 $y$ 分量。高斯单位制下，平面波满足 $\boldsymbol{k}\times\boldsymbol{E}=k_0\mu\boldsymbol{H}$，因此 $H_x=-k_z E_y/(k_0\mu)$。记入射、反射、透射波的 $E_y$ 振幅分别为 $A_{\mathrm i},A_{\mathrm r},A_{\mathrm t}$。切向场连续给出

$$
A_{\mathrm i}+A_{\mathrm r}=A_{\mathrm t},\qquad
u(A_{\mathrm i}-A_{\mathrm r})=\frac{q}{\mu}A_{\mathrm t}.
$$

消去 $A_{\mathrm t}$，得到 $r_\perp=A_{\mathrm r}/A_{\mathrm i}=(\mu u-q)/(\mu u+q)$。

对平行偏振，取三个波的 $H_y$ 振幅为 $B_{\mathrm i},B_{\mathrm r},B_{\mathrm t}$。由 $\boldsymbol{k}\times\boldsymbol{H}=-k_0\varepsilon\boldsymbol{E}$ 得 $E_x=k_zH_y/(k_0\varepsilon)$。切向场连续给出

$$
B_{\mathrm i}+B_{\mathrm r}=B_{\mathrm t},\qquad
u(B_{\mathrm i}-B_{\mathrm r})=\frac{q}{\varepsilon}B_{\mathrm t}.
$$

消去 $B_{\mathrm t}$，得到 $r_\parallel=B_{\mathrm r}/B_{\mathrm i}=(\varepsilon u-q)/(\varepsilon u+q)$。入射波和反射波的法向能流大小之比等于同类场振幅之比的模平方，故

$$
\boxed{
R_\perp=\left|
\frac{\mu\cos\theta_0-\sqrt{\varepsilon\mu-\sin^2\theta_0}}
     {\mu\cos\theta_0+\sqrt{\varepsilon\mu-\sin^2\theta_0}}
\right|^2,\qquad
R_\parallel=\left|
\frac{\varepsilon\cos\theta_0-\sqrt{\varepsilon\mu-\sin^2\theta_0}}
     {\varepsilon\cos\theta_0+\sqrt{\varepsilon\mu-\sin^2\theta_0}}
\right|^2 .
}
$$

例如，普通无耗散介质在正入射时有 $q=\sqrt{\varepsilon\mu}$，两种振幅在所选约定下互为相反数，反射系数相等。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Calculations entirely analogous to those given above furnish the result

$$
R _ {\perp} = \left| \frac {\mu \cos \theta_ {0} - \sqrt {(\varepsilon \mu - \sin^ {2} \theta_ {0})}}{\mu \cos \theta_ {0} + \sqrt {(\varepsilon \mu - \sin^ {2} \theta_ {0})}} \right| ^ {2},
$$

$$
R _ {1} = \left| \frac {\varepsilon \cos \theta_ {0} - \sqrt {(\varepsilon \mu - \sin^ {2} \theta_ {0})}}{\varepsilon \cos \theta_ {0} + \sqrt {(\varepsilon \mu - \sin^ {2} \theta_ {0})}} \right| ^ {2}.
$$

---
