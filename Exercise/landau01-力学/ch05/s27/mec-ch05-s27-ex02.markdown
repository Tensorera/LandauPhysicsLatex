## 题面

> [中文第 1 卷 · §27 · 第 2 题 · 原书 PDF 第 100 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch05-ex-s27-problems.tex) / [英文第 1 卷 · §27 · 第 2 题 · 原书 PDF 第 110 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch05-ex-s27-problems.tex)

对无阻尼参变振子
$$
\ddot x+\omega_0^2(1+h\cos\gamma t)x=0,
$$
其中 $\omega_0$ 为未调制时的固有角频率，$|h|\ll1$，求 $\gamma=\omega_0$ 附近共振的不稳定区间边界。

## 解答

### 解题思路

这一次边界解的基频是 $\gamma$。基频分量乘上调制因子 $\cos\gamma t$ 后，只产生常量和二次谐波，所以要再经过一次耦合才能影响基频，边界的失谐从 $h^2$ 阶开始。

### 求常量和二次谐波

令 $\gamma=\omega_0+\varepsilon$，并记 $\theta=\gamma t$。当 $h=0$、$\gamma=\omega_0$ 时，自由振动恰好每个调制周期重复一次。这个不稳定区间的边界上有一个周期解，可写成
$$
x=a_0\cos\theta+b_0\sin\theta+c_1
+a_1\cos2\theta+b_1\sin2\theta+\cdots.
$$
由
$$
\cos^2\theta=\frac{1+\cos2\theta}{2},\qquad
\sin\theta\cos\theta=\frac{\sin2\theta}{2}
$$
可见，常量只由基频余弦分量产生。对常量和二次谐波保留一阶项，其中 $\omega_0^2-4\gamma^2$ 可取为 $-3\omega_0^2$，得到
$$
\begin{aligned}
\omega_0^2c_1+\frac{h\omega_0^2}{2}a_0&=0,\\
-3\omega_0^2a_1+\frac{h\omega_0^2}{2}a_0&=0,\\
-3\omega_0^2b_1+\frac{h\omega_0^2}{2}b_0&=0.
\end{aligned}
$$
因此 $c_1=-ha_0/2$、$a_1=ha_0/6$、$b_1=hb_0/6$。英文材料末行的 $a_1=ha_0$ 漏掉了分母 6，由二次谐波方程即可核定。

### 回代基频方程

常量乘以调制因子直接给出基频余弦项，二次谐波乘以调制因子则各有一半系数回到基频。又因为 $\varepsilon/\omega_0=O(h^2)$，所以 $\omega_0^2-\gamma^2$ 可取为 $-2\omega_0\varepsilon$。基频方程为
$$
\begin{aligned}
0&=-2\omega_0\varepsilon a_0+\frac{h\omega_0^2}{2}a_1+h\omega_0^2c_1
  =\left(-2\omega_0\varepsilon-\frac{5h^2\omega_0^2}{12}\right)a_0,\\
0&=-2\omega_0\varepsilon b_0+\frac{h\omega_0^2}{2}b_1
  =\left(-2\omega_0\varepsilon+\frac{h^2\omega_0^2}{12}\right)b_0.
\end{aligned}
$$
分别令两个括号为零，得到不稳定区间的下、上边界
$$
\boxed{\gamma_-=\omega_0-\frac{5}{24}h^2\omega_0+o(h^2\omega_0),\qquad
\gamma_+=\omega_0+\frac{1}{24}h^2\omega_0+o(h^2\omega_0).}
$$
区间宽度的最低阶为 $h^2\omega_0/4$。余弦分量多出的一条经常量返回基频的耦合路径，使下边界的偏移绝对值更大。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Putting $\gamma = \omega_{0} + \epsilon$ , we obtain the equation of motion

$$
\ddot {x} + \omega_ {0} ^ {2} [ 1 + h \cos (\omega_ {0} + \epsilon) t ] x = 0.
$$

Since the required limiting values of $\epsilon \sim h^2$ , we seek a solution in the form

$$
x = a _ {0} \cos (\omega_ {0} + \epsilon) t + b _ {0} \sin (\dot {\omega} _ {0} + \epsilon) t + a _ {1} \cos 2 (\omega_ {0} + \epsilon) t + b _ {1} \sin 2 (\omega_ {0} + \epsilon) t + c _ {1},
$$

which includes terms of the first two orders. To determine the limits of instability, we again treat the coefficients as constants, obtaining

$$
\begin{array}{r l} & {[ - 2 \omega_ {0} \epsilon a _ {0} + \frac {1}{2} h \omega_ {0} ^ {2} a _ {1} + h \omega_ {0} ^ {2} c _ {1} ] \cos (\omega_ {0} + \epsilon) t +} \\ & {\quad + [ - 2 \omega_ {0} \epsilon b _ {0} + \frac {1}{2} h \omega_ {0} ^ {2} b _ {1} ] \sin (\omega_ {0} + \epsilon) t +} \\ & {\quad + [ - 3 \omega_ {0} ^ {2} a _ {1} + \frac {1}{2} h \omega_ {0} ^ {2} a _ {0} ] \cos (2 (\omega_ {0} + \epsilon) t +} \\ & {\quad + [ - 3 \omega_ {0} ^ {2} b _ {1} + \frac {1}{2} h \omega_ {0} ^ {2} b _ {0} ] \sin (2 (\omega_ {0} + \epsilon) t + [ c _ {1} \omega_ {0} ^ {2} + \frac {1}{2} h \omega_ {0} ^ {2} a _ {0} ] = 0.} \end{array}
$$

Hence $a_1 = ha_{0}, b_1 = hb_0 / 6, c_1 = -\frac{1}{2}ha_0$ , and the limits are $\epsilon = -5h^2\omega_0 / 24, \epsilon = h^2\omega_0 / 24$ .

[Source: Mechanics, §27, Problem 2, English PDF pp. 110–111.]

---
