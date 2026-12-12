## 题面

> [中文第 1 卷 · §27 · 第 3 题 · 原书 PDF 第 100 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch05-ex-s27-problems.tex) / [英文第 1 卷 · §27 · 第 3 题 · 原书 PDF 第 111 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch05-ex-s27-problems.tex)

平面摆的悬挂点沿竖直方向做简谐振动，振幅为 $a$，角频率为 $\gamma$。求摆在竖直向下位置附近做微振动时的参变共振条件。摆长为 $l$，重力加速度为 $g$，忽略阻尼。

## 解答

### 解题思路

在随悬挂点运动的参考系中，悬挂点的加速度会周期性地改变有效重力。先写出小摆角方程，再把有效重力的相对调制幅度代入参变共振的频率边界。

### 小摆角方程

取竖直向下为正，悬挂点的位移为 $y_{\mathrm p}=a\cos\gamma t$。在随悬挂点平动的参考系中，摆球的有效重力加速度为
$$
g-\ddot y_{\mathrm p}=g+a\gamma^2\cos\gamma t.
$$
设 $\varphi$ 是摆线偏离竖直向下方向的角度。沿切线列运动方程并用 $\sin\varphi\simeq\varphi$，得
$$
\ddot\varphi+\omega_0^2(1+h\cos\gamma t)\varphi=0,\qquad
\omega_0=\sqrt{\frac{g}{l}},\qquad h=\frac{a\gamma^2}{g}.
$$
竖直振动调制了乘在 $\varphi$ 上的系数，因此可以使已有的小扰动增长。

### 主共振及较窄的共振区间

主共振附近令 $\gamma=2\omega_0+\varepsilon$。当 $a/l\ll1$ 时，边界上 $\varepsilon=O((a/l)\omega_0)$，于是
$$
h=\frac{a(2\omega_0+\varepsilon)^2}{g}
=\frac{4a}{l}+O\!\left(\frac{a^2}{l^2}\right).
$$
主区间的一阶条件为 $|\varepsilon|<|h|\omega_0/2$，故
$$
\boxed{\left|\gamma-2\sqrt{\frac gl}\right|
<\frac{2a}{l}\sqrt{\frac gl}
=\frac{2a\sqrt g}{l^{3/2}}.}
$$
这里的 $4a/l$ 是主共振附近的一阶调制幅度，精确的小摆角方程采用的是 $a\gamma^2/g$。

弱调制时，更窄的共振区间出现在 $\gamma\simeq 2\omega_0/n$，其中 $n=2,3,\ldots$。调制每次把一个频率分量移动 $\pm\gamma$，连接 $+\omega_0$ 与 $-\omega_0$ 需要约 $n$ 次耦合。特别地，在 $\gamma\simeq\omega_0$ 的区间，所需最低阶为二阶，此时可在二阶项中取 $h=a/l$。边界给出
$$
-\frac{5}{24}\left(\frac al\right)^2\omega_0
<\gamma-\omega_0<
\frac{1}{24}\left(\frac al\right)^2\omega_0,
$$
两侧均取到 $a/l$ 的二阶。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The Lagrangian derived in §5, Problem 3(c), gives for small oscillations $(\phi \ll 1)$ the equation of motion $\phi + \omega_0^2 [1 + (4a / l)\cos (2\omega_0 + \epsilon)l]\phi = 0$ , where $\omega_0^2 = g / l$ . Hence we see that the parameter $h$ is here represented by $4a / l$ . The condition (27.11), for example, becomes $|\epsilon| < 2a\sqrt{(g / l^3)}$ .

[Source: Mechanics, §27, Problem 3, English PDF p. 111.]

---
