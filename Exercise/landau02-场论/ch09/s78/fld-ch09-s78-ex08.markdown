## 题面

> [中文第 2 卷 · §78 · 第 8 题 · 原书 PDF 第 258 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s78-problems.tex) / [英文第 2 卷 · §78 · 第 9 题 · 原书 PDF 第 232 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s78-problems.tex)

求线偏振波被一个带电振子散射的有效截面，计入辐射阻尼。振子由质量为 $m$、电量为 $e$ 的电荷组成，电荷在弹性回复力作用下作小振动，自由振动角频率为 $\omega_0$。采用高斯单位制。

## 解答

### 解题思路

先求电荷对入射电场的稳态受迫响应，因为电偶极辐射功率取决于电荷的加速度。辐射反作用含位移的三阶时间导数，它给谐振响应的分母提供虚部，使共振处的截面有限。

### 含辐射阻尼的受迫振动

设电荷相对平衡位置的位移为 $\boldsymbol r$，入射电场为 $\operatorname{Re}(\boldsymbol E_0 e^{-\mathrm i\omega t})$，其中 $\boldsymbol E_0$ 沿固定的偏振方向。以下用复数求解，实际位移取实部。在非相对论的电偶极近似下，

$$
\ddot{\boldsymbol r}+\omega_0^2\boldsymbol r
=\frac{e}{m}\boldsymbol E_0 e^{-\mathrm i\omega t}
+\tau_{\mathrm r}\frac{\mathrm d^3\boldsymbol r}{\mathrm dt^3},
\qquad
\tau_{\mathrm r}=\frac{2e^2}{3mc^3}.
$$

给定文本中，英文运动方程的辐射反作用项和中英近似代换式都出现了导数点漏写。$\tau_{\mathrm r}$ 具有时间量纲，乘位移的三阶导数才得到加速度。对周期运动，$\dot{\boldsymbol r}\cdot\mathrm d^3\boldsymbol r/\mathrm dt^3$ 的周期平均等于 $-\overline{|\ddot{\boldsymbol r}|^2}$，也验证了该项的符号对应能量耗散。

令 $\boldsymbol r=\boldsymbol R e^{-\mathrm i\omega t}$。三阶导数给出因子 $\mathrm i\omega^3$，因此按入射频率振荡的稳态解满足

$$
\left(\omega_0^2-\omega^2-\mathrm i\tau_{\mathrm r}\omega^3\right)
\boldsymbol R=\frac{e}{m}\boldsymbol E_0.
$$

对于弱阻尼 $\tau_{\mathrm r}\omega_0\ll 1$，在共振附近可在阻尼项中取 $\omega^2\simeq\omega_0^2$。这就是时域中用 $\mathrm d^3\boldsymbol r/\mathrm dt^3\simeq-\omega_0^2\dot{\boldsymbol r}$ 的近似。定义 $\gamma=\tau_{\mathrm r}\omega_0^2$，得到

$$
\boldsymbol R\simeq
\frac{e\boldsymbol E_0/m}{\omega_0^2-\omega^2-\mathrm i\omega\gamma}.
$$

### 由偶极辐射求截面

电偶极矩为 $\boldsymbol d=e\boldsymbol r$，故 $\overline{|\ddot{\boldsymbol d}|^2}=e^2\omega^4|\boldsymbol R|^2/2$。散射总功率和入射平均能流密度分别为

$$
\overline P_{\mathrm{sc}}
=\frac{2}{3c^3}\overline{|\ddot{\boldsymbol d}|^2}
=\frac{e^2\omega^4}{3c^3}|\boldsymbol R|^2,
\qquad
\overline W=\frac{c|\boldsymbol E_0|^2}{8\pi}.
$$

两者相除即得总散射截面。在三阶辐射反作用方程所给出的谐波响应下，

$$
\sigma=\frac{8\pi}{3}
\left(\frac{e^2}{mc^2}\right)^2
\frac{\omega^4}{(\omega_0^2-\omega^2)^2+\tau_{\mathrm r}^2\omega^6}.
$$

在弱阻尼的共振区，这化为题给解法采用的形式

$$
\boxed{
\sigma\simeq\frac{8\pi}{3}
\left(\frac{e^2}{mc^2}\right)^2
\frac{\omega^4}{(\omega_0^2-\omega^2)^2+\omega^2\gamma^2}
},
\qquad
\gamma=\frac{2e^2\omega_0^2}{3mc^3}.
$$

英文末式中的 $(\omega^2-\omega^2)^2$ 漏掉了第一个频率的下标 $0$。这一项来自受迫响应分母的实部。远离共振且阻尼项相对失谐项可以忽略时，截面恢复无阻尼结果，低频时随 $\omega^4$ 衰减。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: We write the equation of motion of the charge in the incident field in the form

$$
\ddot {\mathbf {r}} + \omega_ {0} ^ {2} \mathbf {r} = \frac {e}{m} \mathbf {E} _ {0} e ^ {- i \omega t} + \frac {2 e ^ {2}}{3 m c ^ {3}} \ddot {\mathbf {r}}.
$$

In the damping force, we can substitute approximately $\ddot{r} = -\omega_{0}^{2}\dot{r}$ ; then we find

$$
\ddot {\mathbf {r}} + \gamma \dot {\mathbf {r}} + \omega \mathbf {r} _ {0} ^ {2} = \frac {e}{m} \mathbf {E} _ {0} e ^ {- i \omega t},
$$

where $\gamma = (2e^{2} / 3mc^{3})\omega_{0}^{2}$ . From this we obtain

$$
\mathbf {r} = \frac {e}{m} \mathbf {E} _ {0} \frac {e ^ {- i \omega t}}{\omega_ {0} ^ {2} - \omega^ {2} - i \omega \gamma}.
$$

The effective cross-section is

$$
\sigma = \frac {8 \pi}{3} \left(\frac {e ^ {2}}{m c ^ {2}}\right) ^ {2} \frac {\omega^ {4}}{(\omega^ {2} - \omega^ {2}) ^ {2} + \omega^ {2} \gamma^ {2}}.
$$

[Source: The Classical Theory of Fields, §78, Problem 9, English PDF p. 232.]

---
