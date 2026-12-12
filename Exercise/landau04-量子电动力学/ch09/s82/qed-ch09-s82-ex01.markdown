## 题面

> [中文第 4 卷 · §82 · 第 1 题 · 原书 PDF 第 351 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch09-ex-s82-problems.tex) / [英文第 4 卷 · §82 · 第 1 题 · 原书 PDF 第 350 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch09-ex-s82-problems.tex)

求速度为 $v$ 的相对论性电子通过物质时，由原子电子激发和电离造成的有效滞阻。设每个靶原子有 $Z$ 个电子，平均激发能为 $I$，入射电子质量为 $m$，洛伦兹因子为 $\gamma=(1-v^2/c^2)^{-1/2}$。有效滞阻 $\varkappa$ 是能量转移对散射截面的加权积分，因而在独立原子近似下，若原子数密度为 $N$，则 $-\mathrm dE/\mathrm dx=N\varkappa$。采用高斯电荷单位。

## 解答

### 解题思路

用一个中间能量 $T_1$ 将碰撞分成两段。小动量转移段取决于靶原子的偶极响应，大动量转移段可以把靶电子视为自由粒子，但须保留两个末态电子的交换效应。把两段相加后，中间尺度 $T_1$ 应当消去。

### 小动量转移段

推导中先取 $\hbar=c=1$，记 $\beta=v/c$，并以 $Q^2=-q^2>0$ 表示四动量转移的平方的绝对值。选分界 $Q_1^2=2mT_1$，其中 $T_1$ 是分界对应的自由电子反冲能量。在弱束缚、高速碰撞的近似下，分界可选在原子偶极响应与自由电子反冲描述都可用于匹配的范围。

对激发能为 $\omega_a$ 的原子跃迁，沿入射方向的动量转移为 $q_z\simeq\omega_a/\beta$，因此 $Q_{\min}^2=\omega_a^2/(\gamma^2\beta^2)$。若跃迁的偶极矩阵元为 $\mathbf d_a$，则电荷和电流对散射的合贡献正比于 $\big|(\mathbf q-\omega_a\boldsymbol\beta)\cdot\mathbf d_a\big|^2$。对靶原子作方向平均后，动量相关的分子为
$$
q_\perp^2+(q_z-\beta\omega_a)^2
=Q^2-\frac{\omega_a^2}{\gamma^2}.
$$
除以光子传播子平方的分母 $Q^4$，再对 $Q^2$ 积分，得到
$$
\int_{Q_{\min}^2}^{Q_1^2}\frac{\mathrm dQ^2}{Q^2}
\left(1-\frac{\omega_a^2}{\gamma^2 Q^2}\right)
\simeq\ln\frac{Q_1^2\gamma^2\beta^2}{\omega_a^2}-\beta^2.
$$
这里略去了积分上限处的 $\omega_a^2/(\gamma^2Q_1^2)$。按能量转移加权后，各跃迁的系数为 $2\pi e^4 f_a/(m\beta^2)$，其中 $f_a=2m\omega_a|\mathbf d_a|^2/3$ 是偶极振子强度。利用 $\sum_a f_a=Z$ 和 $\ln I=Z^{-1}\sum_a f_a\ln\omega_a$，得到
$$
\varkappa_{\rm soft}=\frac{2\pi Ze^4}{m\beta^2}
\left[\ln\frac{2mT_1(\gamma^2-1)}{I^2}-\beta^2\right].
$$
这里的求和也包括连续电离谱。

### 大动量转移段与电子交换

令 $d=\gamma-1$，$y=T/(md)$，其中 $T$ 是两出射电子中动能较小者的动能。两个电子合计的动能为 $md$，且交换对称的振幅已经包含两种末态指派，所以对每个末态只计一次时，$y$ 的上限为 $1/2$。

