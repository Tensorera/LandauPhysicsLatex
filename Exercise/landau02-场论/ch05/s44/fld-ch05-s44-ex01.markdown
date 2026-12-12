## 题面

> [中文第 2 卷 · §44 · 第 1 题 · 原书 PDF 第 131 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch05-ex-s44-problems.tex) / [英文第 2 卷 · §44 · 第 1 题 · 原书 PDF 第 117 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch05-ex-s44-problems.tex)

求由两个非相对论点电荷（速度满足 $v\ll c$）组成的体系在质心系中的轨道磁矩与角动量之比。

## 解答

### 解题思路

每个点电荷的轨道磁矩都等于它的轨道角动量乘以各自的荷质比因子。在质心系中，两粒子的轨道角动量都与相对运动的角动量共线，求出各自所占的比例即可相加。

### 用相对运动表示磁矩

采用高斯单位制，两个粒子的电荷为 $e_1,e_2$，质量为 $m_1,m_2$。以质心为原点，令 $\boldsymbol r=\boldsymbol r_1-\boldsymbol r_2$。由 $m_1\boldsymbol r_1+m_2\boldsymbol r_2=0$ 可得

$$
\boldsymbol r_1=\frac{m_2}{m_1+m_2}\boldsymbol r,\qquad
\boldsymbol r_2=-\frac{m_1}{m_1+m_2}\boldsymbol r.
$$

在质心系中，$\boldsymbol p_1=-\boldsymbol p_2=\boldsymbol p$，其中 $\boldsymbol p=\mu\dot{\boldsymbol r}$，$\mu=m_1m_2/(m_1+m_2)$ 是约化质量。总轨道角动量为

$$
\boldsymbol M=\boldsymbol r_1\times\boldsymbol p_1
+\boldsymbol r_2\times\boldsymbol p_2=\boldsymbol r\times\boldsymbol p.
$$

因此，第一个粒子的轨道角动量为 $m_2\boldsymbol M/(m_1+m_2)$，第二个为 $m_1\boldsymbol M/(m_1+m_2)$。点电荷的轨道磁矩为 $(e_i/2c)\boldsymbol r_i\times\boldsymbol v_i$。用 $\boldsymbol p_i=m_i\boldsymbol v_i$，两项相加得到

$$
\begin{aligned}
\boldsymbol{\mathfrak m}
&=\frac{1}{2c}
\left(\frac{e_1}{m_1}\frac{m_2}{m_1+m_2}
+\frac{e_2}{m_2}\frac{m_1}{m_1+m_2}\right)\boldsymbol M\\
&=\boxed{\frac{\mu}{2c}
\left(\frac{e_1}{m_1^2}+\frac{e_2}{m_2^2}\right)\boldsymbol M}.
\end{aligned}
$$

当 $\boldsymbol M\ne0$ 时，括在 $\boldsymbol M$ 前的带符号系数就是所求之比。若两粒子的荷质比均为 $k$，这个系数化为 $k/(2c)$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: Choosing the origin of coordinates as the center of mass of the two particles we have $m_{1}r_{1} + m_{2}r_{2} = 0$ and $p_{1} = -p_{2} = p$ , where p is the momentum of the relative motion. With the aid of these relations, we find

$$
\mathfrak {m} = \frac {1}{2 c} \left(\frac {e _ {1}}{m _ {1} ^ {2}} + \frac {e _ {2}}{m _ {2} ^ {2}}\right) \frac {m _ {1} m _ {2}}{m _ {1} + m _ {2}} \mathbf {M}.
$$

[Source: The Classical Theory of Fields, §44, Problem 1, English PDF p. 117.]

---
