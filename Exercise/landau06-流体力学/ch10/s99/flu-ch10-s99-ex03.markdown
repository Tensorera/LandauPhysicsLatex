## 题面

> [中文第 6 卷 · §99 · 第 3 题 · 原书 PDF 第 436 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch10-ex-s99-problems.tex) / [英文第 6 卷 · §99 · 第 3 题 · 原书 PDF 第 383 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch10-ex-s99-problems.tex)

一根半无穷长圆柱形管道占据 $x>0$，在 $x=0$ 处装有阀门。管内起初充满压强为 $p_0$ 的静止多方气体。$t=0$ 时打开阀门，气体流入压强为 $p_{\mathrm e}<p_0$ 的外部介质。求由此产生的管内气流及出口状态。图 77(a)、(b) 示意出口附近存在和不存在等速区的情形。

## 解答

### 解题思路

先沿稀疏波的等熵关系，求出气体若在出口处达到外压所需的速度。再检查承载该状态的稀疏扇内侧边界是否还在管内，这等价于检查相应的出口流动是否达到声速。

### 外压决定出口状态的情形

记初始密度和声速为 $\rho_0,c_0$，多方指数为 $\gamma>1$，取出流速度的大小为 $w=-v$。向管内传播的稀疏波满足

$$
c=c_0-\frac{\gamma-1}{2}w,
\qquad
\frac{\rho}{\rho_0}=\left(\frac{c}{c_0}\right)^{2/(\gamma-1)},
\qquad
\frac{p}{p_0}=\left(\frac{c}{c_0}\right)^{2\gamma/(\gamma-1)}.
$$

若令出口压强等于 $p_{\mathrm e}$，对应的声速和流速大小为

$$
c_{\mathrm e}=c_0\left(\frac{p_{\mathrm e}}{p_0}\right)^{(\gamma-1)/(2\gamma)},
\qquad
w_{\mathrm e}=\frac{2(c_0-c_{\mathrm e})}{\gamma-1}.
$$

稀疏扇内侧边界的传播速度为

$$
c_{\mathrm e}-w_{\mathrm e}=c_0-\frac{\gamma+1}{2}w_{\mathrm e}.
$$

若 $w_{\mathrm e}<2c_0/(\gamma+1)$，该边界向管内传播。图 77(a) 中，从出口到 $x=(c_{\mathrm e}-w_{\mathrm e})t$ 是均匀出流区，$v=-w_{\mathrm e}$、$p=p_{\mathrm e}$。从这条边界到 $x=c_0t$ 是稀疏扇，由 $x/t=v+c$ 得

$$
v=\frac{2}{\gamma+1}\left(\frac{x}{t}-c_0\right).
$$

把 $w=-v$ 代入前面的等熵关系，即得扇内的压强和密度。在 $x>c_0t$ 处，气体保持初始静止状态。

### 出口达到声速的情形

等速区宽度降为零时，$c_{\mathrm e}-w_{\mathrm e}=0$。以带符号的速度 $v$ 表示，声速条件是 $v=-c$。因此临界出流速率与压强为

$$
w_*=c_*=\frac{2c_0}{\gamma+1},
\qquad
p_*=p_0\left(\frac{2}{\gamma+1}\right)^{2\gamma/(\gamma-1)}.
$$

当 $p_{\mathrm e}=p_*$ 时，稀疏扇直接从出口 $x=0$ 延伸至 $x=c_0t$，形成图 77(b) 的分布。当 $p_{\mathrm e}<p_*$ 时，若仍令管内出口压强等于外压，算出的稀疏扇内侧边界将落到 $x<0$。管内稀疏扇在 $\xi=x/t=0$ 处给出的出口状态仍为

$$
v(0,t)=-\frac{2c_0}{\gamma+1},
\qquad
p(0,t)=p_*.
$$

此时朝管内传递扰动的特征速度 $v+c$ 在出口为零，降低外压不会再提高管内的出流速度。从 $p_*$ 到 $p_{\mathrm e}$ 的进一步压强下降发生在管外。这里的最大出流速度是流速大小，量纲为长度除以时间。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let $-v_{e}$ be the gas velocity which corresponds to the external pressure $p_{e}$ according to formula (99.16); for x = 0 and t > 0, we must have $v = -v_{e}$ . If $v_{e} < 2c_{0}/(\gamma + 1)$ , the velocity distribution shown in Fig. 77a results. For $v_{e} = 2c_{0}/(\gamma + 1)$ (corresponding to a rate of outflow equal to the local velocity of sound at the end of the pipe: this is easily seen by putting v = c in formula (99.14)), the region of constant velocity vanishes and the pattern shown in Fig. 77b is obtained. The quantity $2c_{0}/(\gamma + 1)$ is the greatest possible rate of outflow from the pipe in the conditions stated. If the external pressure $p_{e}$ is such that

$$
p _ {e} <   p _ {0} [ 2 / (\gamma + 1) ] ^ {2 \gamma / (\gamma - 1)},\tag{1}
$$

the corresponding velocity $v_{e}$ exceeds $2c_{0}/(\gamma+1)$ . In reality, the pressure at the pipe outlet would still be equal to the limiting value (the right-hand side of (1)), and the rate of outflow would be $2c_{0}/(\gamma+1)$ ; the remaining pressure drop (to $p_{e}$ ) occurs in the external medium.

<!-- Source figure: PDF p. 383, v06_0321_0480, block 1128, bbox [358, 823, 612, 924] -->
FIG. 77

---
