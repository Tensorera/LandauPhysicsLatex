## 题面

> [中文第 6 卷 · §100 · 第 2 题 · 原书 PDF 第 444 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch10-ex-s100-problems.tex) / [英文第 6 卷 · §100 · 第 2 题 · 原书 PDF 第 390 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch10-ex-s100-problems.tex)

两种初始静止的多方气体由一个平面分开，分界面两侧的初始压强相等。一道激波从其中一种气体正入射到分界面。求反射波为激波的条件。

## 解答

### 解题思路

反射波的性质取决于分界面最终的共同压强 $p_*$ 与入射波后压强 $p_2$ 的大小关系。先令 $p_*=p_2$，比较入射激波给气体 2 的速度和透射激波给气体 1 的速度，再用两侧速度必须匹配的条件判断 $p_*$ 应向哪一边调整。

### 两侧气体的速度匹配

取正方向为入射波从气体 2 向气体 1 传播的方向。入射前，气体 1 的压强和比体积为 $p_1,V_1$，气体 2 的相应量为 $p'_2,V'_2$，满足 $p_1=p'_2$。平面接触间断两侧压强必须相等，入射波后的压强 $p_2$ 才满足 $p_2>p_1$。入射波后气体 2 的比体积为 $V_2$，其速度由激波跃变关系给出

$$
v_2=\sqrt{(p_2-p_1)(V'_2-V_2)}.
$$

分界面两侧最终具有共同压强 $p_*$ 和共同法向速度。若取试探值 $p_*=p_2$，气体 2 保持速度 $v_2$，气体 1 则被透射激波加速到

$$
w_1(p_2)=\sqrt{(p_2-p_1)\big[V_1-V_{1,\mathrm d}(p_2)\big]},
$$

其中 $V_{1,\mathrm d}(p_2)$ 是气体 1 经激波压缩到 $p_2$ 时的比体积。提高 $p_*$ 会使气体 1 获得更大的正向速度，同时使气体 2 经反射压缩进一步减速。因此 $v_2>w_1(p_2)$ 时，匹配需要 $p_*>p_2$，反射波是激波。若 $v_2<w_1(p_2)$，则需要 $p_*<p_2$，气体 2 经反射稀疏波膨胀并加速。等号对应没有反射波。

### 化成入射前状态的判据

设 $r=p_2/p_1>1$。对任一初始压强为 $p_1$、比体积为 $V$、多方指数为 $\gamma$ 的静止气体，激波把压强升到 $p_2$ 时，激波绝热线给出

$$
\frac{V_{\mathrm d}}{V}
=\frac{(\gamma+1)+(\gamma-1)r}{(\gamma-1)+(\gamma+1)r},
\qquad
V-V_{\mathrm d}
=\frac{2V(r-1)}{(\gamma+1)r+(\gamma-1)}.
$$

把这个比体积差分别代入 $v_2^2$ 和 $w_1(p_2)^2$，约去共同的正因子 $2(p_2-p_1)(r-1)$。反射波为激波的条件是

$$
\frac{V_1}{(\gamma_1+1)r+(\gamma_1-1)}
<
\frac{V'_2}{(\gamma_2+1)r+(\gamma_2-1)}.
$$

这里 $\gamma_1,\gamma_2$ 分别是两种气体的多方指数。弱入射极限 $r\to1$ 下，条件化为 $V_1/\gamma_1<V'_2/\gamma_2$。由于初始声阻抗 $\rho c=\sqrt{\gamma p_1/V}$，这正是从低声阻抗的气体向高声阻抗的气体入射时发生压缩反射的判据。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let $p_{1} < p_{2}, V_{1}, V_{2}$ , be the pressures and specific volumes of the two media before the incidence of the shock wave (propagated in gas 2), at their surface of separation, and $p_{2}, V_{2}$ the values behind the shock wave. The condition for the reflected wave to be a shock wave is given by the inequality (100.2), in which we must now put

$$
v _ {1} - v _ {2} = \sqrt {\left[ \left(p _ {2} - p _ {2 ^ {\cdot}}\right) \left(V _ {2 ^ {\cdot}} - V _ {2}\right) \right]}.
$$

Expressing all quantities in terms of the ratio of pressures $p_{2}/p_{1}$ and the initial specific volumes $V_{1}, V_{2}$ , we obtain

$$
\frac {V _ {1}}{(\gamma_ {1} + 1) p _ {2} / p _ {1} + (\gamma_ {1} - 1)} <   \frac {V _ {2 ^ {\prime}}}{(\gamma_ {2} + 1) p _ {2} / p _ {1} + (\gamma_ {2} - 1)}.
$$

---
