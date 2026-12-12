## 题面

> [中文第 1 卷 · §21 · 第 3 题 · 原书 PDF 第 75 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch05-ex-s21-problems.tex) / [英文第 1 卷 · §21 · 第 3 题 · 原书 PDF 第 87 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch05-ex-s21-problems.tex)

质量为 $m$ 的质点可沿一直线自由运动。弹簧一端连在质点上，另一端固定在距该直线为 $l$ 的 $A$ 点（图22）。把弹簧拉到长度 $l$ 所需的拉力为 $F$。试求质点在平衡位置附近的小振动角频率。

![原书图 22](<../../../../ConvertedLatex(CN)/01Mechanics/images/p0075-0977.jpg>)

## 解答

### 解题思路

质点从 $A$ 点在直线上的垂足移开时，弹簧长度的变化从位移的二次项开始。计算这段伸长引起的势能变化，就能读出沿直线方向的等效刚度。

### 弹簧长度与势能

以垂足为原点，设质点沿直线的位移为 $x$。在 $x=0$ 时，弹簧的拉力垂直于直线，其沿直线的分量为零。弹簧长度为 $L(x)=\sqrt{l^2+x^2}$，因此在 $|x|\ll l$ 时，

$$
\delta l=L-l=\frac{x^2}{\sqrt{l^2+x^2}+l}
=\frac{x^2}{2l}+O(x^4).
$$

设弹簧势能为 $U(L)$。在长度 $l$ 处有 $U'(l)=F$，故

$$
U(L)-U(l)=F\,\delta l+O((\delta l)^2)
=\frac{F}{2l}x^2+O(x^4).
$$

### 小振动角频率

动能为 $T=m\dot x^2/2$。保留势能的二次项，运动方程及角频率为

$$
m\ddot x+\frac{F}{l}x=0,\qquad
\boxed{\omega=\sqrt{\frac{F}{ml}}}.
$$

题设中的预拉力 $F>0$ 使垂足处成为稳定平衡位置。若 $F=0$，势能的二次项消失，线性化方程给不出非零的小振动角频率。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The potential energy of the spring is (to within higher-order terms) equal to the force $F$ multiplied by the extension $\delta l$ of the spring. For $x \ll l$ we have $\delta l = \sqrt{(l^2 + x^2)} - l = x^2 / 2l$ , so that $U = Fx^2 / 2l$ . Since the kinetic energy is $\frac{1}{2} mx^2$ , we have $\omega = \sqrt{(F / ml)}$ .

[Source: Mechanics, §21, Problem 3, English PDF p. 87.]

---
