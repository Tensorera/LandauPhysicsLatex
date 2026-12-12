## 题面

> [中文第 3 卷 · §54 · 第 1 题 · 原书 PDF 第 200 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch08-ex-s54-problems.tex) / [英文第 3 卷 · §54 · 第 1 题 · 原书 PDF 第 217 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch08-ex-s54-problems.tex)

一个自旋为 $\tfrac12$ 的粒子处于 $s_z=\tfrac12$ 的态。$z'$ 轴与 $z$ 轴的夹角为 $\theta$。求自旋在 $z'$ 轴上的投影取各可能值的概率。自旋投影以 $\hbar$ 为单位。

## 解答

### 解题思路

沿 $z'$ 轴测量只有两个结果。把同一个投影的期望值分别写成平均自旋矢量的投影和两个测量结果的加权平均，就能用概率归一化求出两个概率。

### 从自旋期望值求投影概率

在 $s_z=\tfrac12$ 的本征态中，绕 $z$ 轴旋转只给态矢量乘上一个整体相位。平均自旋矢量因而在这种旋转下保持不变，横向分量为零，纵向分量为 $\tfrac12$。将它投影到 $z'$ 轴，得

$$
\langle s_{z'}\rangle=\frac12\cos\theta.
$$

设 $w_+$ 和 $w_-$ 分别为测得 $+\tfrac12$ 和 $-\tfrac12$ 的概率。按期望值的定义，

$$
\frac12w_+-\frac12w_-=\frac12\cos\theta,
\qquad w_++w_-=1.
$$

解得

$$
w_+=\frac{1+\cos\theta}{2}=\cos^2\frac{\theta}{2},
\qquad
w_-=\frac{1-\cos\theta}{2}=\sin^2\frac{\theta}{2}.
$$

两轴同向时 $w_+=1$，反向时 $w_-=1$。英文对照中的概率差次序与各自的投影本征值不符，其概率公式也缺少半角。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The mean spin vector $\hat{\mathbf{s}}$ is evidently along the $z$ -axis and has magnitude $\frac{1}{2}$ . Taking the component along the $z'$ -axis, we find that the mean value of the spin in that direction is $\overline{s_{z'}} = \frac{1}{2} \cos \theta$ . We also have $\overline{s_{z'}} = \frac{1}{2}(w_{-} - w_{+})$ , where $w_{\pm}$ are the probabilities of the values $s_{z'} = \pm \frac{1}{2}$ . Since $w_{+} + w_{-} = 1$ , we find $w_{+} = \cos^2 |\theta|, w_{-} = \sin^2 |\theta|$ .

[Source: Quantum Mechanics, §54, Problem 1, English PDF p. 217.]

---
