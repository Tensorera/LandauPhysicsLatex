## 题面

> [中文第 2 卷 · §21 · 第 1 题 · 原书 PDF 第 75 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch03-ex-s21-problems.tex) / [英文第 2 卷 · §21 · 第 1 题 · 原书 PDF 第 67 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch03-ex-s21-problems.tex)

将一个带电的各向同性空间谐振子置于均匀恒定的磁场中。无磁场时，振子沿各方向的小振动本征角频率均为 $\omega_0$。求加上磁场后的各本征角频率。采用高斯单位制。

## 解答

### 解题思路

沿磁场方向的振动直接由回复力决定。垂直于磁场的两个分量通过速度耦合，把它们合成一个复坐标，就能直接求出两种圆偏振模。

### 纵向和横向的本征频率

令 $\mathbf H=H\hat{\mathbf z}$，设振子的质量为 $m$、电荷为 $e$，记带符号的回旋参数 $\Omega=eH/(mc)$。小振动的线性近似中，$m\ddot{\mathbf r}=-m\omega_0^2\mathbf r+(e/c)\dot{\mathbf r}\times\mathbf H$，故
$$
\ddot x+\omega_0^2x=\Omega\dot y,\qquad
\ddot y+\omega_0^2y=-\Omega\dot x,\qquad
\ddot z+\omega_0^2z=0.
$$
由第三式，纵向角频率为 $\omega_z=\omega_0$。

定义 $\xi=x+\mathrm i y$。将第二式乘 $\mathrm i$ 后与第一式相加，得到
$$
\ddot\xi+\omega_0^2\xi=-\mathrm i\Omega\dot\xi.
$$
中文材料在回复项 $\omega_0^2\xi$ 上多写了一点，英文材料则在同一个复坐标上混用了两个符号。回复力与位移成正比，磁力项才含一阶时间导数。

令 $\xi\propto e^{-\mathrm i\lambda t}$，则 $\lambda^2-\Omega\lambda-\omega_0^2=0$，两根为
$$
\lambda=\frac{\Omega}{2}\pm\sqrt{\omega_0^2+\frac{\Omega^2}{4}}.
$$
两根异号，表示横向平面内两个旋向相反的圆振动。取各根的绝对值，两种正角频率可写成
$$
\boxed{\omega_\pm=\sqrt{\omega_0^2+\frac14\left(\frac{eH}{mc}\right)^2}
\ \pm\frac{eH}{2mc}.}
$$
改变电荷符号会交换两种旋向所对应的频率。弱场 $|\Omega|\ll\omega_0$ 时，对磁场保留到一阶，$\omega_\pm\simeq\omega_0\pm eH/(2mc)$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The equations of forced vibration of the oscillator in a magnetic field (directed along the z axis) are:

$$
\ddot {x} + \omega_ {0} ^ {2} x = \frac {e H}{m c} \dot {y}, \quad \ddot {y} + \omega_ {0} ^ {2} y = - \frac {e H}{m c} \dot {x}, \quad \ddot {z} + \omega_ {0} ^ {2} z = 0.
$$

Multiplying the second equation by $i$ and combining with the first, we find

$$
\ddot {\zeta} + \omega_ {0} ^ {2} \zeta = - i \frac {e H}{m c} \dot {\xi},
$$

where $\zeta = x + iy$ . From this we find that the frequency of vibration of the oscillator in a plane perpendicular to the field is

$$
\omega = \sqrt {\omega_ {0} ^ {2} + \frac {1}{4} \left(\frac {e H}{m c}\right) ^ {2}} \pm \frac {e H}{2 m c}.
$$

If the field $H$ is weak, this formula goes over into

$$
\omega = \omega_ {0} \pm e H / 2 m c.
$$

The vibration along the direction of the field remains unchanged.

[Source: The Classical Theory of Fields, §21, Problem 1, English PDF p. 67.]

---
