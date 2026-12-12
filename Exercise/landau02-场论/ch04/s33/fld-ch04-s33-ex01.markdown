## 题面

> [中文第 2 卷 · §33 · 第 1 题 · 原书 PDF 第 106 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch04-ex-s33-problems.tex)

求电磁场的能量密度、能流密度和应力张量各分量在洛伦兹变换下的变换规律。

## 解答

### 解题思路

把能量密度、能流密度和应力写成同一个四维张量的分量。将相对运动方向取为 $x$ 轴后，洛伦兹变换只混合时间指标和 $x$ 指标，据此便可逐组算出所有分量。

### 张量约定与变换方向

设 $K'$ 相对于 $K$ 沿 $x$ 轴以速度 $V$ 运动，记 $\beta=V/c$、$\gamma=(1-\beta^2)^{-1/2}$。以下将 $K'$ 中的分量变换到 $K$。取 $x^0=ct$，记能量密度为 $W$，能流密度为 $\boldsymbol S$，麦克斯韦应力张量为 $\sigma_{ij}$。在本题的应力符号约定下，$T^{ij}=-\sigma_{ij}$，于是

$$
T^{\mu\nu}=
\begin{pmatrix}
W&S_x/c&S_y/c&S_z/c\\
S_x/c&-\sigma_{xx}&-\sigma_{xy}&-\sigma_{xz}\\
S_y/c&-\sigma_{xy}&-\sigma_{yy}&-\sigma_{yz}\\
S_z/c&-\sigma_{xz}&-\sigma_{yz}&-\sigma_{zz}
\end{pmatrix}.
$$

从 $K'$ 到 $K$ 有 $ct=\gamma(ct'+\beta x')$ 和 $x=\gamma(x'+\beta ct')$。令 $\Lambda$ 为这一变换的矩阵，由二阶反变张量的变换律，

$$
T^{\mu\nu}=\Lambda^\mu{}_\rho\Lambda^\nu{}_\lambda T'^{\rho\lambda}.
$$

### 时间和纵向分量

时间与纵向指标各变换一次。利用 $T'^{0x}=T'^{x0}$，得

$$
\begin{aligned}
T^{00}&=\gamma^2(T'^{00}+2\beta T'^{0x}+\beta^2 T'^{xx}),\\
T^{0x}&=\gamma^2\big[(1+\beta^2)T'^{0x}+\beta(T'^{00}+T'^{xx})\big],\\
T^{xx}&=\gamma^2(T'^{xx}+2\beta T'^{0x}+\beta^2 T'^{00}).
\end{aligned}
$$

代入各分量的物理含义，得到

$$
\begin{aligned}
W&=\gamma^2\left(W'+\frac{2V}{c^2}S_x'-\frac{V^2}{c^2}\sigma_{xx}'\right),\\
S_x&=\gamma^2\left[\left(1+\frac{V^2}{c^2}\right)S_x'+V(W'-\sigma_{xx}')\right],\\
\sigma_{xx}&=\gamma^2\left(\sigma_{xx}'-\frac{2V}{c^2}S_x'-\frac{V^2}{c^2}W'\right).
\end{aligned}
$$

所给中文材料的 $W$ 式在 $VS_x'/c^2$ 前漏了因子 $2$。两个时间指标各产生一个交叉项，分别含 $T'^{0x}$ 和 $T'^{x0}$。

### 含横向指标的分量

对 $a=y,z$，横向指标不参与混合，因此 $T^{0a}=\gamma(T'^{0a}+\beta T'^{xa})$，$T^{xa}=\gamma(T'^{xa}+\beta T'^{0a})$。具体为

$$
\begin{aligned}
S_y&=\gamma(S_y'-V\sigma_{xy}'),&
S_z&=\gamma(S_z'-V\sigma_{xz}'),\\
\sigma_{xy}&=\gamma\left(\sigma_{xy}'-\frac{V}{c^2}S_y'\right),&
\sigma_{xz}&=\gamma\left(\sigma_{xz}'-\frac{V}{c^2}S_z'\right).
\end{aligned}
$$

两个指标都横向时，得到

$$
\sigma_{yy}=\sigma_{yy}',\qquad
\sigma_{zz}=\sigma_{zz}',\qquad
\sigma_{yz}=\sigma_{yz}'.
$$

应力张量对称，其余分量由 $\sigma_{ji}=\sigma_{ij}$ 给出。反向变换可交换带撇和不带撇的量，并令 $V\to -V$。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解：设 $K'$ 坐标系相对于 $K$ 系沿 $x$ 轴以速度 $V$ 运动. 将 §6 习题1的公式用于对称张量 $T^{ik}$ ，我们得到：

$$
W = \frac {1}{1 - \frac {V ^ {2}}{c ^ {2}}} \left(W ^ {\prime} + \frac {V}{c ^ {2}} S _ {x} ^ {\prime} - \frac {V ^ {2}}{c ^ {2}} \sigma_ {x x} ^ {\prime}\right),
$$

$$
S _ {x} = \frac {1}{1 - \frac {V ^ {2}}{c ^ {2}}} \left[ \left(1 + \frac {V ^ {2}}{c ^ {2}}\right) S _ {x} ^ {\prime} + V W ^ {\prime} - V \sigma_ {x x} ^ {\prime} \right],
$$

$$
S _ {y} = \frac {1}{\sqrt {1 - \frac {V ^ {2}}{c ^ {2}}}} (S _ {y} ^ {\prime} - V \sigma_ {x y} ^ {\prime}),
$$

$$
\sigma_ {x x} = \frac {1}{1 - \frac {V ^ {2}}{c ^ {2}}} \left(\sigma_ {x x} ^ {\prime} - 2 \frac {V}{c ^ {2}} S _ {x} ^ {\prime} - \frac {V ^ {2}}{c ^ {2}} W ^ {\prime}\right),
$$

$$
\sigma_ {y y} = \sigma_ {y y} ^ {\prime}, \quad \sigma_ {z z} = \sigma_ {z z} ^ {\prime}, \quad \sigma_ {y z} = \sigma_ {y z} ^ {\prime},
$$

$$
\sigma_ {x y} = \frac {1}{\sqrt {1 - \frac {V ^ {2}}{c ^ {2}}}} \left(\sigma_ {x y} ^ {\prime} - \frac {V}{c ^ {2}} S _ {y} ^ {\prime}\right)
$$

及对于 $S_{z}$ 和 $\sigma_{xz}$ 的类似的公式.

---
