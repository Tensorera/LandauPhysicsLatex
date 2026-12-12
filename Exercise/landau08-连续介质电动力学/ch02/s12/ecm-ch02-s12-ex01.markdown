## 题面

> [中文第 8 卷 · §12 · 第 1 题 · 原书 PDF 第 85 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s12-problems.tex) / [英文第 8 卷 · §12 · 第 1 题 · 原书 PDF 第 66 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s12-problems.tex)

求真空中的各向同性介电椭球在均匀外电场中的体积变化和电热效应。外电场沿椭球的一条主轴。

## 解答

### 解题思路

外场沿主轴时，椭球的内部电场和偶极矩由该方向的退极化系数确定。先写出固定外场下的热力学势，再对外压强和温度求导，分别得到体积变化和等温加场时吸收的热量。

### 电场对热力学势的贡献

取高斯单位制。记外场大小为 $E_0$，沿场主轴的退极化系数为 $n$，外压强为 $P$，温度为 $T$。椭球的内部场 $E_{\mathrm{in}}$ 和沿场偶极矩 $p$ 为

$$
E_{\mathrm{in}}=\frac{E_0}{1+n(\varepsilon-1)},\qquad
p=\frac{V}{4\pi}\frac{\varepsilon-1}{1+n(\varepsilon-1)}E_0.
$$

在给定外场下，线性诱导偶极矩的热力学势贡献为 $-\int_0^{E_0}p(\xi)\,d\xi=-pE_0/2$。令 $G(P,T,E_0)$ 为计入此项的热力学势，$G_0(P,T)$ 为无场时的势，则

$$
G-G_0=-\frac{VE_0^2}{8\pi}f(\varepsilon),\qquad
f(\varepsilon)=\frac{\varepsilon-1}{1+n(\varepsilon-1)}.
$$

求最低阶电场效应时，右端的体积、介电常量及其热力学导数可取无场值。这里按各向同性的热膨胀和静水压缩处理，无场椭球随 $P,T$ 的变化作相似伸缩，因而求导时 $n$ 固定。于是

$$
\frac{df}{d\varepsilon}=\frac{1}{[1+n(\varepsilon-1)]^2}.
$$

### 体积变化和等温电热效应

设 $V_0$ 为同一 $P,T$ 下的无场体积。用 $K$ 表示体积模量，用 $\alpha$ 表示体膨胀系数，即

$$
\frac{1}{K}=-\frac{1}{V_0}\left(\frac{\partial V_0}{\partial P}\right)_T,
\qquad
\alpha=\frac{1}{V_0}\left(\frac{\partial V_0}{\partial T}\right)_P.
$$

由 $V=(\partial G/\partial P)_{T,E_0}$，对 $Vf(\varepsilon)$ 同时求体积项和介电常量项的导数，得

