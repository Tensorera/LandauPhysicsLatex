## 题面

> [中文第 1 卷 · §37 · 第 1 题 · 原书 PDF 第 138 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch06-ex-s37-problems.tex) / [英文第 1 卷 · §37 · 第 1 题 · 原书 PDF 第 147 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch06-ex-s37-problems.tex)

设非对称陀螺的三个主转动惯量满足 $I_1<I_2<I_3$，相应的惯量主轴为 $x_1,x_2,x_3$。求陀螺在转轴接近 $x_3$ 或 $x_1$ 时的自由转动。图 51 表示角动量端点在陀螺本体坐标系中的轨迹。

## 解答

### 解题思路

自由转动时，角动量 $\mathbf M$ 在空间中固定，但它在陀螺主轴上的分量会变化。把欧拉方程对两个很小的横向分量线性化，先求它们在本体系中的振动，再用欧拉角求各主轴在空间中的运动。

### 两根主轴附近的欧拉方程

用 $(p,q,k)$ 表示一组右手顺序的主轴指标。研究 $x_3$ 时取 $(p,q,k)=(1,2,3)$，研究 $x_1$ 时取 $(p,q,k)=(2,3,1)$。令空间 $Z$ 轴沿 $\mathbf M$，并选取靠近 $\mathbf M$ 的主轴正向作为 $\mathbf n_k$ 的方向。记 $M_i=\mathbf M\cdot\mathbf n_i$、$M=|\mathbf M|$。当 $M_p,M_q$ 很小时，

$$
M_k=\sqrt{M^2-M_p^2-M_q^2}\simeq M,
\qquad
\Omega_k=\frac{M_k}{I_k}\simeq\Omega_0=\frac{M}{I_k}.
$$

这里 $M_k-M$ 从横向分量的二阶起算。利用 $\Omega_i=M_i/I_i$，无外力矩的欧拉方程给出

$$
\begin{aligned}
\dot M_p&=M_q\Omega_k-M_k\Omega_q
=\Omega_0\left(1-\frac{I_k}{I_q}\right)M_q,\\
\dot M_q&=M_k\Omega_p-M_p\Omega_k
=\Omega_0\left(\frac{I_k}{I_p}-1\right)M_p,
\end{aligned}
$$

其中右端保留到一阶。再对第一式求导，得到 $\ddot M_p+\omega^2M_p=0$，其中

$$
\omega=\Omega_0
\sqrt{\left(\frac{I_k}{I_p}-1\right)
      \left(\frac{I_k}{I_q}-1\right)}.
$$

最大惯量轴 $x_3$ 对应两个正因子，最小惯量轴 $x_1$ 对应两个负因子，两种情形的 $\omega^2$ 都为正。为写出两种情形的相位关系，定义

$$
A=\sqrt{\left|\frac{I_k}{I_p}-1\right|},
\qquad
B=\sqrt{\left|\frac{I_k}{I_q}-1\right|},
\qquad
\sigma=\begin{cases}
+1,&k=3,\\
-1,&k=1.
\end{cases}
$$

取任意初相位 $u_0$ 和小振幅参数 $a$，令 $u=\omega t+u_0$。由第一条线性化方程确定正弦项的符号，解为

$$
\frac{M_p}{M}=aB\cos u,
\qquad
\frac{M_q}{M}=\sigma aA\sin u,
\qquad
\omega=\Omega_0AB.
$$

这两式给出图 51 中极点附近的小椭圆，其在横向平面上的半轴为 $MaB$ 和 $MaA$。绕 $x_3$ 时，$M_1/M=a\sqrt{I_3/I_2-1}\cos u$，$M_2/M=a\sqrt{I_3/I_1-1}\sin u$。绕 $x_1$ 时，$M_2/M=a\sqrt{1-I_1/I_3}\cos u$，$M_3/M=-a\sqrt{1-I_1/I_2}\sin u$。英文 OCR 把部分三角因子并入了根号，线性方程要求余弦和正弦都在根号之外。

### 欧拉角和各主轴在空间中的运动

以 $\mathbf n_k$ 为本体极轴，沿用题中的欧拉角约定。$\theta$ 是 $\mathbf n_k$ 与 $Z$ 的夹角，$\mathbf n_k$ 的方位角为 $\varphi-\pi/2$。将 $\mathbf M$ 投影到三根主轴上，有

