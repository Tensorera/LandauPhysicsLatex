## 题面

> [中文第 1 卷 · §44 · 第 1 题 · 原书 PDF 第 161 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch07-ex-s44-problems.tex) / [英文第 1 卷 · §44 · 第 1 题 · 原书 PDF 第 169 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch07-ex-s44-problems.tex)

质量为 $m$ 的质点在势能为 $U(\boldsymbol r)$ 的定常保守场中运动。由固定能量 $E$、固定轨道两端位置的莫培督变分原理（44.10）

$$
\delta\int \sqrt{E-U(\boldsymbol r)}\,\mathrm dl=0
$$

导出轨道的微分方程。这里 $l$ 是沿轨道量取的弧长。

## 解答

### 解题思路

变动轨道时，势能 $U$ 和线元 $\mathrm dl$ 都会变化。把线元的变分写成 $\mathrm d(\delta\boldsymbol r)$ 的投影，再分部积分，就能读出弧长形式的轨道方程。

### 对轨道作变分

考虑 $E>U$ 的正则轨道段，记 $g=\sqrt{E-U}$，$\boldsymbol t=\mathrm d\boldsymbol r/\mathrm dl$ 为单位切向量。固定 $E$ 时，

$$
\delta g=-\frac{\nabla U\cdot\delta\boldsymbol r}{2g}.
$$

由 $\mathrm dl=|\mathrm d\boldsymbol r|$ 得

$$
\delta(\mathrm dl)
=\frac{\mathrm d\boldsymbol r}{\mathrm dl}\cdot\mathrm d(\delta\boldsymbol r)
=\boldsymbol t\cdot\mathrm d(\delta\boldsymbol r).
$$

于是

$$
\delta\int g\,\mathrm dl
=\int\left(-\frac{\nabla U}{2g}\cdot\delta\boldsymbol r\,\mathrm dl
+g\boldsymbol t\cdot\mathrm d(\delta\boldsymbol r)\right).
$$

第二项分部积分后，端点项因 $\delta\boldsymbol r=0$ 而消失。轨道内部的 $\delta\boldsymbol r$ 可以任意选取，因此

$$
2\sqrt{E-U}\,\frac{\mathrm d}{\mathrm dl}
\left(\sqrt{E-U}\frac{\mathrm d\boldsymbol r}{\mathrm dl}\right)
=-\nabla U.
$$

### 化为轨道曲率方程

引入力 $\boldsymbol F=-\nabla U$。沿轨道有 $\mathrm dg/\mathrm dl=(\boldsymbol F\cdot\boldsymbol t)/(2g)$，所以展开上式即得

$$
\frac{\mathrm d^2\boldsymbol r}{\mathrm dl^2}
=\frac{\boldsymbol F-(\boldsymbol F\cdot\boldsymbol t)\boldsymbol t}
{2(E-U)}.
$$

中文材料在这一步将左端写成了对时间 $t$ 的二阶导数。由展开过程可知，这里应对弧长 $l$ 求导，右端的量纲也是长度的倒数。

记 $\boldsymbol F_n=\boldsymbol F-(\boldsymbol F\cdot\boldsymbol t)\boldsymbol t$。在曲率非零处，$\mathrm d\boldsymbol t/\mathrm dl=\boldsymbol n/R$，其中 $\boldsymbol n$ 为主法线单位矢量，$R$ 为曲率半径。代入 $2(E-U)=mv^2$ 得

$$
\boldsymbol F_n=\frac{mv^2}{R}\boldsymbol n.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Effecting the variation, we have

$$
\delta \int \sqrt {(E - U)} \mathrm{d} l = - \int \left\{\frac {\partial U}{\partial \mathbf {r}} \cdot \frac {\delta \mathbf {r}}{2 \sqrt {(E - U)}} \mathrm{d} l - \sqrt {(E - U)} \frac {\mathrm{d} \mathbf {r}}{\mathrm{d} l} \cdot \mathrm{d} \delta \mathbf {r} \right\}.
$$

In the second term we have used the fact that $dl^{2} = dr^{2}$ and therefore $dl d\delta l = dr \cdot d\delta r$ . Integrating this term by parts and then equating to zero the coefficient of $\delta r$ in the integrand, we obtain the differential equation of the path:

$$
2 \sqrt {(E - U)} \frac {\mathrm{d}}{\mathrm{d} l} \left[ \sqrt {(E - U)} \frac {\mathrm{d} \mathbf {r}}{\mathrm{d} l} \right] = - \partial U / \partial \mathbf {r},
$$

Expanding the derivative on the left-hand side and putting the force $F = -\partial U/\partial r$ gives

$$
\mathrm{d} ^ {2} \mathbf {r} / \mathrm{d} l ^ {2} = [ \mathbf {F} - (\mathbf {F} \cdot \mathbf {t}) \mathbf {t} ] / 2 (E - U),
$$

where t = dr/dl is a unit vector tangential to the path. The difference $F - (F \cdot t)t$ is the component $F_n$ of the force normal to the path. The derivative $d^2\tau/dl^2 = dt/dl$ is known from differential geometry to be n/R, where R is the radius of curvature of the path and n the unit vector along the principal normal. Replacing E - U by $\frac{1}{2}mv^2$ , we have $(mv^2/R)n = F_n$ , in agreement with the familiar expression for the normal acceleration in motion in a curved path.

[Source: Mechanics, §44, Problem 1, English PDF pp. 169–170.]

---
