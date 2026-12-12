## 题面

> [中文第 3 卷 · §38 · 第 4 题 · 原书 PDF 第 138 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch06-ex-s38-problems.tex) / [英文第 3 卷 · §38 · 第 4 题 · 原书 PDF 第 151 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch06-ex-s38-problems.tex)

一个具有无限高势壁的球形势阱，经微小的等体积形变，成为半轴为 $a=b$ 和 $c$ 的略长或略扁的旋转椭球。求形变后阱内粒子能级的分裂。（А. Б. Мигдал，1959）

## 解答

### 解题思路

先沿三个坐标轴分别缩放，把椭球壁映回原来的球面。这样波函数仍满足球面上的零边界条件，形变则表现为动能算符中沿轴向和垂直轴向的系数差异。利用轴对称性选取角动量投影 $m$ 确定的球阱态，再计算各态的一级能量修正。

### 将形变写成固定球域上的微扰

设 $M$ 为粒子质量，能量从阱底算起。等体积条件给出原球阱的半径 $R=(a^2c)^{1/3}$。用 $(X,Y,Z)$ 表示椭球中的原坐标，令

$$
X=\frac{a}{R}x,\qquad Y=\frac{a}{R}y,\qquad Z=\frac{c}{R}z.
$$

椭球壁 $(X^2+Y^2)/a^2+Z^2/c^2=1$ 变成球面 $x^2+y^2+z^2=R^2$，波函数在此球面上为零。变换的雅可比行列式为 $a^2c/R^3=1$，所以波函数的归一化保持不变。记 $\hat p_i=-\mathrm i\hbar\partial_i$，其中 $\partial_i$ 对缩放后的坐标求导。由链式法则，

$$
\hat H=\frac{1}{2M}
\left[\frac{R^2}{a^2}(\hat p_x^2+\hat p_y^2)+\frac{R^2}{c^2}\hat p_z^2\right].
$$

定义无量纲椭度 $\beta$，使 $a/R=1-\beta/3+O(\beta^2)$、$c/R=1+2\beta/3+O(\beta^2)$。于是 $\beta>0$ 对应长椭球，$\beta<0$ 对应扁椭球。展开 $R^2/a^2$ 和 $R^2/c^2$，得到球阱哈密顿量 $\hat H_0$ 和一级微扰 $\hat V$，

$$
\hat H_0=\frac{\hat{\mathbf p}^{\,2}}{2M},\qquad
\hat V=\frac{\beta}{3M}\left(\hat{\mathbf p}^{\,2}-3\hat p_z^2\right).
$$

### 确定一级能移

用 $n$ 标记给定 $l$ 的径向能级，用 $m$ 标记轨道角动量沿旋转轴的投影，$m=-l,\ldots,l$。球阱的能量 $E_{nl}^{(0)}$ 与 $m$ 无关。由于 $\hat V$ 绕 $z$ 轴旋转不变，同一 $(n,l)$ 多重态内不同 $m$ 的矩阵元为零，因此一级能移就是 $\langle nlm|\hat V|nlm\rangle$。

这里也可以直接排除需要与其他 $l$ 态一起对角化的情形。$\hat{\mathbf p}^{\,2}-3\hat p_z^2$ 是二阶无迹张量的轴对称分量，角动量和宇称选择定则只允许 $l'=l,l\pm2$。球阱本征波数由 $j_l(kR)=0$ 决定，其中 $j_l$ 是球贝塞尔函数。同一 $l$ 的不同径向根给出不同能量。若 $j_l$ 和 $j_{l+2}$ 有共同正零点，三项递推式会使 $j_{l+1}$ 也在该点为零，再由 $j_l'(x)=l j_l(x)/x-j_{l+1}(x)$ 得到 $j_l'$ 同时为零。这与其二阶微分方程的解的唯一性矛盾。

对 $\hat p_z^2$ 的期望值分部积分，球面上的边界项因波函数为零而消失。再用 $\langle\hat{\mathbf p}^{\,2}\rangle=2ME_{nl}^{(0)}$，得到

$$
\Delta E_{nlm}^{(1)}
=\frac{2\beta}{3}E_{nl}^{(0)}
-\frac{\beta\hbar^2}{M}
\int_{r<R}|\partial_z\psi_{nlm}|^2\,\mathrm d^3r.
$$

英文材料中第一项的系数写成了 $1/2$，但由 $\hat V$ 中的 $\hat{\mathbf p}^{\,2}/(3M)$ 直接得到的系数是 $2/3$。

### 计算轴向动能并给出分裂

写 $\psi_{nlm}=u(r)Y_{lm}(\theta,\varphi)$，其中径向函数 $u$ 取实值，满足 $u(R)=0$ 和 $\int_0^R r^2u^2\,\mathrm dr=1$。采用归一化球谐函数的通常相位约定，令

$$
A_{jm}=\sqrt{\frac{j^2-m^2}{(2j-1)(2j+1)}}.
$$

