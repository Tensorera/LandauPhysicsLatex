## 题面

> [中文第 1 卷 · §29 · 第 1 题 · 原书 PDF 第 108 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch05-ex-s29-problems.tex) / [英文第 1 卷 · §29 · 第 1 题 · 原书 PDF 第 119 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch05-ex-s29-problems.tex)

对受简谐外力 $f\cos\gamma t$ 驱动的弱非线性振子，求 $\gamma\simeq3\omega_0$ 附近的共振振幅关系 $b(\varepsilon)$。其中 $\omega_0$ 是线性固有角频率，$\varepsilon=\gamma-3\omega_0$，$b$ 是角频率为 $\gamma/3$ 的振动分量的振幅。

振子质量为 $m$，线性阻尼系数在单位质量的运动方程中为 $2\lambda$，回复项为 $\omega_0^2x+\alpha x^2+\beta x^3$。

## 解答

### 解题思路

先求外力在 $\gamma$ 处直接激起的响应，再看它与两个 $\gamma/3$ 分量的乘积能否产生同频项。这个同频项的大小正比于 $b^2$，要同时平衡阻尼和非线性失谐，才能得到非零的分频振幅。

### 提取分频驱动项

运动方程为
$$
\ddot x+2\lambda\dot x+\omega_0^2x+\alpha x^2+\beta x^3
=\frac fm\cos\gamma t.
$$
令 $\Omega=\gamma/3=\omega_0+\varepsilon/3$。在弱阻尼、小失谐的近似下，外力直接激起的分量为
$$
x^{(1)}\simeq\frac{f}{m(\omega_0^2-\gamma^2)}\cos\gamma t
\simeq-\frac{f}{8m\omega_0^2}\cos3\Omega t.
$$
设所求分频分量为 $y=b\cos(\Omega t+\delta)$。频率锁定要求 $\gamma=3\Omega$，所以 $\Omega-\omega_0=\varepsilon/3$。英文材料中个别位置的 $\varepsilon/2$ 与这个三倍频关系不符。

按题给解法的截断，保留右端的三次混频项 $-3\beta x^{(1)}y^2$。由
$$
\cos3\Omega t\,\cos^2(\Omega t+\delta)
=\frac12\cos3\Omega t+
\frac14\cos(5\Omega t+2\delta)+
\frac14\cos(\Omega t-2\delta)
$$
可提取出与 $y$ 同频的驱动项
$$
C b^2\cos(\Omega t-2\delta),\qquad
C=\frac{3\beta f}{32m\omega_0^2}.
$$

### 非线性频移与振幅方程

记自由振动的最低阶振幅频移为 $\omega(b)-\omega_0=\kappa b^2$。为求 $\kappa$，令 $\theta=\Omega t+\delta$。二次回复项 $\alpha b^2\cos^2\theta$ 产生的常量和二次谐波位移为
$$
y_2=-\frac{\alpha b^2}{2\omega_0^2}+
\frac{\alpha b^2}{6\omega_0^2}\cos2\theta.
$$
它通过 $2\alpha b\cos\theta\,y_2$ 给基频系数贡献 $-5\alpha^2 b^3/(6\omega_0^2)$，三次项 $\beta b^3\cos^3\theta$ 则贡献 $3\beta b^3/4$。将两者之和与线性失谐项 $-2\omega_0(\omega(b)-\omega_0)b$ 平衡，得到
$$
\kappa=\frac{3\beta}{8\omega_0}-\frac{5\alpha^2}{12\omega_0^3}.
$$

