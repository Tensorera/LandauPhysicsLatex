## 题面

> [中文第 7 卷 · §13 · 第 5 题 · 原书 PDF 第 70 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s13-problems.tex) / [英文第 7 卷 · §13 · 第 5 题 · 原书 PDF 第 67 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s13-problems.tex)

一块无限薄板开有一个半径为 $R$ 的圆孔。板在远处承受均匀的单向拉伸，求应力分布。

## 解答

### 解题思路

先把远处的单向拉应力写成艾里应力函数。以孔心为极点后，它只有轴对称项和 $\cos 2\varphi$ 项。对这两项分别加上应力在远处衰减的修正，再由孔边的径向应力和剪应力均为零确定系数。

### 求满足自由孔边条件的应力函数

取 $x$ 轴沿拉伸方向，极角 $\varphi$ 从 $x$ 轴起算。设远处的应力为 $\sigma_{xx}=T$、$\sigma_{yy}=\sigma_{xy}=0$，这里 $T$ 的量纲是应力。无孔时，相应的艾里应力函数为

$$
\chi^{(0)}=\frac{T}{2}y^2
=\frac{T}{4}r^2(1-\cos 2\varphi).
$$

圆孔边界是 $r=R$，极坐标中的边界条件不混合不同的角向谐波，因此取修正 $\chi^{(1)}=f(r)+g(r)\cos 2\varphi$。对形如 $r^p\cos m\varphi$ 的项，有

$$
\Delta^2\bigl(r^p\cos m\varphi\bigr)
=(p^2-m^2)\bigl((p-2)^2-m^2\bigr)r^{p-4}\cos m\varphi.
$$

当 $m=0$ 时，重根 $p=0,2$ 给出 $1$、$\ln(r/R)$、$r^2$、$r^2\ln(r/R)$。常数项不产生应力，后两个径向项不能作为远处应力趋零的修正。当 $m=2$ 时，四个幂次是 $-2,0,2,4$，其中只有 $r^{-2}$ 和 $r^0$ 对应的应力在远处衰减。给定材料列举这一组径向解时漏掉了 $r^0$ 项，而该项正是满足孔边条件所需的独立解。故取

$$
\chi^{(1)}=C\ln\frac r R+\left(D+\frac{G}{r^2}\right)\cos 2\varphi.
$$

写总应力函数为 $\chi=a(r)+b(r)\cos 2\varphi$。用极坐标下的应力函数关系，有

$$
\begin{aligned}
\sigma_{rr}&=\frac{a'}r+\left(\frac{b'}r-\frac{4b}{r^2}\right)\cos 2\varphi,\\
\sigma_{\varphi\varphi}&=a''+b''\cos 2\varphi,\\
\sigma_{r\varphi}&=2\left(\frac{b'}r-\frac{b}{r^2}\right)\sin 2\varphi,
\end{aligned}
\qquad
\begin{aligned}
a(r)&=\frac{T}{4}r^2+C\ln\frac rR,\\
b(r)&=-\frac{T}{4}r^2+D+\frac{G}{r^2}.
\end{aligned}
$$

孔边的法向沿径向，故 $\sigma_{rr}(R,\varphi)=\sigma_{r\varphi}(R,\varphi)=0$。分别令径向应力的常数项、$\cos 2\varphi$ 项和剪应力的 $\sin 2\varphi$ 项为零，得到

$$
\frac T2+\frac C{R^2}=0,\qquad
\frac T2-\frac{4D}{R^2}-\frac{6G}{R^4}=0,\qquad
-\frac T2-\frac{2D}{R^2}-\frac{6G}{R^4}=0.
$$

解得 $C=-TR^2/2$、$D=TR^2/2$、$G=-TR^4/4$，所以

$$
\chi^{(1)}
=\frac{TR^2}{2}\left[
-\ln\frac rR+\left(1-\frac{R^2}{2r^2}\right)\cos 2\varphi
\right].
$$

### 应力分布与孔边应力

令 $q=R^2/r^2$。将系数代回各应力分量，得

$$
\begin{aligned}
\sigma_{rr}
&=\frac T2(1-q)\bigl[1+(1-3q)\cos 2\varphi\bigr],\\
\sigma_{\varphi\varphi}
&=\frac T2\bigl[1+q-(1+3q^2)\cos 2\varphi\bigr],\\
\sigma_{r\varphi}
&=-\frac T2(1+2q-3q^2)\sin 2\varphi.
\end{aligned}
$$

当 $r\to\infty$ 时，$q\to0$，三式恢复单向应力 $\sigma_{xx}=T$ 在极坐标基底中的分量。当 $r=R$ 时，径向应力和剪应力均为零，剩下环向应力

$$
\sigma_{\varphi\varphi}(R,\varphi)=T(1-2\cos 2\varphi).
$$

在 $\varphi=\pm\pi/2$ 处，孔边环向拉应力达到最大值 $3T$，即远处拉应力的三倍。在 $\varphi=0,\pi$ 处，环向应力为 $-T$，是压应力。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The uniform tension of a continuous sheet corresponds to stresses $\sigma^{(0)}_{xx} = T$ , $\sigma^{(0)}_{yy} = \sigma^{(0)}_{xy} = 0$ , where $T$ is the tension force. These in turn correspond to the stress function $\chi^{(0)} = \frac{1}{2} Ty^2 = \frac{1}{2} Tr^2\sin^2\phi = \frac{1}{4} Tr^2(1 - \cos 2\phi)$ . When there is a circular aperture (with the centre as the origin of polar co-ordinates $r, \phi$ ), we seek the stress function in the form $\chi = \chi^{(0)} + \chi^{(1)}, \chi^{(1)} = f(r) + F(r)\cos 2\phi$ . The integral of the biharmonic equation which is independent of $\phi$ is of the form $f(r) = ar^2\log r + br^2 + c\log r$ , and in the integral proportional to $\cos 2\phi$ we have $F(r) = dr^2 + er^4 + g/r^2$ . The constants are determined by the conditions $\sigma^{(1)}_{ik} = 0$ for $r = \infty$ and $\sigma_{rr} = \sigma_{r\phi} = 0$ for $r = R$ . The result is

$$
\chi^ {(1)} = \frac {1}{2} T R ^ {2} \left\{- \log r + \left(1 - \frac {R ^ {2}}{2 r ^ {2}}\right) \cos 2 \phi \right\},
$$

and the stress distribution is given by

$$
\sigma_ {r r} = \frac {1}{2} T \left(1 - \frac {R ^ {2}}{r ^ {2}}\right) \left\{1 + \left(1 - \frac {3 R ^ {2}}{r ^ {2}}\right) \cos 2 \phi \right\},
$$

$$
\sigma_ {\phi \phi} = \frac {1}{2} T \left\{1 + \frac {R ^ {2}}{r ^ {2}} - \left(1 + \frac {3 R ^ {4}}{r ^ {4}}\right) \cos 2 \phi \right\},
$$

$$
\sigma_ {r \phi} = - \frac {1}{2} T \left(1 + \frac {2 R ^ {2}}{r ^ {2}} - \frac {3 R ^ {4}}{r ^ {4}}\right) \sin 2 \phi .
$$

In particular, at the edge of the aperture we have $\sigma_{\phi \phi} = T(1 - 2\cos 2\phi)$ , and for $\phi = \pm \frac{1}{2}\pi$ , $\sigma_{\phi \phi} = 3T$ , i.e. three times the stress at infinity (cf. §7, Problem 12).

---