$$
\sin\theta\sin\psi=\frac{M_p}{M},
\qquad
\sin\theta\cos\psi=\frac{M_q}{M},
\qquad
\cos\theta=\frac{M_k}{M}.
$$

因此在小倾角近似下，

$$
\theta^2\simeq a^2(B^2\cos^2u+A^2\sin^2u),
\qquad
\tan\psi=\sigma\frac{B}{A}\cot u.
$$

$\psi$ 的象限由 $M_p,M_q$ 的符号共同确定。角速度的轴向分量满足 $\Omega_k=\dot\psi+\dot\varphi\cos\theta$。因 $\cos\theta$ 到一阶为 $1$，可得

$$
\chi\equiv\varphi+\psi\simeq\Omega_0t+\chi_0,
\qquad
\varphi\simeq\Omega_0t+\chi_0-\psi,
$$

其中 $\chi_0$ 由初始姿态确定。英文 OCR 在角速度关系中漏掉了两个时间导数。

到一阶，$\mathbf n_p,\mathbf n_q$ 在 $XY$ 平面上的投影保持互相垂直，并以角速度 $\Omega_0$ 匀速转动。它们的高度分量分别为 $n_{pZ}=M_p/M$ 和 $n_{qZ}=M_q/M$，均以角频率 $\omega$ 振动。对近乎竖直的 $\mathbf n_k$，由其方位角得到

$$
n_{kX}+\mathrm i n_{kY}
\simeq-\mathrm i\,\theta\,\mathrm e^{\mathrm i\varphi}
\simeq-\mathrm e^{\mathrm i\chi}\frac{M_p+\mathrm i M_q}{M},
\qquad
n_{kZ}\simeq1.
$$

代入横向分量并将正弦、余弦展开成指数，得到

$$
n_{kX}+\mathrm i n_{kY}
\simeq-\frac{a}{2}
\left[
(B+\sigma A)\mathrm e^{\mathrm i(\chi+u)}
+(B-\sigma A)\mathrm e^{\mathrm i(\chi-u)}
\right].
$$

实部和虚部分别给出 $X,Y$ 分量。对 $k=3$ 和 $k=1$，近竖直主轴的横向运动都由绕 $Z$ 轴、角速度为 $\Omega_0+\omega$ 和 $\Omega_0-\omega$ 的两个圆周运动叠加而成。振幅为零时，陀螺绕所选主轴作匀速转动，此时两个单独的欧拉角 $\varphi,\psi$ 无须区分，只需它们的和 $\chi$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let the $x_3$ -axis be near the direction of M. Then the components $M_1$ and $M_2$ are small quantities, and the component $M_3 = M$ (apart from quantities of the second and higher orders of smallness). To the same accuracy the first two Euler's equations (36.5) can be written $\mathrm{d}M_1 / \mathrm{d}t = \Omega_0M_2(1 - I_3 / I_2)$ , $\mathrm{d}M_2 / \mathrm{d}t = \Omega_0M_1(I_3 / I_1 - 1)$ , where $\Omega_0 = M / I_3$ . As usual we seek solutions for $M_1$ and $M_2$ proportional to $\exp (\mathrm{i}\omega t)$ , obtaining for the frequency $\omega$

$$
\omega = \Omega_ {0} \sqrt {\left[ \left(\frac {I _ {3}}{I _ {1}} - 1\right) \left(\frac {I _ {3}}{I _ {2}} - 1\right) \right]}.\tag{1}
$$

The values of $M_{1}$ and $M_{2}$ are

$$
M _ {1} = M a \sqrt {\left(\frac {I _ {3}}{I _ {2}} - 1\right) \cos \omega t}, \quad M _ {2} = M a \sqrt {\left(\frac {I _ {3}}{I _ {1}} - 1\right) \sin \omega t},\tag{2}
$$

where $a$ is an arbitrary small constant. These formulae give the motion of the vector $\mathbf{M}$ relative to the top. In Fig. 51, the terminus of the vector $\mathbf{M}$ describes, with frequency $\omega$ , a small ellipse about the pole on the $x_{3}$ -axis.

To determine the absolute motion of the top in space, we calculate its Eulerian angles. In the present case the angle $\theta$ between the $x_{3}$ -axis and the $Z$ -axis (direction of M) is small,

and by formulae (37.14) $\tan \psi = M_1 / M_2, \theta^2 \approx 2(1 - \cos \theta) = 2(1 - M_3 / M) \approx (M_1^2 + M_2^2) / M^2$ ; substituting (2), we obtain

