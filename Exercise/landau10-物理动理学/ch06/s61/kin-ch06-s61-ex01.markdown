## 题面

> [中文第 10 卷 · §61 · 第 1 题 · 原书 PDF 第 262 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch06-ex-s61-problems.tex) / [英文第 10 卷 · §61 · 第 1 题 · 原书 PDF 第 276 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch06-ex-s61-problems.tex)

对 $\boldsymbol k\cdot\boldsymbol V$ 接近于 $\Omega_e$ 的情形，确定冷等离子体中束不稳定区的边界。其中 $\boldsymbol V$ 为电子束相对于背景等离子体的速度，$\Omega_e$ 为背景电子等离子体频率。

## 解答

### 解题思路

束模的频率接近 $\boldsymbol k\cdot\boldsymbol V$，背景电子振荡的频率接近 $\Omega_e$，两者相遇时必须保留背景介电响应对频率偏移的一阶变化。不稳定区边界处，一对复频率合并成实重根，因此可同时令色散方程及其频率导数为零。

### 共振区的三次方程

令 $q=\boldsymbol k\cdot\boldsymbol V$，记电子束的等离子体频率为 $\Omega'_e$，假定 $\Omega'_e\ll\Omega_e$。在冷电子高频近似下，纵向色散方程为

$$
1-\frac{\Omega_e^2}{\omega^2}
-\frac{\Omega_e^{\prime 2}}{(\omega-q)^2}=0 .
$$

考虑 $q\simeq+\Omega_e$，写成 $\omega=q+\delta$。当 $|q-\Omega_e|,|\delta|\ll\Omega_e$ 时，

$$
\frac{\Omega_e^{\prime 2}}{\delta^2}
=1-\frac{\Omega_e^2}{(q+\delta)^2}
\simeq \frac{2}{\Omega_e}(q-\Omega_e+\delta).
$$

在共振附近，$q-\Omega_e$ 和 $\delta$ 可以同阶。取频率尺度 $\Delta=(\Omega_e\Omega_e^{\prime 2}/2)^{1/3}$，令 $\xi=\delta/\Delta$、$\tau=(q-\Omega_e)/\Delta$，则

$$
F(\xi)=\xi^3+\tau\xi^2-1=0.
$$

### 重根与不稳定区

由 $F'(\xi)=\xi(3\xi+2\tau)$，且 $F(0)=-1$，可知重根只能在 $\xi=-2\tau/3$。代回得

$$
F(-2\tau/3)=\frac{4\tau^3}{27}-1=0,
\qquad
\tau_{\rm c}=\frac{3}{2^{2/3}}.
$$

当 $\tau>\tau_{\rm c}$ 时，三次方程有三个实根。当 $\tau<\tau_{\rm c}$ 时，判别式 $4\tau^3-27$ 为负，存在一对共轭复根。采用扰动因子 $\exp[i(\boldsymbol k\cdot\boldsymbol r-\omega t)]$，其中 $\operatorname{Im}\omega>0$ 的根随时间增长。因此在所考察的正共振附近，

$$
\boxed{
q_{\rm c}\simeq
\Omega_e+\frac32(\Omega_e\Omega_e^{\prime 2})^{1/3},
\qquad
q<q_{\rm c}\ \text{的一侧不稳定}.
}
$$

材料中“三个根都是实根”的不等式给出的是稳定侧。共振区的三个根中有两个来自束分支，另一个来自背景等离子体的正频振荡。

还可以直接核对冷模型的边界。对 $q>0$，合并发生在 $0<\omega<q$。在该区间令介电函数的频率导数为零，得到 $\omega/(q-\omega)=\Omega_e^{2/3}/\Omega_e^{\prime\,2/3}$。代回色散方程可得

$$
q_{\rm c}=(\Omega_e^{2/3}+\Omega_e^{\prime\,2/3})^{3/2}.
$$

其稀束展开与上面的三次方程结果一致。负共振区由 $(q,\omega)\mapsto(-q,-\omega)$ 得到。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION: For small values of $(\mathbf{k} \cdot \mathbf{V})^2 - \Omega_e^2$ , (61.7) is insufficiently accurate. Retaining the term of the next order in $\delta$ in the equation $\epsilon_i = 0$ , with $\epsilon_i$ from (61.3), we obtain

$$
\frac {\Omega_ {e} ^ {2}}{\delta^ {2}} = 1 - \frac {\Omega_ {e} ^ {2}}{(\mathbf {k} \cdot \mathbf {V}) ^ {2}} + \frac {2 \Omega_ {e} ^ {2} \delta}{(\mathbf {k} \cdot \mathbf {V}) ^ {3}} = \frac {2 (\mathbf {k} \cdot \mathbf {V} - \Omega_ {e})}{\Omega_ {e}} + \frac {2 \delta}{\Omega_ {e}}.
$$

With new variables $\xi$ and $\tau$ defined by

$$
\delta = \xi (\frac {1}{2} \Omega_ {\epsilon} ^ {\prime 2} \Omega_ {\epsilon}) ^ {1 / 3}, \quad \tau = (2 / \Omega_ {\epsilon} ^ {\prime 2} \Omega_ {\epsilon}) ^ {1 / 3} (\mathbf {k} \cdot \mathbf {V} - \Omega_ {\epsilon}),
$$

<!-- Source PDF p. 277 -->

we reduce this equation to

$$
\xi^ {3} + \tau \xi^ {2} = 1\tag{1}
$$

(taking the particular case where $\mathbf{k} \cdot \mathbf{V}$ is close to $+\Omega_{e}$ , not to $-\Omega_{e}$ ). All three roots of equation (1) are real if $\tau > 3.2^{23}$ , and this determines the instability region. Two of them correspond to the two roots of (61.6), and the other corresponds to the oscillation frequency of the plasma at rest, which is close to them if $\Omega_{e} = \mathbf{k} \cdot \mathbf{V}$ .

---
