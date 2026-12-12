## 题面

> [中文第 4 卷 · §82 · 第 2 题 · 原书 PDF 第 351 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch09-ex-s82-problems.tex) / [英文第 4 卷 · §82 · 第 2 题 · 原书 PDF 第 350 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch09-ex-s82-problems.tex)

在上一题的条件下，求相对论性正电子由靶原子电子的激发和电离造成的有效滞阻，并给出极端相对论极限。设正电子速度为 $v$，质量为 $m$，$\gamma=(1-v^2/c^2)^{-1/2}$；靶原子有 $Z$ 个电子，平均激发能为 $I$。有效滞阻定义为 $\varkappa=\int T\,\mathrm d\sigma$，其中 $T$ 是传给靶原子的能量。采用高斯电荷单位和独立原子近似。

## 解答

### 解题思路

小动量转移时，正电子产生的偶极激发概率仍正比于入射电荷的平方，因此可以沿用上一题的小动量转移贡献。大动量转移时改用电子–正电子弹性散射截面，并把靶电子的反冲能量积分到入射正电子的全部动能。

### 小动量转移与反冲上限

先取 $\hbar=c=1$，令 $\beta=v/c$、$d=\gamma-1$。选能量分界 $T_1$，对应 $Q_1^2=2mT_1$。按上一题的偶极响应积分和振子强度求和，
$$
\varkappa_{\rm soft}
=\frac{2\pi Ze^4}{m\beta^2}
\left[\ln\frac{2mT_1(\gamma^2-1)}{I^2}-\beta^2\right].
$$
在大动量转移段，以 $T$ 表示自由靶电子的反冲动能，令 $y=T/(md)$。两粒子质量相同，正碰时入射正电子可以把全部动能传给电子，故 $y_{\max}=1$。用 $\Delta=T/m$ 表示转移能量时，这相当于 $\Delta_{\max}=\gamma-1$。

### 大动量转移段的积分

记 $h=\gamma+1$，则 $s=2m^2h$、$t=-2m^2dy$、$u=-2m^2d(1-y)$。由上一题莫勒振幅平方中的不变量表达式互换 $s,u$，即可得到包含散射图、虚湮没图及其干涉的巴巴弹性散射截面。提取共同系数后写成
$$
\frac{\mathrm d\sigma_{\rm B}}{\mathrm dy}
=\frac{2\pi e^4}{m^2\beta^2d}K_{\rm B}(y),
$$
其中三行依次为散射平方项、湮没平方项和干涉项，
$$
\begin{aligned}
K_{\rm B}(y)={}&
\frac{1}{y^2}-\frac{dh}{\gamma^2y}+\frac{d^2}{2\gamma^2}\\
&+\frac{d^2}{2\gamma^2h^2}
\left[\gamma^2+1+2h-2d^2y+2d^2y^2\right]\\
&-\frac{d}{\gamma^2hy}
\left[d^2(1-y)^2+4d(1-y)+3\right].
\end{aligned}
$$
乘以 $T=mdy$ 后，只有散射平方项中的 $1/y$ 产生下限对数。其余项在 $y=0$ 处可积，因而将它们从 $0$ 积到 $1$，得
$$
\varkappa_{\rm hard}
=\frac{2\pi Ze^4}{m\beta^2}
\left[\ln\frac{md}{T_1}+C_{\rm B}(\gamma)\right],
$$
其中三项的积分之和为
$$
\begin{aligned}
C_{\rm B}(\gamma)={}&-\frac{dh}{\gamma^2}+\frac{d^2}{4\gamma^2}
+\frac{d^2}{2\gamma^2h^2}
\left[\frac{\gamma^2+1+2h}{2}-\frac{d^2}{6}\right]\\
&-\frac{d}{\gamma^2h}\left[\frac{d^2}{3}+2d+3\right].
\end{aligned}
$$
把两段相加并恢复 $c$，得到相同近似下的一般结果
$$
\varkappa=\frac{2\pi Ze^4}{mv^2}
\left[
\ln\frac{2m^2c^4(\gamma^2-1)(\gamma-1)}{I^2}
-\beta^2+C_{\rm B}(\gamma)
\right].
$$

### 极端相对论极限

令 $\gamma\gg1$，上面的截面核化为
$$
K_{\rm B}(y)\longrightarrow
\frac1{y^2}-\frac2y+3-2y+y^2.
$$
扣除产生对数的 $1/y$ 项后，大动量转移段的有限部分为
$$
C_{\rm B}(\infty)
=\int_0^1(-2+3y-2y^2+y^3)\,\mathrm dy
=-2+\frac32-\frac23+\frac14=-\frac{11}{12}.
$$
小动量转移段的有限部分另有 $-\beta^2\to-1$，两者相加即为 $-23/12$。因此
$$
\boxed{\varkappa\simeq\frac{2\pi Ze^4}{mc^2}
\left[\ln\frac{2m^2c^4\gamma^3}{I^2}-\frac{23}{12}\right].}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. For $d\sigma_{\Delta}$ in the range of large momentum transfers, the expression (81.23) must be used, the upper limit for $\Delta$ being $\gamma - 1$ . In the ultra-relativistic case, the result is

$$
\kappa = \frac {2 \pi Z e ^ {4}}{m c ^ {2}} \left(\log \frac {2 m ^ {2} c ^ {4} \gamma^ {3}}{I ^ {2}} - \frac {2 3}{1 2}\right).
$$

---
