## 题面

> [中文第 2 卷 · §13 · 第 2 题 · 原书 PDF 第 57 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch02-ex-s13-problems.tex) / [英文第 2 卷 · §13 · 第 2 题 · 原书 PDF 第 51 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch02-ex-s13-problems.tex)

质量相等的两个粒子发生弹性碰撞，$m_1=m_2=m$。在实验室系 $L$ 中，粒子 1 以总能量 $\mathcal E_1>m$ 入射，粒子 2 初始静止。求碰后两粒子动量之间的最小分离角 $\theta_{\min}$，构形见图 5。采用 $c=1$ 的单位制。

## 解答

### 解题思路

等质量时，入射动量三角形的两个固定顶点恰好是动量椭圆的长轴端点。用点 $C$ 在椭圆上的参数表示两个碰后动量，再用点积和叉积判断夹角在哪里最小。

### 确定夹角的极小位置

用椭圆中心作为坐标原点，令 $A=(-a,0)$、$B=(a,0)$，其中 $a$、$b$ 分别为长、短半轴。由关于长轴的对称性，可取 $C=(a\cos u,b\sin u)$，$0<u<\pi$。长轴两端各有一个出射粒子静止，分离角在这些端点没有定义。在所取半椭圆上，
$$
\mathbf p'_1=\bigl(a(1+\cos u),\,b\sin u\bigr),\qquad
\mathbf p'_2=\bigl(a(1-\cos u),\,-b\sin u\bigr).
$$
两矢量的点积和叉积大小分别为
$$
\mathbf p'_1\cdot\mathbf p'_2=(a^2-b^2)\sin^2 u,\qquad
|\mathbf p'_1\times\mathbf p'_2|=2ab\sin u.
$$
故分离角 $\theta$ 满足
$$
\cot\theta=\frac{a^2-b^2}{2ab}\sin u.
$$
有非零入射动量时 $a>b$。$\cot\theta$ 随 $\theta$ 增大而减小，因此 $\sin u=1$ 时分离角最小。此时 $C$ 位于短轴端点，两个碰后动量为 $(a,b)$ 和 $(a,-b)$，正是图 5 的对称构形。

### 代入半轴之比

两个动量各与入射方向成 $\theta_{\min}/2$ 角。利用 $b/a=1/\gamma_V$ 和 $V=p_1/(\mathcal E_1+m)$，得到
$$
\tan\frac{\theta_{\min}}{2}
=\frac{b}{a}
=\sqrt{1-\frac{\mathcal E_1^2-m^2}{(\mathcal E_1+m)^2}}
=\sqrt{\frac{2m}{\mathcal E_1+m}}.
$$
利用半角公式，也可写成
$$
\boxed{\cos\theta_{\min}=\frac{\mathcal E_1-m}{\mathcal E_1+3m}}.
$$
低速极限 $\mathcal E_1\to m$ 给出 $\theta_{\min}\to\pi/2$，与经典等质量弹性碰撞的结果一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: If $m_{1}=m_{2}$ , the point A of the diagram lies on the ellipse, while the minimum separation angle corresponds to the situation where point C is at the end of the minor axis (Fig. 5). From the construction it is clear that $\tan\left(\Theta_{\mathrm{min}}/2\right)$ is the ratio of the lengths of the semiaxes, and we find:

$$
\tan \frac {\Theta_ {\min}}{2} = \sqrt {\frac {2 m}{\mathcal {E} _ {1} + m}},
$$

or

$$
\cos \Theta_ {\min} = \frac {\mathcal {E} _ {1} - m}{\mathcal {E} _ {1} + 3 m}.
$$

Fig. 5. [English PDF p. 51]

[Source: The Classical Theory of Fields, §13, Problem 2, English PDF p. 51.]

---
