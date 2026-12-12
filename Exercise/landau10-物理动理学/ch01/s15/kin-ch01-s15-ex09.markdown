## 题面

> [中文第 10 卷 · §15 · 第 9 题 · 原书 PDF 第 73 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch01-ex-s15-problems.tex) / [英文第 10 卷 · §15 · 第 9 题 · 原书 PDF 第 74 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch01-ex-s15-problems.tex)

两个平行固体平面相距 $L$，气体的平均自由程 $l$ 满足 $L\ll l$。两平面沿自身平面以相对速率 $V$ 滑动，温度分别为 $T_1$ 和 $T_2$。假设分子与两平面碰撞时完全适应，求两平面之间单位面积上的摩擦力。取 $k_{\mathrm B}=1$。

## 解答

### 解题思路

间隙里的分子可分为从两壁出射的两群，每群携带的平均切向动量由上一次碰壁的壁速决定。先由零净法向粒子流求两群共有的单向通量，再乘以每次碰壁的平均切向动量变化。

### 求两壁之间的单向通量

取平面 1 静止，平面 2 以 $V\boldsymbol e_x$ 运动，$\boldsymbol e_y$ 由平面 1 指向平面 2。忽略气体分子间碰撞。设从平面 1 和 2 出发的分子在间隙中的数密度分别为 $N_1$、$N_2$，总数密度为 $N=N_1+N_2$。按速度体积归一化的分布为

$$
f(\boldsymbol v)=
\begin{cases}
2N_1\left(\dfrac{m}{2\pi T_1}\right)^{3/2}
 \exp\!\left(-\dfrac{mv^2}{2T_1}\right), & v_y>0,\\[6pt]
2N_2\left(\dfrac{m}{2\pi T_2}\right)^{3/2}
 \exp\!\left(-\dfrac{m|\boldsymbol v-V\boldsymbol e_x|^2}{2T_2}\right), & v_y<0.
\end{cases}
$$

因每群只占半个速度空间，所以归一化中有因子 $2$。对各半空间以 $|v_y|$ 加权积分，得到单向通量 $\nu_i=N_i\sqrt{2T_i/(\pi m)}$。稳态下壁面没有净粒子交换，故

$$
N_1\sqrt{T_1}=N_2\sqrt{T_2},
\qquad
\nu_1=\nu_2\equiv\nu
=N\sqrt{\frac{2}{\pi m}}\,
\frac{\sqrt{T_1T_2}}{\sqrt{T_1}+\sqrt{T_2}}.
$$

### 求切向动量交换

从平面 2 出发的分子带有平均切向动量 $mV\boldsymbol e_x$，到达平面 1 并完全适应后，重新逸出的平均切向动量为零，所以平面 1 受到沿 $+x$ 的力。到达平面 2 的分子平均切向动量为零，逸出时获得 $mV\boldsymbol e_x$，所以平面 2 受到沿 $-x$ 的力。记两壁所受单位面积的摩擦力为 $\boldsymbol F_1,\boldsymbol F_2$，得

$$
\boxed{
\boldsymbol F_1=-\boldsymbol F_2
=m\nu V\boldsymbol e_x
=VN\sqrt{\frac{2m}{\pi}}\,
\frac{\sqrt{T_1T_2}}{\sqrt{T_1}+\sqrt{T_2}}\boldsymbol e_x.}
$$

给定解答列出的正值对应摩擦力大小。按这里指定的 $+x$ 方向，运动平面 2 所受力的 $x$ 分量为负。

两群分子贡献的法向动量通量相加，壁面所受压强为 $P=N_1T_1+N_2T_2$。当 $T_1=T_2=T$ 时，$N_1=N_2=N/2$ 且 $P=NT$，所以摩擦力大小为

$$
|\boldsymbol F_2|=VP\sqrt{\frac{m}{2\pi T}},
$$

其中乘在 $V$ 前面的系数与题 6 的 $\theta_0$ 一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let plane 1 (at temperature $T_1$ ) be at rest, and plane 2 be moving at speed $V$ in the $x$ -direction, and let the $y$ -direction be from plane 1 to plane 2. Molecules with speeds $v_1 > 0$ and $v_2 < 0$ are reflected from planes 1 and 2 respectively; with complete accommodation, their distribution functions are

$$
f = \frac {2 N _ {1}}{(2 \pi m T _ {1}) ^ {3 / 2}} \exp \left(- \frac {m v ^ {2}}{2 T _ {1}}\right) \quad \text { for } \quad v _ {y} > 0,
$$

$$
f = \frac {2 N _ {2}}{(2 \pi m T _ {2}) ^ {3 / 2}} \exp \left(- \frac {m (\mathbf {v} - \mathbf {V}) ^ {2}}{2 T _ {2}}\right) \quad \text { for } \quad v _ {\mathrm{y}} <   0,
$$

<!-- Source PDF p. 75 -->

where $N_{1}$ and $N_{2}$ are the corresponding number densities of particles; the total density $N = N_{1} + N_{2}$ . The condition of zero total flux in the y-direction gives

$$
N _ {1} \vee T _ {1} = N _ {2} \vee T _ {2}.
$$

A pressure $P = N_{1}T_{1} + N_{2}T_{2}$ acts on each plane, and the frictional force per unit area is

$$
\begin{array}{r l} F _ {2} = - F _ {1} = m V \int_ {v _ {3} > 0} v _ {3} f d ^ {3} p \\ & = V N _ {2} \vee (2 m T _ {2} / \pi) \\ & = V N \vee (2 m / \pi) (T _ {1} T _ {2}) ^ {1 / 2} / (T _ {1} ^ {1 / 2} + T _ {2} ^ {1 / 2}). \end{array}
$$

If $\mathbf{T}_1 = \mathbf{T}_2 = \mathbf{T}$ , then

$$
F _ {2} = - F _ {1} = V P \vee (m / 2 \pi T).
$$

in agreement with (15.15) and (15.16).

---
