## 题面

> [中文第 2 卷 · §25 · 第 1 题 · 原书 PDF 第 86 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch03-ex-s25-problems.tex) / [英文第 2 卷 · §25 · 第 1 题 · 原书 PDF 第 77 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch03-ex-s25-problems.tex)

求一个参考系相对于原参考系的速度，使得在该参考系中，电场与磁场共线。

## 解答

### 解题思路

先找一个速度同时垂直于 $\boldsymbol E$ 和 $\boldsymbol H$ 的参考系。把洛伦兹变换后的两场代入 $\boldsymbol E'\times\boldsymbol H'=0$，就能把问题化成一个关于速率的二次方程。

### 垂直于两场的洛伦兹变换

采用高斯单位制。设 $K'$ 相对于 $K$ 的速度为 $\boldsymbol V=c\boldsymbol\beta$，其中 $\boldsymbol\beta$ 垂直于两场，$\gamma=(1-\beta^2)^{-1/2}$。由于两场沿变换方向的分量均为零，场的变换式为

$$
\boldsymbol E'=\gamma(\boldsymbol E+\boldsymbol\beta\times\boldsymbol H),
\qquad
\boldsymbol H'=\gamma(\boldsymbol H-\boldsymbol\beta\times\boldsymbol E).
$$

记 $E=|\boldsymbol E|$、$H=|\boldsymbol H|$。展开叉积，两个一次项分别给出 $-E^2\boldsymbol\beta$ 和 $-H^2\boldsymbol\beta$，二次项为 $\beta^2\boldsymbol E\times\boldsymbol H$，所以

$$
\frac{\boldsymbol E'\times\boldsymbol H'}{\gamma^2}
=(1+\beta^2)\boldsymbol E\times\boldsymbol H
-(E^2+H^2)\boldsymbol\beta.
$$

因此所求速度满足

$$
\frac{\boldsymbol\beta}{1+\beta^2}
=\frac{\boldsymbol E\times\boldsymbol H}{E^2+H^2}.
$$

### 物理根与存在条件

若 $\boldsymbol E\times\boldsymbol H\ne0$，速度沿 $\boldsymbol E\times\boldsymbol H$。设 $A=E^2+H^2$，$P=|\boldsymbol E\times\boldsymbol H|$，则 $P\beta^2-A\beta+P=0$。选取 $\beta<1$ 的根并有理化，得到

$$
\boxed{
\boldsymbol V=
\frac{2c\,\boldsymbol E\times\boldsymbol H}
{E^2+H^2+\sqrt{(E^2-H^2)^2+4(\boldsymbol E\cdot\boldsymbol H)^2}}.
}
$$

由于 $2P\le 2EH\le A$，当 $2P<A$ 时，上式给出亚光速解。若两场原已共线，或其中一个场为零，取 $\boldsymbol V=0$ 即可使叉积为零。找到一个共线场的参考系后，再沿共同轴作任意亚光速洛伦兹变换，场的纵向分量保持不变，因此会得到一族参考系。

非零的等强正交场满足 $2P=A$，方程只给出 $\beta=1$。这类场在任意惯性系中都有 $E'^2-H'^2=0$ 和 $\boldsymbol E'\cdot\boldsymbol H'=0$。若再要求两场共线，就必须两场都为零，而可逆的洛伦兹变换无法把非零场变为零。因此这种情形不存在所求惯性系。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: Systems of reference $K'$ , satisfying the required condition, exist in infinite numbers. If we have found one such, then the same property will be had by any other system moving relative to the first with its velocity directed along the common direction of E and H. Therefore it is sufficient to find one of these systems which has a velocity perpendicular to both fields. Choosing the direction of the velocity as the x axis, and making use of the fact that in $K'$ : $E_{z}=H_{z}^{\prime}=0$ , $E_{y}^{\prime}H_{z}^{\prime}-E_{z}^{\prime}H_{y}^{\prime}=0$ , we obtain with the aid of formulas (24.2) and (24.3) for the velocity V of the $K'$ system relative to the original system the following equation:

$$
\frac {\overline {{{c}}}}{1 + \frac {\mathbf {V} ^ {2}}{c ^ {2}}} = \frac {\mathbf {E} \times \mathbf {H}}{E ^ {2} + H ^ {2}}
$$

(we must choose that root of the quadratic equation for which V < c).

[Source: The Classical Theory of Fields, §25, Problem 1, English PDF p. 77.]

---
