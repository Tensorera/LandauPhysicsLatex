## 题面

> [中文第 10 卷 · §10 · 第 2 题 · 原书 PDF 第 45 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch01-ex-s10-problems.tex) / [英文第 10 卷 · §10 · 第 2 题 · 原书 PDF 第 44 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch01-ex-s10-problems.tex)

沿用第1题的稀薄单原子气体和首项近似，在黏度的展开式（10.13）中只保留首项，求气体的剪切黏度。

## 解答

### 解题思路

剪切应力由速度的无迹二阶矩决定，因而用这个张量作首项基函数。求出它的碰撞增量，再与第1题热流基函数的增量比较，可以直接建立黏度和热导率的关系。

### 剪切应力的首项投影

沿用 $k_{\mathrm B}=1$、$\beta=m/(2T)$ 和第1题的麦克斯韦权重。定义无迹张量及剪切形变率
$$
H_{ij}(\mathbf v)=v_iv_j-\frac13v^2\delta_{ij},
\qquad
E_{ij}=\frac12(\partial_iV_j+\partial_jV_i)
-\frac13\delta_{ij}\nabla\cdot\mathbf V,
$$
其中 $\mathbf V$ 在此式中是气体的宏观速度。局部麦克斯韦分布的剪切流项是 $2\beta f_{\mathrm M}H_{ij}E_{ij}$。首项近似取 $\delta f=-C_\eta f_{\mathrm M}H_{ij}E_{ij}$，并定义
$$
\mathcal I_\eta=\int\varphi(\mathbf v)\varphi(\mathbf v_1)\,
g\,\Delta H_{ij}\Delta H_{ij}\,d^3v\,d^3v_1\,d\sigma.
$$

无迹对称张量有五个独立分量。各向同性使投影到给定 $E_{ij}$ 上的平方平均等于全缩并结果乘以 $E_{ij}E_{ij}/5$。碰撞前后和粒子交换的对称化仍给出 $1/4$，故投影方程为
$$
\frac{2\beta n}{5}\langle H_{ij}H_{ij}\rangle
=\frac{C_\eta n^2}{20}\mathcal I_\eta.
$$
由 $H_{ij}H_{ij}=2v^4/3$ 和 $\langle v^4\rangle=15/(4\beta^2)$，得 $C_\eta=20/(n\beta\mathcal I_\eta)$。将 $\delta f$ 代入无迹动量通量 $m\int H_{ij}\delta f\,d^3v=-2\eta E_{ij}$，得到
$$
\eta=\frac{mnC_\eta}{10}\langle H_{ij}H_{ij}\rangle
=\frac{5m}{\beta^3\mathcal I_\eta}.
$$
按原展开式的归一化，$b_{00}=\beta^3\mathcal I_\eta/4$，因而
$$
B_0=\frac{nC_\eta}{\beta^2}=\frac5{b_{00}},
\qquad
\eta=\frac{5m}{4b_{00}}.
$$

### 与热导率的关系

用第1题的质心速度和相对速度 $\mathbf g$ 表示两原子的速度。碰撞前后质心速度相同，$g'=g$，所以质心项和迹项都在取差时消去，
$$
\Delta H_{ij}=\frac12(g'_ig'_j-g_ig_j).
$$
若把碰撞增量定义成碰撞前减碰撞后，右边整体反号，平方不变。缩并得
$$
\Delta H_{ij}\Delta H_{ij}
=\frac14\big[g'^4+g^4-2(\mathbf g\cdot\mathbf g')^2\big]
=\frac12g^4\sin^2\theta.
$$
第1题中，热流基函数平方增量对质心速度的完整高斯平均为 $(\beta/2)g^4\sin^2\theta$。其余碰撞权重相同，故 $\mathcal I_q=\beta\mathcal I_\eta$，从而
$$
b_{00}=a_{11},
\qquad
\boxed{\eta=\frac{4m}{15}\kappa}.
$$

每原子的定压热容为 $c_p=5/2$。设运动黏度为 $\nu=\eta/(nm)$，温度传导率为 $\chi=\kappa/(nc_p)$，则首项近似给出
$$
\boxed{\mathrm{Pr}=\frac{\nu}{\chi}
=\frac{\eta c_p}{m\kappa}=\frac23}.
$$
两种输运系数中的散射积分在比值中抵消，因此首项近似下这个数值与原子间的相互作用定律无关。

对于 $U(r)=\alpha/r^4$，散射的长度尺度随 $g^{-1/2}$ 变化，所以固定散射角下的截面因子正比于 $g^{-1}$。碰撞核 $g\,d\sigma$ 因而与相对速率无关，线性化碰撞算符在相应的低阶速度多项式空间中封闭。剪切的无迹二次基函数，以及剔除守恒动量后的热流三次基函数，各自构成封闭的投影，首项结果在此情形下是精确的。代入该势的散射截面积分所得数值为
$$
\kappa=3.04\,\frac{T}{\sqrt{m\alpha}},
\qquad
\eta=0.81\,T\sqrt{\frac{m}{\alpha}}.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We find in a similar manner

$$
B _ {0} = 5 / b _ {0 0}, \quad \eta = 5 m / 4 b _ {0 0}
$$

In the integral (10.15) with 1 = s = 0,

$$
\Delta (v _ {o} v _ {\beta} - \frac {1}{3} v ^ {2} \delta_ {o \beta}) = \frac {1}{2} (v _ {r e t, o} v _ {r e t, \beta} - v _ {r e t, o} ^ {\prime} v _ {r e t, \beta} ^ {\prime}).
$$

The square of this is

$$
\frac {1}{2} c _ {\text {rel}} ^ {4} \sin^ {2} \theta .
$$

Integration over $d^{\mathrm{V}}$ and over the directions of $\mathbf{v}_{\mathrm{rel}}$ shows that $b_{10} = a_{11}$ , so that

$$
\eta = 4 m \kappa / 1 5.\tag{3}
$$

For a monatomic gas, the specific heat $c_{p} = 5/2$ ; hence the ratio of the kinematic viscosity $\nu = \eta/Nm$ to the thermometric conductivity $\chi = \kappa/Nc_{p}$ , called the Prandtl number, is, in this approximation

$$
v / x = 2 / 3\tag{4}
$$

whatever the law of interaction of the atoms. $^{†}$

<!-- Source footnote, PDF p. 44 -->
† For a gas with the interaction law $U=\alpha/r^4$, formulae (1)–(4) become exact, and lead to the values

$$
\kappa=3.04T(m\alpha)^{-1/2},\quad \eta=0.81T(m/\alpha)^{1/2}.
$$

---
