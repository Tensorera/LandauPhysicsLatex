## 题面

> [英文第 2 卷 · §78 · 第 8 题 · 原书 PDF 第 231 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s78-problems.tex)

一个电荷在由各个方向的电磁波叠加而成的辐射场中运动。在辐射场的参考系中，各传播方向的分布是各向同性的。求辐射场对该电荷施加的平均力。

## 解答

### 解题思路

先在电荷的瞬时静止系中用单束波的辐射压确定散射力，再将它写成四维协变形式。各向同性辐射的能量通量为零、压强为能量密度的三分之一，把这两个条件代入即可求得运动电荷所受的力。

### 构造满足四速度归一化的散射四力

采用号差 $(+---)$，令 $ds=c\,d\tau$，$u^i=dx^i/ds$，故 $u^iu_i=1$。用 $\sigma$ 表示本节自由电荷散射近似下的截面。在电荷瞬时静止系中，若一束波的能量密度为 $W'$，其能量通量是 $cW'$，入射方向的平均力为 $\sigma W'$。以 $T^{ik}$ 表示辐射的能量动量张量，则 $(\sigma/c)T^{ik}u_k$ 的空间分量在这个系中正好给出该力除以 $c$。

由于粒子静质量固定，四力 $mc\,du^i/ds$ 必须与 $u^i$ 正交。将上述向量沿 $u^i$ 的分量扣除，得到
$$
mc\frac{du^i}{ds}
=\frac{\sigma}{c}
\left(T^{ik}u_k-u^i T^{kl}u_k u_l\right).
$$
第二项中的缩并必须是标量 $T^{kl}u_k u_l$，这样才能保证右侧与 $u_i$ 缩并后为零。这个表达式对 $T^{ik}$ 线性，因此可直接用于各方向的波叠加后的平均张量。

### 求各向同性辐射场中的三维力

在辐射各向同性的参考系中，令总能量密度为 $W$。由旋转对称性，$T^{0\alpha}=0$，$T^{\alpha\beta}=P\delta_{\alpha\beta}$。电磁场的能量动量张量无迹，所以 $W-3P=0$，即 $P=W/3$。

令 $\boldsymbol\beta=\mathbf v/c$、$\gamma=(1-\beta^2)^{-1/2}$。四速度为 $u^i=\gamma(1,\boldsymbol\beta)$，其空间协变分量取负号。于是
$$
T^{\alpha k}u_k=-\frac W3\gamma\beta^\alpha,\qquad
T^{kl}u_k u_l=W\gamma^2\left(1+\frac{\beta^2}{3}\right).
$$
代入四力的空间分量，用 $1+\gamma^2(3+\beta^2)=4\gamma^2$，得
$$
mc\frac{du^\alpha}{ds}=-\frac{4\sigma W}{3c}\gamma^3\beta^\alpha.
$$
最后利用 $ds=c\,dt/\gamma$ 和 $\mathbf p=m\gamma\mathbf v$，得到该参考系中的平均力
$$
\boxed{
\frac{d\mathbf p}{dt}
=-\frac{4\sigma W}{3c}\frac{\mathbf v}{1-v^2/c^2}.
}
$$
力的方向与电荷的运动方向相反。在线性低速极限 $v\ll c$，才可取 $\gamma\simeq1$，此时 $m\,d\mathbf v/dt\simeq-4\sigma W\mathbf v/(3c)$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: We write the equation of motion of the charge in four-dimensional form,

$$
m c \frac {d u ^ {i}}{d s} = g ^ {i}.
$$

To determine the four-vector $g^{i}$ , we note that in a system of reference in which the charge is at rest at a given moment, in the presence of a single wave propagating along a definite direction (say, along the X axis), the equation of motion is $(v_{x} \equiv v)$

$$
m \frac {d v}{d t} = \sigma W
$$

(we omit the average sign throughout). This means that the X-component of the vector $g^{i}$ must become $(W/c)\sigma$ . The four-vector $(\sigma/c)T^{itc}u_{tc}$ has this property, where $T^{itc}$ is the energy-momentum tensor of the wave, and $u^{i}$ is the four-velocity of the charge. In addition, $g^{i}$ must satisfy the condition $g^{i}u_{i}=0$ . This can be achieved by adding to the previous expression a four-vector of the form $\alpha u^{i}$ ,

where $\alpha$ is a scalar. Determining $\alpha$ suitably, we obtain

$$
m c \frac {d u ^ {i}}{d s} = \frac {\sigma}{c} \left(T ^ {i k} u _ {k} - u ^ {i} u _ {k} u _ {i} T ^ {k l}\right).\tag{1}
$$

In an electromagnetic field of isotropic radiation, the Poynting vector vanishes because of symmetry, and the stress tensor $\sigma_{\alpha\beta}$ must have the form const $\cdot\delta_{\alpha\beta}$ . Noting also that we must have $T_{i}^{t}=0$ , so that $\sigma_{\alpha\beta}=T_{0}^{0}=W$ , we find

$$
\sigma_ {\alpha \beta} = \frac {W}{3} \delta_ {\alpha \beta}.
$$

Substituting these expressions in (1), we find for the force acting on the charge:

$$
\frac {d}{d t} \left(\frac {m v}{\sqrt {1 - \frac {v ^ {2}}{c ^ {2}}}}\right) = - \frac {4 W \sigma v}{3 c \left(1 - \frac {v ^ {2}}{c ^ {2}}\right)}.
$$

This force acts in the direction opposite to the motion of the charge, i.e. the charge experiences a retardation. We note that for $v \leqslant c$ , the retarding force is proportional to the velocity of the charge:

$$
m \frac {d v}{d t} = - \frac {4 W \sigma v}{3 c}.
$$

[Source: The Classical Theory of Fields, §78, Problem 8, English PDF pp. 231–232.]

---
