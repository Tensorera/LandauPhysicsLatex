## 题面

> [中文第 4 卷 · §139 · 第 1 题 · 原书 PDF 第 625 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch14-ex-s139-problems.tex) / [英文第 4 卷 · §139 · 第 1 题 · 原书 PDF 第 646 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch14-ex-s139-problems.tex)

求电子被自旋为零的强子弹性散射的截面。给出以曼德尔斯塔姆变量表示的微分截面，并写出 $|t|\gg m^2$ 时强子初始静止系中的角分布。电子质量为 $m$，强子质量为 $M$。采用 $\hbar=c=1$ 的高斯单位制。

## 解答

### 解题思路

自旋零强子的弹性电磁流由一个形状因子决定。把它与电子的自旋平均张量缩并，先求不变微分截面，再用实验室系的反冲关系将 $\mathrm dt$ 换成散射立体角。

### 单光子交换振幅和不变截面

记初、末态电子四动量为 $k,k'$，初、末态强子四动量为 $P_i,P_f$，并取度规为 $(+,-,-,-)$。定义

$$
q=k-k'=P_f-P_i,\qquad
s=(k+P_i)^2,\qquad t=q^2,\qquad u=(k-P_f)^2,\qquad
P=P_i+P_f.
$$

由于 $q\cdot P=P_f^2-P_i^2=0$，自旋零强子的守恒弹性流可写成 $P^\mu F(t)$，其中 $F(0)$ 为以基本电荷为单位的强子电荷。单光子交换振幅为

$$
\mathcal M=-\frac{4\pi\alpha}{t}F(t)\,
\bar u(k')\gamma^\mu u(k)P_\mu.
$$

按 $\sum u(k)\bar u(k)=\not k+m$ 归一化，对末态电子自旋求和并对初态电子自旋平均，得到

$$
L^{\mu\nu}
=\frac12\operatorname{tr}
\left[(\not k'+m)\gamma^\mu(\not k+m)\gamma^\nu\right]
=2\left(k'^\mu k^\nu+k'^\nu k^\mu+\frac{t}{2}g^{\mu\nu}\right).
$$

弹性运动学给出 $P^2=4M^2-t$、$P\cdot k'=P\cdot k=(s-u)/2$，从而

$$
L^{\mu\nu}P_\mu P_\nu=(s-u)^2+t(4M^2-t).
$$

记 $\lambda=[s-(M+m)^2][s-(M-m)^2]$。两体相空间公式 $\mathrm d\sigma/\mathrm dt=\overline{|\mathcal M|^2}/(16\pi\lambda)$ 给出

$$
\boxed{\frac{\mathrm d\sigma}{\mathrm dt}
=\frac{\pi\alpha^2 F^2(t)}{\lambda\,t^2}
\left[(s-u)^2+t(4M^2-t)\right].}
$$

在这里的弹性散射区 $t<0$，形状因子可取实数。

### 强子初始静止系中的角分布

记实验室系的入射和出射电子能量为 $\varepsilon,\varepsilon'$，电子散射角为 $\vartheta$，并设 $x=\sin^2(\vartheta/2)$。当 $|t|\gg m^2$ 时可在运动学中略去电子质量。由强子的在壳条件 $(P_i+q)^2=M^2$ 及电子四动量差的平方，有

$$
t=-2M(\varepsilon-\varepsilon')=-4\varepsilon\varepsilon'x,\qquad
\varepsilon'=\frac{\varepsilon}{1+(2\varepsilon/M)x}.
$$

此时 $\lambda\simeq4M^2\varepsilon^2$，且 $s-u=2M(\varepsilon+\varepsilon')$。利用 $(\varepsilon-\varepsilon')^2=t^2/(4M^2)$，截面分子化为

$$
(s-u)^2+t(4M^2-t)
=16M^2\varepsilon\varepsilon'\cos^2\frac{\vartheta}{2}.
$$

由 $t=-4\varepsilon^2x/[1+(2\varepsilon/M)x]$ 得 $|\mathrm dt/\mathrm dx|=4\varepsilon'^2$。方位角积分给出 $\mathrm d\Omega'=4\pi\,\mathrm dx$，故 $|\mathrm dt/\mathrm d\Omega'|=\varepsilon'^2/\pi$。代回得到

$$
\boxed{\frac{\mathrm d\sigma}{\mathrm d\Omega'}
=\frac{\alpha^2}{4\varepsilon^2}
\frac{\cos^2(\vartheta/2)}{\sin^4(\vartheta/2)}
\frac{F^2(t)}{1+(2\varepsilon/M)\sin^2(\vartheta/2)}.}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Using (138.5), we have instead of (139.3)

$$
M _ {f i} = - \frac {4 \pi e ^ {2}}{q ^ {2}} (\bar {u} _ {e} ^ {\prime} (\gamma P _ {h}) u _ {e}) F (q ^ {2}).
$$

The cross-section is found to be

$$
d \sigma = \frac {\pi \alpha^ {2} d t [ (s - u) ^ {2} + (4 M ^ {2} - t) t ]}{[ s - (M + m) ^ {2} ] [ s - (M - m) ^ {2} ] t ^ {2}} F ^ {2} (t),
$$

with the same notation as in (139.4). When $|t| \gg m^2$ ,

$$
d \sigma = d o _ {e} ^ {\prime} \frac {\alpha^ {2}}{4 \varepsilon_ {e} ^ {2}} \frac {\cos^ {2} \frac {1}{2} \vartheta}{\sin^ {4} \frac {1}{2} \vartheta} \frac {F ^ {2} (t)}{1 + (2 \varepsilon_ {e} / M) \sin^ {2} \frac {1}{2} \vartheta}
$$

with the same notation as in (139.10).

---
