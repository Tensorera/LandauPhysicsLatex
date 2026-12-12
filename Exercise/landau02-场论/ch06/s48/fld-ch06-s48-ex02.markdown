## 题面

> [中文第 2 卷 · §48 · 第 2 题 · 原书 PDF 第 145 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch06-ex-s48-problems.tex) / [英文第 2 卷 · §48 · 第 2 题 · 原书 PDF 第 130 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch06-ex-s48-problems.tex)

求电荷在平面单色线偏振电磁波场中的运动。取波沿 $x$ 轴正向传播，电场沿 $y$ 轴。采用高斯单位制，求粒子在一个振荡周期内无净位移的参考系中的轨道和动量。

## 解答

### 解题思路

横向机械动量随矢势变化，纵向动量则由守恒量 $\mathcal E/c-p_x$ 和能量–动量关系确定。线偏振波的矢势只有一个正弦分量，其平方含有二倍频项，因此轨道在横向和纵向以不同频率振荡。

### 求参数方程

令 $\eta=\omega(t-x/c)$，其中 $\omega$ 为波的角频率。若 $E_y=E_0\cos\eta$，则在标势为零且矢势的相位平均为零的规范中，由 $E_y=-(1/c)\partial A_y/\partial t$ 得

$$
A_y=-\frac{cE_0}{\omega}\sin\eta,\qquad A_x=A_z=0.
$$

令 $a=eE_0/\omega$，它具有动量量纲并保留电荷 $e$ 的符号。前题的平面波积分给出 $p_y=-eA_y/c=a\sin\eta$、$p_z=0$，以及

$$
p_x=\frac{m^2c^2+a^2\sin^2\eta-\gamma^2}{2\gamma},
\qquad \gamma=\frac{\mathcal E}{c}-p_x>0.
$$

一个相位周期内无纵向净位移，故 $p_x$ 的相位平均为零。利用 $\langle\sin^2\eta\rangle_\eta=1/2$，得到

$$
\gamma^2=m^2c^2+\frac{a^2}{2},\qquad
p_x=-\frac{a^2}{4\gamma}\cos 2\eta,\qquad
\mathcal E=c(\gamma+p_x).
$$

由前题的轨道方程，$\mathrm d\boldsymbol r/\mathrm d\eta=c\boldsymbol p/(\omega\gamma)$。分别积分，选取轨道中心为坐标原点，并用 $t=\eta/\omega+x/c$，得

$$
\begin{aligned}
x&=-\frac{ca^2}{8\gamma^2\omega}\sin 2\eta,
&y&=-\frac{ca}{\gamma\omega}\cos\eta,
&z&=0,\\
t&=\frac{\eta}{\omega}-\frac{a^2}{8\gamma^2\omega}\sin 2\eta.
\end{aligned}
$$

### 八字形轨道与周期

设 $L_x=ca^2/(8\gamma^2\omega)$、$L_y=c|a|/(\gamma\omega)$。对非零振幅且带电的情形，利用 $\sin 2\eta=2\sin\eta\cos\eta$ 消去参数，得到

$$
\frac{x^2}{L_x^2}=4\frac{y^2}{L_y^2}
   \left(1-\frac{y^2}{L_y^2}\right),\qquad |y|\le L_y.
$$

$\eta=\pi/2$ 和 $3\pi/2$ 时，粒子两次通过原点。两叶分别位于 $y>0$ 和 $y<0$，构成沿 $y$ 轴伸展的对称八字形。$\eta$ 增加 $2\pi$ 时，坐标和动量都回到原值，坐标时间增加 $2\pi/\omega$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: Choosing the direction of the field E of the wave as the y axis, we write:

$$
E _ {y} = E = E _ {0} \cos \omega \xi , \quad A _ {y} = A = - \frac {c E _ {0}}{\omega} \sin \omega \xi
$$

$(\xi = t - x / c)$ . From formulas (3) and (4) of problem 2, § 47, we find (in the reference system in which the particle is at rest on the average) the following representation of the motion in terms of the parameter $\eta = \omega \xi$ :

$$
x = - \frac {e ^ {2} E c _ {0} ^ {2}}{8 \gamma^ {2} \omega^ {3}} \sin 2 \eta , \quad y = - \frac {e E _ {0} c}{\gamma \omega^ {2}} \cos \eta , \quad z = 0,
$$

$$
t = \frac {\eta}{\omega} - \frac {e ^ {2} E _ {0} ^ {2}}{8 \gamma^ {2} \omega^ {3}} \sin 2 \eta , \quad \gamma^ {2} = m ^ {2} c ^ {2} + \frac {e ^ {2} E _ {0} ^ {2}}{2 \omega^ {2}};
$$

$$
p _ {x} = - \frac {e ^ {2} E _ {0} ^ {2}}{4 \gamma \omega^ {2}} \cos 2 \eta , \quad p _ {y} = \frac {e E _ {0}}{\omega} \sin \eta , \quad p _ {z} = 0.
$$

The charge moves in the $x, y$ plane in a symmetric figure-8 curve with its longitudinal axis along the $y$ axis.

[Source: The Classical Theory of Fields, §48, Problem 2, English PDF p. 130.]

---
