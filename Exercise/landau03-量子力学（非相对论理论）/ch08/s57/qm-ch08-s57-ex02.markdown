## 题面

> [中文第 3 卷 · §57 · 第 2 题 · 原书 PDF 第 212 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch08-ex-s57-problems.tex) / [英文第 3 卷 · §57 · 第 2 题 · 原书 PDF 第 229 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch08-ex-s57-problems.tex)

求自旋算符作用在自旋为 $1$ 的粒子的矢量波函数 $\boldsymbol\Psi$ 上的公式。自旋算符以 $\hbar$ 为单位。

## 解答

### 解题思路

先用二阶对称旋量的两个指标计算 $\hat s_z$ 的作用，因为每个指标的 $z$ 投影已知。再换回笛卡尔矢量分量，用旋转对称性得到沿任意方向的公式。

### 从对称旋量得到矢量形式

记矢量波函数的分量为 $\psi_x,\psi_y,\psi_z$，并令 $\psi_\pm=\psi_x\pm i\psi_y$。沿用旋量变换

$$
\psi^{11}=\frac{i}{\sqrt2}\psi_-,
\qquad
\psi^{22}=-\frac{i}{\sqrt2}\psi_+,
\qquad
\psi^{12}=-\frac{i}{\sqrt2}\psi_z.
$$

总自旋算符对两个旋量指标各作用一次。指标 $1$ 和 $2$ 的 $\hat s_z$ 本征值分别为 $\tfrac12$ 和 $-\tfrac12$，所以 $\psi^{11},\psi^{22},\psi^{12}$ 的投影依次为 $+1,-1,0$。转回矢量分量便有

$$
\hat s_z\psi_+=-\psi_+,\qquad
\hat s_z\psi_-=\psi_-,\qquad
\hat s_z\psi_z=0.
$$

将前两个等式相加、相减，得到

$$
(\hat s_z\boldsymbol\Psi)_x=-i\psi_y,\qquad
(\hat s_z\boldsymbol\Psi)_y=i\psi_x,\qquad
(\hat s_z\boldsymbol\Psi)_z=0.
$$

英文对照在这组等式的前两项中把算符下标写成了 $x$。这里求的是绕 $z$ 轴的旋转生成元，所以它混合 $x,y$ 分量，且在 $z$ 分量上给出零。对坐标轴作循环置换，三个算符的作用可合写为

$$
\begin{aligned}
\hat s_x\boldsymbol\Psi&=(0,-i\psi_z,i\psi_y)^{\mathsf T},\\
\hat s_y\boldsymbol\Psi&=(i\psi_z,0,-i\psi_x)^{\mathsf T},\\
\hat s_z\boldsymbol\Psi&=(-i\psi_y,i\psi_x,0)^{\mathsf T}.
\end{aligned}
$$

取 Levi-Civita 符号 $\epsilon_{xyz}=1$，以上结果即

$$
\boxed{\displaystyle
(\hat s_i\boldsymbol\Psi)_k=-i\sum_l\epsilon_{ikl}\psi_l,
\qquad
\hat s_{\mathbf n}\boldsymbol\Psi=i\,\mathbf n\times\boldsymbol\Psi,
}
$$

其中 $\mathbf n$ 是投影方向的单位矢量。

### 垂直于实部和虚部所在平面的自旋投影

写 $\boldsymbol\Psi=e^{i\alpha}(\mathbf u+i\mathbf v)$，其中 $\mathbf u,\mathbf v$ 为实矢量。由于 $\boldsymbol\Psi\cdot\boldsymbol\Psi=e^{2i\alpha}(\mathbf u^2-\mathbf v^2+2i\,\mathbf u\cdot\mathbf v)$，可选择 $\alpha$ 使 $e^{-2i\alpha}\boldsymbol\Psi\cdot\boldsymbol\Psi$ 为实数，从而使 $\mathbf u\cdot\mathbf v=0$。

若 $\mathbf u,\mathbf v$ 张成一个平面，取其单位法线 $\mathbf n$。若它们只张成一条直线，则可取任意垂直于该直线的 $\mathbf n$。两种情形均有 $\mathbf n\cdot\boldsymbol\Psi=0$。由叉乘公式，$\hat s_{\mathbf n}$ 的零本征态是沿 $\mathbf n$ 的纵向分量，而且

$$
\hat s_{\mathbf n}^{\,2}\boldsymbol\Psi
=\boldsymbol\Psi-\mathbf n(\mathbf n\cdot\boldsymbol\Psi)
=\boldsymbol\Psi.
$$

因此沿 $\mathbf n$ 的测量结果只能是 $+1$ 或 $-1$，取 $0$ 的概率为零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The relation between the components of the vector function $\Psi$ and the components of the spinor $\psi^{\mu}$ is given by formulae (57.9), and from (57.5) we have

(where $\psi_{\pm} = \psi_x \pm i\psi_y$ or

$$
\begin{array}{r l r l r l} & {\hat {s} _ {x} \psi_ {+} = - \psi_ {+},} & & {\hat {s} _ {x} \psi_ {-} = \psi_ {-},} & & {\hat {s} _ {z} \psi_ {z} = 0} \\ & & & & & \\ & {\hat {s} _ {x} \psi_ {x} = - i \psi_ {y},} & & {\hat {s} _ {x} \psi_ {y} = i \psi_ {x},} & & {\hat {s} _ {z} \psi_ {z} = 0.} \end{array}
$$

The remaining formulae are derived from these by cyclic permutation of the suffixes x, y, z. They can be written together as

$$
\hat {s} _ {i} \psi_ {k} = - i e _ {i k l} \psi_ {l}.
$$

The complex vector $\psi$ can be put in the form $\psi = e^{i\alpha}(\mathbf{u} + i\mathbf{v})$ , where $\mathbf{u}$ and $\mathbf{v}$ are real vectors, which can be taken to be mutually perpendicular if the common phase $\alpha$ is suitably chosen. The two vectors $\mathbf{u}$ and $\mathbf{v}$ determine a plane which has the property that the spin component perpendicular to it can take only the values $\pm 1$ .

[Source: Quantum Mechanics, §57, Problem 2, English PDF p. 229.]

---
