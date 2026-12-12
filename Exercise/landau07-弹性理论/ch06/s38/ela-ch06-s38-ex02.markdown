## 题面

> [中文第 7 卷 · §38 · 第 2 题 · 原书 PDF 第 189 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch06-ex-s38-problems.tex)

研究指标 $n=1$ 的向错对形如 $\delta\boldsymbol n(\varphi)$ 的小扰动的稳定性，分别考虑图 27(a) 的径向向错和图 27(b) 的环形向错。（С. И. Анисимов、И. Е. Дзялошинский，1972）

## 解答

### 解题思路

用两个小角分别表示面内转动和向轴向的倾斜，并保留指向矢归一化产生的二阶项。把这两个角按 $\varphi$ 展开成傅里叶模态，就可由自由能二次变分的符号判断哪一种扰动最先失稳。

### 角向形变的能量

设 $K_1,K_2,K_3>0$ 为展曲、扭曲和弯曲弹性常数，撇号表示对 $\varphi$ 求导。柱坐标分量只依赖 $\varphi$ 时，

$$
\nabla\cdot\boldsymbol n=\frac{n_r+n_\varphi'}{r},\qquad
\nabla\times\boldsymbol n
=\frac1r\bigl(n_z',\,0,\,n_\varphi-n_r'\bigr),
$$

其中旋度按 $(r,\varphi,z)$ 排列。弯曲量的平方等于旋度平方减去扭曲量 $\boldsymbol n\cdot\nabla\times\boldsymbol n$ 的平方。上述形变梯度都有 $1/r$ 因子，因此以芯半径 $a$ 和外尺度 $R$ 截断后，单位长度的能量含有径向因子

$$
L=\int_a^R\frac{\mathrm dr}{r}=\ln\frac R a.
$$

给定式中的 $R^2/4$ 与角向梯度的 $1/r$ 因子不符。将形变能密度中的 $1/2$ 计入后，角积分前应为 $L/2$。以下检验题设的纯角向扰动，即径向边界允许这类扰动。若外壁把未扰动的指向矢严格固定，非零的纯角向扰动无法同时满足该边界条件。

### （a）径向向错

未扰动场为 $\boldsymbol n=\boldsymbol e_r$。设 $\Theta$ 为向轴向倾斜的小角，$\Phi$ 为面内转角，则

$$
n_r=\cos\Theta\cos\Phi\simeq1-\frac{\Theta^2+\Phi^2}{2},
\quad
n_\varphi=\cos\Theta\sin\Phi\simeq\Phi,
\quad
n_z=\sin\Theta\simeq\Theta.
$$

展曲量平方乘以 $r^2$ 后，到二阶为 $1+2\Phi'+(\Phi')^2-\Theta^2-\Phi^2$。扭曲量平方乘以 $r^2$ 后为 $(\Theta')^2$。旋度平方中还含 $\Phi^2/r^2$，它给出弯曲能。减去未扰动能量并用周期性消去 $\int_0^{2\pi}\Phi'\,\mathrm d\varphi$，二次能量变化为

$$
\Delta\mathcal F^{(2)}_a=\frac L2\int_0^{2\pi}
\left[K_1(\Phi')^2+K_2(\Theta')^2
+(K_3-K_1)\Phi^2-K_1\Theta^2\right]\mathrm d\varphi.
$$

以 $\Theta=\sum_s\Theta_s\mathrm e^{\mathrm is\varphi}$、$\Phi=\sum_s\Phi_s\mathrm e^{\mathrm is\varphi}$ 展开实角场，$s$ 取整数，正负阶系数互为复共轭。由正交性，

$$
\Delta\mathcal F^{(2)}_a=\pi L\sum_s
\left[(K_2s^2-K_1)|\Theta_s|^2+
(K_1s^2+K_3-K_1)|\Phi_s|^2\right].
$$

均匀轴向倾斜 $\Theta_0$ 的系数为 $-K_1<0$，因此径向向错总能沿这个扰动方向降低自由能，属于不稳定平衡。

### （b）环形向错

未扰动场为 $\boldsymbol n=\boldsymbol e_\varphi$。现在 $\Phi$ 从圆周方向量起，所以

$$
n_r\simeq-\Phi,\qquad
n_\varphi\simeq1-\frac{\Theta^2+\Phi^2}{2},\qquad
n_z\simeq\Theta.
$$

展曲量在一阶为 $-\Phi/r$，扭曲量在一阶为 $\Theta/r$。旋度平方乘以 $r^2$ 后，到二阶为 $1+2\Phi'+(\Phi')^2+(\Theta')^2-\Phi^2-\Theta^2$。再减去扭曲量平方，弯曲项中的 $\Theta^2$ 系数变为 $-2$。因此

$$
\begin{aligned}
\Delta\mathcal F^{(2)}_b
&=\frac L2\int_0^{2\pi}
\left[K_3\bigl((\Theta')^2+(\Phi')^2\bigr)
+(K_1-K_3)\Phi^2+(K_2-2K_3)\Theta^2\right]\mathrm d\varphi\\
&=\pi L\sum_s
\left[(K_3s^2+K_1-K_3)|\Phi_s|^2
+(K_3s^2+K_2-2K_3)|\Theta_s|^2\right].
\end{aligned}
$$

两类扰动的最低系数都出现在 $s=0$。严格的二次稳定条件为

$$
\boxed{K_1>K_3,\qquad K_2>2K_3.}
$$

若任一系数低于临界值，相应的常角扰动就使能量下降。在 $K_2=2K_3$ 时，均匀轴向倾斜的精确能量变化为 $-\pi L K_3\sin^4\Theta$，故仍然不稳定。在 $K_1=K_3$ 时，均匀面内转角在能量上简并，因而没有严格恢复力。上述判据针对局部角向扰动。与轴上无奇异性的位形比较总能量，判断的是平面向错能否成为全局最低能量态。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解:(a) 未扰动径向向错场(图 27(a))为 $n_{r}=1, n_{\varphi}=n_{z}=0$ . 而扰动场的形式为:

$$
\begin{array}{l} n _ {r} = \cos \Theta \cos \Phi \approx 1 - \frac {1}{2} (\Theta^ {2} + \Phi^ {2}), \\ n _ {\varphi} = \cos \Theta \sin \Phi \approx \Phi , \\ n _ {z} = \sin \Theta \approx \Theta , \end{array}
$$

其中角度 $\Theta$ 与 $\Phi$ 均为角坐标 $\varphi$ 的函数. 与该扰动有关的能量是

$$
\int F _ {\mathrm{d}} r \mathrm{d} r \mathrm{d} \varphi = \frac {R ^ {2}}{4} \int \left\{K _ {1} \Phi^ {\prime 2} + K _ {2} \Theta^ {\prime 2} + \left(K _ {3} - K _ {1}\right) \Phi^ {2} - K _ {1} \Theta^ {2} \right\} \mathrm{d} \varphi .
$$

为了做普遍的研究,需令

$$
\Theta (\varphi) = \sum_ {s = - \infty} ^ {\infty} \Theta_ {s} \mathrm{e} ^ {\mathrm{i} s \varphi}, \quad \Phi (\varphi) = \sum_ {s = - \infty} ^ {\infty} \Phi_ {s} \mathrm{e} ^ {\mathrm{i} s \varphi}
$$

并将能量表示为所有 $\Theta_{s},\Phi_{s}$ 的函数.但即使不这样做已可马上看出，我们所研究的向错对 $\Theta_0$ 的扰动始终是不稳定的（因能量中含 $-K_{1}\Theta_{0}^{2}$ 项）.

(b) 未扰动的环形向错场(图 27(b))为: $n_{r}=n_{z}=0,n_{\varphi}=1$ . 扰动场可写为

$$
n _ {r} = \cos \Theta \cos \left(\frac {\pi}{2} + \Phi\right) \approx - \Phi ,
$$

$$
n _ {\varphi} = \cos \Theta \sin \left(\frac {\pi}{2} + \Phi\right) \approx 1 - \frac {1}{2} (\Theta^ {2} + \Phi^ {2}),
$$

$$
n _ {z} = \sin \Theta \approx \Theta
$$

的形式(注意与情况(a)比较,这里 $\Phi$ 的定义有改变).相应的能量为

$$
\int F _ {\mathrm{d}} r \mathrm{d} r \mathrm{d} \varphi = \frac {R ^ {2}}{4} \int \left\{K _ {3} \left(\Theta^ {\prime 2} + \Phi^ {\prime 2}\right) + \left(K _ {1} - K _ {3}\right) \Phi^ {2} + \left(K _ {2} - 2 K _ {3}\right) \Theta^ {2} \right\} \mathrm{d} \varphi .
$$

$\Theta_0$ 和 $\Phi_0$ 是最“危险”的扰动；相对这些扰动的稳定性条件为：

$$
K _ {1} > K _ {3}, \quad K _ {2} > 2 K _ {3}.
$$

在正文和习题1中所得到的 $n = 1$ 向错形变自由能高于轴对称非奇异解能量的论断，只是表明这些向错在最好的情况下也只能是亚稳的。现在我们看到，径向向错一般而言是不稳定的，而环形向错在符合弹性模量间确定关系的情况下，相对于所给出的扰动是稳定的。

---
