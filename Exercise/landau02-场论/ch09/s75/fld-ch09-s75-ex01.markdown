## 题面

> [中文第 2 卷 · §75 · 第 1 题 · 原书 PDF 第 246 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s75-problems.tex) / [英文第 2 卷 · §75 · 第 1 题 · 原书 PDF 第 218 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s75-problems.tex)

两个彼此吸引的带电粒子在库仑作用下作椭圆运动，速度远小于光速，并因电偶极辐射而损失能量和角动量。求它们相互“降落”的时间。采用高斯单位制，假定每一周内能量和角动量的相对变化都很小，可用缓慢变化的开普勒椭圆描述运动。

## 解答

### 解题思路

辐射使椭圆的尺度和偏心率同时变化，因此需要联立能量和角动量的轨道平均损失率。先消去时间，求出偏心率与角动量的关系，再用角动量作为积分变量求降落时间。

### 偶极辐射与开普勒轨道平均

设两粒子的质量为 $m_1,m_2$，电荷为 $e_1,e_2$，定义

$$
\mu=\frac{m_1m_2}{m_1+m_2},\qquad
\alpha=|e_1e_2|,\qquad
\Delta=\frac{e_1}{m_1}-\frac{e_2}{m_2}.
$$

取相对坐标 $\mathbf r=\mathbf r_1-\mathbf r_2$。在质心系中，电偶极矩为 $\mathbf d=\mu\Delta\mathbf r$。由 $\mu\ddot{\mathbf r}=-\alpha\mathbf r/r^3$，得到 $\ddot{\mathbf d}=-\alpha\Delta\mathbf r/r^3$。记束缚能的大小为 $B=|\mathcal E|=-\mathcal E$，相对运动的角动量为 $\mathbf M=\mu\mathbf r\times\dot{\mathbf r}$，其大小为 $M$。偶极辐射的能量和角动量平衡式给出慢变损失率

$$
\dot B=\frac{2\alpha^2\Delta^2}{3c^3}\langle r^{-4}\rangle,\qquad
\dot M=-\frac{2\alpha\Delta^2}{3c^3}M\langle r^{-3}\rangle.
$$

第二式来自 $-2\dot{\mathbf d}\times\ddot{\mathbf d}/(3c^3)$，其方向与 $\mathbf M$ 相反。角括号表示对一个开普勒周期取时间平均。

设 $\varepsilon$ 为偏心率、$f$ 为真近点角、$p=M^2/(\mu\alpha)$ 为半通径。轨道方程、面积定律和周期为

$$
r=\frac{p}{1+\varepsilon\cos f},
\qquad
\mathrm dt=\frac{\mu r^2}{M}\,\mathrm df,
\qquad
T=\frac{2\pi\alpha\sqrt\mu}{(2B)^{3/2}},
\qquad
\varepsilon^2=1-\frac{2BM^2}{\mu\alpha^2}.
$$

因此

$$
\begin{aligned}
\langle r^{-3}\rangle
&=\frac{\mu}{MTp}\int_0^{2\pi}(1+\varepsilon\cos f)\,\mathrm df
=\frac{2\pi\mu}{MTp},\\
\langle r^{-4}\rangle
&=\frac{\mu}{MTp^2}\int_0^{2\pi}(1+\varepsilon\cos f)^2\,\mathrm df
=\frac{2\pi\mu}{MTp^2}\left(1+\frac{\varepsilon^2}{2}\right).
\end{aligned}
$$

代回后得到

$$
\dot B=\frac{(2B)^{3/2}\mu^{5/2}\alpha^3\Delta^2}{3c^3M^5}
\left(3-\frac{2BM^2}{\mu\alpha^2}\right),
\qquad
\dot M=-\frac{2\alpha(2\mu B)^{3/2}\Delta^2}{3c^3M^2}.
$$

中文转录的能量损失式中有一处 $c^2$，由偶极辐射功率的 $2|\ddot{\mathbf d}|^2/(3c^3)$ 可确定此处分母为 $c^3$。

### 轨道收缩时能量和偏心率的关系

两式相除并整理成全导数，

$$
\frac{\mathrm dB}{\mathrm dM}=\frac{B}{M}-\frac{3\mu\alpha^2}{2M^3},
\qquad
\frac{\mathrm d}{\mathrm dM}\left(\frac BM\right)
=-\frac{3\mu\alpha^2}{2M^4}.
$$

以初始值 $B_0=|\mathcal E_0|$、$M_0>0$ 定积分，得到

$$
B(M)=\frac{\mu\alpha^2}{2M^2}
 +\left(B_0-\frac{\mu\alpha^2}{2M_0^2}\right)\frac{M}{M_0}
=\frac{\mu\alpha^2}{2M^2}
\left[1-\varepsilon_0^2\left(\frac M{M_0}\right)^3\right],
$$

其中 $\varepsilon_0$ 是初始偏心率。于是 $\varepsilon^2=\varepsilon_0^2(M/M_0)^3$。当 $M\to0$ 时，偏心率趋于零，半长轴 $\alpha/(2B)$ 也趋于零。

### 积分求降落时间

将 $B(M)$ 代入 $\dot M$，以 $x=M/M_0$ 积分，有

$$
t_{\rm fall}
=\frac{3c^3M_0^6}{2\mu^3\alpha^4\Delta^2}
\int_0^1\frac{x^5\,\mathrm dx}{(1-\varepsilon_0^2x^3)^{3/2}}.
$$

