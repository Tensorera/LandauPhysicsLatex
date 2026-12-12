## 题面

> [中文第 1 卷 · §38 · 第 2 题 · 原书 PDF 第 143 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch06-ex-s38-problems.tex) / [英文第 1 卷 · §38 · 第 2 题 · 原书 PDF 第 152 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch06-ex-s38-problems.tex)

一根重为 $P$、长为 $l$ 的均质杆 $BD$ 按图 52 靠在墙上，下端 $B$ 由绳 $AB$ 拉住。求各支撑点的反作用力和绳的张力。

## 解答

### 解题思路

先绕下端 $B$ 取矩，地面反力和绳张力都通过 $B$，可直接求出墙在 $C$ 点对杆的反力。再把这个反力分解到水平方向和竖直方向，分别求绳张力与地面反力。

### 接触几何与取矩

图 52 的几何按两版解答共同给出的受力方向确定。$B$ 点的支撑面水平，绳 $AB$ 水平，杆在墙的支撑处 $C$ 所受反力垂直于杆。$h$ 表示 $C$ 相对 $B$ 的高度，$\alpha$ 表示杆与竖直方向的夹角，因此 $BC=h/\cos\alpha$。$C$ 点的反力方向是所用的接触条件。若把墙的支撑改成普通光滑竖直面与杆端接触，墙的法向会是水平的，须采用相应的几何重新列式。

记墙的反力大小为 $R_C$。杆的重力作用于中点，相对于 $B$ 的力臂是中点的水平距离 $(l/2)\sin\alpha$。由于 $R_C$ 垂直于杆，它的力臂就是 $BC$。两力的力矩方向相反，因此

$$
R_C\frac{h}{\cos\alpha}=P\frac l2\sin\alpha,
\qquad
R_C=\frac{Pl}{4h}\sin 2\alpha.
$$

### 水平和竖直方向的平衡

$R_C$ 的水平分量大小为 $R_C\cos\alpha$，方向与从 $B$ 指向 $A$ 的绳张力相反。其竖直分量 $R_C\sin\alpha$ 向上，与地面反力 $R_B$ 一起平衡重力。于是

$$
T=R_C\cos\alpha,
\qquad
R_B=P-R_C\sin\alpha.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The weight of the rod can be represented by a force $P$ vertically downwards, applied at its midpoint. The reactions $R_B$ and $R_C$ are respectively vertically upwards and perpendicular to the rod; the tension $T$ in the string is directed from $B$ to $A$ . The solution of the equations of equilibrium gives $R_C = (Pl/4h)\sin 2\alpha, R_B = P - R_C\sin \alpha, T = R_C\cos \alpha$ .

[Source: Mechanics, §38, Problem 2, English PDF p. 152.]

---
