## 题面

> [中文第 10 卷 · §12 · 第 1 题 · 原书 PDF 第 51 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch01-ex-s12-problems.tex) / [英文第 10 卷 · §12 · 第 1 题 · 原书 PDF 第 51 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch01-ex-s12-problems.tex)

两种稀薄气体组成混合物，一种的粒子质量 $m_1$ 远小于另一种的粒子质量 $m_2$。把轻、重粒子分别视为直径 $d_1$、$d_2$ 的弹性硬球，求扩散系数，并分别给出轻组分浓度很低和重组分浓度很低时的结果。

## 解答

### 解题思路

轻粒子稀少时，可把重粒子视为近似静止的散射中心，先按轻粒子的速率求扩散系数。重粒子稀少时，单次碰撞只让重粒子的速度发生微小变化，先求它在轻气体中的阻力，再由扩散与迁移率的关系得到扩散系数。

### 硬球输运截面

取 $k_{\mathrm B}=1$。两球的球心接触距离为 $a=(d_1+d_2)/2$。由硬球散射的几何关系，$d\sigma/d\Omega=a^2/4$，与散射方向无关。输运截面为
$$
\sigma_t=\int(1-\cos\theta)\,d\sigma
=\pi a^2=\frac{\pi}{4}(d_1+d_2)^2.
$$
其中 $\cos\theta$ 在全立体角上的积分为零，所以输运截面等于总截面。

### 轻组分浓度很低

设重组分数密度为 $n_2$。在 $m_1/m_2\to0$ 的极限，轻粒子以速率 $v$ 碰撞时，运动方向以频率 $n_2v\sigma_t$ 松弛。对弱浓度梯度，速度分布的一阶各向异性修正等于流项乘以松弛时间并取反号。对速度方向平均，$\langle v_i v_j\rangle_{\text{方向}}=v^2\delta_{ij}/3$，故固定速率下的扩散系数为 $v^2/(3n_2v\sigma_t)$。等温浓度扩散再对轻粒子的麦克斯韦速率分布取平均，
$$
D_{\text{轻组分稀少}}
=\frac{\langle v\rangle}{3n_2\sigma_t},
\qquad
\langle v\rangle=\sqrt{\frac{8T}{\pi m_1}}.
$$
此时总压强 $P\simeq n_2T$，于是
$$
\boxed{
D_{\text{轻组分稀少}}
=\frac43\left(\frac2\pi\right)^{3/2}
\frac{T^{3/2}}{(d_1+d_2)^2P\sqrt{m_1}}
}.
$$
数值因子约为 $0.68$。

### 重组分浓度很低

设轻组分数密度为 $n_1$。在一个以小速度 $\mathbf U$ 漂移的重粒子的静止系中，记轻粒子的速度为 $\mathbf w$，$w=|\mathbf w|$，归一化麦克斯韦分布为 $\varphi_1$。轻粒子的分布在 $\mathbf U$ 的一阶近似下为
$$
\varphi_1(\mathbf w+\mathbf U)
=\varphi_1(\mathbf w)
\left(1-\frac{m_1}{T}\mathbf w\cdot\mathbf U\right).
$$
在质量比的最低阶，轻粒子碰撞时保持速率，交给重粒子的沿入射方向的动量为 $m_1 w(1-\cos\theta)$。乘以碰撞率并积分，重粒子所受的平均力为
$$
\mathbf F
=n_1m_1\sigma_t\int w\mathbf w\,
\varphi_1(\mathbf w+\mathbf U)\,d^3w
=-\gamma\mathbf U,
\qquad
\gamma=\frac{n_1m_1^2\sigma_t}{3T}\langle w^3\rangle.
$$
最后一步用到了 $\langle w w_iw_j\rangle=\delta_{ij}\langle w^3\rangle/3$。麦克斯韦速率矩满足 $\langle w^3\rangle=4(T/m_1)\langle w\rangle$，于是 $\gamma=(4/3)n_1m_1\sigma_t\langle w\rangle$。由爱因斯坦关系 $D=T/\gamma$，再用 $P\simeq n_1T$，得到
$$
\boxed{
D_{\text{重组分稀少}}
=\frac{3}{2\sqrt{2\pi}}\,
\frac{T^{3/2}}{(d_1+d_2)^2P\sqrt{m_1}}
}.
$$
数值因子约为 $0.60$。两个结果分别对应两端的稀释极限。共同的温度因子 $T^{3/2}$ 来自热速率的 $T^{1/2}$ 和用 $P/T$ 表示背景数密度时产生的另一个 $T$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The collision cross-section $d\sigma = \pi (d_1 + d_2)^2 \, d\sigma / 16\pi$ , and so the transport cross-section $\sigma_t = \frac{1}{4}\pi (d_1 + d_2)^2$ , equal in this case to the total cross-section $\sigma$ . The diffusion coefficient is

$$
D = A T ^ {1 / 2} / (d _ {1} + d _ {2}) ^ {2} P m _ {1} ^ {1 / 2},
$$

where $m_{1}$ is the mass of a light particle and A is a numerical factor. When the concentration of the light gas is small, a calculation from (11.10) gives

$$
A = 4 (2 / \pi) ^ {3 / 2} = 0. 6 8.
$$

When the concentration of the heavy gas is small, (12.4) gives

$$
\mathrm{A} = 3 / 2 \sqrt {(2 \pi)} = 0. 6.
$$

Note that the values of A in the two limiting cases are almost equal.

---
