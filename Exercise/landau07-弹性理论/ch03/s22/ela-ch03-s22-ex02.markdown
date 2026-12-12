## 题面

> [中文第 7 卷 · §22 · 第 2 题 · 原书 PDF 第 118 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s22-problems.tex) / [英文第 7 卷 · §22 · 第 2 题 · 原书 PDF 第 115 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s22-problems.tex)

同第 1 题，但改为一束单色横波从各向同性弹性固体内部射向固体与真空的平界面，且振动方向位于入射面内。试确定反射系数。

若振动方向垂直于入射面，反射波仍为同一偏振的横波，因而 $R_t=1$。

## 解答

### 解题思路

对入射横波和两种反射波分别投影应力，令自由表面的两个牵引分量相消。横波比纵波慢，因而大角度入射时，相位匹配可能使反射纵波的法向波数变为虚数，此时应选取向固体内部衰减的解。

### 相位匹配与表面应力

取固体位于 $x<0$，界面为 $x=0$，入射面为 $xy$ 平面。以 $c_t,c_l$ 表示横波、纵波波速，令 $q=c_t/c_l<1$。入射角为 $\theta_0$，两种反射波的角度为 $\theta_t,\theta_l$。界面上的切向波数相等，故

$$
\theta_t=\theta_0,\qquad
\frac{\sin\theta_l}{c_l}=\frac{\sin\theta_0}{c_t},
\qquad
\sin\theta_l=q^{-1}\sin\theta_0.
$$

这个关系来自切向波数匹配，给定英文材料中重复写成横波角度的等式不能定出 $\theta_l$。设临界角为 $\theta_*=\arcsin q$。当 $\theta_0\le\theta_*$ 时，反射纵波取实数的 $\cos\theta_l\ge0$。当 $\theta_0>\theta_*$ 时，式中的 $\sin\theta_l$ 用来表示无量纲切向波数，纵波的法向波数应取

$$
k_{lx}=-\frac{\omega}{c_l}\cos\theta_l,
\qquad
\cos\theta_l=\mathrm i\sqrt{q^{-2}\sin^2\theta_0-1}.
$$

按空间因子 $\mathrm e^{\mathrm i\boldsymbol k\cdot\boldsymbol r}$ 的约定，这个符号使纵波振幅在 $x\to-\infty$ 时衰减。

设 $A_0,A_t,A_l$ 分别为入射横波、反射横波和反射纵波的位移振幅。对横波取偏振 $\boldsymbol e_z\times\boldsymbol n$，其中 $\boldsymbol n$ 为相应波矢除以波数。于是入射横波的偏振为 $(-\sin\theta_0,\cos\theta_0,0)$，反射横波的偏振为 $(-\sin\theta_0,-\cos\theta_0,0)$。纵波位移沿 $(-\cos\theta_l,\sin\theta_l,0)$。

令 $S=\sin2\theta_0$、$B=\cos2\theta_0$、$S_l=2\sin\theta_l\cos\theta_l$。由横波应变 $\varepsilon_{xx}=\mathrm i k_x A p_x$，两束横波对法向应力的贡献符号相反。由 $\varepsilon_{xy}=\mathrm i A(k_xp_y+k_yp_x)/2$，它们对切向应力的贡献同号。纵波的法向应力系数利用 $1-2q^2\sin^2\theta_l=B$ 化简。将总应力除以公共系数 $\mathrm i\rho\omega c_t$ 和界面相位因子后，零牵引条件成为

$$
S(A_t-A_0)+q^{-1}B A_l=0,\qquad
B(A_t+A_0)-qS_l A_l=0.
$$

消去 $A_l$，得到 $(q^2 S_lS+B^2)A_t=(q^2 S_lS-B^2)A_0$。解出两种反射振幅为

$$
\boxed{
\frac{A_t}{A_0}=\frac{q^2 S_lS-B^2}{q^2 S_lS+B^2},
\qquad
\frac{A_l}{A_0}=\frac{2qSB}{q^2 S_lS+B^2}.
}
$$

