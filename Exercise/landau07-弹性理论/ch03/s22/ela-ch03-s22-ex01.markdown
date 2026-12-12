## 题面

> [中文第 7 卷 · §22 · 第 1 题 · 原书 PDF 第 117 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s22-problems.tex) / [英文第 7 卷 · §22 · 第 1 题 · 原书 PDF 第 114 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s22-problems.tex)

一束单色纵波从各向同性弹性固体内部，以任意入射角射向固体与真空的平界面。试确定反射系数。入射波、反射纵波和反射横波的几何关系见图 20，各角均从界面法线量起。

## 解答

### 解题思路

自由表面的法向应力和切向应力都必须为零，斜入射时通常需要反射纵波和反射横波共同满足这两个条件。先用沿界面的相位匹配确定反射方向，再用应力条件求振幅，最后将振幅换算成垂直于界面的能流。

### 传播方向与偏振

取界面为 $x=0$，固体占据 $x<0$，入射面为 $xy$ 平面。设入射角为 $\theta_0$，反射纵波和横波的反射角分别为 $\theta_l,\theta_t$。由图 20 所示的几何关系，可取传播方向为

$$
\begin{aligned}
\boldsymbol n_0&=(\cos\theta_0,\sin\theta_0,0),\\
\boldsymbol n_l&=(-\cos\theta_l,\sin\theta_l,0),\\
\boldsymbol n_t&=(-\cos\theta_t,\sin\theta_t,0).
\end{aligned}
$$

纵波沿传播方向振动。入射面内的反射横波取偏振 $\boldsymbol e_z\times\boldsymbol n_t=(-\sin\theta_t,-\cos\theta_t,0)$。垂直于入射面的横波独立满足另一组边界条件，纵波入射不会激发该偏振。

设纵波和横波的波速分别为 $c_l,c_t$，角频率为 $\omega$，并令 $q=c_t/c_l$。各波的沿界面波数必须相同，因此

$$
\frac{\omega}{c_l}\sin\theta_0
=\frac{\omega}{c_l}\sin\theta_l
=\frac{\omega}{c_t}\sin\theta_t,
\qquad
\theta_l=\theta_0,\qquad
\sin\theta_t=q\sin\theta_0.
$$

由于 $q<1$，反射横波在任何实际入射角下都能传播。

### 用零表面应力求振幅

设 $A_0,A_l,A_t$ 为三束波沿各自偏振方向的位移振幅，采用时间因子 $\mathrm e^{-\mathrm i\omega t}$。对振幅为 $A$、偏振为 $\boldsymbol p$ 的平面波，略去指数因子，应变为

$$
\varepsilon_{ij}=\frac{\mathrm i A}{2}
(k_i p_j+k_j p_i).
$$

设 $\rho$ 为介质密度。各向同性弹性本构关系可写为

$$
\sigma_{ij}
=2\rho c_t^2\varepsilon_{ij}
+\rho(c_l^2-2c_t^2)\varepsilon_{mm}\delta_{ij}.
$$

令 $B=\cos2\theta_t$、$S_0=\sin2\theta_0$、$S_t=\sin2\theta_t$。对于纵波，归一化后的法向应力系数来自

$$
\frac{c_l^2-2c_t^2+2c_t^2\cos^2\theta_0}{c_lc_t}
=q^{-1}\cos2\theta_t.
$$

纵波的切向应力含有传播方向两个分量的乘积，反射后法向分量变号。对横波，按所选偏振代入应变式，得到归一化的法向、切向应力系数分别为 $S_t$ 和 $B$。于是去掉界面上的公共相位因子和公共系数 $\mathrm i\rho\omega c_t$ 后，$\sigma_{xx}=\sigma_{xy}=0$ 给出

$$
q^{-1}B(A_0+A_l)+S_tA_t=0,\qquad
qS_0(A_0-A_l)+BA_t=0.
$$

将第一式乘以 $qB$，第二式乘以 $qS_t$ 后相减，可消去 $A_t$。再从同一方程组求 $A_t$，得到

$$
\boxed{
\frac{A_l}{A_0}=\frac{q^2S_tS_0-B^2}{B^2+q^2S_tS_0},
\qquad
\frac{A_t}{A_0}=-\frac{2qS_0 B}{B^2+q^2S_tS_0}.
}
$$

### 换算为能流反射系数

弹性波的瞬时能流分量为 $-\sigma_{ij}\dot u_j$。对于振幅为 $A$、波速为 $c$ 的传播平面波，平均动能密度与平均弹性能密度相等，各为 $\rho\omega^2|A|^2/4$，平均能流沿传播方向，大小为 $\rho\omega^2 c|A|^2/2$。因此，两种反射波的法向能流大小与入射法向能流大小之比分别为

$$
\boxed{
R_l=\left|\frac{A_l}{A_0}\right|^2,\qquad
R_t=\frac{c_t\cos\theta_t}{c_l\cos\theta_0}
\left|\frac{A_t}{A_0}\right|^2.
}
$$

