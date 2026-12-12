## 题面

> [中文第 1 卷 · §17 · 第 1 题 · 原书 PDF 第 61 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch04-ex-s17-problems.tex) / [英文第 1 卷 · §17 · 第 1 题 · 原书 PDF 第 74 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch04-ex-s17-problems.tex)

质量为 $m_1$ 的运动质点与质量为 $m_2$ 的静止质点发生弹性碰撞。试用两个质点在实验室参考系中的偏角，分别表示它们碰撞后的速度大小。偏角均从入射质点的初速度方向量起。

## 解答

### 解题思路

弹性碰撞保持相对速度的大小。将碰后相对速度用总动量守恒消去，可以分别得到只含一个产物的速率与偏角的方程。

### 靶粒子的速度

设入射速度为 $\mathbf v$，大小为 $v$，碰后速度分别为 $\mathbf v'_1,\mathbf v'_2$。动量守恒给出 $\mathbf v'_1=\mathbf v-(m_2/m_1)\mathbf v'_2$。两体系统的动能等于质心平动能加上 $\mu|\mathbf v'_1-\mathbf v'_2|^2/2$，其中 $\mu=m_1m_2/(m_1+m_2)$ 是约化质量。质心速度守恒，故相对速度的大小仍为 $v$。于是

$$
\left|\mathbf v-\frac{m_1+m_2}{m_1}\mathbf v'_2\right|^2=v^2.
$$

展开后消去两边的 $v^2$。若第二个质点确实飞出，除以 $v'_2=|\mathbf v'_2|$，得到

$$
v'_2=\frac{2m_1}{m_1+m_2}\,v\cos\theta_2
=\frac{2\mu}{m_2}\,v\cos\theta_2.
$$

非零速的靶粒子满足 $0\le\theta_2<\pi/2$。零速时飞出方向没有定义。

### 入射粒子的速度与根的选择

这次消去 $\mathbf v'_2$，用 $\mathbf v'_2=(m_1/m_2)(\mathbf v-\mathbf v'_1)$ 代入相对速度守恒式，得

$$
\left|\mathbf v'_1-\frac{m_1}{m_1+m_2}\mathbf v\right|^2
=\left(\frac{m_2}{m_1+m_2}v\right)^2.
$$

记 $w=v'_1/v$。按偏角 $\theta_1$ 展开，得到二次方程及其根

$$
\begin{aligned}
w^2-\frac{2m_1}{m_1+m_2}w\cos\theta_1
+\frac{m_1-m_2}{m_1+m_2}&=0,\\
w&=\frac{m_1\cos\theta_1
\pm\sqrt{m_2^2-m_1^2\sin^2\theta_1}}{m_1+m_2}.
\end{aligned}
$$

由平方展开可见，二次式一次项的系数应为 $2m_1/(m_1+m_2)=2\mu/m_2$，与给定材料中的最终根一致。

- 当 $m_1>m_2$ 时，两个根同号。取正速率要求 $\cos\theta_1>0$，判别式又要求 $\sin\theta_1\le m_2/m_1$，所以 $0\le\theta_1\le\arcsin(m_2/m_1)$。允许范围内两支都可取，在最大偏角处合并。
- 当 $m_1<m_2$ 时，两根异号，只取加号。此时 $0\le\theta_1\le\pi$。
- 当 $m_1=m_2$ 时，非零速的解为 $v'_1=v\cos\theta_1$，其中 $0\le\theta_1<\pi/2$。二次式的零根对应入射质点停下。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. From Fig. 16 we have $p_2' = 2OB \cos \theta_2$ or $v_2' = 2v(m / m_2) \cos \theta_2$ . The momentum $p_1' = AC$ is given by $OC^2 = AO^2 + p_1'^2 - 2AO \cdot p_1' \cos \theta_1$ or

$$
\left(\frac {v _ {1} ^ {\prime}}{v}\right) ^ {2} - \frac {2 m}{m _ {2}} \frac {v _ {1} ^ {\prime}}{v} \cos \theta_ {1} + \frac {m _ {1} - m _ {2}}{m _ {1} + m _ {2}} = 0.
$$

Hence

$$
\frac {v _ {1} ^ {\prime}}{v} = \frac {m _ {1}}{m _ {1} + m _ {2}} \cos \theta_ {1} \pm \frac {1}{m _ {1} + m _ {2}} \sqrt {(m _ {2} ^ {2} - m _ {1} ^ {2} \sin^ {2} \theta_ {1})};
$$

for $m_1 > m_2$ the radical may have either sign, but for $m_2 > m_1$ it must be taken positive.

[Source: Mechanics, §17, Problem 1, English PDF p. 74.]

---
