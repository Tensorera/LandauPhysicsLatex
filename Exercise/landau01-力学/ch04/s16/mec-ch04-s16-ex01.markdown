## 题面

> [中文第 1 卷 · §16 · 第 1 题 · 原书 PDF 第 58 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch04-ex-s16-problems.tex) / [英文第 1 卷 · §16 · 第 1 题 · 原书 PDF 第 70 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch04-ex-s16-problems.tex)

一个质点在实验室参考系中运动，并分裂成质量为 $m_1$、$m_2$ 的两个质点。以分裂前的运动方向为轴，两个产物的飞出角分别为 $\theta_1$ 和 $\theta_2$。试求这两个实验室系飞出角之间的关系。

## 解答

### 解题思路

两个产物在质心系中反向飞出。把同一个质心速度加到各自的速度上，可以把两个实验室系角度都写成同一个质心系角度的函数，再消去该角度。

### 消去质心系飞出角

设质心在实验室系中的速率为 $V>0$，两个产物在质心系中的速率分别为 $a=v_{10}$、$b=v_{20}$。若第一个产物在质心系中的极角为 $\theta_0$，第二个的极角就是 $\pi-\theta_0$。非共线时，将实验室系速度的轴向分量写成横向分量的大小乘以偏角的余切，有

$$
V+a\cos\theta_0=a\sin\theta_0\cot\theta_1,\qquad
V-b\cos\theta_0=b\sin\theta_0\cot\theta_2.
$$

将两式分别除以 $a$ 和 $b$ 后相加，求得 $\sin\theta_0$，再回代得 $\cos\theta_0$。令 $D=\cot\theta_1+\cot\theta_2$，则

$$
\sin\theta_0=\frac{V(a+b)}{abD},\qquad
\cos\theta_0=\frac{V(a\cot\theta_1-b\cot\theta_2)}{abD}.
$$

将两式平方相加，利用 $D\sin\theta_1\sin\theta_2=\sin(\theta_1+\theta_2)$。展开后得到

$$
a^2\sin^2\theta_2+b^2\sin^2\theta_1
-2ab\sin\theta_1\sin\theta_2\cos(\theta_1+\theta_2)
=\frac{a^2b^2}{V^2}\sin^2(\theta_1+\theta_2).
$$

质心系中 $m_1a=m_2b$。若分裂释放给相对运动的动能为 $\varepsilon=\tfrac12m_1a^2+\tfrac12m_2b^2$，则 $ab=2\varepsilon/(m_1+m_2)$。将上式除以 $ab$，即得

$$
\frac{m_2}{m_1}\sin^2\theta_2
+\frac{m_1}{m_2}\sin^2\theta_1
-2\sin\theta_1\sin\theta_2\cos(\theta_1+\theta_2)
=\frac{2\varepsilon}{(m_1+m_2)V^2}\sin^2(\theta_1+\theta_2).
$$

非共线飞出时，两个横向速度反向，且上式推导中的 $D>0$，所以物理分支满足 $0<\theta_1+\theta_2<\pi$。共线时直接检查轴向速度 $V\pm a$、$V\mp b$ 的符号即可判断朝前还是朝后，零速产物没有飞出方向。若 $V=0$，两产物在实验室系中直接反向飞出。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In the C system, the corresponding angles are related by $\theta_{10} = \pi -\theta_{20}$ . Calling $\theta_{10}$ simply $\theta_0$ and using formula (16.5) for each of the two particles, we can put $V + v_{10}\cos \theta_0 = v_{10}\sin \theta_0\cot \theta_1,V - v_{20}\cos \theta_0 = v_{20}\sin \theta_0\cot \theta_2$ . From these two equations we must eliminate $\theta_0$ . To do so, we first solve for $\cos \theta_0$ and $\sin \theta_0$ , and then

form the sum of their squares, which is unity. Since $v_{10}/v_{20} = m_{2}/m_{1}$ , we have finally, using (16.2),

$$
\begin{array}{l} (m _ {2} / m _ {1}) \sin^ {2} \theta_ {2} + (m _ {1} / m _ {2}) \sin^ {2} \theta_ {1} - 2 \sin \theta_ {1} \sin \theta_ {2} \cos (\theta_ {1} + \theta_ {2}) \\ = \frac {2 \epsilon}{(m _ {1} + m _ {2}) V ^ {2}} \sin^ {2} (\theta_ {1} + \theta_ {2}). \end{array}
$$

[Source: Mechanics, §16, Problem 1, English PDF pp. 70–71.]

---
