## 题面

> [中文第 2 卷 · §13 · 第 3 题 · 原书 PDF 第 58 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch02-ex-s13-problems.tex) / [英文第 2 卷 · §13 · 第 3 题 · 原书 PDF 第 51 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch02-ex-s13-problems.tex)

两个质量均为 $m$ 的粒子发生弹性碰撞。在实验室系 $L$ 中，粒子 1 以总能量 $\mathcal E_1>m$ 入射，粒子 2 初始静止。用粒子 1 在 $L$ 系中的散射角 $\theta_1$ 表示碰后两粒子在该系中的总能量 $\mathcal E'_1,\mathcal E'_2$，以及粒子 1 在质心系中的散射角 $\chi$。采用 $c=1$ 的单位制。

## 解答

### 解题思路

把粒子 2 的碰后四动量写成总四动量减去粒子 1 的碰后四动量，利用两个粒子质量相同，把能量和实验室散射角联系起来。再用质心系到实验室系的能量变换，从同一个 $\mathcal E'_1$ 解出 $\chi$。

### 由实验室散射角求能量

取四矢量内积的号差为 $(+,-,-,-)$。记总四动量和粒子 1 碰后的四动量为
$$
P=(\mathcal E_1+m,\mathbf p_1),\qquad
q=(\mathcal E'_1,\mathbf p'_1).
$$
由于 $q^2=(P-q)^2=m^2$，展开第二个平方得 $2P\cdot q=P^2$。再用 $P^2=2m(\mathcal E_1+m)$，得到
$$
(\mathcal E_1+m)(\mathcal E'_1-m)
=p_1|\mathbf p'_1|\cos\theta_1.
$$
当 $|\mathbf p'_1|>0$ 时，左边为正，因此 $0\leq\theta_1<\pi/2$。代入 $p_1^2=(\mathcal E_1-m)(\mathcal E_1+m)$ 和 $|\mathbf p'_1|^2=(\mathcal E'_1-m)(\mathcal E'_1+m)$，平方后约去公共因子，得
$$
\frac{\mathcal E'_1-m}{\mathcal E'_1+m}
=\frac{\mathcal E_1-m}{\mathcal E_1+m}\cos^2\theta_1.
$$
解出 $\mathcal E'_1$，再用总能量守恒求 $\mathcal E'_2$，结果为
$$
\boxed{
\mathcal E'_1=m\,
\frac{(\mathcal E_1+m)+(\mathcal E_1-m)\cos^2\theta_1}
     {(\mathcal E_1+m)-(\mathcal E_1-m)\cos^2\theta_1}
},
$$
$$
\boxed{
\mathcal E'_2=m+
\frac{(\mathcal E_1^2-m^2)\sin^2\theta_1}
     {2m+(\mathcal E_1-m)\sin^2\theta_1}
}.
$$
英文材料在 $\mathcal E'_1$ 的式子中漏了因子 $m$。分式本身无量纲，乘上 $m$ 后，$\theta_1=0$ 才给出 $\mathcal E'_1=\mathcal E_1$。

### 由能量变换求质心系散射角

质心系中，粒子 1 碰前、碰后的能量均为 $\mathcal E_{10}$，动量大小均为 $p_0$。变换回 $L$ 系时，
$$
\mathcal E'_1=\gamma_V(\mathcal E_{10}+Vp_0\cos\chi).
$$
等质量使两粒子在质心系中的能量各占总能量的一半，所以 $\gamma_V\mathcal E_{10}=(\mathcal E_1+m)/2$。碰前粒子 1 的质心系动量沿入射方向，代入 $\cos\chi=1$ 和 $\mathcal E'_1=\mathcal E_1$，可得 $\gamma_V Vp_0=(\mathcal E_1-m)/2$。于是
$$
\mathcal E'_1=\mathcal E_1-\frac{\mathcal E_1-m}{2}(1-\cos\chi).
$$
令 $D=2m+(\mathcal E_1-m)\sin^2\theta_1$。用上面求得的 $\mathcal E'_2-m=\mathcal E_1-\mathcal E'_1$，得到
$$
1-\cos\chi
=\frac{2(\mathcal E'_2-m)}{\mathcal E_1-m}
=\frac{2(\mathcal E_1+m)\sin^2\theta_1}{D},
$$
因此
$$
\boxed{\cos\chi=
\frac{2m-(\mathcal E_1+3m)\sin^2\theta_1}
     {2m+(\mathcal E_1-m)\sin^2\theta_1},
\qquad \chi\in[0,\pi].}
$$
英文材料在最后一式的分母中把 $\mathcal E_1-m$ 写成了 $\mathcal E_1+m$。当 $\chi\to\pi$ 时，粒子 1 在实验室系中趋于静止，$\theta_1\to\pi/2$，正确的分式在此极限给出 $\cos\chi\to-1$。恰好静止时，粒子 1 的实验室散射角无定义。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: Inversion of formula (13.5) in this case gives:

$$
\mathcal {E} _ {1} ^ {\prime} = \frac {(\mathcal {E} _ {1} + m) + (\mathcal {E} _ {1} - m) \cos^ {2} \theta_ {1}}{(\mathcal {E} _ {1} + m) - (\mathcal {E} _ {1} - m) \cos^ {2} \theta_ {1}}, \quad \mathcal {E} _ {2} ^ {\prime} = m + \frac {(\mathcal {E} _ {1} ^ {2} - m ^ {2}) \sin^ {2} \theta_ {1}}{2 m + (\mathcal {E} _ {1} - m) \sin^ {2} \theta_ {1}}.
$$

Comparing with the expression for $\mathcal{E}'_{1}$ in terms of $\chi$ :

$$
\mathcal {E} _ {1} ^ {\prime} = \mathcal {E} _ {1} - \frac {\mathcal {E} _ {1} - m}{2} (1 - \cos \chi),
$$

we find the angle of scattering in the C-system:

$$
\cos \chi = \frac {2 m - (\mathcal {E} _ {1} + 3 m) \sin^ {2} \theta_ {1}}{2 m + (\mathcal {E} _ {1} + m) \sin^ {2} \theta_ {1}}.
$$

[Source: The Classical Theory of Fields, §13, Problem 3, English PDF p. 51.]

---
