## 题面

> [中文第 2 卷 · §70 · 第 2 题 · 原书 PDF 第 222 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s70-problems.tex) / [英文第 2 卷 · §70 · 第 2 题 · 原书 PDF 第 198 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s70-problems.tex)

求两个带电粒子在一次库仑散射中放出的总辐射能量 $\Delta\mathcal E$，分别考虑相吸和相斥，并求相斥电荷正碰时的结果。沿用第 1 题的质心系和高斯单位制，在非相对论电偶极近似下，按忽略辐射损失时的库仑轨道计算。

## 解答

### 解题思路

总辐射能量是瞬时功率 $I\propto r^{-4}$ 沿整条散射轨道的时间积分。对有碰撞参数的双曲线，用角动量守恒把它化为对轨道角的积分；对相斥正碰，直接用径向速度换元可求出有限的极限。

### 双曲线轨道与积分限

记 $\mu=m_1m_2/(m_1+m_2)$、$q=e_1/m_1-e_2/m_2$、$\alpha=|e_1e_2|>0$。令 $s=+1$ 表示相吸，$s=-1$ 表示相斥，势能统一写为 $U=-s\alpha/r$。下文分母和散射角公式中的 $\alpha$ 均取正的库仑耦合强度。这也解释了英文材料为何在相吸公式的分母中写 $|\alpha|$。

设 $v_0$ 为无穷远处的相对速率，$\rho$ 为碰撞参数。对 $\rho>0$，角动量大小 $M=\mu v_0\rho$，轨道能量为 $\mu v_0^2/2$。取最近点为 $\varphi=0$，双曲线可写成

$$
\frac1r=\frac{s+\varepsilon\cos\varphi}{p},\qquad
p=\frac{M^2}{\mu\alpha},\qquad
\varepsilon=\sqrt{1+\frac{M^2v_0^2}{\alpha^2}}.
$$

无穷远处 $1/r=0$，所以入射和出射的极角为 $-\varphi_0$ 和 $\varphi_0$，满足 $\cos\varphi_0=-s/\varepsilon$。入射速度指向中心一侧，出射速度沿远离中心的一侧，故两速度方向的夹角为 $\chi=|\pi-2\varphi_0|$。于是

$$
2\varphi_0=\pi+s\chi,\qquad
\sin\frac{\chi}{2}=\frac1{\varepsilon},\qquad
\cot\frac{\chi}{2}=\sqrt{\varepsilon^2-1}
=\frac{\mu v_0^2\rho}{\alpha}.
$$

### 相吸与相斥的总辐射

两类轨道的库仑加速度大小都是 $\alpha/(\mu r^2)$，因此 $I=2\alpha^2q^2/(3c^3r^4)$。用 $\mathrm dt=\mu r^2\,\mathrm d\varphi/M$ 得

$$
\Delta\mathcal E
=\frac{2\alpha^2q^2\mu}{3c^3Mp^2}
\int_{-\varphi_0}^{\varphi_0}(s+\varepsilon\cos\varphi)^2\,\mathrm d\varphi.
$$

展开平方，并在最后一步使用 $\varepsilon\cos\varphi_0=-s$，得到

$$
\begin{aligned}
\int_{-\varphi_0}^{\varphi_0}(s+\varepsilon\cos\varphi)^2\,\mathrm d\varphi
&=(2+\varepsilon^2)\varphi_0+
4s\varepsilon\sin\varphi_0+\frac{\varepsilon^2}{2}\sin2\varphi_0\\
&=(2+\varepsilon^2)\varphi_0+3s\varepsilon\sin\varphi_0.
\end{aligned}
$$

令 $h=\tan(\chi/2)$，则 $M=\alpha/(v_0h)$、$\varepsilon^2=1+h^{-2}$、$\varepsilon\sin\varphi_0=h^{-1}$。代回得到相吸时

$$
\boxed{\Delta\mathcal E_{\rm 吸}
=\frac{\mu^3v_0^5q^2}{3c^3\alpha}h^3
\left[(\pi+\chi)(1+3h^2)+6h\right],}
$$

相斥时

$$
\boxed{\Delta\mathcal E_{\rm 斥}
=\frac{\mu^3v_0^5q^2}{3c^3\alpha}h^3
\left[(\pi-\chi)(1+3h^2)-6h\right].}
$$

### 相斥正碰

当 $\rho=0$ 时，角动量为零，相对运动沿径向往返。设 $b=2\alpha/(\mu v_0^2)$，能量守恒给出最近距离 $b$ 和径向速率 $v_0\sqrt{1-b/r}$。入射与出射各贡献一次相同的积分，故

$$
\Delta\mathcal E_{\rm 正碰}
=\frac{4\alpha^2q^2}{3c^3v_0}
\int_b^\infty\frac{\mathrm dr}{r^4\sqrt{1-b/r}}.
$$

令 $u=\sqrt{1-b/r}$，则积分为 $2b^{-3}\int_0^1(1-u^2)^2\,\mathrm du=16/(15b^3)$。因此

$$
\boxed{\Delta\mathcal E_{\rm 正碰}
=\frac{8\mu^3v_0^5}{45c^3\alpha}
\left(\frac{e_1}{m_1}-\frac{e_2}{m_2}\right)^2.}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: In the case of attraction the trajectory is the hyperbola (70.11) and in the case of repulsion, (70.23). The angle between the asymptotes of the hyperbola and its axis is $\phi_{0}$ , determined from $\pm\cos\phi_{0}=1/\varepsilon$ , and the angle of deflection of the particles (in the system of coordinates in which the center of mass is at rest) is $\chi=|\pi-2\phi_{0}|$ . The calculation proceeds the same as in Problem

1 (the integral over $\phi$ is taken between the limits $-\phi_0$ and $+\phi_0$ ). The result for the case of attraction is

$$
\Delta \mathcal {E} = \frac {\mu^ {3} v _ {0} ^ {5}}{3 c ^ {3} | \alpha |} \tan^ {3} \frac {\chi}{2} \left\{(\pi + \chi) \left(1 + 3 \tan^ {2} \frac {\chi}{2}\right) + 6 \tan \frac {\chi}{2} \right\} \left(\frac {e _ {1}}{m _ {1}} - \frac {e _ {2}}{m _ {2}}\right) ^ {2},
$$

and for the case of repulsion:

$$
\Delta \mathcal {E} = \frac {\mu^ {3} v _ {0} ^ {5}}{3 c ^ {3} \alpha} \tan^ {3} \frac {\chi}{2} \left\{(\pi - \chi) \left(1 + 3 \tan^ {2} \frac {\chi}{2}\right) - 6 \tan \frac {\chi}{2} \right\} \left(\frac {e _ {1}}{m _ {1}} - \frac {e _ {2}}{m _ {2}}\right) ^ {2}.
$$

In both, $\chi$ is understood to be a positive angle, determined from the relation

$$
\cot \frac {\chi}{2} = \frac {\mu v _ {0} ^ {2} \varrho}{\alpha}.
$$

Thus for a head-on collision $(\varrho \rightarrow 0, \chi \rightarrow \pi)$ of charges repelling each other:

$$
\Delta \mathcal {E} = \frac {8 \mu^ {3} v _ {0} ^ {5}}{4 5 c ^ {3} \alpha} \left(\frac {e _ {1}}{m _ {1}} - \frac {e _ {2}}{m _ {2}}\right) ^ {2}.
$$

[Source: The Classical Theory of Fields, §70, Problem 2, English PDF pp. 198–199.]

---
