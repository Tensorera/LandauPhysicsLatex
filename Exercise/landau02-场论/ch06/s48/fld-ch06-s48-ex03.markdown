## 题面

> [中文第 2 卷 · §48 · 第 3 题 · 原书 PDF 第 146 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch06-ex-s48-problems.tex) / [英文第 2 卷 · §48 · 第 3 题 · 原书 PDF 第 130 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch06-ex-s48-problems.tex)

求电荷在平面单色圆偏振电磁波场中的运动。取波沿 $x$ 轴正向传播，采用高斯单位制，求粒子在一个振荡周期内无净位移的参考系中的轨道和动量。

## 解答

### 解题思路

圆偏振波的横向矢势匀速转动且大小恒定，所以横向动量的大小固定。把这一点代入平面波的纵向动量公式，再用无净位移条件确定 $\gamma=\mathcal E/c-p_x$，就能求出轨道所在的平面。

### 圆轨道、动量与能量

令 $\eta=\omega(t-x/c)$，取一种圆偏振方向，使

$$
E_y=E_0\cos\eta,\qquad E_z=E_0\sin\eta.
$$

选标势为零且矢势没有常数项，由 $\boldsymbol E=-(1/c)\partial_t\boldsymbol A$ 得

$$
A_y=-\frac{cE_0}{\omega}\sin\eta,\qquad
A_z=\frac{cE_0}{\omega}\cos\eta,\qquad A_x=0.
$$

令 $a=eE_0/\omega$。在无平均漂移的参考系中，平面波积分给出 $\boldsymbol p_\perp=-e\boldsymbol A/c$，所以 $|\boldsymbol p_\perp|^2=a^2$。进而

$$
p_x=\frac{m^2c^2+a^2-\gamma^2}{2\gamma}.
$$

右端是常数。要使一周期内的纵向净位移为零，必须有 $p_x=0$，故

$$
\gamma^2=m^2c^2+\frac{e^2E_0^2}{\omega^2},\qquad
\mathcal E=c\gamma.
$$

中英所给解答的 $\gamma^2$ 式都把波场项中的 $e^2$ 写成了 $c^2$。该项来自 $|\boldsymbol p_\perp|^2=e^2|\boldsymbol A|^2/c^2$，且必须具有动量平方的量纲。

取粒子所在的纵向位置为 $x=0$，于是 $\eta=\omega t$。动量及其大小为

$$
p_x=0,\qquad p_y=a\sin\omega t,\qquad p_z=-a\cos\omega t,\qquad
|\boldsymbol p|=|a|.
$$

由 $\boldsymbol v=c^2\boldsymbol p/\mathcal E=c\boldsymbol p/\gamma$ 积分，取圆心为坐标原点，得

$$
x=0,\qquad
y=-\frac{ca}{\gamma\omega}\cos\omega t,\qquad
z=-\frac{ca}{\gamma\omega}\sin\omega t.
$$

粒子以周期 $2\pi/\omega$ 在 $yz$ 平面内做匀速圆周运动，半径为 $c|e|E_0/(\gamma\omega^2)$。另一种圆偏振方向可令 $E_z$ 变号，此时 $z$ 与 $p_z$ 一并变号，圆周运动的方向随之反转。

### 动量与磁场的方向

对沿 $+x$ 传播的真空平面波，高斯单位制下有 $\boldsymbol H=\hat{\boldsymbol x}\times\boldsymbol E$，因此

$$
\boldsymbol H=E_0(0,-\sin\eta,\cos\eta),\qquad
\boldsymbol p=-\frac{e}{\omega}\boldsymbol H.
$$

中英解答对动量与磁场的相对方向给出了相反的说法。按这里沿 $+x$ 传播、且 $e$ 表示带符号的电荷的约定，正电荷的动量与磁场反向，负电荷的动量与磁场同向。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: For the field of the wave we have:

$$
E _ {y} = E _ {0} \cos \omega \xi , \quad E _ {z} = E _ {0} \sin \omega \xi ,
$$

$$
A _ {y} = - \frac {c E _ {0}}{\omega} \sin \omega \xi , \quad A _ {z} = \frac {c E _ {0}}{\omega} \cos \omega \xi .
$$

The motion is given by the formulas:

$$
x = 0, \quad y = - \frac {e c E _ {0}}{\gamma \omega^ {2}} \cos \omega t, \quad z = - \frac {e c E _ {0}}{\gamma \omega^ {2}} \sin \omega t,
$$

$$
p _ {x} = 0, \quad p _ {y} = \frac {e E _ {0}}{\omega} \sin \omega t, \quad p _ {z} = - \frac {e E _ {0}}{\omega} \cos \omega t,
$$

$$
\gamma^ {2} = m ^ {2} c ^ {2} + \frac {c ^ {2} E _ {0} ^ {2}}{\omega^ {2}}.
$$

Thus the charge moves in the y, z plane along a circle of radius $ecE_{0}/\gamma\omega^{2}$ with a momentum having the constant magnitude $p = eE_{0}/\omega$ ; at each instant the direction of the momentum p coincides with the direction of the magnetic field H of the wave.

[Source: The Classical Theory of Fields, §48, Problem 3, English PDF p. 130.]

---