令 $\Delta=\varepsilon/3$，$G=C/(2\omega_0)$。因为驱动项的相位为 $\theta-3\delta$，分取 $\cos\theta$ 和 $\sin\theta$ 系数，得到
$$
-(\Delta-\kappa b^2)b=G b^2\cos3\delta,\qquad
-\lambda b=G b^2\sin3\delta.
$$
两式平方相加，消去相位，
$$
\boxed{b^2\bigl[(\varepsilon/3-\kappa b^2)^2+\lambda^2\bigr]=A b^4,
\qquad A=G^2=\frac{9\beta^2 f^2}{2^{12}m^2\omega_0^6}.}
$$
对 $b\ne0$，令 $u=b^2$，约去一个 $u$ 并整理为
$$
\kappa^2u^2-(2\kappa\Delta+A)u+\Delta^2+\lambda^2=0.
$$
所以 $b=0$ 始终是一个解。若 $\kappa\ne0$，非零解由下式给出，根号内须非负，且只取 $u>0$：
$$
\boxed{b^2=u_\pm
=\frac{\Delta}{\kappa}+\frac{A}{2\kappa^2}
\pm\frac{1}{|\kappa|}
\sqrt{\frac{\Delta A}{\kappa}+\frac{A^2}{4\kappa^2}-\lambda^2}.}
$$
若 $\kappa=0$ 且 $A>0$，在同一截断下直接得到 $b^2=(\Delta^2+\lambda^2)/A$。

### 图 34 的折返点与稳定性

图 34 对应 $\kappa>0$。取 $A>0$、$\lambda>0$，根号为零时两条非零分支相接，折返点 $A$ 的坐标为
$$
\boxed{\varepsilon_k=\frac{3(4\kappa^2\lambda^2-A^2)}{4\kappa A},
\qquad b_k^2=\frac{4\kappa^2\lambda^2+A^2}{4\kappa^2 A}.}
$$
在 $\varepsilon>\varepsilon_k$ 时有两条非零分支。要判别它们的稳定性，让 $b,\delta$ 随时间缓慢变化。在基频系数中保留 $-2\Omega\dot b\sin\theta$ 和 $-2\Omega b\dot\delta\cos\theta$，用 $\Omega\simeq\omega_0$，得到
$$
\dot b=-\lambda b-Gb^2\sin3\delta,\qquad
\dot\delta=-\Delta+\kappa b^2-Gb\cos3\delta.
$$
在非零定常解处，用前面的相位平衡式化简线性化矩阵 $J$，得
$$
\operatorname{tr}J=-2\lambda,\qquad
\det J=3u\bigl[2\kappa(\kappa u-\Delta)-A\bigr].
$$
对 $u_\pm$，行列式方括号分别等于根号内平方根的 $\pm2|\kappa|$ 倍。因此上支 $u_+$ 稳定，对应图 34 的分支 $AB$，并且在该支上 $b>b_k$。下支 $u_-$ 是鞍点。折返点上行列式为零，两条分支合并。$b=0$ 附近有 $\dot b=-\lambda b+O(b^2)$，所以直接受迫的振动对微小分频扰动稳定。要进入稳定的分频振动状态，需要有限的初始扰动。

这些结果用于 $|\varepsilon|\ll\omega_0$、$\lambda\ll\omega_0$、$|\kappa|b^2\ll\omega_0$ 的范围。对 $\kappa>0$，条件
$$
\frac{\lambda^2}{\omega_0}\ll\frac{A}{\kappa}\ll\omega_0
$$
使折返点处的 $|\varepsilon_k|$ 和 $\kappa b_k^2$ 都远小于 $\omega_0$。

### 截断所采用的近似

上面重现了题给解法保留的直接三次混频项。若对原运动方程按位移统一保留到三次阶，二次回复项经非共振谐波产生的混频，以及外力引起的频移，也会进入平衡式。令 $d=-f/(8m\omega_0^2)$，则直接受迫分量为 $d\cos3\Omega t$。二次项产生的混合谐波为
$$
\frac{\alpha db}{3\omega_0^2}\cos(2\Omega t-\delta)
+\frac{\alpha db}{15\omega_0^2}\cos(4\Omega t+\delta),
$$
因为它们对应的线性失谐因子分别为 $-3\omega_0^2$ 和 $-15\omega_0^2$。把这些谐波、$y_2$ 以及由 $d^2\cos^2 3\Omega t$ 产生的常量 $-\alpha d^2/(2\omega_0^2)$ 代回二次项，提取基频，与直接三次项合并，得到
$$
\begin{aligned}
C_{\mathrm{full}}&=-d\left(\frac{3\beta}{4}+\frac{\alpha^2}{2\omega_0^2}\right),\\
\Delta_{\mathrm{full}}&=\frac{\varepsilon}{3}
-\frac{d^2}{2\omega_0}
  \left(\frac{3\beta}{2}-\frac{3\alpha^2}{5\omega_0^2}\right).
