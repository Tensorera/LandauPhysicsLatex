## 题面

> [中文第 1 卷 · §38 · 第 4 题 · 原书 PDF 第 144 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch06-ex-s38-problems.tex) / [英文第 1 卷 · §38 · 第 4 题 · 原书 PDF 第 153 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch06-ex-s38-problems.tex)

两根长度均为 $l$、重量可忽略的杆 $AC$ 和 $BC$，上端在 $C$ 点用铰链相连，下端 $A,B$ 用绳 $AB$ 连接。两杆立在支撑平面上，如图 54 所示。在一根杆的中点施加力 $\mathbf F$，求各处的反作用力。

![原书图 54](<../../../../ConvertedLatex(CN)/01Mechanics/images/p0144-2413.jpg>)

## 解答

### 解题思路

先把两杆作为整体，取矩时铰链力和绳张力都无须列入，可先求两个支点的反力。再单独考察未受外加力的杆，用力矩平衡确定铰链力的作用线。

### 求两个支点的反力

文字题面未写出 $\mathbf F$ 的方向。以下采用中文解所对应的图示布置，支撑面水平且光滑，大小为 $F$ 的力竖直向下，作用于 $AC$ 的中点。记 $\alpha=\angle CAB$。由于两杆等长，$C$ 位于 $AB$ 中点的正上方。令 $b=AB=2l\cos\alpha$，则 $AC$ 中点的水平投影距 $A$ 为 $b/4$。

对两杆整体绕 $A$ 取矩。绳的两端张力沿 $AB$，铰链的两力等大反向且作用于同一点。支撑反力 $R_B$ 与外力 $F$ 的力矩大小相等，所以

$$
R_B b=F\frac b4.
$$

再用竖直方向的力平衡，得到

$$
R_B=\frac F4,
\qquad
R_A=F-R_B=\frac{3F}{4}.
$$

### 求铰链反力和绳张力

记铰链对 $AC$ 的力为 $\mathbf R_C$，则铰链对 $BC$ 的力为 $-\mathbf R_C$。对 $BC$ 绕 $B$ 取矩，$R_B$ 和绳张力均作用于 $B$，所以铰链力的作用线必沿 $BC$。由 $BC$ 的力平衡，$\mathbf R_C$ 指向从 $B$ 到 $C$ 的方向。它的竖直分量等于 $R_B$，水平分量与绳在 $B$ 点的拉力同向。因此

$$
R_C\sin\alpha=R_B,
\qquad
T=R_C\cos\alpha,
$$

即

$$
R_C=\frac{F}{4\sin\alpha},
\qquad
T=\frac F4\cot\alpha.
$$

英文 OCR 所列的两个 $F/2$ 与整体的取矩方程冲突。竖直力作用在一根杆的中点时，它距近侧支点的水平力臂是整个支点间距的四分之一，因而近侧与远侧的反力分别为 $3F/4$ 和 $F/4$。若改在 $BC$ 中点施加同样的力，则两支点的结果互换。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The tension $T$ acts at $A$ from $A$ to $B$ , and at $B$ from $B$ to $A$ . The reactions $R_A$ and $R_B$ at $A$ and $B$ are perpendicular to the plane. Let $R_C$ be the reaction on the rod $AC$ at the hinge; then a reaction $-R_C$ acts on the rod $BC$ . The condition that the sum of the moments of the forces $R_B$ , $T$ and $-R_C$ acting on the rod $BC$ should be zero shows that $R_C$ acts along $BC$ . The remaining conditions of equilibrium (for the two rods separately) give $R_A = \frac{1}{2} F$ , $R_B = \frac{1}{2} F$ , $R_C = \frac{1}{4} F$ cosec $\alpha$ , $T = \frac{1}{2} F \cot \alpha$ , where $\alpha$ is the angle $CAB$ .

[Source: Mechanics, §38, Problem 4, English PDF p. 153.]

---
