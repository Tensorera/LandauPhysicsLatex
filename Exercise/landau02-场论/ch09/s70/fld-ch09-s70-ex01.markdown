## 题面

> [中文第 2 卷 · §70 · 第 1 题 · 原书 PDF 第 222 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s70-problems.tex) / [英文第 2 卷 · §70 · 第 1 题 · 原书 PDF 第 198 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s70-problems.tex)

两个带电粒子在彼此吸引的库仑力作用下作椭圆相对运动。求一个轨道周期内平均的总辐射功率。采用高斯单位制，在质心系内作非相对论电偶极近似，并将辐射视为对库仑轨道的微扰。

## 解答

### 解题思路

先把电偶极矩写成两粒子相对位置的倍数，再用库仑加速度得到瞬时功率 $I\propto r^{-4}$。作周期平均时，用角动量守恒把时间积分换成真近点角积分。

### 瞬时总功率

设粒子的质量和电荷分别为 $m_1,m_2$ 和 $e_1,e_2$，相对位置为 $\mathbf r=\mathbf r_1-\mathbf r_2$，约化质量为 $\mu=m_1m_2/(m_1+m_2)$。记

$$
q=\frac{e_1}{m_1}-\frac{e_2}{m_2},
\qquad
U(r)=-\frac{\alpha}{r},\qquad \alpha=|e_1e_2|.
$$

在质心系中，$\mathbf r_1=(\mu/m_1)\mathbf r$、$\mathbf r_2=-(\mu/m_2)\mathbf r$，故 $\mathbf d=\mu q\mathbf r$。运动方程为 $\mu\ddot{\mathbf r}=-\alpha\mathbf r/r^3$，于是电偶极总功率为

$$
I=\frac{2}{3c^3}|\ddot{\mathbf d}|^2
=\frac{2\alpha^2q^2}{3c^3r^4}.
$$

### 轨道平均

记 $M$ 为相对运动的角动量大小、$\mathcal E<0$ 为轨道能量、$\varepsilon$ 为离心率、$p$ 为半通径。以近心点方向为 $\varphi=0$，有

$$
\frac{1}{r}=\frac{1+\varepsilon\cos\varphi}{p},\qquad
p=\frac{M^2}{\mu\alpha},\qquad
\varepsilon^2=1-\frac{2|\mathcal E|M^2}{\mu\alpha^2}.
$$

角动量守恒给出 $\mathrm dt=\mu r^2\,\mathrm d\varphi/M$。因此，记轨道周期为 $T$，有

$$
\begin{aligned}
\overline I
&=\frac{2\alpha^2q^2}{3c^3}\frac{\mu}{MTp^2}
\int_0^{2\pi}(1+\varepsilon\cos\varphi)^2\,\mathrm d\varphi\\
&=\frac{2\alpha^2q^2}{3c^3}\frac{\pi\mu}{MTp^2}
(2+\varepsilon^2).
\end{aligned}
$$

椭圆的半长轴为 $a=\alpha/(2|\mathcal E|)$，半短轴为 $a\sqrt{1-\varepsilon^2}$。用椭圆面积除以面积速度 $M/(2\mu)$，并利用 $p=a(1-\varepsilon^2)$，得

$$
T=2\pi\sqrt{\frac{\mu a^3}{\alpha}}
=\frac{2\pi\alpha\sqrt{\mu}}{(2|\mathcal E|)^{3/2}}.
$$

代入并消去 $p$、$T$ 和 $\varepsilon$，得到

$$
\boxed{\overline I=
\frac{2^{3/2}}{3c^3}
\left(\frac{e_1}{m_1}-\frac{e_2}{m_2}\right)^2
\frac{\mu^{5/2}\alpha^3|\mathcal E|^{3/2}}{M^5}
\left(3-\frac{2|\mathcal E|M^2}{\mu\alpha^2}\right).}
$$

圆轨道的 $\varepsilon=0$，$r=p$ 恒定，此时平均值直接化为 $2\alpha^2q^2/(3c^3p^4)$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: From the expression (70.1) for the dipole moment, we have for the total intensity of the radiation:

$$
I = \frac {2 \mu^ {2}}{3 c ^ {3}} \left(\frac {e _ {1}}{m _ {1}} - \frac {e _ {2}}{m _ {2}}\right) \ddot {\mathbf {r}} ^ {2} = \frac {2 \alpha^ {2}}{3 c ^ {3}} \left(\frac {e _ {1}}{m _ {1}} - \frac {e _ {2}}{m _ {2}}\right) ^ {2} \frac {1}{r ^ {4}},
$$

where we have used the equation of motion $\mu\ddot{r} = -\alpha r/r^{3}$ . We express the coordinate r in terms of $\phi$ from the orbit equation (70.2) and, by using the equation $dt = \mu r^{2} d\phi/M$ , we replace the time integration by an integration over the angle $\phi$ (from 0 to $2\pi$ ). As a result, we find for the average intensity:

$$
\bar {I} = \frac {1}{T} \int_ {0} ^ {T} I d t = \frac {2 ^ {3 / 2}}{3 c ^ {3}} \left(\frac {e _ {1}}{m _ {1}} - \frac {e _ {2}}{m _ {2}}\right) ^ {2} \frac {\mu^ {5 / 2} \alpha^ {3} | \mathcal {E} | ^ {3 / 2}}{M ^ {5}} \left(3 - \frac {2 | \mathcal {E} | M ^ {2}}{\mu \alpha^ {2}}\right).
$$

[Source: The Classical Theory of Fields, §70, Problem 1, English PDF p. 198.]

---
