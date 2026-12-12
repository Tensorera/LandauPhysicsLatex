## 题面

> [中文第 2 卷 · §67 · 第 1 题 · 原书 PDF 第 210 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s67-problems.tex) / [英文第 2 卷 · §67 · 第 1 题 · 原书 PDF 第 188 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s67-problems.tex)

在高斯单位制下，求电偶极矩 $\mathbf d$ 以恒定角速度 $\Omega$ 在一个平面内转动时产生的辐射，包括频率、角分布、总功率和偏振。

具有偶极矩的转子或对称陀螺可以产生这种辐射。对于转子，$\mathbf d$ 是它的总偶极矩。对于对称陀螺，$\mathbf d$ 是它的偶极矩在垂直于进动轴的平面上的投影，进动轴沿总角动量方向。

## 解答

### 解题思路

把转动分解为两个相差四分之一周期的简谐分量。偶极辐射由 $\ddot{\mathbf d}$ 在垂直于观测方向的平面上的投影决定，投影的平方给出功率，两个正交分量的振幅与相位差给出偏振。

### 频率、角分布与总功率

取转动平面为 $xy$ 平面，令 $d_0$ 为偶极矩的大小，$c$ 为光速。略去只会改变相位原点的传播延迟，有

$$
\mathbf d(t)=d_0(\mathbf e_x\cos\Omega t+\mathbf e_y\sin\Omega t),
\qquad
\ddot{\mathbf d}=-\Omega^2\mathbf d.
$$

辐射场随时间只含一个谐波，故辐射的角频率为 $\omega=\Omega$。沿单位矢量 $\mathbf n$ 的立体角元记为 $\mathrm d\Omega_{\mathbf n}$。电偶极辐射公式给出该立体角元内的功率

$$
\mathrm d I=\frac{1}{4\pi c^3}
\left(|\ddot{\mathbf d}|^2-(\mathbf n\cdot\ddot{\mathbf d})^2\right)
\mathrm d\Omega_{\mathbf n}.
$$

设 $\theta$ 为 $\mathbf n$ 与 $z$ 轴正向的夹角，$\varphi$ 为其方位角，则 $\mathbf n\cdot\ddot{\mathbf d}=-d_0\Omega^2\sin\theta\cos(\Omega t-\varphi)$。对一周取平均，余弦平方的平均值为 $1/2$，得到

$$
\overline{\mathrm d I}
=\frac{d_0^2\Omega^4}{8\pi c^3}
(1+\cos^2\theta)\,\mathrm d\Omega_{\mathbf n}.
$$

利用 $\int\cos^2\theta\,\mathrm d\Omega_{\mathbf n}=4\pi/3$，得到平均总功率

$$
\boxed{\overline I=\frac{2d_0^2\Omega^4}{3c^3}.}
$$

由于 $|\ddot{\mathbf d}|$ 恒定，这也是任一时刻的总辐射功率。

### 偏振

在观测方向的横截面内，取 $\mathbf e_\theta$ 沿 $\mathbf n$ 与 $z$ 轴所张平面，取 $\mathbf e_\varphi$ 垂直于该平面。令 $\psi=\Omega t-\varphi$，则偶极矩的横向投影为

$$
\mathbf d_\perp
=d_0\left(\cos\theta\cos\psi\,\mathbf e_\theta+
\sin\psi\,\mathbf e_\varphi\right).
$$

辐射电场与 $\mathbf d_\perp$ 成正比。两个分量相差四分之一周期，振幅之比为 $|\cos\theta|:1$，所以一般为椭圆偏振，短半轴与长半轴之比为 $|\cos\theta|$。沿 $z$ 轴的两个方向均为圆偏振，沿转动平面传播时为线偏振。

原解使用的 $\ddot{\mathbf d}\times\mathbf n$ 是辐射磁场的方向。电场和磁场的偏振椭圆在横截面内相差 $90^\circ$，轴比相同。$\cos\theta$ 带有符号，反映两分量的相对转向，几何轴比应取其绝对值。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: Choosing the plane of the rotation as the x, y plane, we have:

$$
d _ {x} = d _ {0} \cos \Omega t, \quad d _ {y} = d _ {0} \sin \Omega t.
$$

Since these functions are monochromatic, the radiation is also monochromatic, with frequency $\omega = \Omega$ . From formula (67.7) we find for the angular distribution of the radiation (averaged over the period of the rotation):

$$
\bar {d I} = \frac {d _ {0} ^ {2} \Omega^ {4}}{8 \pi c ^ {3}} (1 + \cos^ {2} \theta) d o,
$$

where $\theta$ is the angle between the direction n of the radiation and the z axis. The total radiation is

$$
\bar {I} = \frac {2 d _ {0} ^ {2} \Omega^ {4}}{3 c ^ {3}}.
$$

The polarization of the radiation is along the vector $\ddot{d} \times n = \omega^{2} n \times d$ . Resolving it into components in the n, z plane and perpendicular to it, we find that the radiation is elliptically polarized, and that the ratio of the axes of the ellipse is equal to $n_{z} = \cos \theta$ ; in particular, the radiation along the z axis is circularly polarized.

Original footnotes

† The radiation from a rotator or a symmetric top which has a dipole moment is of this type. In the first case, d is the total dipole moment of the rotator; in the second case d is the projection of the dipole moment of the top on a plane perpendicular to its axis of precession (i.e. the direction of the total angular momentum).

[Source: The Classical Theory of Fields, §67, Problem 1, English PDF p. 188.]

---
