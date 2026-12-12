## 题面

> [中文第 2 卷 · §111 · 第 1 题 · 原书 PDF 第 415 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch14-ex-s111-problems.tex) / [英文第 2 卷 · §107 · 第 1 题 · 原书 PDF 第 348 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch12-ex-s107-problems.tex)

将式（111.7）的正曲率各向同性空间线元
$$
\mathrm dl^2=\frac{\mathrm dr^2}{1-r^2/a^2}
+r^2(\mathrm d\theta^2+\sin^2\theta\,\mathrm d\varphi^2)
$$
变换到共形欧氏坐标，使它成为欧氏线元平方乘以一个公共因子。这里 $a$ 是空间的曲率半径。

## 解答

### 解题思路

角向项已经是球坐标的形式，所以只需重新选择径向坐标。要求径向项和角向项具有同一个共形因子，由此得到新旧半径的微分关系。

### 确定共形径向坐标

记 $\mathrm d\Omega_2^2=\mathrm d\theta^2+\sin^2\theta\,\mathrm d\varphi^2$。先用角变量 $\chi$ 写成 $r=a\sin\chi$，从而
$$
\mathrm dl^2=a^2(\mathrm d\chi^2+\sin^2\chi\,\mathrm d\Omega_2^2).
$$
设所求形式为 $\mathrm dl^2=F^2(\mathrm dr_1^2+r_1^2\mathrm d\Omega_2^2)$。分别比较径向和角向系数，得 $F\,\mathrm dr_1=a\,\mathrm d\chi$ 和 $Fr_1=a\sin\chi$，所以
$$
\frac{\mathrm dr_1}{r_1}=\frac{\mathrm d\chi}{\sin\chi},\qquad
r_1=C\tan\frac{\chi}{2}.
$$
取 $C=2a$，使得 $r_1/r\to1$ 在原点附近成立。用半角公式得到
$$
r=\frac{r_1}{1+r_1^2/(4a^2)},\qquad
F=\frac{1}{1+r_1^2/(4a^2)}.
$$
因此
$$
\boxed{
\mathrm dl^2=\left(1+\frac{r_1^2}{4a^2}\right)^{-2}
\left(\mathrm dr_1^2+r_1^2\mathrm d\theta^2+
r_1^2\sin^2\theta\,\mathrm d\varphi^2\right).
}
$$
括号内是欧氏球坐标的线元平方。用 $\chi$ 延拓到整个三球面时，$0\le r_1<\infty$ 对应 $0\le\chi<\pi$，对极点 $\chi=\pi$ 位于此坐标的无穷远处。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The substitution

$$
r = \frac {r _ {1}}{1 + \frac {r _ {1} ^ {2}}{4 a ^ {2}}}
$$

leads to the result:

$$
d l ^ {2} = \left(1 + \frac {r _ {1} ^ {2}}{4 a ^ {2}}\right) ^ {- 2} (d r _ {1} ^ {2} + r _ {1} ^ {2} d \theta^ {2} + r _ {1} ^ {2} \sin^ {2} \theta \cdot d \phi^ {2}).
$$

[Source: The Classical Theory of Fields, §107, Problem 1, English PDF p. 348.]

---