$$
\begin{aligned}
V-V_0
&=-\frac{E_0^2}{8\pi}
\left[f\left(\frac{\partial V_0}{\partial P}\right)_T
+V_0 f'\left(\frac{\partial\varepsilon}{\partial P}\right)_T\right],\\
\frac{V-V_0}{V}
&=\frac{E_0^2}{8\pi}
\left[
\frac{\varepsilon-1}{[1+n(\varepsilon-1)]K}
-\frac{1}{[1+n(\varepsilon-1)]^2}
\left(\frac{\partial\varepsilon}{\partial P}\right)_T
\right].
\end{aligned}
$$

第二式在所保留的 $E_0^2$ 阶精度内可用 $V$ 或 $V_0$ 作分母。由 $S=-(\partial G/\partial T)_{P,E_0}$，等温、定压且可逆地从零加场到 $E_0$ 时，物体吸收的热量为 $Q=T(S-S_0)$，所以

$$
\boxed{
Q=\frac{TVE_0^2}{8\pi}
\left[
\frac{\alpha(\varepsilon-1)}{1+n(\varepsilon-1)}
+\frac{1}{[1+n(\varepsilon-1)]^2}
\left(\frac{\partial\varepsilon}{\partial T}\right)_P
\right].
}
$$

若物体热隔绝，仍在定压下可逆加场，等温加场本会产生的熵变 $Q/T$ 由温度变化引起的熵变 $C_P\Delta T/T$ 抵消。因此 $\Delta T=-Q/C_P$，其中 $C_P$ 是物体的定压热容量。

### 薄板、长柱和导体极限

外场垂直于薄平板时取 $n=1$，得到

$$
\begin{aligned}
\frac{V-V_0}{V}
&=\frac{E_0^2}{8\pi}
\left[\frac{\varepsilon-1}{\varepsilon K}
-\frac{1}{\varepsilon^2}\left(\frac{\partial\varepsilon}{\partial P}\right)_T\right],\\
Q&=\frac{TVE_0^2}{8\pi}
\left[\frac{\alpha(\varepsilon-1)}{\varepsilon}
+\frac{1}{\varepsilon^2}\left(\frac{\partial\varepsilon}{\partial T}\right)_P\right].
\end{aligned}
$$

外场平行于薄板板面，或沿可忽略端部效应的长柱轴线时，取 $n=0$，于是

$$
\begin{aligned}
\frac{V-V_0}{V}
&=\frac{E_0^2}{8\pi}
\left[\frac{\varepsilon-1}{K}
-\left(\frac{\partial\varepsilon}{\partial P}\right)_T\right],\\
Q&=\frac{TVE_0^2}{8\pi}
\left[\alpha(\varepsilon-1)+\left(\frac{\partial\varepsilon}{\partial T}\right)_P\right].
\end{aligned}
$$

对固定 $n>0$ 的理想导电椭球，先取导体极限 $f\to1/n$，再对压强求导，体积变化为

$$
\frac{V-V_0}{V}=\frac{E_0^2}{8\pi Kn}.
$$

球的 $n=1/3$，因此 $(V-V_0)/V=3E_0^2/(8\pi K)$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. From formulae (12.3) and (8.10) we have

$$
\mathcal {G} ^ {0} = \mathcal {G} ^ {0} _ {0} - \frac {V}{8 \pi} \frac {\varepsilon - 1}{n \varepsilon + 1 - n} \mathfrak {E} ^ {2}.
$$

The relative change in volume is found to be‡

$$
\frac {V - V _ {0}}{V} = \frac {\mathfrak {E} ^ {2}}{8 \pi} \left[ \frac {\varepsilon - 1}{n \varepsilon + 1 - n} \frac {1}{K} - \frac {1}{(n \varepsilon + 1 - n) ^ {2}} \left(\frac {\partial \varepsilon}{\partial P}\right) _ {T} \right],
$$

and the electrocaloric effect

$$
Q = \frac {T V \mathbb {E} ^ {2}}{8 \pi} \left[ \frac {\varepsilon - 1}{n \varepsilon + 1 - n} \alpha + \frac {1}{(n \varepsilon + 1 - n) ^ {2}} \left(\frac {\partial \varepsilon}{\partial T}\right) _ {p} \right],
$$

where $1, K = -(1, V)(\partial V / \partial P)_T$ is the compressibility of the body, and $\alpha = (1, V)(\partial V / \partial T)_P$ the thermal expansion coefficient.

In particular, for a plane disc in a field perpendicular to it, $n = 1$ , so that

$$
\frac {V - V _ {0}}{V} = \frac {\mathfrak {E} ^ {2}}{8 \pi} \left[ \frac {\varepsilon - 1}{\varepsilon} \frac {1}{K} - \frac {1}{\varepsilon^ {2}} \left(\frac {\partial \varepsilon}{\partial P}\right) _ {T} \right],
$$

$$
Q = \frac {T V \mathfrak {E} ^ {2}}{8 \pi} \left[ \frac {\varepsilon - 1}{\varepsilon} \alpha + \frac {1}{\varepsilon^ {2}} \left(\frac {\partial \varepsilon}{\partial T}\right) _ {P} \right].
$$

<!-- Source PDF p. 67 -->

For a similar disc (or any cylinder) in a longitudinal field, $n = 0$ , and

$$
\frac {V - V _ {0}}{V} = \frac {\mathfrak {E} ^ {2}}{8 \pi} \left[ \frac {\varepsilon - 1}{K} - \left(\frac {\partial \varepsilon}{\partial P}\right) _ {T} \right], Q = \frac {T V \mathfrak {E} ^ {2}}{8 \pi} \left[ (\varepsilon - 1) \alpha + \left(\frac {\partial \varepsilon}{\partial T}\right) _ {P} \right]
$$

<!-- Source footnote, PDF p. 66 -->
† If the body is thermally insulated, the application of the field results in a change of temperature $\Delta T = -Q/\mathcal{C}_{P}$ , where $C_{P}$ is the heat capacity at constant pressure.

<!-- Source footnote, PDF p. 66 -->
‡ In the limit $\varepsilon \to \infty$ , we find as the change in volume of a conducting ellipsoid $(V - V_0) / V = \mathfrak{E}^2 / 8\pi Kn$ . For a sphere, $n = \frac{1}{3}$ , and we recover the result in §5, Problem 4.

---