$$
\begin{array}{r} \tan \psi = \sqrt [ ]{[ I _ {1} (I _ {3} - I _ {2}) / I _ {2} (I _ {3} - I _ {1}) ]} \cot \omega t, \\ \theta^ {2} = a ^ {2} \biggl [ \left(\frac {I _ {3}}{I _ {2}} - 1\right) \cos^ {2} \omega t + \left(\frac {I _ {3}}{I _ {1}} - 1\right) \sin^ {2} \omega t \biggr ]. \end{array}\tag{3}
$$

To find $\phi$ , we note that, by the third formula (35.1), we have, for $\theta \ll 1$ , $\Omega_0 \approx \Omega_3 \approx \psi + \phi$ . Hence

$$
\phi = \Omega_ {0} t - \psi ,\tag{4}
$$

omitting an arbitrary constant of integration.

A clearer idea of the nature of the motion of the top is obtained if we consider the change in direction of the three axes of inertia. Let $\mathbf{n}_1, \mathbf{n}_2, \mathbf{n}_3$ be unit vectors along these axes. The vectors $\mathbf{n}_1$ and $\mathbf{n}_2$ rotate uniformly in the $XY$ -plane with frequency $\Omega_0$ , and at the same time execute small transverse oscillations with frequency $\omega$ . These oscillations are given by the $Z$ -components of the vectors:

$$
\begin{array}{r l} & n _ {1 Z} \approx M _ {1} / M = a \sqrt {(I _ {3} / I _ {2} - 1)} \cos \omega t, \\ & n _ {2 Z} \approx M _ {2} / M = a \sqrt {(I _ {3} / I _ {1} - 1)} \sin \omega t. \end{array}
$$

For the vector $\mathbf{n}_3$ we have, to the same accuracy, $n_{3x} \approx \theta \sin \phi$ , $n_{3y} \approx -\theta \cos \phi$ , $n_{3z} \approx 1$ . (The polar angle and azimuth of $\mathbf{n}_3$ with respect to the axes $X$ , $Y$ , $Z$ are $\theta$ and $\phi - \frac{1}{2}\pi$ ; see the footnote to §35.) We also write, using formulae (37.13),

$$
\begin{array}{r l} {m _ {3 x} =} & {\theta \sin (\Omega_ {0} t - \psi)} \\ & {= \theta \sin \Omega_ {0} t \cos \psi - \theta \cos \Omega_ {0} t \sin \psi} \\ & {= (M _ {2} / M) \sin \Omega_ {0} t - (M _ {1} / M) \cos \Omega_ {0} t} \\ & {= a \sqrt {\left(\frac {I _ {3}}{I _ {1}} - 1\right)} \sin \Omega_ {0} t \sin \omega t - a \sqrt {\left(\frac {I _ {3}}{I _ {2}} - 1\right)} \cos \Omega_ {0} t \cos \omega t} \\ & {= - \frac {1}{2} a \left[ \sqrt {\left(\frac {I _ {3}}{I _ {1}} - 1\right)} + \sqrt {\left(\frac {I _ {3}}{I _ {2}} - 1\right)} \right] \cos (\Omega_ {0} + \omega) t +} \\ & {+ b a \left[ \sqrt {\left(\frac {I _ {3}}{I _ {1}} - 1\right)} - \sqrt {\left(\frac {I _ {3}}{I _ {2}} - 1\right)} \right] \cos (\Omega_ {0} - \omega).} \end{array}
$$

Similarly

$$
\begin{array}{r l} {m _ {y} =} & {- \frac {1}{2} a \Big [ \sqrt {\left(\frac {I _ {3}}{I _ {1}} - 1\right)} + \sqrt {\left(\frac {I _ {3}}{I _ {2}} - 1\right)} \Big ] \sin (\Omega_ {0} + \omega) t +} \\ & {+ \frac {1}{2} a \Big [ \sqrt {\left(\frac {I _ {3}}{I _ {1}} - 1\right)} - \sqrt {\left(\frac {I _ {3}}{I _ {2}} - 1\right)} \Big ] \sin (\Omega_ {0} - \omega) t.} \end{array}
$$

From this we see that the motion of $n_{3}$ is a superposition of two rotations about the Z-axis with frequencies $\Omega_{0}\pm\omega$ .

[Source: Mechanics, §37, Problem 1, English PDF pp. 147–148.]

---
