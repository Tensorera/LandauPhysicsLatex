## 题面

> [中文第 1 卷 · §15 · 第 2 题 · 原书 PDF 第 53 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch03-ex-s15-problems.tex) / [英文第 1 卷 · §15 · 第 2 题 · 原书 PDF 第 67 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch03-ex-s15-problems.tex)

质量为 $m$ 的质点在有心力场 $U=-\alpha/r^2$ 中运动，其中 $\alpha>0$。试积分质点的运动方程。

## 解答

### 解题思路

离心势和给定势能都按 $1/r^2$ 变化，合并后只剩一个系数。时间积分可用 $r^2$ 换元，轨道方程则可用 $u=1/r$ 把径向能量式化成关于 $u$ 的二次式。

### 径向运动与时间

取角动量大小为 $M$，记 $A=\alpha-M^2/(2m)$。能量为

$$
E=\frac m2\dot r^2-\frac{A}{r^2},\qquad
r^2\dot r^2=\frac{2}{m}(Er^2+A).
$$

允许半径满足 $r>0$ 且 $Er^2+A\ge0$。在径向单调的一段上取 $s=\operatorname{sgn}\dot r$，则

$$
\mathrm dt=s\sqrt{\frac m2}\frac{r\,\mathrm dr}{\sqrt{Er^2+A}}.
$$

以该段上 $(t_0,r_0)$ 为参考点，直接积分得

$$
t-t_0=
\begin{cases}
\displaystyle
\frac{s}{E}\sqrt{\frac m2}
\left(\sqrt{Er^2+A}-\sqrt{Er_0^2+A}\right), & E\ne0,\\[6pt]
\displaystyle
s\sqrt{\frac{m}{2A}}\,\frac{r^2-r_0^2}{2}, & E=0,\ A>0.
\end{cases}
$$

给定材料中的单个根式对应选定了积分常数和径向分支的写法。若存在普通转折点，应在该处反转 $s$。当 $E=A=0$ 时，半径可取任意固定正值。

### 非零角动量时的轨道

设 $M>0$，沿运动方向量取极角，使 $\dot\varphi=M/(mr^2)>0$。令 $u=1/r$，则 $\dot r=-(M/m)\,\mathrm du/\mathrm d\varphi$，故

$$
\left(\frac{\mathrm du}{\mathrm d\varphi}\right)^2
=\frac{2m}{M^2}(E+A u^2).
$$

分离变量，并选取适当的角度原点 $\varphi_0$，可得到以下三种非临界情形。

1. **$E>0,\ A<0$。** 令 $k=\sqrt{2m|A|}/M$，并取 $u=\sqrt{E/|A|}\cos q$，分离变量后有 $q=k(\varphi-\varphi_0)$，所以
   $$
   \frac1r=\sqrt{\frac E{|A|}}\cos\bigl(k(\varphi-\varphi_0)\bigr),
   \qquad |k(\varphi-\varphi_0)|<\frac{\pi}{2}.
   $$
   $\varphi_0$ 对应最近点，质点由无穷远接近，转折后再回到无穷远。

2. **$E>0,\ A>0$。** 令 $k=\sqrt{2mA}/M$，代入 $u=\sqrt{E/A}\sinh q$ 后，根式化为 $\sqrt E\cosh q$。取含坠落的分支，得
   $$
   \frac1r=\sqrt{\frac EA}\sinh\bigl(k(\varphi-\varphi_0)\bigr),
   \qquad \varphi>\varphi_0.
   $$
   外行分支用 $\varphi_0-\varphi>0$ 替换根式解中的角差，即取 $1/r=\sqrt{E/A}\sinh\bigl(k(\varphi_0-\varphi)\bigr)$。

3. **$E<0,\ A>0$。** 同样取 $k=\sqrt{2mA}/M$，令 $u=\sqrt{|E|/A}\cosh q$，两侧便可约去 $\sinh q$，得到
   $$
   \frac1r=\sqrt{\frac{|E|}{A}}\cosh\bigl(k(\varphi-\varphi_0)\bigr).
   $$
   $\varphi_0$ 对应最远点 $r_{\max}=\sqrt{A/|E|}$，其后的分支向力心坠落。

其余允许情形可直接积分同一个 $u$ 方程。若 $E=0,\ A>0$，有 $u=u_0\exp[\pm k(\varphi-\varphi_0)]$，正号对应内行。若 $A=0,\ E>0$，则 $u=u_0\pm(\sqrt{2mE}/M)(\varphi-\varphi_0)$，取 $u>0$ 的区段。若 $A=E=0$，质点以恒定半径做圆周运动。若 $M=0$，质点沿固定径向运动，直接使用时间积分即可。

### 坠落到力心所需的时间

在 $A>0$ 的内行分支上，由距离 $r$ 到达力心所需的时间为

$$
T=\sqrt{\frac m2}\int_0^r\frac{\rho\,\mathrm d\rho}{\sqrt{E\rho^2+A}}
=
\begin{cases}
\displaystyle
\frac{1}{E}\sqrt{\frac m2}
\left(\sqrt{A+Er^2}-\sqrt A\right),&E\ne0,\\[6pt]
\displaystyle
\sqrt{\frac{m}{2A}}\,\frac{r^2}{2},&E=0.
\end{cases}
$$

即使 $E<0$，第一式的括号和分母也同为负，故时间为正。若 $M>0$，这些内行分支均在 $\varphi\to+\infty$ 时趋于力心，尽管所用时间有限。临界情形 $A=0,\ E>0$ 的内行径向速度为常数，到达力心的时间为 $r\sqrt{m/(2E)}$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. From formulae (14.6) and (14.7) we have, if $\phi$ and $t$ are appropriately measured,

$$
\text { (a)   for } E > 0 \text { and } M ^ {2} / 2 m > \alpha , \frac {1}{r} = \sqrt {\frac {2 m E}{M ^ {2} - 2 m \alpha}} \cos \left[ \phi \sqrt {\left(1 - \frac {2 m \alpha}{M ^ {2}}\right)} \right],
$$

$$
\text {(b) for} E > 0 \text { and } M ^ {2} / 2 m <   \alpha , \frac {1}{r} = \sqrt {\frac {2 m E}{2 m \alpha - M ^ {2}}} \sinh \left[ \phi \sqrt {\left(\frac {2 m \alpha}{M ^ {2}} - 1\right)} \right],
$$

$$
\text { (c)   for   } E <   0 \text {   and   } M ^ {2} / 2 m <   \alpha , \frac {1}{r} = \sqrt {\frac {2 m | E |}{2 m x - M ^ {2}}} \cosh \left[ \phi \sqrt {\left(\frac {2 m x}{M ^ {2}} - 1\right)} \right].
$$

In all three cases

$$
t = \frac {1}{E} \sqrt {\left[ \frac {1}{2} m \Big (E r ^ {2} - \frac {M ^ {2}}{2 m} + \alpha \Big) \right]}.
$$

In cases (b) and (c) the particle “falls” to the centre along a path which approaches the origin as $\phi \rightarrow \infty$ . The fall from a given value of r takes place in a finite time, namely

$$
\frac {1}{E} \sqrt {(\frac {1}{2} m)} \Bigl \{\sqrt {\left(\alpha - \frac {M ^ {2}}{2 m} + E r ^ {2}\right)} - \sqrt {\left(\alpha - \frac {M ^ {2}}{2 m}\right)} \Bigr \}.
$$

[Source: Mechanics, §15, Problem 2, English PDF p. 67.]

---
