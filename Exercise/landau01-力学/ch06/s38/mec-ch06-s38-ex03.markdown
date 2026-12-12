## 题面

> [中文第 1 卷 · §38 · 第 3 题 · 原书 PDF 第 143 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch06-ex-s38-problems.tex) / [英文第 1 卷 · §38 · 第 3 题 · 原书 PDF 第 152 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch06-ex-s38-problems.tex)

一根重为 $P$ 的杆 $AB$，端点 $A$ 靠在竖直面上，端点 $B$ 支承在水平面上。两条水平绳 $AD$ 和 $BC$ 把杆固定在图 53 所示的位置，其中绳 $BC$ 与杆 $AB$ 位于同一竖直面内。求两支撑面的反作用力和两条绳的张力。

![原书图 53](<../../../../ConvertedLatex(CN)/01Mechanics/images/p0144-2401.jpg>)

## 解答

### 解题思路

绕上端 $A$ 取矩，可以同时消去 $A$ 点的反力和绳 $AD$ 的张力。先用竖直方向的平衡求出 $B$ 点反力，再用力矩平衡求 $BC$ 的张力，最后处理水平面内的力平衡。

### 竖直方向平衡与绕 $A$ 的力矩

按题解所用的光滑接触条件，$A$ 点的反力 $R_A$ 水平且垂直于墙，$B$ 点的反力 $R_B$ 竖直向上。两条绳均水平，所以

$$
R_B=P.
$$

设杆长为 $L$，与水平面成角 $\alpha$。题面没有明确给出质心位置，系数 $1/2$ 对应质心在中点，例如均质杆。先设质心距 $A$ 沿杆为 $d$，再取 $d=L/2$。

绕 $A$ 取矩时，绳 $BC$ 的张力 $T_B$ 与 $R_B$、重力都在杆所在的竖直面内。$R_B$ 和重力的力臂分别为 $L\cos\alpha$ 和 $d\cos\alpha$，两者的力矩相反。$T_B$ 向着 $A$ 在水平面上的投影一侧拉，其力臂为 $L\sin\alpha$，力矩与重力同向。因此

$$
R_B L\cos\alpha-Pd\cos\alpha-T_B L\sin\alpha=0,
$$

从而

$$
T_B=P\left(1-\frac dL\right)\cot\alpha.
$$

当质心在中点时，$T_B=\frac P2\cot\alpha$。

### 水平面内的力平衡

绳 $AD$ 从墙上的 $A$ 点沿水平方向拉，且两端都在该墙面所处的竖直平面内，这一方向也可由水平力矩平衡确定。具体地说，绕经过 $A$ 的竖直轴，$A$ 点的力均无力矩，$BC$ 的方向沿 $AB$ 的水平投影，竖直力也无力矩。在墙面内分解张力时，取 $\beta$ 为 $BC$ 的方向与墙面的锐角，并采用图 53 中 $AD$ 沿墙拉住杆的布置。$T_B$ 垂直于墙的分量由 $R_A$ 平衡，平行于墙的分量由绳 $AD$ 的张力 $T_A$ 平衡。因此

$$
R_A=T_B\sin\beta,
\qquad
T_A=T_B\cos\beta.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The tensions $T_{A}$ and $T_{B}$ are from A to D and from B to C respectively. The reactions $R_{A}$ and $R_{B}$ are perpendicular to the corresponding planes. The solution of the equations of equilibrium gives $R_{B}=P$ , $T_{B}=\frac{1}{2}P\cot\alpha$ , $R_{A}=T_{B}\sin\beta$ , $T_{A}=T_{B}\cos\beta$ .

[Source: Mechanics, §38, Problem 3, English PDF pp. 152–153.]

---
