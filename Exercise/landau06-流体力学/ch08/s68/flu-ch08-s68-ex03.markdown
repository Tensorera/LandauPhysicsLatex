## 题面

> [中文第 6 卷 · §68 · 第 3 题 · 原书 PDF 第 316 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s68-problems.tex) / [英文第 6 卷 · §68 · 第 3 题 · 原书 PDF 第 278 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s68-problems.tex)

写出定常运动介质中声线的费马原理。

## 解答

### 解题思路

定常介质中的声线有固定的实验室系频率。先用色散关系把相位积分的微元 $\boldsymbol k\cdot\mathrm d\boldsymbol l$ 写成频率乘以传播时间，再由群速度与流速的关系，把传播时间表示为路径的泛函。

### 从相位积分到传播时间

记介质的局部流速为 $\boldsymbol u$，局部声速为 $c$，波矢为 $\boldsymbol k$，$k=|\boldsymbol k|$。在几何声学近似下，实验室系的频率和群速度为

$$
\omega=ck+\boldsymbol u\cdot\boldsymbol k,\qquad
\boldsymbol v=c\frac{\boldsymbol k}{k}+\boldsymbol u.
$$

设路径微元为 $\mathrm d\boldsymbol l=\boldsymbol n\,\mathrm dl$，其中 $\boldsymbol n$ 是沿传播方向的单位切向。若沿这一方向的群速度为 $\boldsymbol v=v\boldsymbol n$，则 $\mathrm dt=\mathrm dl/v$，且

$$
\boldsymbol k\cdot\mathrm d\boldsymbol l
=\boldsymbol k\cdot\boldsymbol v\,\mathrm dt
=(ck+\boldsymbol u\cdot\boldsymbol k)\,\mathrm dt
=\omega\,\mathrm dt.
$$

于是固定端点 $A,B$ 和频率 $\omega$ 时，声线使 $\int_A^B\boldsymbol k\cdot\mathrm d\boldsymbol l$ 的一阶变分为零，也就是使传播时间的一阶变分为零。这里是两点之间的路径积分，英文材料中的闭合积分号与固定两端点的题意不符。驻值条件适用于一般声线，其中取得最短时间的是最早到达的路径。

### 求路径上的时间微元

由 $|v\boldsymbol n-\boldsymbol u|=c$，令 $U=\boldsymbol u\cdot\boldsymbol n$、$u=|\boldsymbol u|$，则

$$
v^2-2Uv+u^2-c^2=0.
$$

在亚声速流动 $u<c$ 中，每个路径方向都有唯一的正根

$$
v=U+\sqrt{c^2-u^2+U^2}.
$$

将 $\mathrm dt=\mathrm dl/v$ 的分母有理化，再用 $U\,\mathrm dl=\boldsymbol u\cdot\mathrm d\boldsymbol l$，得

$$
\mathrm dt
=\frac{
\sqrt{(c^2-u^2)\,\mathrm dl^2+(\boldsymbol u\cdot\mathrm d\boldsymbol l)^2}
-\boldsymbol u\cdot\mathrm d\boldsymbol l
}{c^2-u^2}.
$$

因此，定常亚声速介质中声线的费马原理为

$$
\boxed{
\delta\int_A^B
\frac{
\sqrt{(c^2-u^2)\,\mathrm dl^2+(\boldsymbol u\cdot\mathrm d\boldsymbol l)^2}
-\boldsymbol u\cdot\mathrm d\boldsymbol l
}{c^2-u^2}=0.
}
$$

静止介质中 $\boldsymbol u=0$，积分化为 $\int_A^B\mathrm dl/c$。对达到或超过声速的流动，允许的路径方向受限，应从 $|\mathrm d\boldsymbol l-\boldsymbol u\,\mathrm dt|=c\,\mathrm dt$ 中选取对应于该声线的正传播时间分支。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Fermat's principle is that the integral

$$
\oint \mathbf {k} \cdot \mathrm{d} \mathbf {l},
$$

taken along a ray between two given points, is a minimum; k is supposed expressed as a function of the frequency $\omega$ and the direction n of the ray (see Fields, §53). This function can be found by eliminating v and k from the relations $\omega = ck + u \cdot k$ and $v_{n} = ck/k + u$ . Fermat's principle then takes the form

$$
\delta \oint \left\{\sqrt {\left[ (c ^ {2} - u ^ {2}) \mathrm{d} l ^ {2} + (\mathbf {u} \cdot \mathrm{d} \mathbf {l}) ^ {2} \right]} - \mathbf {u} \cdot \mathrm{d} \mathbf {l} \right\} / (c ^ {2} - u ^ {2}) = 0.
$$

In a medium at rest, this integral reduces to the usual one, $\oint dl/c$ .

---
