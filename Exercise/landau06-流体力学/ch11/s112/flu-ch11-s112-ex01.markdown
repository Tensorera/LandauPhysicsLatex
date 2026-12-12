## 题面

> [中文第 6 卷 · §112 · 第 1 题 · 原书 PDF 第 497 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch11-ex-s112-problems.tex) / [英文第 6 卷 · §112 · 第 1 题 · 原书 PDF 第 443 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch11-ex-s112-problems.tex)

均匀超声速气流绕过转角极小的压缩楔角。设气流的转角为 $\chi\ll 1$，上游马赫数 $M_1$ 满足 $M_1\chi\ll 1$。求附着弱激波的位置和强度。

## 解答

### 解题思路

转角趋于零时，弱激波趋于一条马赫线。先把斜激波的转角关系在马赫角附近展开，求出上游法向马赫数偏离 1 的量，再由法向动量跃变求压强升高。

### 斜激波关系与弱支

设 $\varphi$ 为激波面与上游速度之间的夹角，$\alpha_1=\arcsin(1/M_1)$ 为马赫角，下标 1、2 分别表示波前和波后。同一小转角在激波极线上有两支。图 64 中，靠近 $P$ 的支趋于正激波，靠近 $Q$ 的弱支趋于马赫角 $\alpha_1$。

记 $N=M_1\sin\varphi$ 为波前法向马赫数。切向速度连续，法向速度按密度比 $r_\rho=\rho_2/\rho_1$ 减小。结合理想气体的法向激波跃变关系，有

$$
\tan(\varphi-\chi)=\frac{\tan\varphi}{r_\rho},
\qquad
r_\rho=\frac{(\gamma+1)N^2}{2+(\gamma-1)N^2}.
$$

应用正切差角公式，得到转角与激波角的关系

$$
\tan\chi=
\frac{2\cot\varphi\,(M_1^2\sin^2\varphi-1)}
     {M_1^2(\gamma+\cos 2\varphi)+2}.
$$

### 激波角和压强跃变

分子中的 $M_1^2\sin^2\varphi-1$ 已是一阶小量。把其余因子取在 $\varphi=\alpha_1$ 处，并用 $\cos 2\alpha_1=1-2/M_1^2$，可得

$$
N^2-1\simeq
\frac{\gamma+1}{2}M_1^2\tan\alpha_1\,\chi
=\frac{\gamma+1}{2}\frac{M_1^2}{\sqrt{M_1^2-1}}\,\chi.
$$

在 $\varphi=\alpha_1$ 处展开 $N^2$，其角度导数为 $2M_1^2\sin\alpha_1\cos\alpha_1=2\sqrt{M_1^2-1}$。所以附着激波从楔角顶点出发，与来流的夹角为

$$
\boxed{
\varphi\simeq\alpha_1+\frac{\gamma+1}{4}\frac{M_1^2}{M_1^2-1}\,\chi
}.
$$

给出的中英文材料在激波角增量的分母中都写成了 $\sqrt{M_1^2-1}$。从法向马赫数增量换算为角度增量时，还须除以上述导数 $2\sqrt{M_1^2-1}$，因此角度公式中的分母为 $M_1^2-1$。

压强跃变由法向激波关系直接给出

$$
\boxed{
\frac{p_2-p_1}{p_1}
=\frac{2\gamma}{\gamma+1}(N^2-1)
\simeq\frac{\gamma M_1^2}{\sqrt{M_1^2-1}}\,\chi
}.
$$

当 $M_1\gg 1$ 时，$\alpha_1\simeq 1/M_1$，上式给出的角度增量为 $\chi$ 的同阶量，故 $M_1\chi\ll 1$ 保证它远小于马赫角。若 $M_1$ 同时趋于 1，还需满足更严格的近声速条件。此时马赫角离 $\pi/2$ 只有约 $\sqrt{M_1^2-1}$，要求角度增量远小于这一距离，给出 $\chi\ll(M_1^2-1)^{3/2}$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. When $\chi \ll 1$ , the shock polar gives two values: close to $\frac{1}{2}\pi$ (near $P$ in Fig. 64) and close to the Mach angle $\alpha_{1}$ (near $Q$ ). The relevant shock wave in the weak family corresponds to the latter. From (92.11), when $\chi \ll 1$ ,

$$
\begin{array}{r l} \mathbf {M} _ {1} ^ {2} \sin^ {2} \phi - 1 & \cong \chi \cdot \frac {1}{2} (\gamma + 1) \mathbf {M} _ {1} ^ {2} \tan \alpha_ {1} \\ & = \chi \cdot \frac {1}{2} (\gamma + 1) \mathbf {M} _ {1} ^ {2} / \sqrt {(\mathbf {M} _ {1} ^ {2} - 1)}. \end{array}
$$

<!-- Source PDF p. 444 -->

Substitution of this in (92.9) gives

$$
(p _ {2} - p _ {1}) / p _ {1} = \gamma \mathbf {M} _ {1} ^ {2} \chi / \sqrt {(\mathbf {M} _ {1} ^ {2} - 1)}.
$$

The angle $\phi$ is sought in the form $\phi = \alpha_{1} + \varepsilon$ , where $\varepsilon \ll \alpha_{1}$ ; the same formula gives

$$
\phi - \alpha_ {1} = \frac {1}{4} (\gamma + 1) \mathbf {M} _ {1} ^ {2} \chi / \sqrt {(\mathbf {M} _ {1} ^ {2} - 1)}.
$$

When $M_{1} \gg 1$ , the angle $\alpha_{1} \cong 1/M_{1}$ , and for the above expressions to be valid we must have $M_{1}\chi \ll 1$ .

---
