## 题面

> [中文第 2 卷 · §48 · 第 1 题 · 原书 PDF 第 144 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch06-ex-s48-problems.tex) / [英文第 2 卷 · §48 · 第 1 题 · 原书 PDF 第 129 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch06-ex-s48-problems.tex)

已知单色平面电磁波电场的复振幅 $\boldsymbol E_0$，求偏振椭圆两条轴的方向和大小。

## 解答

### 解题思路

在固定位置，电场随时间描出的椭圆，是由正弦和余弦构成的单位圆经一个实矩阵映射所得。把复振幅分解成实部和虚部，就能写出这个矩阵，并从相应的对称矩阵读出椭圆的主轴。

### 半轴长度和主轴方向

取波沿 $x$ 轴正向传播，采用约定

$$
\boldsymbol E(x,t)=\operatorname{Re}\!\left[
  \boldsymbol E_0\,e^{-\mathrm i(\omega t-kx)}\right],\qquad k=\frac{\omega}{c}.
$$

写 $\boldsymbol E_0=\boldsymbol u+\mathrm i\boldsymbol v$，其中 $\boldsymbol u,\boldsymbol v$ 是 $yz$ 平面内的实矢量。令 $\psi=\omega t-kx$，则 $\boldsymbol E=\boldsymbol u\cos\psi+\boldsymbol v\sin\psi$。设 $M$ 的两列为 $\boldsymbol u$ 和 $\boldsymbol v$，则 $M M^{\mathsf T}$ 的特征矢量给出椭圆的主轴方向，特征值给出半轴长度的平方。因为将 $M$ 作奇异值分解后，右侧的正交变换保持单位圆，奇异值沿两个方向伸缩单位圆，左侧的正交变换再把这两个方向转到实际的主轴上。

记 $A=|E_{0y}|$、$B=|E_{0z}|$。两分量均非零时，令 $\delta=\arg E_{0z}-\arg E_{0y}$。于是

$$
C=M M^{\mathsf T}=\operatorname{Re}(\boldsymbol E_0\boldsymbol E_0^\dagger)
=\begin{pmatrix}
A^2 & AB\cos\delta\\
AB\cos\delta & B^2
\end{pmatrix}.
$$

即使其中一个分量为零，非对角元也可直接用 $\operatorname{Re}(E_{0y}E_{0z}^*)$ 计算。由 $\operatorname{tr}C=A^2+B^2$、$\det C=A^2B^2\sin^2\delta$，得长、短半轴 $b_1\ge b_2\ge 0$：

$$
b_{1,2}^2=\frac{A^2+B^2\ \pm\
\sqrt{(A^2-B^2)^2+4A^2B^2\cos^2\delta}}{2}.
$$

两条整轴的长度分别为 $2b_1$ 和 $2b_2$。由行列式还得 $b_1b_2=|AB\sin\delta|$。原解中带符号的 $AB\sin\delta$ 表示有向面积因子，取半轴长度时要加绝对值。只剩一个电场分量时，唯一非零的半轴等于该分量的振幅，也可用来检验英文半轴式中漏掉的因子 $1/2$。

设长轴与 $y$ 轴的夹角为 $\theta$。将 $C$ 沿单位矢量 $(\cos\theta,\sin\theta)$ 的投影取到最大，等价于最大化

$$
\frac{A^2+B^2}{2}+\frac{A^2-B^2}{2}\cos 2\theta
  +AB\cos\delta\,\sin 2\theta.
$$

因此长轴的方向为

$$
2\theta=\operatorname{atan2}\!\left(2AB\cos\delta,\ A^2-B^2\right)
\pmod{2\pi},
$$

短轴沿 $\theta+\pi/2$。使用双参数反正切可确定长轴所在的象限。两半轴相等且非零时为圆偏振，轴的方向可以任取。$b_2=0<b_1$ 时为线偏振，长轴就是电场的振动方向。

### 电场的转向