若写成带波速的形式，公共分母为 $c_t^2 S_lS+c_l^2 B^2$。这里 $B^2$ 前的 $c_l^2$ 来自法向与切向应力系数的比值，给定中文材料中的 $c_t^2$ 会改变反射振幅。

### 传播反射、临界角与全反射

当 $\theta_0<\theta_*$ 时，两束反射波都能传播。位移振幅为 $A$ 的传播波，其法向平均能流大小为 $\rho\omega^2|A|^2 c\cos\theta/2$。因此

$$
\boxed{
R_t=\left|\frac{A_t}{A_0}\right|^2,\qquad
R_l=\frac{c_l\cos\theta_l}{c_t\cos\theta_0}
\left|\frac{A_l}{A_0}\right|^2.
}
$$

由 $S_l=q^{-1}(\cos\theta_l/\cos\theta_0)S$，代入振幅式可得 $R_t+R_l=1$。正入射时 $R_t=1$、$R_l=0$。

当 $\theta_0>\theta_*$ 时，$q^2S_lS$ 为纯虚数，$B^2$ 为实数，所以 $|A_t/A_0|=1$。衰减的纵波场可以在界面附近存在，但它没有向固体内部输运的平均法向能流。实际上，单独对这个场作时间平均，能流不随切向坐标变化，无耗散条件使其法向分量沿 $x$ 守恒，而远离界面时该分量趋于零。故此时 $R_t=1$、$R_l=0$。在临界角，纵波沿界面传播，法向能流也为零。若恰有 $q=1/\sqrt2$，则临界角处 $S_l=B=0$，振幅式应取角度极限。此时边界条件给出 $A_t=A_0$，连续极限给出 $A_l=0$。

若入射横波垂直于入射面偏振，位移只有 $u_z$ 分量，与上述两种波解耦。反射横波与入射横波的法向波数相反，取相同的 $z$ 向位移振幅即可使 $\sigma_{xz}=\mu\,\partial_x u_z$ 在界面上相消，因而这一偏振在所有入射角下均有 $R_t=1$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The wave is reflected as a transverse and a longitudinal wave, with $\theta_{t} = \theta_{0}$ , $c_{t} \sin \theta_{t} = c_{t} \sin \theta_{0}$ . The total displacement vector is

$$
\mathbf {u} = \mathbf {a} \times \mathbf {n} _ {0} A _ {0} e ^ {i \mathbf {k} _ {0} \cdot \mathbf {r}} + \mathbf {n} _ {l} A _ {l} e ^ {i \mathbf {k} _ {l} \cdot \mathbf {r}} + \mathbf {a} \times \mathbf {n} _ {t} A _ {t} e ^ {i \mathbf {k} _ {t} \cdot \mathbf {r}}.
$$

The expressions for the amplitudes of the reflected waves are

$$
\begin{array}{l} \frac {A _ {t}}{A _ {0}} = \frac {c _ {t} ^ {2} \sin 2 \theta_ {l} \sin 2 \theta_ {0} - c _ {l} ^ {2} \cos^ {2} 2 \theta_ {0}}{c _ {t} ^ {2} \sin 2 \theta_ {l} \sin 2 \theta_ {0} + c _ {l} ^ {2} \cos^ {2} 2 \theta_ {0}}, \\ \frac {A _ {l}}{A _ {0}} = \frac {2 c _ {l} c _ {t} \sin 2 \theta_ {0} \cos 2 \theta_ {0}}{c _ {t} ^ {2} \sin 2 \theta_ {l} \sin 2 \theta_ {0} + c _ {l} ^ {2} \cos^ {2} 2 \theta_ {0}}. \end{array}
$$

† If the oscillations are perpendicular to the plane of incidence, the wave is entirely reflected as a wave of the same kind, and so $R_{t} = 1$ .

---
