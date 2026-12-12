## 题面

> [中文第 8 卷 · §92 · 第 1 题 · 原书 PDF 第 414 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s92-problems.tex) / [英文第 8 卷 · §92 · 第 1 题 · 原书 PDF 第 335 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s92-problems.tex)

线偏振光被取向均匀随机的小粒子散射。粒子的电极化率张量有三个不同的主值。沿用本节的电偶极近似，略去粒子的磁偶极矩，求给定散射方向上散射光的退偏振系数。

## 解答

### 解题思路

退偏振系数是散射方向的横向平面内两个主偏振强度之比。先对诱导电偶极矩的二次乘积做取向平均，再把结果投影到该平面。取向平均后的四阶张量具有各向同性，只需用两个旋转不变量确定它。

### 极化率的取向平均

记三个主值为 $\alpha_1,\alpha_2,\alpha_3$，允许它们为复数。入射电场为 $\boldsymbol E$，粒子的诱导电偶极矩为 $\mathcal P_i=\alpha_{il}E_l$。以下重复的三维指标求和。取向平均给出

$$
\langle \mathcal P_i\mathcal P_k^*\rangle
=\langle\alpha_{il}\alpha_{km}^*\rangle E_lE_m^*.
$$

各向同性的四阶张量由两两配对的克罗内克符号构成。由于极化率张量对称，平均结果在 $i,l$ 互换和 $k,m$ 互换下分别不变，因此

$$
\langle\alpha_{il}\alpha_{km}^*\rangle
=A\delta_{il}\delta_{km}
+B(\delta_{ik}\delta_{lm}+\delta_{im}\delta_{kl}).
$$

分别令 $l=i,\ m=k$ 和 $k=i,\ m=l$ 并求和。左边得到两个与粒子取向无关的量

$$
T=\left|\alpha_1+\alpha_2+\alpha_3\right|^2,
\qquad
S=|\alpha_1|^2+|\alpha_2|^2+|\alpha_3|^2.
$$

右边的两次缩并分别给出 $T=9A+6B$ 和 $S=3A+12B$，所以

$$
A=\frac{2T-S}{15},
\qquad
B=\frac{3S-T}{30}
=\frac{|\alpha_1-\alpha_2|^2+|\alpha_2-\alpha_3|^2+|\alpha_3-\alpha_1|^2}{30}.
$$

线偏振波的复振幅只有一个公共相位，选取相位原点后可令 $\boldsymbol E$ 为实矢量。于是

$$
\langle\mathcal P_i\mathcal P_k^*\rangle
=(A+B)E_iE_k+B|\boldsymbol E|^2\delta_{ik}.
$$

### 横向投影与退偏振系数

设 $\boldsymbol n$ 是散射方向，$R$ 是到粒子的距离。在高斯单位制下，远区电偶极辐射的电场为

$$
\boldsymbol E'
=\frac{\omega^2}{c^2R}
\bigl[\boldsymbol{\mathcal P}
-\boldsymbol n(\boldsymbol n\cdot\boldsymbol{\mathcal P})\bigr],
$$

其中略去了公共的传播相位。取 $z$ 轴沿 $\boldsymbol n$，$x$ 轴沿入射电场在横向平面上的投影，$y$ 轴垂直于该投影。若 $\theta$ 为 $\boldsymbol E$ 与 $\boldsymbol n$ 的夹角，则 $E_x=|\boldsymbol E|\sin\theta$，$E_y=0$。因此横向强度张量 $I_{\alpha\beta}=\langle E'_\alpha E_\beta'^*\rangle$ 的交叉项为零，两个主强度为

$$
I_x=\frac{\omega^4|\boldsymbol E|^2}{c^4R^2}
\bigl[B+(A+B)\sin^2\theta\bigr],
\qquad
I_y=\frac{\omega^4|\boldsymbol E|^2}{c^4R^2}B.
$$

所求退偏振系数为

$$
\boxed{\frac{I_y}{I_x}
=\frac{B}{B+(A+B)\sin^2\theta}
=\frac{3S-T}{3S-T+(3T+S)\sin^2\theta}.}
$$

三个主值不全相等时 $B>0$。沿 $\boldsymbol E$ 方向观察时，横向平面内没有优先方向，两主强度相等。三个主值都趋于同一个非零值时，$B$ 趋于零，只要 $\sin\theta\ne0$，散射光就趋于完全线偏振。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Neglecting, as above, the magnetic moment, we have from (92.1)

$$
\mathbf {E} ^ {\prime} = (\omega^ {2} / c ^ {2} R) (\mathbf {n} \times \mathcal {P}) \times \mathbf {n}.
$$

The required depolarizing factor is given by the ratio of the principal values of the two-dimensional tensor $I_{\alpha \beta} = \langle E_u E_\beta^* \rangle$ , where the brackets denote an averaging over orientations of the scattering particle for a given direction of scattering $\mathfrak{n}$ , and the suffixes $\alpha$ and $\beta$ take two values in the plane perpendicular to $\mathfrak{n}$ (see Fields, §50). It is more convenient, however, to average the three-dimensional tensor $\mathcal{P}_i \mathcal{P}_k^*$ and then project it on the plane perpendicular to $\mathfrak{n}$ ; these components of the tensor $\langle \mathcal{P}_i \mathcal{P}_k^* \rangle$ are proportional to the corresponding components $I_{\alpha \beta}$ . Substituting $\mathcal{P}_i = \sigma_{ik} E_k$ , we have

$$
\langle \mathcal {P} _ {i} \mathcal {P} _ {k} ^ {*} \rangle = \langle \alpha_ {i i} \alpha_ {k m} ^ {*} \rangle E _ {i} E _ {m} ^ {*}.
$$

In effecting the averaging we use the formula

$$
\langle \alpha_ {\tilde {u}} \alpha_ {k m} ^ {*} \rangle = A \delta_ {\tilde {u}} \delta_ {k m} + B (\delta_ {i k} \delta_ {l m} + \delta_ {i m} \delta_ {k l}).
$$

This is the most general tensor of rank four which is symmetrical in $i, l$ and $k, m$ and contains only scalar constants. These constants are determined from two equations obtained by contracting the tensor, firstly with respect to $i, l$ and $k, m$ , secondly with respect to $i, k$ and $l, m$ . They are

$$
A = \frac {1}{1 5} (2 \alpha_ {u} \alpha_ {k k} ^ {*} - \alpha_ {i k} \alpha_ {i k} ^ {*}),
$$

$$
B = \frac {1}{3 0} (3 \alpha_ {i k} \alpha_ {i k} ^ {*} - \alpha_ {i i} \alpha_ {k k} ^ {*}).
$$

In a linearly polarized wave, the field amplitude $\mathbf{E}$ (we omit the time factor $e^{-i\omega t}$ ) can always be defined so as to be real. Then we have

$$
\langle \mathcal {P} _ {i} \mathcal {P} _ {k} ^ {*} \rangle = (A + B) E _ {i} E _ {k} + B \delta_ {i k} E ^ {2}.\tag{1}
$$

Let the $z$ -axis be in the direction of $\mathbf{n}$ , and the $xz$ -plane contain the directions of $\mathbf{n}$ and $\mathbf{E}$ , these axes are the principal axes of the tensor $I_{ab}$ . Taking the appropriate components of the tensor (1), we find the depolarizing factor $I_{y}/I_{x}=B/[ (A+B)\sin^{2}\theta+B]$ , where $\theta$ is the angle between $\mathbf{E}$ and $\mathbf{n}$ .

---
