## 题面

> [中文第 10 卷 · §15 · 第 1 题 · 原书 PDF 第 69 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch01-ex-s15-problems.tex) / [英文第 10 卷 · §15 · 第 1 题 · 原书 PDF 第 71 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch01-ex-s15-problems.tex)

初始时刻 $t=0$，气体占据半空间 $x<0$，另一侧为真空。忽略分子间碰撞，求以后各时刻的密度分布。按本题原解所用的初态，气体在 $x<0$ 内均匀，初始数密度为 $N_0$，速度服从无平均流速的麦克斯韦分布。温度 $T$ 以能量为单位，即取 $k_{\mathrm B}=1$。

## 解答

### 解题思路

沿分子的直线轨迹从位置 $x$ 倒推到 $t=0$，就能确定哪些速度的分子可以到达这里。把初始麦克斯韦分布在这些速度上积分，便得到当地的数密度。

### 沿轨迹确定分布函数

设 $f(\boldsymbol r,\boldsymbol v,t)$ 按速度体积 $\mathrm d^3v$ 归一化，得 $N=\int f\,\mathrm d^3v$。无外力、无碰撞时，

$$
\frac{\partial f}{\partial t}+\boldsymbol v\cdot\nabla_{\boldsymbol r} f=0,
\qquad
f(\boldsymbol r,\boldsymbol v,t)
=f(\boldsymbol r-\boldsymbol vt,\boldsymbol v,0).
$$

对 $t>0$，分子在 $t=0$ 的坐标为 $x-v_xt$。只有 $x-v_xt<0$ 的轨迹起初有分子，因此

$$
f(\boldsymbol r,\boldsymbol v,t)=
\begin{cases}
N_0\left(\dfrac{m}{2\pi T}\right)^{3/2}
 \exp\!\left(-\dfrac{mv^2}{2T}\right), & v_x>x/t,\\[6pt]
0, & v_x<x/t,
\end{cases}
$$

其中 $m$ 为分子质量。若采用按动量体积归一化的分布函数，则积分测度是 $\mathrm d^3p=m^3\mathrm d^3v$，所得密度相同。

### 积分得到密度

对 $v_y,v_z$ 积分后，只剩 $v_x$ 的高斯尾积分。令 $u=v_x\sqrt{m/(2T)}$，得

$$
\begin{aligned}
N(t,x)
&=N_0\sqrt{\frac{m}{2\pi T}}
  \int_{x/t}^{\infty}\exp\!\left(-\frac{mv_x^2}{2T}\right)\mathrm dv_x\\
&=\frac{N_0}{2}\left[1-\Phi\!\left(\frac{x}{t}\sqrt{\frac{m}{2T}}\right)\right],
\qquad
\Phi(\xi)=\frac{2}{\sqrt{\pi}}\int_0^\xi e^{-u^2}\,\mathrm du.
\end{aligned}
$$

在 $x=0$ 处只有朝 $+x$ 运动的一半速度分布有贡献，故 $N=N_0/2$。固定 $x<0$ 或 $x>0$ 令 $t\to0^+$，分别恢复 $N_0$ 或零。

对于有有限平均自由程 $l$ 的真实气体，无碰撞近似要求主要贡献分子的飞行期间很少发生碰撞。设热速率量级为 $v_{\rm th}=\sqrt{T/m}$，则在过渡区 $|x|\sim v_{\rm th}t$，短时条件 $v_{\rm th}t\ll l$ 同时给出 $|x|\ll l$。单凭离初始界面近，无法保证任意长时间后的分布仍由自由飞行决定。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. If collisions are neglected, the transport equation reduces to

$$
\partial f / \partial t + \mathbf {v}. \partial f / \partial \mathbf {r} = 0,
$$

the general solution being $f = f(\mathbf{r} - \mathbf{v}\mathbf{l},\mathbf{v})$ . With the given initial condition, we have

$$
f _ {0} = f _ {0} (v) \quad \text { for } \quad v _ {x} > x / l, \quad f = 0 \quad \text { for } \quad v _ {x} <   x / l,
$$

where $f_{0}$ is the Maxwellian distribution. The gas density is

$$
\begin{array}{r l} N (t, x) & = \int_ {- \infty} ^ {\tau} \int_ {- \infty} ^ {\tau} \int_ {x t} ^ {\tau} f _ {0} (v) m ^ {3} d v _ {x} d v _ {y} d v _ {z} \\ & = \frac {1}{2} N _ {0} \left[ 1 - \Phi \left(\frac {x}{t} \sqrt {\frac {m}{2 T}}\right) \right], \end{array}
$$

where

$$
\Phi (\xi) = \frac {2}{\sqrt {\pi}} \int_ {0} ^ {t} e ^ {- y t} d y,
$$

and $N_0$ is the initial density. Since collisions have been neglected, these formulae are actually valid only in the range $|x| < l$ .

---