令 $q=\varepsilon_0^2$、$s_0=\sqrt{1-q}$，先作代换 $y=x^3$，再令 $z=\sqrt{1-qy}$。当 $q>0$ 时，积分化为

$$
\frac13\int_0^1\frac{y\,\mathrm dy}{(1-qy)^{3/2}}
=\frac{2}{3q^2}\int_{s_0}^1(z^{-2}-1)\,\mathrm dz
=\frac{2}{3s_0(1+s_0)^2}.
$$

$q=0$ 时直接积分得 $1/6$，也等于上式在 $s_0=1$ 的值。因此

$$
\boxed{\displaystyle
t_{\rm fall}=\frac{c^3M_0^6}
{\mu^3\alpha^4\Delta^2\,s_0(1+s_0)^2},
\qquad
s_0=\sqrt{\frac{2B_0M_0^2}{\mu\alpha^2}}.}
$$

等价地，用初始能量和初始角动量写成

$$
t_{\rm fall}
=\frac{c^3M_0^5}
{\alpha\sqrt{2B_0\mu^3}\,
 \Delta^2\bigl(\sqrt{\mu\alpha^2}+\sqrt{2B_0M_0^2}\bigr)^2}.
$$

这个有限时间是非相对论、轨道平均方程外推到 $M=0$ 的结果。在外推的末段，轨道速度会增大到超出非相对论近似，实际的末段运动需要另外处理。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: Assuming that the relative energy loss in one revolution is small, we can equate the time derivative of the energy to the average intensity of the radiation (which was determined in problem 1 of § 70):

$$
\frac {d | \mathcal {E} |}{d t} = \frac {(2 | \mathcal {E} |) ^ {3 / 2} \mu^ {5 / 2} \alpha^ {3}}{3 c ^ {3} M ^ {5}} \left(\frac {e _ {1}}{m _ {1}} - \frac {e _ {2}}{m _ {2}}\right) ^ {2} \left(3 - \frac {2 | \mathcal {E} | M ^ {2}}{\mu \alpha^ {2}}\right),\tag{1}
$$

where $\alpha = |e_{1}e_{2}|$ . Together with the energy, the particles lose angular momentum. The loss of angular momentum per unit time is given by formula (75.7); substituting the expression (70.1) for d, and noting that $\mu\ddot{r} = -\alpha r/r^{3}$ and $M = \mu r \times v$ , we find:

$$
\frac {d \mathbf {M}}{d t} = - \frac {2 \alpha}{3 c ^ {3}} \left(\frac {e _ {1}}{m _ {1}} - \frac {e _ {2}}{m _ {2}}\right) ^ {2} \frac {\mathbf {M}}{r ^ {3}}.
$$

We average this expression over a period of the motion. Because of the slowness of the changes in M, it is sufficient to average on the right only over $r^{-3}$ ; this average value is computed in precisely the same way as the average of $r^{-4}$ was found in problem 1 of § 70. As a result we find for the average loss of angular momentum per unit time the following expression:

$$
\frac {d M}{d t} = - \frac {2 \alpha (2 \mu | \mathcal {E} |) ^ {3 / 2}}{3 c ^ {3} M ^ {2}} \left(\frac {e _ {1}}{m _ {1}} - \frac {e _ {2}}{m _ {2}}\right) ^ {2}\tag{2}
$$

[as in equation (1), we omit the average sign]. Dividing (1) by (2), we get the differential equation

$$
\frac {d | \mathcal {E} |}{d M} = - \frac {\mu \alpha^ {2}}{2 M ^ {3}} \left(3 - 2 \frac {| \mathcal {E} | M ^ {2}}{\mu \alpha^ {2}}\right),
$$

which, on integration, gives:

$$
| \mathcal {E} | = \frac {\mu \alpha^ {2}}{2 M ^ {2}} \left(1 - \frac {M ^ {3}}{M _ {0} ^ {3}}\right) + \frac {| \mathcal {E} _ {0} |}{M _ {0}} M.\tag{3}
$$

The constant of integration is chosen so that for $M = M_{0}$ , we have $E = E_{0}$ , where $M_{0}$ and $E_{0}$ are the initial angular momentum and energy of the particles.

The “falling in” of the particles toward one another corresponds to $M \rightarrow 0$ . From (3) we see that then $E \rightarrow -\infty$ .

We note that the product $|\mathcal{E}|M^{2}$ tends toward $\mu\alpha^{2}/2$ , and from formula (70.3) it is clear that the eccentricity $\varepsilon\to0$ , i.e. as the particles approach one another, the orbit approaches a circle. Substituting (3) in (2), we determine the derivative dt/dM expressed as a function of M, after which integration with respect to M between the limits $M_{0}$ and 0 gives the time of fall:

$$
t _ {\text { fall }} = \frac {c ^ {3} M _ {0} ^ {5}}{\alpha \sqrt {2 | \mathcal {E} _ {0} | \mu^ {3}}} \left(\frac {e _ {1}}{m _ {1}} - \frac {e _ {2}}{m _ {2}}\right) ^ {- 2} (\sqrt {\mu \alpha^ {2}} + \sqrt {2 M _ {0} ^ {2} | \mathcal {E} _ {0} |}) ^ {- 2}.
$$

[Source: The Classical Theory of Fields, §75, Problem 1, English PDF pp. 218–219.]

---
