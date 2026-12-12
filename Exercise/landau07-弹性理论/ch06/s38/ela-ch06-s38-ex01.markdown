## 题面

> [中文第 7 卷 · §38 · 第 1 题 · 原书 PDF 第 188 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch06-ex-s38-problems.tex)

求圆柱形容器中向列相介质平衡方程的轴对称解，要求指向矢在圆柱轴上无奇异性。边界条件对应图 27(b)，即指向矢在圆柱侧壁沿圆周切线方向。

## 解答

### 解题思路

侧壁要求指向矢沿圆周，而圆周方向在轴上没有定义。让指向矢从侧壁向内逐渐转向圆柱轴，就能消除轴上的奇异性。代入弗朗克自由能后，用对数径向坐标消去能量密度对径向坐标的显式依赖。

### 指向矢与平衡方程的第一积分

取柱坐标 $(r,\varphi,z)$，容器半径为 $R$。考虑与 $z$ 无关的轴对称位形

$$
n_r=0,\qquad n_\varphi=\cos\chi(r),\qquad n_z=\sin\chi(r),
\qquad \chi(R)=0,\quad \chi(0)=\frac{\pi}{2}.
$$

也可取向相反轴向倾斜的对称解。设 $K_1,K_2,K_3$ 分别为展曲、扭曲和弯曲弹性常数，弗朗克形变自由能密度为

$$
F_{\mathrm d}=\frac12\left[
K_1(\nabla\cdot\boldsymbol n)^2+
K_2\bigl(\boldsymbol n\cdot\nabla\times\boldsymbol n\bigr)^2+
K_3\bigl|\boldsymbol n\times(\nabla\times\boldsymbol n)\bigr|^2
\right].
$$

对上述指向矢，散度为零，旋度的非零分量为

$$
(\nabla\times\boldsymbol n)_\varphi
=-\cos\chi\,\frac{\mathrm d\chi}{\mathrm dr},
\qquad
(\nabla\times\boldsymbol n)_z
=\frac{\cos\chi}{r}-\sin\chi\,\frac{\mathrm d\chi}{\mathrm dr}.
$$

因此扭曲量为 $\sin\chi\cos\chi/r-\mathrm d\chi/\mathrm dr$，弯曲量的平方为 $\cos^4\chi/r^2$。取 $\xi=\ln(r/R)$，用点号表示对 $\xi$ 求导。单位轴长的自由能为

$$
\mathcal F=\pi\int_{-\infty}^{0}
\left[K_2(\sin\chi\cos\chi-\dot\chi)^2+K_3\cos^4\chi\right]\mathrm d\xi.
$$

被积式不显含 $\xi$，故其变分方程有第一积分

$$
K_2\dot\chi^2-K_2\sin^2\chi\cos^2\chi-K_3\cos^4\chi=\text{常量}.
$$

在轴上，正则性要求 $\cos\chi\to0$ 且 $\dot\chi=r\,\mathrm d\chi/\mathrm dr\to0$，故常量为零。

### 指向矢的径向分布

令 $k'=\sqrt{K_2/K_3}$。从轴向外，$\chi$ 单调减小，应取第一积分的负根。令 $s=\sin\chi$，得

$$
\frac{\mathrm ds}{\mathrm d\xi}
=-\frac{1-s^2}{k'}\sqrt{1-(1-k'^2)s^2}.
$$

作代换 $y=k's/\sqrt{1-(1-k'^2)s^2}$，上式化为 $\mathrm dy/\mathrm d\xi=-(1-y^2)$。侧壁上 $y=0$，所以 $\operatorname{artanh}y=-\xi$。当 $K_3>K_2$ 时，记 $k^2=1-k'^2$，可写成

