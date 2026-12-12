## 题面

> [中文第 6 卷 · §55 · 第 2 题 · 原书 PDF 第 255 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch05-ex-s55-problems.tex) / [英文第 6 卷 · §55 · 第 2 题 · 原书 PDF 第 228 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch05-ex-s55-problems.tex)

流体绕固体球作稳态流动，雷诺数很小。设球的热导率很大，求球温与远处流体温度之差。球处于热平衡，内部无热源。

## 解答

### 解题思路

高热导率使球面近似等温，球的热平衡又要求穿过球面的总热流为零。用斯托克斯绕流求出黏性生热率，再对温度方程作球面平均，就能直接求得球温。

### 斯托克斯绕流的黏性生热率

设球半径为 $R$，来流速度大小为 $u$，远处流体温度为 $T_0$。取球心为原点，极轴沿来流，令 $s=R/r$。在 $Re=uR/\nu\ll1$ 时，速度采用斯托克斯绕流解

$$
v_r=u\cos\theta\left(1-\frac32s+\frac12s^3\right),\qquad
v_\theta=-u\sin\theta\left(1-\frac34s-\frac14s^3\right),
\qquad v_\varphi=0.
$$

按给定解所用的导热近似，同时要求热佩克莱数 $Pe=uR/\chi=Re\,Pr$ 很小。在固定 $Pr$ 下取 $Re\to0$ 即满足这一条件。以 $e_{ij}$ 表示应变率张量，即速度梯度的对称部分，忽略热对流后的稳态热方程为

$$
\nabla^2T=-\frac{2\nu}{\chi c_p}e_{ij}e_{ij}.
$$

在球坐标的正交基中，$e_{rr}=\partial_rv_r$，$e_{\theta\theta}=(\partial_\theta v_\theta+v_r)/r$，而 $2e_{r\theta}=\partial_rv_\theta-v_\theta/r+\partial_\theta v_r/r$。代入速度得

$$
e_{rr}=\frac{3u}{2r}s(1-s^2)\cos\theta,\qquad
e_{\theta\theta}=e_{\varphi\varphi}=-\frac12 e_{rr},\qquad
e_{r\theta}=-\frac{3u}{4r}s^3\sin\theta.
$$

故 $e_{ij}e_{ij}=\tfrac32e_{rr}^2+2e_{r\theta}^2$。令 $A=9Pr\,u^2/(4c_p)$，其中 $Pr=\nu/\chi$，整理得

$$
\nabla^2T=-A\frac{R^2}{r^4}
\left[(3-6s^2+2s^4)\cos^2\theta+s^4\right].
$$

所给中、英文材料的这一步把前因子写成了 $R^4/r^4$。由于 $A$ 具有温度量纲，右端还须有长度的负二次方量纲。上式的 $R^2/r^4$ 既由应变率直接得到，也与材料随后给出的径向方程相符。

### 球面平均与球温

定义球面平均温度

$$
H(r)=\frac12\int_0^\pi T(r,\theta)\sin\theta\,\mathrm d\theta.
$$

温度拉普拉斯算符的角向部分在球面上的积分为零，且 $\cos^2\theta$ 的球面平均值为 $1/3$。乘以 $r^2$ 后，平均温度方程为

