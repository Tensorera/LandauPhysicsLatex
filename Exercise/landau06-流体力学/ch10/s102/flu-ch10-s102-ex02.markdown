## 题面

> [中文第 6 卷 · §102 · 第 2 题 · 原书 PDF 第 457 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch10-ex-s102-problems.tex) / [英文第 6 卷 · §102 · 第 2 题 · 原书 PDF 第 402 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch10-ex-s102-problems.tex)

求单色球面声波在传播中因波形畸变而产生的二次谐波强度。

## 解答

### 解题思路

球面波的一次谐波速度振幅按 $1/r$ 减小，但速度对传播速度的修正会沿途积累，产生随 $\ln r$ 增长的相位畸变。把这个修正代入一次谐波并展开，就能读出二次谐波的振幅，再由声能流求强度。

### 从传播时间求二次谐波

考虑向外传播的弱声波，径向速度 $v$ 以向外为正。设 $c$、$\rho_0$ 为未扰动声速和密度，$\omega$ 为角频率，$k=\omega/c$，$\alpha$ 为弱非线性系数。取参考半径 $r_1$，在该处可把波视为单色波，并写成

$$
r_1v(r_1,t_1)=A\cos(kr_1-\omega t_1).
$$

在远场、波形畸变尚小且未形成激波时，沿一条向外的特征线，以最低阶近似取 $rv=W$ 为常量，传播速度为 $c+\alpha W/r$。从 $r_1$ 到 $r$ 的传播时间为

$$
t-t_1=\int_{r_1}^{r}\frac{\mathrm dr'}{c+\alpha W/r'}
\simeq \frac{r-r_1}{c}-\frac{\alpha W}{c^2}\ln\frac{r}{r_1}.
$$

令 $\phi=kr-\omega t$，则出发相位为

$$
kr_1-\omega t_1
=\phi-\frac{\alpha k}{c}W\ln\frac{r}{r_1}.
$$

在小相位修正中取 $W=A\cos\phi$，展开余弦得到

$$
rv
=A\cos\phi+
\frac{\alpha k A^2}{2c}\ln\frac{r}{r_1}\sin(2\phi)
$$

至所需阶数成立。这个展开要求 $|\alpha k A\ln(r/r_1)/c|\ll1$。材料中的二次谐波项带负号。按这里采用的 $\phi=kr-\omega t$、$v$ 向外为正以及传播速度 $c+\alpha v$，正速度使传播时间缩短，回推到 $r_1$ 的相位修正为负，展开所得的正弦系数为正。所求强度取决于系数的平方，两种符号给出相同结果。

### 由振幅求强度

设 $A_2$ 是二次谐波在 $rv$ 中的振幅大小，即

$$
A_2=\left|\frac{\alpha k A^2}{2c}\ln\frac{r}{r_1}\right|.
$$

半径 $r$ 处二次谐波的局部时间平均声强为 $\rho_0cA_2^2/(2r^2)$。乘以球面积 $4\pi r^2$ 得到穿过整球面的时间平均功率。用 $I_1$ 和 $I_2$ 表示基频和二次谐波各自的这一总强度，有

$$
I_1=2\pi\rho_0cA^2,\qquad I_2=2\pi\rho_0cA_2^2.
$$

消去 $A$，得到

$$
\boxed{
I_2=\frac{\alpha^2k^2}{8\pi\rho_0c^3}
\left(\ln\frac{r}{r_1}\right)^2 I_1^2.
}
$$

在参考面 $r=r_1$ 上，畸变积累为零，公式给出 $I_2=0$，与参考面上的单色条件一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Writing the wave in the form $rv = A \cos(kr - \omega t)$ , we can allow for the distortion, in the first approximation, by adding $\delta r$ to r on the right-hand side of this equation, and expanding in powers of $\delta r$ . This gives, by (102.11),

$$
r v = A \cos (k r - \omega t) - (\alpha k / 2 c) A ^ {2} \log (r / r _ {1}) \sin 2 (k r - \omega t);
$$

<!-- Source PDF p. 403 -->

here $r_{1}$ must be taken as a distance at which the wave can still be regarded, with sufficient accuracy, as strictly monochromatic. The second term in this formula is the second harmonic in the spectral resolution of the wave. Its total (time-averaged) intensity $I_{2}$ is

$$
I _ {2} = (\alpha^ {2} k ^ {2} / 8 \pi c ^ {3} \rho_ {0}) \log^ {2} (r / r _ {1}) I _ {1} ^ {2},
$$

where $I_{1}=2\pi c\rho A^{2}$ is the intensity of the first harmonic.

---
