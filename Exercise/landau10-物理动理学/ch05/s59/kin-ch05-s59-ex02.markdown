## 题面

> [中文第 10 卷 · §59 · 第 2 题 · 原书 PDF 第 251 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch05-ex-s59-problems.tex) / [英文第 10 卷 · §59 · 第 1 题 · 原书 PDF 第 264 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch05-ex-s59-problems.tex)

等离子体沿 $x$ 方向不均匀，由沿 $z$ 方向的磁场约束。已知稳态温度分布 $T(x)$，在电子回旋频率远大于电子—离子碰撞频率的条件 $\omega_{B\mathrm e}\gg\nu_{\mathrm{ei}}$ 下，求密度和磁场的分布。采用高斯单位制，温度以能量为单位。电子和离子取共同局部温度，单电荷情形取 $z=1$。

## 解答

### 解题思路

稳态约束使横向粒子通量和电流的 $x$ 分量为零，但温度梯度仍会驱动 $y$ 向电流。用安培定律把该电流换成磁压梯度，再与横向总压平衡联立，就能由给定的 $T(x)$ 求出密度和磁场。

### 由热电流求磁压梯度

写 $\boldsymbol B=B(x)\hat{\boldsymbol z}$，电子数密度记为 $N_{\mathrm e}(x)$。约束给出 $V_x=j_x=0$，所以电子和离子各自的粒子通量在 $x$ 方向都为零。为求强场下的热电流，在局部离子参考系中取各向同性的电子麦克斯韦分布 $f_0$。记 $\mathcal K=mv^2/2$，则空间梯度和电场对电子分布的驱动为 $-v_x f_0 H(v)$，其中

$$
H(v)=\frac{d\ln N_{\mathrm e}}{dx}
+\left(\frac{\mathcal K}{T}-\frac32\right)\frac{d\ln T}{dx}
+\frac{eE'_x}{T}.
$$

$E'_x$ 为离子参考系中的横向电场。写一阶角谐波为 $\delta f=f_0[a(v)v_x+b(v)v_y]$。电子回旋算子为 $\omega_{B\mathrm e}\partial_\varphi$，因此在强场下，最低阶和下一阶分别给出

$$
b(v)=-\frac{H(v)}{\omega_{B\mathrm e}},\qquad
a(v)=-\frac{\nu_{\mathrm{ei}}(v)H(v)}{\omega_{B\mathrm e}^2}.
$$

对第二式只需使用它的粒子通量矩。即使计入电子—电子碰撞，该碰撞项的动量矩为零，所以零通量条件仍是 $\int v_x^2 f_0\nu_{\mathrm{ei}} H\,d^3p=0$。库仑频率 $\nu_{\mathrm{ei}}(v)\propto v^{-3}$，角积分后的速率权重为 $v e^{-mv^2/(2T)}\,dv$，在该权重下 $\langle\mathcal K/T\rangle=1$。零通量条件于是消去 $H$ 的常数项，给出

$$
H(v)=\left(\frac{\mathcal K}{T}-1\right)\frac{d\ln T}{dx}.
$$

计算 $y$ 向电流时，$v_y^2 f_0$ 的径向权重为 $v^4 e^{-mv^2/(2T)}\,dv$，相应的 $\langle\mathcal K/T\rangle=5/2$。由 $\int v_y^2f_0\,d^3p=N_{\mathrm e}T/m$ 得

$$
j_y=-e\int v_y\,\delta f\,d^3p
=\frac{3eN_{\mathrm e}}{2m\omega_{B\mathrm e}}\frac{dT}{dx}
=\frac{3cN_{\mathrm e}}{2B}\frac{dT}{dx}.
$$

准中性保证总电流在转回实验室参考系时保持这一数值。安培定律的 $y$ 分量为 $j_y=-(c/4\pi)dB/dx$。代入得到

$$
\boxed{\frac{d}{dx}\left(\frac{B^2}{8\pi}\right)
=-\frac32 N_{\mathrm e}\frac{dT}{dx}}.
$$

因此沿着温度升高的方向，磁压降低。

### 联立总压平衡并积分

忽略强场展开中更高阶的黏性项，稳态 $x$ 向力平衡给出

$$
\frac{d}{dx}(P_{\mathrm e}+P_{\mathrm i})=\frac{j_yB}{c}
=-\frac{d}{dx}\left(\frac{B^2}{8\pi}\right).
$$

对单电荷等离子体，$N_{\mathrm i}=N_{\mathrm e}$，于是

$$
2N_{\mathrm e}T+\frac{B^2}{8\pi}=P_{\rm tot},
$$

其中 $P_{\rm tot}$ 是常数。对上式求导，代入磁压梯度，得到

$$
2T\frac{dN_{\mathrm e}}{dx}+\frac12N_{\mathrm e}\frac{dT}{dx}=0,
\qquad
\frac{d\ln N_{\mathrm e}}{dx}=-\frac14\frac{d\ln T}{dx}.
$$

若参考点 $x_0$ 处的值为 $T_0,N_0,B_0$，所求分布为

$$
\boxed{
N_{\mathrm e}(x)=N_0\left(\frac{T_0}{T(x)}\right)^{1/4},
\qquad
B^2(x)=B_0^2+16\pi\bigl[N_0T_0-N_{\mathrm e}(x)T(x)\bigr]
}.
$$

磁场方向取约束场在参考点的方向。这组分布适用于 $B^2>0$ 且强磁化条件沿所讨论区域成立的范围。若离子带固定电荷 $ze$，在相同的共同温度与强场输运近似下，总热压为 $(1+1/z)N_{\mathrm e}T$，相应有

$$
N_{\mathrm e}T^{\,1-\frac{3}{2(1+1/z)}}=\mathrm{const.},
\qquad
(1+1/z)N_{\mathrm e}T+\frac{B^2}{8\pi}=\mathrm{const.}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The gradients of the temperature T and the pressure P are in the x-direction, and so is the electric field E (a potential field in the stationary case) which results from the inhomogeneity of the plasma. The confinement signifies that there is no movement of the plasma or electric current in the x-direction: $V_{x}=0$ , $j_{x}=0$ .

Using these results and Maxwell's equation $\mathrm{curl}B = 4\pi \mathrm{j} / c$ we obtain by taking the y-component of (58.13)

$$
(c / 4 \pi) d B / d x = - j _ {y} = \mathcal {K} \sigma_ {x} B d T / d x.
$$

Substitution of (59.17) for $N\sigma_{1}$ gives

$$
\frac {d}{d x} \left(\frac {B ^ {2}}{8 \pi}\right) = - \frac {3}{2} N _ {\bullet} \frac {d T}{d x}.\tag{1}
$$

The magnetic field is "expelled" from the hotter parts of the plasma.

By taking the $x$ -component of (58.3) and neglecting the viscosity terms which make a contribution of a higher order of smallness in $1 / B$ , we obtain a second equation.

$$
d (P _ {e} + P _ {i}) / d x = j, B / c,
$$

which by means of the same Maxwell's equation can be converted (when z = 1) to

$$
2 N _ {e} T + B ^ {2} / 8 \pi = \text { constant }.\tag{2}
$$

Equation (1) may be put in a more convenient form by eliminating the magnetic field by means of equation (2). After integration, we have

$$
N _ {e} T ^ {1 / 4} = \text { constant }.\tag{3}
$$

The formulae (2) and (3) give the solution. The temperature distribution comes from the equation of thermal conduction.

---
