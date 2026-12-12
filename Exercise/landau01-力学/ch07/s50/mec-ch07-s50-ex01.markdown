## 题面

> [中文第 1 卷 · §50 · 第 1 题 · 原书 PDF 第 178 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch07-ex-s50-problems.tex) / [英文第 1 卷 · §50 · 第 1 题 · 原书 PDF 第 186 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch07-ex-s50-problems.tex)

对于质量为 $m$、频率 $\omega(t)>0$ 随时间变化的简谐振子，其哈密顿函数为式（49.11）

$$
H(q,p,t)=\frac{p^2}{2m}+\frac12m\omega(t)^2q^2.
$$

写出用正则变量 $I,w$ 表示的运动方程，其中 $I$ 为作用变量，$w$ 为角变量。

## 解答

### 解题思路

先固定瞬时频率，用相平面上的椭圆定义 $I,w$。由于这个正则变换随时间变化，求新哈密顿量时还要计入生成函数的显式时间导数。

### 构造作用–角变量及其哈密顿量

固定 $\omega$ 时，能量为 $E$ 的相轨道是椭圆，半轴为 $\sqrt{2E/(m\omega^2)}$ 和 $\sqrt{2mE}$。椭圆面积除以 $2\pi$ 给出 $I=E/\omega$。选择相位使 $w=0$ 时 $q=0$、$p>0$，则

$$
q=\sqrt{\frac{2I}{m\omega}}\sin w,\qquad
p=\sqrt{2m\omega I}\cos w.
$$

以 $q,I$ 为自变量的生成函数 $S_0$ 满足 $p=(\partial S_0/\partial q)_{I,\omega}$。沿固定 $I,\omega$ 的相轨道，以 $w$ 为积分变量可取

$$
S_0=\int p\,\mathrm dq=2I\int_0^w\cos^2 u\,\mathrm du
=I(w+\sin w\cos w).
$$

这里 $w$ 在每个局部分支上由 $q,I,\omega$ 确定。固定 $I$ 与 $\omega$ 对 $I$ 求导时应保持 $q$，此时 $(\partial w/\partial I)_{q,\omega}=-\tan w/(2I)$，故 $(\partial S_0/\partial I)_{q,\omega}=w$。同样，固定 $q,I$ 改变 $\omega$，由 $q$ 的表达式有

$$
\left(\frac{\partial w}{\partial\omega}\right)_{q,I}=\frac{\tan w}{2\omega},
\qquad
\left(\frac{\partial S_0}{\partial\omega}\right)_{q,I}
=2I\cos^2 w\,\frac{\tan w}{2\omega}
=\frac{I}{2\omega}\sin 2w.
$$

因此时变正则变换后的哈密顿量为

$$
K(I,w,t)=H+\left(\frac{\partial S_0}{\partial t}\right)_{q,I}
=\omega I+\frac{\dot\omega}{2\omega}I\sin 2w.
$$

### 运动方程

由 $\dot I=-\partial K/\partial w$、$\dot w=\partial K/\partial I$ 得

$$
\dot I=-I\frac{\dot\omega}{\omega}\cos 2w,\qquad
\dot w=\omega+\frac{\dot\omega}{2\omega}\sin 2w.
$$

频率恒定时，$\dot I=0$，相位以角速度 $\omega$ 匀速增长。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Since all the operations in (50.1)-(50.3) are for constant $\lambda$ ( $\lambda$ being in this case the frequency $\omega$ itself), the relation of $q$ and $p$ to $w$ has the same form as for constant frequency with $w = \omega t$ :

$$
{ q } { = \sqrt { \frac { 2 E } { m \omega ^ { 2 } } } \sin w = \sqrt { \frac { 2 I } { m \omega } } \sin w , }
$$

$$
\hat {p} = \sqrt {(2 I \omega m)} \cos w.
$$

Hence

$$
S _ {0} = \int p \mathrm{d} q = \int p (\partial q / \partial w) _ {I, \omega} \mathrm{d} w = 2 I \int \cos^ {2} w \mathrm{d} w
$$

and

$$
\Lambda = \left(\frac{\partial S_{0}}{\partial \omega}\right)_{q,I} = \left(\frac{\partial S_{0}}{\partial w}\right)_{I} \left(\frac{\partial w}{\partial \omega}\right)_{q} = \frac{I}{2\omega}\sin 2w.
$$

Equations (50.10) and (50.11) then become

$$
\dot{I} = -I(\dot{\omega}/\omega)\cos 2w,\quad \dot{w} = \omega + (\dot{\omega}/2\omega)\sin 2w.
$$

[Source: Mechanics, §50, Problem 1, English PDF p. 186.]

---
