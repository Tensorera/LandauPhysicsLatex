## 题面

> [中文第 1 卷 · §21 · 第 1 题 · 原书 PDF 第 75 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch05-ex-s21-problems.tex) / [英文第 1 卷 · §21 · 第 1 题 · 原书 PDF 第 87 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch05-ex-s21-problems.tex)

试用一维简谐振动的初始坐标 $x_0$ 和初始速度 $v_0$ 表示振幅和初始相位。取平衡位置为坐标原点，记振动角频率为 $\omega$。

## 解答

### 解题思路

在余弦形式的振动解中，初始坐标和初始速度分别给出初相位的余弦和正弦。用这两个量一起确定振幅及相位所在的象限。

### 由初始条件确定振幅和相位

取 $x(t)=a\cos(\omega t+\alpha)$，其中 $a\ge0$。对时间求导并令 $t=0$，得到

$$
x_0=a\cos\alpha,\qquad -\frac{v_0}{\omega}=a\sin\alpha.
$$

两式平方相加，得到

$$
\boxed{a=\sqrt{x_0^2+\frac{v_0^2}{\omega^2}}}.
$$

当 $a>0$ 时，初相位由下式确定，模 $2\pi$ 唯一：

$$
\boxed{\alpha=\operatorname{atan2}\!\left(-\frac{v_0}{\omega},\,x_0\right)}.
$$

这里 $\operatorname{atan2}(y,x)$ 给出平面向量 $(x,y)$ 相对正 $x$ 轴的有向角。若 $x_0\ne0$，两式相除也给出 $\tan\alpha=-v_0/(\omega x_0)$，象限仍须由正弦和余弦的符号确定。若 $x_0=v_0=0$，质点始终静止在平衡位置，初相位任意。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION.

$$
a = \sqrt {(x _ {0} ^ {2} + v _ {0} ^ {2} / \omega^ {2})}, \tan \alpha = - v _ {0} / \omega x _ {0}.
$$

[Source: Mechanics, §21, Problem 1, English PDF p. 87.]

---
