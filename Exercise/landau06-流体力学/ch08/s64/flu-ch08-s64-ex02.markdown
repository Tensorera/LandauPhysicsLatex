## 题面

> [中文第 6 卷 · §64 · 第 2 题 · 原书 PDF 第 300 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s64-problems.tex) / [英文第 6 卷 · §64 · 第 2 题 · 原书 PDF 第 267 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s64-problems.tex)

气体被加热到极高的温度，以至于其中的平衡黑体辐射压与气体本身的压强相当。求声速。

## 解答

### 解题思路

声波压缩时，气体和辐射的压强都随温度改变，而绝热条件约束的是两者的总熵。先求总比熵不变时温度随粒子数密度的变化，再对总压强求导。

### 总压强、总比熵和质量密度

采用能量单位表示温度，即 $k_{\mathrm B}=1$。设气体为经典单原子理想气体，$n$ 为粒子数密度，$m$ 为单个粒子的质量，$c_0$ 为光速，令

$$
a=\frac{4\pi^2}{45\hbar^3c_0^3}.
$$

气体和黑体辐射在声振动过程中保持局部热平衡。总压强为 $p=nT+aT^4/4$。辐射的体积熵密度是 $\mathrm d(aT^4/4)/\mathrm dT=aT^3$。以 $\rho=mn$ 为流体的惯性质量密度，则总比熵为

$$
s=\frac{1}{m}\left(\frac32\ln T-\ln n\right)+\frac{aT^3}{mn}+\text{常数}.
$$

所附中英文公式的辐射熵项都少了因子 $1/m$。$aT^3/n$ 是按气体粒子数折算的辐射熵，除以 $m$ 才能和气体的单位质量熵相加。采用 $\rho=mn$ 还要求辐射能量密度和气体热能密度相对静质量能量密度足够小。这可以与两种压强相当同时成立。

### 计算绝热导数

令 $\sigma=ms$，并记 $\eta=aT^3/n$，即辐射压与气体压之比的四倍。各偏导数为

$$
\begin{aligned}
\left(\frac{\partial \sigma}{\partial n}\right)_T
&=-\frac{1+\eta}{n},
&
\left(\frac{\partial \sigma}{\partial T}\right)_n
&=\frac{\tfrac32+3\eta}{T},\\
\left(\frac{\partial p}{\partial n}\right)_T&=T,
&
\left(\frac{\partial p}{\partial T}\right)_n&=n(1+\eta).
\end{aligned}
$$

绝热声扰动满足 $\mathrm d\sigma=0$，故

$$
\left(\frac{\partial T}{\partial n}\right)_{\sigma}
=\frac{T}{n}\frac{1+\eta}{\tfrac32+3\eta}.
$$

以 $u$ 表示声速，得到

$$
\begin{aligned}
u^2=\left(\frac{\partial p}{\partial\rho}\right)_s
&=\frac1m\left[
\left(\frac{\partial p}{\partial n}\right)_T
+\left(\frac{\partial p}{\partial T}\right)_n
\left(\frac{\partial T}{\partial n}\right)_\sigma
\right]\\
&=\frac{T}{m}\left[1+\frac{(1+\eta)^2}{\tfrac32+3\eta}\right].
\end{aligned}
$$

将 $(1+\eta)^2=1+2\eta+\eta^2$ 代入，整理为

$$
\boxed{u^2=\frac{5T}{3m}\left[1+\frac{2a^2T^6}{5n(n+2aT^3)}\right].}
$$

辐射压趋于零时，结果回到单原子理想气体的 $u^2=5T/(3m)$。$T/m$ 具有速度平方的量纲，括号内的修正是无量纲的。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The pressure is $p = nT + \frac{1}{4}aT^{4}$ , and the entropy is

$$
s = (1 / m) \log (T ^ {\frac {3}{2}} / n) + a T ^ {3} / n.
$$

In these expressions the first terms relate to the particles, and the second terms to the radiation; $n$ is the number density of particles, $m$ their mass, and $a = 4\pi^2 / 45h^3c^3$ (see SP1, §63).† The density of matter is not affected by the black-body radiation, so that $\rho = mn$ . The velocity of sound, denoted here by $u$ to distinguish it from that of light, is given by

$$
u ^ {2} = \frac {\partial (p , s)}{\partial (\rho , s)} = \frac {\partial (p , s)}{\partial (n , T)} / \frac {\partial (\rho , s)}{\partial (n , T)},
$$

where the derivatives have been written in Jacobian form. Evaluating the Jacobians, we have

$$
u ^ {2} = \frac {5 T}{3 m} \left[ 1 + \frac {2 a ^ {2} T ^ {6}}{5 n (n + 2 a T ^ {3})} \right].
$$

---