利用 $S_t=q(\cos\theta_t/\cos\theta_0)S_0$，可将两项相加为

$$
R_l+R_t
=\frac{(q^2S_tS_0-B^2)^2+4q^2S_tS_0 B^2}
{(B^2+q^2S_tS_0)^2}
=1.
$$

正入射时 $A_l=-A_0$、$A_t=0$，所以 $R_l=1$。恰好沿界面传播时，入射法向能流为零，能流之比只能按掠入射极限理解。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. When the wave is reflected, there are in general both longitudinal and transverse reflected waves. It is clear from symmetry that the displacement vector in the transverse reflected wave lies in the plane of incidence (Fig. 20, where $n_{0}$ , $n_{l}$ and $n_{t}$ are unit vectors in the direction of propagation of the incident, longitudinal reflected and transverse reflected waves, and $u_{0}$ , $u_{i}$ , $u_{t}$ the corresponding displacement vectors). The total displacement in the body is given by the sum (omitting the common factor $e^{-i\omega t}$ for brevity)

‡ The more general case of the reflection of sound waves from a solid-liquid interface, and the similar problem of the reflection of a wave incident from a liquid on to a solid, are discussed by L. M. BREKHOVSKIKH, Waves in Layered Media, §4, Academic Press, New York 1960.

$$
\mathbf {u} = A _ {0} \mathbf {n} _ {0} e ^ {i \mathbf {k} _ {0} \cdot \mathbf {r}} + A _ {l} \mathbf {n} _ {l} e ^ {i \mathbf {k} _ {l} \cdot \mathbf {r}} + A _ {t} \mathbf {a} \times \mathbf {n} _ {t} e ^ {i \mathbf {k} _ {t} \cdot \mathbf {r}},
$$

where a is a unit vector perpendicular to the plane of incidence. The magnitudes of the wave vectors are $k_{0} = k_{i} = \omega / c_{i}$ , $k_{t} = \omega / c_{t}$ , and the angles of incidence $\theta_{0}$ and of reflection $\theta_{i}$ , $\theta_{t}$ are related by $\theta_{i} = \theta_{0}$ , $\sin \theta_{t} = (c_{t} / c_{i}) \sin \theta_{0}$ . For the components of the strain tensor at the boundary we obtain

$$
u _ {x x} = i k _ {0} \left(A _ {0} + A _ {l}\right) \cos^ {2} \theta_ {0} + i A _ {t} k _ {t} \cos \theta_ {t} \sin \theta_ {t}, \quad u _ {l l} = i k _ {0} \left(A _ {0} + A _ {l}\right),
$$

$$
u _ {x y} = i k _ {0} (A _ {0} - A _ {l}) \sin \theta_ {0} \cos \theta_ {0} + \frac {1}{2} i A _ {t} k _ {t} (\cos^ {2} \theta_ {t} - \sin^ {2} \theta_ {t}),
$$

again omitting the common exponential factor. The components of the stress tensor can be calculated from the general formula (5.11), which can here be conveniently written

$$
\sigma_ {i k} = 2 \rho c _ {t} ^ {2} u _ {i k} + \rho (c _ {l} ^ {2} - 2 c _ {t} ^ {2}) u _ {l l} \delta_ {i k}.
$$

The boundary conditions at the free surface of the medium are $\sigma_{ik}n_{k}=0$ , whence

$$
\sigma_ {x x} = \sigma_ {y x} = 0,
$$

giving two equations which express $A_{t}$ and $A_{t}$ in terms of $A_{0}$ . The result is

$$
\begin{array}{c} A _ {l} = A _ {0} \frac {c _ {t} ^ {2} \sin 2 \theta_ {t} \sin 2 \theta_ {0} - c _ {l} ^ {2} \cos^ {2} 2 \theta_ {t}}{c _ {t} ^ {2} \sin 2 \theta_ {t} \sin 2 \theta_ {0} + c _ {l} ^ {2} \cos^ {2} 2 \theta_ {t}}, \\ A _ {t} = - A _ {0} \frac {2 c _ {l} c _ {t} \sin 2 \theta_ {0} \cos 2 \theta_ {t}}{c _ {t} ^ {2} \sin 2 \theta_ {t} \sin 2 \theta_ {0} + c _ {l} ^ {2} \cos^ {2} 2 \theta_ {t}}. \end{array}
$$

For $\theta_{0}=0$ we have $A_{l}=-A_{0}, A_{t}=0$ , i.e. the wave is reflected as a purely longitudinal wave. The ratio of the energy flux density components normal to the surface in the reflected and incident longitudinal waves is $R_{l}=|A_{l}/A_{0}|^{2}$ . The corresponding ratio for the reflected transverse wave is

$$
R _ {t} = \frac {c _ {t} \cos \theta_ {t}}{c _ {l} \cos \theta_ {0}} \left| \frac {A _ {t}}{A _ {0}} \right| ^ {2}.
$$

The sum of $R_{l}$ and $R_{t}$ is, of course, 1.

---