\end{aligned}
$$
第一式乘以 $b^2\cos(\Omega t-2\delta)$，给出合计的分频驱动。第二式扣除了与 $d^2b\cos(\Omega t+\delta)$ 对应的频移。若这些修正在所用参数下不可忽略，振幅方程仍有相同形式，其中 $\Delta$ 取 $\Delta_{\mathrm{full}}$，$A$ 取 $C_{\mathrm{full}}^2/(4\omega_0^2)$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In the first approximation, $x^{(1)} = -(f/8m\omega_{0}^{2}) \cos(3\omega_{0}+\epsilon)t$ . For the second approximation $x^{(2)}$ we have from (29.1) the equation

$$
\ddot {x} ^ {(2)} + 2 \lambda \dot {x} ^ {(2)} + \omega_ {0} ^ {2} x ^ {(2)} + \alpha x ^ {(2) 2} + \beta x ^ {(2) 3} = - 3 \beta x ^ {(1)} x ^ {(2) 2},
$$

where only the term which gives the required resonance has been retained on the right-hand side. Putting $x^{(2)} = b \cos[(\omega_0 + \frac{1}{2}\epsilon)t + \delta]$ and taking the resonance term out of the product of three cosines, we obtain on the right-hand side the expression

$$
(3 \beta b ^ {2} f / 3 2 m \omega_ {0} ^ {2}) \cos [ (\omega_ {0} + \frac {1}{3} \epsilon) t - 2 \delta ].
$$

Hence it is evident that $b(\epsilon)$ is obtained by replacing $f$ by $3\beta b^2 f / 32\omega v^2$ , and $\epsilon$ by $\frac{1}{2}\epsilon$ , in (29.4):

$$
b ^ {2} [ (\frac {1}{3} \epsilon - \kappa b ^ {2}) ^ {2} + \lambda^ {2} ] = (9 \beta^ {2} f ^ {2} / 2 ^ {1 2} m ^ {2} \omega_ {0} ^ {6}) b ^ {4} \equiv A b ^ {4}.
$$

The roots of this equation are

$$
b = 0, \quad b ^ {2} = \frac {\epsilon}{3 \kappa} + \frac {A}{2 \kappa^ {2}} \pm \frac {1}{\kappa} \sqrt {\left(\frac {\epsilon A}{3 \kappa} + \frac {A ^ {2}}{4 \kappa^ {2}} - \lambda^ {2}\right)}.
$$

Fig. 34 shows a graph of the function $b(\epsilon)$ for $\kappa > 0$ . Only the value $b = 0$ (the $\epsilon$ -axis) and the branch $AB$ corresponds to stability. The point $A$ corresponds to $\epsilon_k = 3(4\kappa^2\lambda^2 - A^2)/4\kappa A$ ,

$b_{k}^{2}=(4\kappa^{2}\lambda^{2}+A^{2})/4\kappa^{2}A$ . Oscillations exist only for $\epsilon>\epsilon_{k}$ , and then $b>b_{k}$ . Since the state b=0 is always stable, an initial “push” is necessary in order to excite oscillations.

The formulae given above are valid only for small $\epsilon$ . This condition is satisfied if $\lambda$ is small and also the amplitude of the force is such that $\kappa \lambda^2 / \omega_0 \leqslant A \leqslant \kappa \omega_0$ .

Fig. 34 [English PDF p. 120]

[Source: Mechanics, §29, Problem 1, English PDF pp. 119–120.]

---