$$
\boxed{\frac rR=
\left(
\frac{\sqrt{1-k^2\sin^2\chi}-k'\sin\chi}
{\sqrt{1-k^2\sin^2\chi}+k'\sin\chi}
\right)^{1/2}.}
$$

等价地，令 $t=r/R$，直接解出

$$
\tan\chi=\frac{1-t^2}{2k't}.
$$

后一形式对任意正的 $K_2,K_3$ 均成立。轴附近 $\pi/2-\chi\simeq 2k'r/R$，故 $n_\varphi\boldsymbol e_\varphi$ 正比于 $r\boldsymbol e_\varphi=(-y,x,0)$，在轴上光滑地趋于零。

### 单位长度的自由能

将第一积分代回自由能，利用 $\chi$ 从 $\pi/2$ 降到 $0$，交叉项 $-2K_2\sin\chi\cos\chi\,\dot\chi$ 的积分给出 $K_2$。其余各项用 $s=\sin\chi$ 积分，得到

$$
\frac{\mathcal F}{\pi K_2}
=1+\frac{2}{k'}\int_0^1\sqrt{1-(1-k'^2)s^2}\,\mathrm ds.
$$

当 $K_3>K_2$ 时，积分为 $\tfrac12(k'+\arcsin k/k)$，故

$$
\boxed{\mathcal F=\pi K_2\left(2+\frac{\arcsin k}{kk'}\right).}
$$

$K_2=K_3$ 时，直接取积分得到 $\mathcal F=3\pi K_2$。作为比较，图 27(b) 的平面环形向错 $\boldsymbol n=\boldsymbol e_\varphi$ 只有弯曲能。用芯半径 $a$ 截断后，其单位长度能量为 $\pi K_3 L$，其中 $L=\ln(R/a)$。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解:我们寻求形为

$$
n _ {r} = 0, \quad n _ {\varphi} = \cos \chi (r), \quad n _ {z} = \sin \chi (r)
$$

的解,边界条件为

$$
\chi (R) = 0, \quad \chi (0) = \frac {\pi}{2}.
$$

由于我们有

$$
\left(\nabla \times \boldsymbol {n}\right) _ {\varphi} = - \cos \chi \frac {\mathrm{d} \chi}{\mathrm{d} r},
$$

$$
\left(\nabla \times \boldsymbol {n}\right) _ {z} = \frac {\cos \chi}{r} - \sin \chi \frac {\mathrm{d} \chi}{\mathrm{d} r},
$$

$$
\nabla \cdot \boldsymbol {n} = 0.
$$

自由能为

$$
\int_ {0} ^ {R} 2 \pi r F _ {\mathrm{d}} \mathrm{d} r = \pi \int_ {- \infty} ^ {\ln R} \left\{K _ {2} \left(\sin \chi \cos \chi - \chi^ {\prime}\right) ^ {2} + K _ {3} \cos^ {4} \chi \right\} \mathrm{d} \xi .
$$

平衡方程的第一积分为

$$
K _ {2} \chi^ {\prime 2} - (K _ {2} \sin^ {2} \chi \cos^ {2} \chi + K _ {3} \cos^ {4} \chi) = 0.
$$

积分这一方程得到以下结果(假定 $K_{3}>K_{2}$ ):

$$
{\frac {r}{R}} = \left\{{\frac {\sqrt {1 - k ^ {2} \sin^ {2} \chi} - k ^ {\prime} \sin \chi}{\sqrt {1 - k ^ {2} \sin^ {2} \chi} + k ^ {\prime} \sin \chi}} \right\} ^ {1 / 2},
$$

$$
k ^ {2} = \frac {K _ {3} - K _ {2}}{K _ {3}}, \quad k ^ {\prime 2} = \frac {K _ {2}}{K _ {3}}.
$$

当 $r \to 0$ 时，角 $\chi$ 以

$$
\frac {\pi}{2} - \chi = 2 k ^ {\prime} \frac {r}{R}
$$

的方式趋于 $\pi / 2$ .

这一形变的自由能为

$$
\int_ {0} ^ {R} F _ {\mathrm{d}} \cdot 2 \pi r \mathrm{d} r = \pi K _ {2} \left\{2 + \frac {1}{k k ^ {\prime}} \arcsin k \right\},
$$

图 27(b) 所示出的平面向错的自由能则为 $\pi K_{3}L$ .

---