对静止自由电子的非极化散射，含交换项的莫勒截面可写成
$$
\frac{\mathrm d\sigma_{\rm M}}{\mathrm dy}
=\frac{2\pi e^4}{m^2\beta^2d}
\left[
\frac{1}{y^2}+\frac{1}{(1-y)^2}
-b\left(\frac{1}{y}+\frac{1}{1-y}\right)+a
\right],
\qquad
b=\frac{2\gamma-1}{\gamma^2},\quad a=\frac{d^2}{\gamma^2}.
$$
这个形式可由两个单光子交换图的自旋迹得到。具体地，取
$$
s=2m^2(\gamma+1),\qquad t=-2m^2dy,\qquad u=-2m^2d(1-y).
$$
直散射项的迹分子是 $(s-2m^2)^2+(u-2m^2)^2+4m^2t$，除以 $t^2$。交换平方项由 $t,u$ 互换得到，干涉项为 $2(s^2-8m^2s+12m^4)/(tu)$，三项共享同一总因子。代入三个不变量并提取上式的截面系数后，直散射项变为 $1/y^2-(\gamma^2-1)/(\gamma^2y)+a/2$，而干涉项变为 $(1-2/\gamma)/[y(1-y)]$。交换平方项把直散射项中的 $y$ 换成 $1-y$。合并后即得系数 $-b$。

将截面乘以 $T=mdy$，从 $y_1=T_1/(md)$ 积到 $1/2$。乘上 $y$ 后，方括号的一个原函数为
$$
\ln y+(1+b)\ln(1-y)+\frac{1}{1-y}+\frac{a}{2}y^2.
$$
于是按 $Z$ 个靶电子计入大动量转移，并略去随 $y_1$ 消失的项，
$$
\varkappa_{\rm hard}
=\frac{2\pi Ze^4}{m\beta^2}
\left[\ln\frac{md}{2T_1}+1-(1+b)\ln2+\frac a8\right].
$$

### 合并与两个极限

相加后 $T_1$ 消去，常数项中的 $1-\beta^2=1/\gamma^2$。恢复 $c$，得
$$
\boxed{
\varkappa=\frac{2\pi Ze^4}{mv^2}
\left[
\ln\frac{m^2c^4(\gamma^2-1)(\gamma-1)}{2I^2}
-\left(\frac{2}{\gamma}-\frac{1}{\gamma^2}\right)\ln2
+\frac{1}{\gamma^2}+\frac{(\gamma-1)^2}{8\gamma^2}
\right].}
$$
对数的分子和分母均为能量平方，前因子的量纲为能量乘面积。

在非相对论且仍满足高速碰撞近似的范围内，$\gamma-1\simeq\beta^2/2$，$b\to1$，$a\to0$，从而
$$
\varkappa\simeq\frac{2\pi Ze^4}{mv^2}
\left[\ln\frac{m^2v^4}{8I^2}+1\right].
$$
在极端相对论极限，$(\gamma^2-1)(\gamma-1)\simeq\gamma^3$，常数项只剩 $a/8\to1/8$。因此
$$
\boxed{\varkappa\simeq\frac{2\pi Ze^4}{mc^2}
\left[\ln\frac{m^2c^4\gamma^3}{2I^2}+\frac18\right].}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The contribution of the range of small momentum transfers is again given by (82.20). For large momentum transfers, (82.24) must be replaced by (81.14), which includes exchange effects. Integrating $\Delta\cdot d\sigma_{\Delta}$ over $d\Delta$ from $|q^{2}|_{1}/2m^{2}$ to $\frac{1}{2}(\gamma-1)$ and adding to (82.20), we get

$$
\kappa = \frac {2 \pi Z e ^ {4}}{m v ^ {2}} \left[ \log \frac {m ^ {2} (\gamma^ {2} - 1) (\gamma - 1) c ^ {4}}{2 I ^ {2}} - \left(\frac {2}{\gamma} - \frac {1}{\gamma^ {2}}\right) \log 2 + \frac {1}{\gamma^ {2}} + \frac {(\gamma - 1) ^ {2}}{8 \gamma^ {2}} \right],\tag{1}
$$

where

$$
\gamma = (1 - v ^ {2} / c ^ {2}) ^ {- \frac {1}{2}}.
$$

In the non-relativistic case, we get the formula given in $QM$ , §149, Problem, and in the ultra-relativistic case ( $\gamma \gg 1$ )

$$
\kappa = \frac {2 \pi Z e ^ {4}}{m c ^ {2}} \left(\log \frac {m ^ {2} c ^ {4} \gamma^ {3}}{2 I ^ {2}} + \frac {1}{8}\right).\tag{2}
$$

---