在固定位置，$\dot{\boldsymbol E}=\omega(-\boldsymbol u\sin\psi+\boldsymbol v\cos\psi)$，因而

$$
(\boldsymbol E\times\dot{\boldsymbol E})_x
=\omega(\boldsymbol u\times\boldsymbol v)_x
=\omega\operatorname{Im}(E_{0z}E_{0y}^*).
$$

此量为正时，电场按绕 $+x$ 轴的右手方向转动，为负时反向，为零时电场沿直线振动或为零。若 $E_{0y}\ne 0$，转向也可由 $\operatorname{Im}(E_{0z}/E_{0y})$ 的符号读出。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The problem consists in determining the vector $\mathbf{b} = \mathbf{b}_1 + i\mathbf{b}_2$ , whose square is real. We have from (48.7):

$$
\mathbf {E} _ {0} \cdot \mathbf {E} _ {0} ^ {*} = b _ {1} ^ {2} + b _ {2} ^ {2}, \quad \mathbf {E} _ {0} \times \mathbf {E} _ {0} ^ {*} = - 2 i \mathbf {b} _ {1} \times \mathbf {b} _ {2},\tag{1}
$$

or

$$
b _ {1} ^ {2} + b _ {2} ^ {2} = A ^ {2} + B ^ {2}, \quad b _ {1} b _ {2} = A B \sin \delta ,
$$

where we have introduced the notation

$$
\left| E _ {0 y} \right| = A, \quad \left| E _ {0 z} \right| = B, \quad \frac {E _ {0 z}}{B} = \frac {E _ {0 y}}{A} e ^ {i \delta}
$$

for the absolute values of $E_{0y}$ and $E_{0z}$ and for the phase difference $\delta$ between them. Then

$$
b _ {1, 2} = \sqrt {A ^ {2} + B ^ {2} + 2 A B \sin \delta} \pm \sqrt {A ^ {2} + B ^ {2} - 2 A B \sin \delta},\tag{2}
$$

from which we get the magnitudes of the semiaxes of the polarization ellipse.

To determine their directions (relative to the arbitrary initial axes $y$ and $z$ ) we start from the equality

$$
\operatorname{Re} \left\{\left(\mathbf {E} _ {0} \cdot \mathbf {b} _ {1}\right) \left(\mathbf {E} _ {0} ^ {*} \cdot \mathbf {b} _ {2}\right) \right\} = 0,
$$

which is easily verified by substituting $\mathbf{E}_0 = (\mathbf{b}_1 + i\mathbf{b}_2)e^{-ta}$ . Writing out this equality in the $y, z$ coordinates, we get for the angle $\theta$ between the direction of $\mathbf{b}_1$ and the $y$ axis:

$$
\tan 2 \theta = \frac {2 A B \cos \delta}{A ^ {2} - B ^ {2}}.\tag{3}
$$

The direction of rotation of the field is determined by the sign of the x component of the vector $b_{1} \times b_{2}$ . Taking its expression from (1)

$$
2 i (\mathbf {b} _ {1} \times \mathbf {b} _ {2}) _ {x} = E _ {0 z} E _ {0 y} ^ {*} - E _ {0 z} ^ {*} E _ {0 y} = | E _ {0 y} | ^ {2} \left\{\left(\frac {E _ {0 z}}{E _ {0 y}}\right) - \left(\frac {E _ {0 z}}{E _ {0 y}}\right) ^ {*} \right\},
$$

we see that the direction of $b_{1} \times b_{2}$ (whether it is along or opposite to the positive direction of the x axis), and the sign of the rotation (whether in the same direction, or opposite to the direction of a right-hand screw along the x axis) are given by the sign of the imaginary part of the ratio $E_{0z}/E_{0y}$ (plus for the first case and minus for the second). This is a generalization of the rule (48.11) for the case of circular polarization.

C.T.F.

[Source: The Classical Theory of Fields, §48, Problem 1, English PDF p. 129.]

---
