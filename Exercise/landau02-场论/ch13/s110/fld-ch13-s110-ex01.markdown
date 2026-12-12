## 题面

> [中文第 2 卷 · §110 · 第 1 题 · 原书 PDF 第 408 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch13-ex-s110-problems.tex) / [英文第 2 卷 · §105 · 第 1 题 · 原书 PDF 第 337 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s105-problems.tex)

两个物体按照牛顿定律相互吸引，绕共同的惯性中心作圆周运动。求引力波辐射在一个轨道周期内的平均总功率，以及按辐射方向和偏振的功率分布。并求引力波带走能量后，两物体缓慢靠近的速度。

## 解答

### 解题思路

在质心系中，两个物体的质量四极矩可以直接用相对位置表示。先把四极矩的三阶时间导数投影到观测方向的两个横向偏振上，再对时间和立体角积分。最后用圆轨道能量随间距的变化率求缓慢靠近的速度。

### 四极矩与两种偏振

记总质量为 $m=m_1+m_2$，约化质量为 $\mu=m_1m_2/m$。令 $\boldsymbol r=\boldsymbol r_1-\boldsymbol r_2$，两物体的质心位置给出 $\boldsymbol r_1=(m_2/m)\boldsymbol r$、$\boldsymbol r_2=-(m_1/m)\boldsymbol r$。取轨道在 $xy$ 平面内，
$$
\boldsymbol r=r(\cos\psi,\sin\psi,0),\qquad
\dot\psi=\omega,\qquad \omega^2r^3=km.
$$
用书中的无迹四极矩归一化
$$
D_{ij}=\sum_a m_a(3x_{ai}x_{aj}-|\boldsymbol r_a|^2\delta_{ij})
=\mu(3r_i r_j-r^2\delta_{ij}).
$$
故随时间变化的部分为
$$
D_{xx}^{\rm osc}=-D_{yy}^{\rm osc}=\frac32\mu r^2\cos2\psi,\qquad
D_{xy}=\frac32\mu r^2\sin2\psi.
$$
$D_{zz}$ 为常数，$D_{xz}=D_{yz}=0$。

设观测方向的极角为 $\theta$、方位角为 $\varphi$，极轴取 $z$ 轴。横向单位矢量是
$$
\boldsymbol e_\theta=(\cos\theta\cos\varphi,\cos\theta\sin\varphi,-\sin\theta),
\qquad \boldsymbol e_\varphi=(-\sin\varphi,\cos\varphi,0).
$$
取单位归一化的偏振张量 $e_1=(\boldsymbol e_\theta\otimes\boldsymbol e_\varphi+\boldsymbol e_\varphi\otimes\boldsymbol e_\theta)/\sqrt2$ 与 $e_2=(\boldsymbol e_\theta\otimes\boldsymbol e_\theta-\boldsymbol e_\varphi\otimes\boldsymbol e_\varphi)/\sqrt2$。令 $\chi=\psi-\varphi$，则 $\boldsymbol r\cdot\boldsymbol e_\theta=r\cos\theta\cos\chi$、$\boldsymbol r\cdot\boldsymbol e_\varphi=r\sin\chi$。用 $e:D=e_{ij}D_{ij}$ 表示缩并，由这两个投影可得
$$
\begin{aligned}
e_1:\dddot D&=-\frac{12\mu r^2\omega^3}{\sqrt2}\,2\cos\theta\cos2\chi,\\
e_2:\dddot D&=\frac{12\mu r^2\omega^3}{\sqrt2}\,(1+\cos^2\theta)\sin2\chi.
\end{aligned}
$$
这里的点号是时间导数。辐射角频率为 $2\omega$，两个分量相差四分之一周期。沿轨道轴观测时为圆偏振，沿轨道平面观测时只有第二种偏振，为线偏振，其余方向一般为椭圆偏振。

### 平均角分布和总功率

对上述四极矩归一化，单一偏振的单位立体角辐射功率是 $k(e_s:\dddot D)^2/(72\pi c^5)$。令 $\mathrm d\Omega$ 表示立体角，横线表示一个轨道周期的时间平均。利用 $\overline{\cos^22\chi}=\overline{\sin^22\chi}=1/2$，得到
$$
\begin{aligned}
\frac{\mathrm d\overline I_1}{\mathrm d\Omega}
&=\frac{k\mu^2\omega^6r^4}{2\pi c^5}\,4\cos^2\theta,\\
\frac{\mathrm d\overline I_2}{\mathrm d\Omega}
&=\frac{k\mu^2\omega^6r^4}{2\pi c^5}\,(1+\cos^2\theta)^2,\\
\frac{\mathrm d\overline I}{\mathrm d\Omega}
&=\frac{k\mu^2\omega^6r^4}{2\pi c^5}
(1+6\cos^2\theta+\cos^4\theta).
\end{aligned}
$$
令 $s=\cos\theta$，方位角积分给出 $2\pi$，极角积分化为对 $s$ 从 $-1$ 到 $1$ 积分。两种偏振对应的多项式积分分别是 $8/3$ 和 $56/15$，故 $\overline I_1/\overline I_2=5/7$，且
$$
\boxed{
\overline I=\frac{32k\mu^2\omega^6 r^4}{5c^5}
=\frac{32k^4m_1^2m_2^2(m_1+m_2)}{5c^5r^5}.
}
$$

### 两物体缓慢靠近的速度

辐射反作用很弱时，可在一个轨道周期内固定 $r$ 来计算辐射，在较长时间上则令 $r$ 沿一系列近圆轨道缓慢变化。圆轨道机械能为 $\mathcal E=-km_1m_2/(2r)$。由 $\overline{\dot{\mathcal E}}=-\overline I$ 得
$$
\boxed{
\dot r=\frac{2r^2}{km_1m_2}\overline{\dot{\mathcal E}}
=-\frac{64k^3m_1m_2(m_1+m_2)}{5c^5r^3}.
}
$$
负号表示间距减小，两物体的靠近速率为 $-\dot r$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: If $m_{1}, m_{2}$ are the masses of the bodies, and r their mutual distance (constant for motion in a circular orbit), then a calculation using (105.12) gives

$$
- \frac {d \mathcal {E}}{d t} = \frac {3 2 k}{5 c ^ {5}} \left(\frac {m _ {1} m _ {2}}{m _ {1} + m _ {2}}\right) ^ {2} r ^ {4} \omega^ {6},
$$

where $\omega = 2\pi / T$ , and $T$ is the period of rotation. The frequency $\omega$ is related to $r$ by $\omega^2 r^3 = k(m_1 + m_2)$ . Since

$$
\mathcal {E} = - \frac {k m _ {1} m _ {2}}{2 r}, \quad \dot {r} = \frac {2 r ^ {2}}{k m _ {1} m _ {2}} \frac {d \mathcal {E}}{d t},
$$

and we get finally

$$
\dot {r} = - \frac {6 4 k ^ {3} m _ {1} m _ {2} (m _ {1} + m _ {2})}{5 c ^ {5} r ^ {3}}.
$$

[Source: The Classical Theory of Fields, §105, Problem 1, English PDF p. 337.]

---