球谐函数的递推关系给出 $\cos\theta\,Y_{lm}=A_{l+1,m}Y_{l+1,m}+A_{lm}Y_{l-1,m}$，以及 $\sin\theta\,\partial_\theta Y_{lm}=lA_{l+1,m}Y_{l+1,m}-(l+1)A_{lm}Y_{l-1,m}$。代入 $\partial_z=\cos\theta\,\partial_r-(\sin\theta/r)\partial_\theta$，得到

$$
\partial_z\psi_{nlm}
=A_{l+1,m}\left(u'-\frac{l}{r}u\right)Y_{l+1,m}
+A_{lm}\left(u'+\frac{l+1}{r}u\right)Y_{l-1,m}.
$$

当 $l=0$ 或 $|m|=l$ 时，省去不存在的 $Y_{l-1,m}$ 项。英文材料将第一项也标成了 $Y_{l-1,0}$，这里的递推式表明它应为 $Y_{l+1,0}$。

令 $k^2=2ME_{nl}^{(0)}/\hbar^2$，$L=l(l+1)$，$I=\int_0^R u^2\,\mathrm dr$。由径向方程 $(r^2u')'+(k^2r^2-L)u=0$ 乘以 $u$ 后积分，以及对 $(u^2)'=2uu'$ 分部积分，分别得到

$$
\int_0^R r^2u'^2\,\mathrm dr=k^2-LI,\qquad
\int_0^R ruu'\,\mathrm dr=-\frac{I}{2}.
$$

这里用了原点处解的正则性及 $u(R)=0$。径向方程写成 $u''+2u'/r-Lu/r^2=-k^2u$ 时，右端必须带有径向函数 $u$，给出的中英式子都漏了这一因子。现在展开两个径向平方项，

$$
\begin{aligned}
\int_0^R r^2\left(u'-\frac{l}{r}u\right)^2\mathrm dr
&=k^2-LI+lI+l^2I=k^2,\\
\int_0^R r^2\left(u'+\frac{l+1}{r}u\right)^2\mathrm dr
&=k^2-LI-(l+1)I+(l+1)^2I=k^2.
\end{aligned}
$$

由球谐函数的正交性，轴向导数的平方积分为 $k^2(A_{l+1,m}^2+A_{lm}^2)$，省去的项按零计。将两个角系数通分，

$$
A_{l+1,m}^2+A_{lm}^2
=\frac{2l(l+1)-2m^2-1}{(2l-1)(2l+3)}.
$$

因此，形变后的能量为 $E_{nlm}=E_{nl}^{(0)}+\Delta E_{nlm}^{(1)}+O(\beta^2)$，其中

$$
\boxed{
\Delta E_{nlm}^{(1)}
=\frac{4\beta E_{nl}^{(0)}}{(2l-1)(2l+3)}
\left[m^2-\frac{l(l+1)}{3}\right].
}
$$

$l=0$ 时一级能移为零。对 $l\ge1$，一级能量只依赖 $|m|$，所以分成 $l+1$ 支，其中 $m=0$ 为单态，其余各支由 $m=\pm|m|$ 两态组成。长椭球中能量随 $|m|$ 增大而升高，扁椭球中的次序相反。由 $\sum_{m=-l}^{l}m^2=(2l+1)l(l+1)/3$ 可知，按各支简并度加权的能级重心在一级近似下保持在 $E_{nl}^{(0)}$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The equation of the well boundary is

$$
\frac {x ^ {2} + y ^ {2}}{a ^ {2}} + \frac {z ^ {2}}{c ^ {2}} = 1,
$$

and by the change of variables $x \to ax / R$ , $y \to ay / R$ , $z \to cz / R$ it is converted into $x^2 + y^2 + z^2 = R^1$ , the equation of a sphere with radius $R$ . The same change of variables converts the Hamiltonian of the particle, $\hat{H} = \hat{\mathbf{p}}^2 / 2M = -h^2\triangle / 2M$ (where $M$ is the mass of the particle and the energy is measured from the bottom of the well) into $\hat{H} = \hat{H}_0 + \hat{V}$ , where

$$
\hat {H} _ {0} = - h ^ {2} \triangle / 2 M,
$$

$$
\hat {V} = - \frac {\hbar^ {2}}{2 M} \left[ \left(\frac {R ^ {2}}{a ^ {2}} - 1\right) \left(\frac {\partial^ {2}}{\partial x ^ {2}} + \frac {\partial^ {2}}{\partial y ^ {2}}\right) + \left(\frac {R ^ {2}}{c ^ {2}} - 1\right) \frac {\partial^ {2}}{\partial z ^ {2}} \right].
$$

Thus the problem of motion in an ellipsoidal well reduces to that of motion in a spherical well. If the ellipsoid is almost a sphere of radius $R = (a^2 c)^{1/3}$ , $\hat{V}$ may be regarded as a small perturbation. If the ellipsoidality $\beta (|\beta| \ll 1)$ is defined by

$$
a \approx R (1 - \frac {1}{3} \beta), \quad c \approx R (1 + \frac {2}{3} \beta),
$$

the perturbation operator may be written

$$
\hat {V} = (\beta / 3 M) (\hat {\mathbf {p}} ^ {2} - 3 \hat {p} _ {z} ^ {2}).
$$

In the first order of perturbation theory, the change in the energy levels of the particle from their values in the spherical well is

$$
\begin{array}{r l} \Delta E _ {n l m} = & E _ {n l m} - E _ {n l} ^ {(0)} \\ = & \langle n l m | V | n l m \rangle , \end{array}
$$

where $l$ and $m$ are the angular momentum of the particle and its component along the axis of the spheroid; $n$ numbers the levels in the spherical well for a given $l$ , which are independent of $m$ . Since $\mathbf{p}^{1}-3p_{t}^{2}$ is the $zz$ -component of an irreducible tensor, $\delta_{isp}^{2}-3pip_{k}$ , with zero trace, we find from (107.2) and (107.6) that the matrix element $\langle nlm|V|nlm\rangle$ is proportional to

$$
(- 1) ^ {m} \biggl ( \begin{array}{c c c} l & 2 & l \\ - m & 0 & m \end{array} \biggr),
$$

and therefore

$$
\langle n l m | V | n l m \rangle = \left(1 - \frac {3 m ^ {2}}{l (l + 1)}\right) \langle n l 0 | V | n l 0 \rangle .
$$

A table of 3j-symbols is given in §106. Next,

$$
\begin{array}{r l} \langle n l 0 | V | n l 0 \rangle & = \frac {1}{2} \beta E _ {n l} ^ {(0)} + \beta \frac {\hbar^ {2}}{M} \langle n l 0 \frac {\partial^ {2}}{\partial z ^ {2}} n l 0 \rangle \\ & = \frac {1}{2} \beta E _ {n l} ^ {(0)} - \beta \frac {\hbar^ {2}}{M} \int_ {- \infty} ^ {+ \infty} \frac {\partial \psi_ {n 0} r ^ {2}}{\partial z} r ^ {2} d r d o, \end{array}
$$

in the first term we have used Schrödinger's equation $\hat{H}_0\psi_{nlm} = E_{nl}^{(0)}\psi_{nlm}$ for a spherical well,

and in the second term integrated by parts. With $Y_{l0}$ in the form (28.11), we find the derivative of $\psi_{nlc} = R_{nl}(r)Y_{lo}(\theta ,\phi)$ to be

$$
\begin{array}{r l} \frac {\hat {c}}{\hat {c} z} \psi_ {n l 0} & = \left(\cos \theta \frac {\hat {c}}{\hat {c} r} - \frac {\sin \theta}{r} \frac {\hat {c}}{\hat {c} \theta}\right) \psi_ {n l 0} \\ & = - \frac {i (l + 1)}{[ 4 (l + 1) ^ {2} - 1 ] ^ {1 / 2}} \left(R _ {n l} ^ {\prime} - \frac {l}{r} R _ {n l}\right) Y _ {l - 1, 0} + \\ & + \frac {i l}{[ 4 l ^ {2} - 1 ] ^ {1 / 2}} \left(R _ {n l} ^ {\prime} + \frac {l + 1}{r} R _ {n l}\right) Y _ {l - 1, 0}. \end{array}
$$

The radial integrals are calculated by means of the formulae

$$
\int_ {0} ^ {\infty} R _ {n l} R _ {n l ^ {\prime}} r \mathrm{d} r = - \frac {1}{2} \int_ {0} ^ {\infty} R _ {n l ^ {2}} \mathrm{d} r.
$$

$$
\int_ {0} ^ {\infty} R _ {n l} ^ {\prime 2} r ^ {2} \mathrm{d} r = \frac {2 M}{\hbar^ {2}} E _ {n l} ^ {(0)} - l (l + 1) \int_ {0} ^ {\infty} R _ {n l} ^ {2} \mathrm{d} r,
$$

which are derived by integrating by parts and using the radial Schrödinger's equation (33.3)

$$
R _ {n l} ^ {\prime \prime} + \frac {2}{r} R _ {n l} - \frac {l (l + 1)}{r ^ {2}} R _ {n l} = - \frac {2 M}{\hbar^ {2}} E _ {n l} ^ {(0)}.
$$

The terms containing integrals of $R_{nl}^{2}$ cancel, and the final result is

$$
\Delta E _ {n l m} = 4 \beta \frac {l (l + 1)}{(2 l - 1) (2 l + 3)} \left[ \frac {m ^ {2}}{l (l + 1)} - \frac {1}{3} \right] E _ {n l} ^ {(0)}.
$$

Note that

$$
\frac {1}{2 l + 1} \sum_ {m = - 1} ^ {l} E _ {n l m} = E _ {n l} ^ {(0)},
$$

i.e. the "centre of gravity" of the multiplet is not shifted.

[Source: Quantum Mechanics, §38, Problem 4, English PDF pp. 151–152.]

---
