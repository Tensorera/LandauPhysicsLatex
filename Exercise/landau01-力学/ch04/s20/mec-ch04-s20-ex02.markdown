## 题面

> [中文第 1 卷 · §20 · 第 2 题 · 原书 PDF 第 72 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch04-ex-s20-problems.tex) / [英文第 1 卷 · §20 · 第 2 题 · 原书 PDF 第 83 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch04-ex-s20-problems.tex)

试求粒子在中心势场 $U(r)=\alpha/r^n$（$n>0$）中的小角度散射微分截面。记入射粒子的质量为 $m_1$，无穷远处的入射速率为 $v_\infty$，碰撞参数为 $\rho$。

## 解答

### 解题思路

先用小角度散射公式求出偏转角与碰撞参数 $\rho$ 的关系。再把入射束中宽度为 $\mathrm d\rho$ 的圆环面积换算到相应的散射立体角内。

### 偏转角与碰撞参数

在小角度近似下，可沿未偏转的直线计算横向冲量。设 $z$ 为沿入射方向的坐标，则 $r=\sqrt{\rho^2+z^2}$，横向力为 $-U'(r)\rho/r$。以朝向碰撞参数增大的方向为正，横向冲量除以入射动量 $m_1v_\infty$，得到带符号的偏转角 $\theta_{\mathrm s}$。利用 $\mathrm dt=\mathrm dz/v_\infty$ 及轨道关于 $z=0$ 的对称性，有

$$
\theta_{\mathrm s}\simeq
-\frac{2\rho}{m_1v_\infty^2}
\int_\rho^\infty\frac{U'(r)}{\sqrt{r^2-\rho^2}}\,\mathrm dr
=
\frac{2\rho\alpha n}{m_1v_\infty^2}
\int_\rho^\infty
\frac{\mathrm dr}{r^{n+1}\sqrt{r^2-\rho^2}}.
$$

两个 $v_\infty$ 因子分别来自动量和积分中的时间换元，因此首式分母为 $m_1v_\infty^2$。令 $u=\rho^2/r^2$，积分变为

$$
\begin{aligned}
\int_\rho^\infty
\frac{\mathrm dr}{r^{n+1}\sqrt{r^2-\rho^2}}
&=\frac{1}{2\rho^{n+1}}\int_0^1
u^{(n-1)/2}(1-u)^{-1/2}\,\mathrm du\\
&=\frac{1}{2\rho^{n+1}}
\frac{\Gamma((n+1)/2)\Gamma(1/2)}
{\Gamma((n+2)/2)}.
\end{aligned}
$$

用 $\Gamma(1/2)=\sqrt{\pi}$ 及 $\Gamma((n+2)/2)=(n/2)\Gamma(n/2)$，得到物理散射角 $\theta_1=|\theta_{\mathrm s}|$ 的首阶结果

$$
\theta_1\simeq\frac{C_n}{\rho^n},
\qquad
C_n=\frac{2\sqrt{\pi}\,\Gamma((n+1)/2)}{\Gamma(n/2)}
\frac{|\alpha|}{m_1v_\infty^2}.
$$

吸引势和排斥势的偏转方向相反，所以用非负散射角表示截面时，系数中应取 $|\alpha|$。若在两体问题的质心系中计算，则以约化质量 $\mu=m_1m_2/(m_1+m_2)$ 代入偏转公式，求得相对运动的偏转角 $\chi$。对初始静止的靶粒子 $m_2$，小角度下有 $\theta_1\simeq m_2\chi/(m_1+m_2)$，换算后仍得到上述实验室系结果。

### 微分截面

绕入射方向的轴对称性给出 $\mathrm d\sigma=2\pi\rho|\mathrm d\rho|$ 和 $\mathrm d\Omega_1=2\pi\sin\theta_1\,\mathrm d\theta_1$。由 $\rho=(C_n/\theta_1)^{1/n}$ 可得

$$
\left|\frac{\mathrm d\rho}{\mathrm d\theta_1}\right|
=\frac{\rho}{n\theta_1}.
$$

在 $\theta_1\ll1$ 时取 $\sin\theta_1\simeq\theta_1$，于是

$$
\boxed{
\frac{\mathrm d\sigma}{\mathrm d\Omega_1}
\simeq
\frac{1}{n}
\left[
\frac{2\sqrt{\pi}\,\Gamma((n+1)/2)}{\Gamma(n/2)}
\frac{|\alpha|}{m_1v_\infty^2}
\right]^{2/n}
\theta_1^{-2-2/n}.
}
$$

$C_n$ 的量纲为长度的 $n$ 次方，因此微分截面具有面积量纲。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. From (20.3) we have

$$
\theta_ {1} = \frac {2 \rho x n}{m _ {1} v _ {\infty} ^ {3}} \int_ {\rho} ^ {\infty} \frac {\mathrm{d} r}{r ^ {n + 1} \sqrt {(r ^ {2} - \rho^ {2})}}.
$$

The substitution $\rho^2 / r^2 = u$ converts the integral to a beta function, which can be expressed in terms of gamma functions:

$$
\theta_ {1} = \frac {2 \pi \sqrt {\pi}}{m _ {1} v _ {x} ^ {2} \rho^ {n}} \cdot \frac {\Gamma (\frac {1}{2} n + \frac {1}{2})}{\Gamma (\frac {1}{2} n)}.
$$

Expressing $\rho$ in terms of $\theta_{1}$ and substituting in (20.4), we obtain

$$
d \sigma = \frac {1}{n} \left[ \frac {2 \sqrt {\pi} \Gamma (\frac {1}{2} n + \frac {1}{2})}{\Gamma (\frac {1}{2} n)} \cdot \frac {\alpha}{m _ {1} v _ {\infty} ^ {2}} \right] ^ {2 / n} \theta_ {1} ^ {- 2 - 2 / n} d o _ {1}.
$$

Original footnotes

† If the above derivation is applied in the C system, the expression obtained for $\chi$ is the same with $m$ in place of $m_1$, in accordance with the fact that the small angles $\theta_1$ and $\chi$ are related by (see (17.4)) $\theta_1=m_2\chi/(m_1+m_2)$.

[Source: Mechanics, §20, Problem 2, English PDF pp. 83–84.]

---