$$
\frac{\mathrm d}{\mathrm dr}\left(r^2H'\right)
=-A\left(s^2-2s^4+\frac53s^6\right).
$$

由 $\frac{\mathrm d}{\mathrm dr}\bigl(r^2\frac{\mathrm d}{\mathrm dr}s^n\bigr)=n(n-1)s^n$，以及远处 $H(\infty)=T_0$，得到

$$
H(r)=T_0+Cs-A\left(\frac12s^2-\frac16s^4+\frac1{18}s^6\right).
$$

穿过球面的总导热通量为 $-4\pi R^2\varkappa H'(R)$，其中 $\varkappa$ 为流体热导率。球内无热源且已达稳态，所以 $H'(R)=0$。利用 $s'(R)=-1/R$，得到

$$
RH'(R)=-C+A\left(1-\frac23+\frac13\right)=0,
\qquad C=\frac23 A.
$$

高热导率使球面各处温度均为 $T_1$，所以 $T_1=H(R)$。于是

$$
\boxed{
T_1-T_0
=A\left(\frac23-\frac12+\frac16-\frac1{18}\right)
=\frac{5Pr}{8}\frac{u^2}{c_p}.}
$$

### 球面的局部热流

为了检验球面各处的热流，把角向温度写成 $T=H+f(r)(\cos^2\theta-1/3)$。括号内的函数是角向拉普拉斯算符本征值为 $-6$ 的本征函数，因此

$$
r^2f''+2rf'-6f=-A(3s^2-6s^4+2s^6).
$$

舍去在无穷远发散的齐次项 $r^2$，逐项求解得

$$
f=A\left(\frac34s^2+s^4-\frac1{12}s^6\right)+C_1s^3.
$$

等温条件是 $f(R)=0$，给出 $C_1=-5A/3$，从而

$$
Rf'(R)=-A\left(\frac32+4-\frac12\right)-3C_1=0.
$$

结合 $H'(R)=0$，可见这个解在球面上处处满足 $\partial_rT=0$，所以也适用于同一导热近似下的绝热球面。若采用材料中的写法 $T=f(r)\cos^2\theta+g(r)$，等温条件仍是 $f(R)=0$，总热流条件则是 $g'(R)+f'(R)/3=0$。所给英文材料在此处把等温条件写成了 $f'(R)=0$，也把角平均的系数写成了 $1/2$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take spherical polar coordinates $r, \theta, \phi$ , with the origin at the centre of the sphere and the polar axis in the direction of the velocity of the main stream. Calculating the components of the tensor $\partial v_{i}/\partial x_{k} + \partial v_{k}/\partial x_{i}$ by means of formulae (15.20) and (20.9), for the velocity of flow past a sphere, we obtain equation (55.3) in the form

$$
\begin{array}{r l} \frac {1}{r ^ {2}} \frac {\partial}{\partial r} \left(r ^ {2} \frac {\partial T}{\partial r}\right) + \frac {1}{r ^ {2} \sin \theta} \frac {\partial}{\partial \theta} \left(\sin \theta \frac {\partial T}{\partial \theta}\right) & = - A (R / r) ^ {4} [ \cos^ {2} \theta \{3 - 6 (R / r) ^ {2} + 2 (R / r) ^ {4} \} + (R / r) ^ {4} ], \end{array}
$$

where $A = 9u^{2}\mathrm{P} / 4c_{p}$ . We look for $T(r,\theta)$ in the form $T = f(r)\cos^2\theta + g(r)$ , and, separating the part which depends on $\theta$ , find two equations for $f$ and $g$ :

$$
\begin{array}{l} r ^ {2} f ^ {\prime \prime} + 2 r f ^ {\prime} - 6 f = - A [ 3 (R / r) ^ {2} - 6 (R / r) ^ {4} + 2 (R / r) ^ {6} ], \\ r ^ {2} g ^ {\prime \prime} + 2 r g ^ {\prime} + 2 f = - A (R / r) ^ {6}. \end{array}
$$

<!-- Source PDF p. 229 -->

From the first we obtain

$$
f = A \left[ \frac {3}{4} (R / r) ^ {2} + (R / r) ^ {4} - \frac {1}{1 2} (R / r) ^ {6} \right] + c _ {1} (R / r) ^ {3};
$$

the term having the form constant $\times r^2$ is omitted, since it does not vanish at infinity. The second equation then gives

$$
g = - \frac {1}{2} A \left[ \frac {3}{2} (R / r) ^ {2} + \frac {1}{3} (R / r) ^ {4} + \frac {1}{1 8} (R / r) ^ {6} \right] - \frac {1}{3} c _ {1} (R / r) ^ {3} + c _ {2} R / r + c _ {3}.
$$

The constants $c_{1}$ , $c_{2}$ , $c_{3}$ are determined from the conditions

$$
T = \text { constant   and } \int (\partial T / \partial r) r ^ {2} \sin \theta d \theta = 0
$$

for r = R, which are equivalent to $f'(R) = 0$ and $g'(R) + \frac{1}{2}f'(R) = 0$ ; also $T = T_{0}$ at infinity. Thus $c_{1} = -5A/3$ , $c_{2} = 2A/3$ , $c_{3} = T_{0}$ . The temperature difference between $T_{1} = T(R)$ and $T_{0}$ is found to be $T_{1} - T_{0} = 5u^{2}P/8c_{p}$ . It may be noted that the temperature distribution obtained actually satisfies the condition $\partial T/\partial r = 0$ for r = R, i.e. $f'(R) = g'(R) = 0$ . Hence it is also the solution of the same problem for a sphere with small thermal conductivity.

---
