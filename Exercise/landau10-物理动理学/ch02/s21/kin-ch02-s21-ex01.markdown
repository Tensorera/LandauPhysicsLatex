## 题面

> [中文第 10 卷 · §21 · 第 1 题 · 原书 PDF 第 98 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch02-ex-s21-problems.tex) / [英文第 10 卷 · §21 · 第 1 题 · 原书 PDF 第 101 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch02-ex-s21-problems.tex)

轻气体中混有少量重气体。假设重粒子的速率远小于轻粒子的速率，求重粒子在动量空间中的扩散系数，即福克尔–普朗克方程（21.9）中的 $B$。

## 解答

### 解题思路

动量扩散由单位时间内随机碰撞造成的动量增量二阶矩决定。先用一次散射的转角求出重粒子得到的动量增量平方，再按轻粒子的碰撞通量加权。

### 单次碰撞与扩散系数

设轻粒子的质量为 $m$、数密度为 $N$，入射动量大小为 $p'$，速率为 $v'=p'/m$。计算扩散时，取重粒子静止并忽略反冲能量，从而轻粒子散射前后的动量大小均为 $p'$。若散射角为 $\chi$，动量守恒给出重粒子的动量增量 $\Delta\boldsymbol p=\boldsymbol p'_{\mathrm{入}}-\boldsymbol p'_{\mathrm{出}}$，故

$$
|\Delta\boldsymbol p|^2=2p'^2(1-\cos\chi).
$$

对给定的入射速度，微分碰撞率为 $Nv'\,\mathrm d\sigma$。设尖括号表示对归一化的轻粒子速度分布求平均，并定义输运截面

$$
\sigma_{\mathrm t}(p')=\int(1-\cos\chi)\,\mathrm d\sigma.
$$

在各向同性的轻气体中，动量增量的二阶矩在三个方向均分。福克尔–普朗克方程的扩散项为 $B\nabla_{\boldsymbol p}^2 f$，每个方向上的二阶矩增长率为 $2B$，所以三方向之和满足

$$
6B=
N\left\langle v'\int|\Delta\boldsymbol p|^2\,\mathrm d\sigma\right\rangle
=2N\left\langle v'p'^2\sigma_{\mathrm t}(p')\right\rangle.
$$

代入 $v'=p'/m$ 后得到

$$
\boxed{
B=\frac{N}{3m}\left\langle p'^3\sigma_{\mathrm t}(p')\right\rangle
}.
$$

$Nv'\sigma_{\mathrm t}$ 具有频率的量纲，所以 $B$ 的量纲是动量平方除以时间。小角散射中的权重 $1-\cos\chi$ 也反映了散射越接近前向，传给重粒子的动量越少。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. As shown in the text, under the conditions stated the momentum transfer may be calculated by assuming the heavy particle to be fixed and neglecting the change in its energy in the collision. The change in the momentum of the heavy particle is then calculated as the equal change in that of the light particle: $(\Delta p)^{2}=2p^{0}(1-\cos\alpha)$ , where $p^{\prime}$ is the momentum of the light particle and $\alpha$ the angle through which it is scattered. Hence

$$
\sum (\Delta p) ^ {2} = \delta t \int 2 p ^ {\prime 2} (1 - \cos \alpha) N v ^ {\prime} d \sigma ,
$$

where N is the number density of light gas particles, and we have finally

$$
\mathbf {B} = (N / 3 m) \langle p ^ {\prime 3} \sigma_ {i} \rangle ,
$$

where $\sigma_{t} = f(1 - \cos \alpha)d\sigma$ is the transport cross-section, and the averaging is taken over the light gas particle distribution.

---
