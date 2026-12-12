## 题面

> [中文第 6 卷 · §77 · 第 5 题 · 原书 PDF 第 352 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s77-problems.tex) / [英文第 6 卷 · §77 · 第 5 题 · 原书 PDF 第 308 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s77-problems.tex)

一根管道的一端由按给定方式振动的薄膜覆盖，另一端开口。以薄膜处为 $x=0$，沿管轴指向开口，管长为 $l$。横截面积按指数规律 $S(x)=S_0e^{\alpha x}$ 变化。沿用前题的一维声场和近似零开口声压条件，求管道开口端的声辐射及声放大系数。用 $p$ 表示声压。

## 解答

### 解题思路

指数截面积会在声压方程中产生一阶导数项。提出因子 $e^{-\alpha x/2}$ 消去这一项，再按照剩余方程的系数正负选取满足开口边界条件的解。

### 声压分布与体积流率

设气体的声速为 $c$、平衡密度为 $\rho$，薄膜振动的角频率为 $\omega$，波数为 $k=\omega/c$。取时间因子 $e^{-i\omega t}$，以 $P(x)$ 和 $v(x)$ 分别表示声压和轴向速度的复振幅，薄膜速度的复振幅为 $u$。一维声学方程给出

$$
P''+\frac{S'}{S}P'+k^2P=0,\qquad
v=\frac{P'}{i\omega\rho}.
$$

代入 $S'/S=\alpha$，令 $P=e^{-\alpha x/2}Y$，得到

$$
Y''+\left(k^2-\frac{\alpha^2}{4}\right)Y=0.
$$

写成 $P(x)=B e^{-\alpha x/2}f(l-x)$，其中 $f(0)=0$、$f'(0)=1$。这样开口条件 $P(l)=0$ 自动满足。两端的声压梯度为

$$
P'(0)=-B\left[f'(l)+\frac{\alpha}{2}f(l)\right],
\qquad
P'(l)=-B e^{-\alpha l/2}.
$$

由 $v(0)=u$，可求出开口速度与薄膜速度之比。进一步乘以截面积比 $S(l)/S_0=e^{\alpha l}$，得到体积流率之比和放大系数

$$
\frac{S(l)v(l)}{S_0u}
=\frac{e^{\alpha l/2}}{f'(l)+\frac{\alpha}{2}f(l)},
\qquad
A=\frac{|S(l)v(l)|^2}{|S_0u|^2}
=\frac{e^{\alpha l}}{\left[f'(l)+\frac{\alpha}{2}f(l)\right]^2}.
$$

功率比中截面积取平方，因为紧凑管口的辐射声压正比于体积流率 $S(l)v(l)$。在前题的无界外部气体近似下，辐射功率为

$$
\overline{\mathcal P}_{\mathrm{rad}}
=\frac{\rho\omega^2}{8\pi c}|S_0u|^2A.
$$

### 三种频率范围

当 $k>|\alpha|/2$ 时，令 $m=\sqrt{k^2-\alpha^2/4}$。取 $f(s)=\sin(ms)/m$，得到

$$
\boxed{
A=\frac{e^{\alpha l}}
{\left(\cos ml+\frac{\alpha}{2m}\sin ml\right)^2}.
}
$$

当 $k<|\alpha|/2$ 时，令 $m'=\sqrt{\alpha^2/4-k^2}$。取 $f(s)=\sinh(m's)/m'$，得到

$$
\boxed{
A=\frac{e^{\alpha l}}
{\left(\cosh m'l+\frac{\alpha}{2m'}\sinh m'l\right)^2}.
}
$$

当 $k=|\alpha|/2$ 时，$Y''=0$，取 $f(s)=s$，所以

$$
\boxed{
A=\frac{e^{\alpha l}}{(1+\alpha l/2)^2}.
}
$$

题面未限制 $\alpha$ 的符号。频率分界由 $k^2-\alpha^2/4$ 决定，故一般写成 $|\alpha|/2$。管道沿传播方向扩张时，$\alpha>0$，分界即为 $\alpha/2$。取 $\alpha=0$，正频率的结果化为柱形管道的 $A=1/\cos^2 kl$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Equation (77.4) becomes $\partial^2 p / \partial x^2 +\alpha \partial p / \partial x + k^2 p = 0$ , whence

$$
p = e ^ {- \frac {1}{2} a x} (a e ^ {i m x} + b e ^ {- i m x}) e ^ {- i \omega t},
$$

with $m = \sqrt{(k^2 - \frac{1}{4}\alpha^2)}$ . Determining $a$ and $b$ from the conditions $v = u$ for $x = 0$ and $p = 0$ for $x = l$ , we find the amplification coefficient.

$$
A = \frac {S _ {0} ^ {2} e ^ {2 \alpha l} \overline {{| v _ {0} | ^ {2}}}}{S _ {0} ^ {2} | u | ^ {2}} = \frac {e ^ {\alpha l}}{\left[ \frac {1}{2} (\alpha / m) \sin m l + \cos m l \right] ^ {2}}
$$

for $k > \frac{1}{2}\alpha$ and

$$
A = \frac {e ^ {\alpha l}}{\left[ \frac {1}{2} (\alpha / m ^ {\prime}) \sinh m ^ {\prime} l + \cosh m ^ {\prime} l \right] ^ {2}}, \quad m ^ {\prime} = \sqrt {(\frac {1}{4} \alpha^ {2} - k ^ {2})},
$$

for $k < \frac{1}{2}\alpha$ .

---
