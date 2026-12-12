## 题面

> [中文第 2 卷 · §66 · 第 1 题 · 原书 PDF 第 207 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s66-problems.tex) / [英文第 2 卷 · §66 · 第 1 题 · 原书 PDF 第 185 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s66-problems.tex)

在高斯单位制中，求一个沿给定轨道运动的点电荷所辐射的四动量的谱分解，并将结果写成四维形式。

## 解答

### 解题思路

先从远区傅里叶势中取出产生辐射的横向分量，再用洛伦兹规范条件把它的模平方写成四势的洛伦兹内积。辐射沿光锥传播，因此可用光锥上的不变积分测度，把频率和方向的谱合成四维谱。

### 远区四势与轨道积分

采用度规 $\operatorname{diag}(1,-1,-1,-1)$，令 $x^i=(ct,\boldsymbol r)$。取观察点 $\boldsymbol R_0=R_0\boldsymbol n$，其中 $\boldsymbol n$ 是单位向量。正频率辐射对应

$$
k^i=(\omega/c,\boldsymbol k),
\qquad
\boldsymbol k=k\boldsymbol n,\quad k=\omega/c>0,
\qquad
k_i k^i=0.
$$

采用时间傅里叶约定 $f_\omega=\int f(t)e^{-i\omega t}\,\mathrm{d}t$，其逆变换使用 $e^{i\omega t}\mathrm{d}\omega/(2\pi)$。设 $j^i=(c\rho,\boldsymbol j)$，则远区推迟四势 $A^i=(\varphi,\boldsymbol A)$ 的 $1/R_0$ 项为

$$
A^i(\boldsymbol R_0,t)
\simeq\frac{1}{cR_0}\int
j^i\left(\boldsymbol r',t-\frac{R_0}{c}
+\frac{\boldsymbol n\cdot\boldsymbol r'}{c}\right)\mathrm{d}^3r'.
$$

对时间作傅里叶变换时，令 $\tau=t-R_0/c+\boldsymbol n\cdot\boldsymbol r'/c$。相位因子变成 $e^{-ikR_0}e^{-i(\omega\tau-\boldsymbol k\cdot\boldsymbol r')}$。点电荷的四电流满足 $j^i(\boldsymbol r',\tau)=e(c,\boldsymbol v(\tau))\delta^{(3)}(\boldsymbol r'-\boldsymbol r_0(\tau))$，于是空间积分把相位取在轨道上，且 $(c,\boldsymbol v)\mathrm{d}\tau=\mathrm{d}x^i$。所以

$$
A_\omega^i=\frac{e\,e^{-ikR_0}}{cR_0}\chi^i,
\qquad
\chi^i=\int_{\text{世界线}}e^{-ik_lx^l}\,\mathrm{d}x^i.
$$

### 从横向辐射场求能量谱

在远区，出射相位 $e^{-ikR_0}$ 使空间微分的领先项等价于乘以 $-i\boldsymbol k$。因此 $\boldsymbol H_\omega=-i\boldsymbol k\times\boldsymbol A_\omega$。洛伦兹规范条件给出 $k\varphi_\omega=\boldsymbol k\cdot\boldsymbol A_\omega$，所以

$$
\begin{aligned}
|\boldsymbol H_\omega|^2
&=k^2|\boldsymbol A_\omega|^2-
|\boldsymbol k\cdot\boldsymbol A_\omega|^2\\
&=k^2\bigl(|\boldsymbol A_\omega|^2-|\varphi_\omega|^2\bigr)
=-k^2 A_{j\omega}A_\omega^{j*}.
\end{aligned}
$$

远区波的径向能流为 $c|\boldsymbol H|^2/(4\pi)$。在时间上积分，并利用实场的正、负频率分量互为复共轭，把两者的贡献合并到 $\omega>0$，得到

$$
\mathrm{d}\mathcal E
=\frac{c}{2\pi}R_0^2|\boldsymbol H_\omega|^2
\,\mathrm{d}\Omega\,\frac{\mathrm{d}\omega}{2\pi}
=-\frac{e^2k^2}{4\pi^2}\chi_j\chi^{j*}\,
\mathrm{d}\Omega\,\mathrm{d}k.
$$

这里用了 $\mathrm{d}\omega=c\,\mathrm{d}k$。洛伦兹规范条件也意味着 $\chi^0=\boldsymbol n\cdot\boldsymbol\chi$，从而 $\chi_j\chi^{j*}=-|\boldsymbol\chi_\perp|^2$，其中 $\boldsymbol\chi_\perp$ 为相对于 $\boldsymbol n$ 的横向部分。这确定了能量谱前的负号。

### 化为光锥上的四动量谱

沿 $\boldsymbol n$ 传播的辐射满足 $\mathrm{d}P^i=(1,\boldsymbol n)\mathrm{d}\mathcal E/c$，即

$$
\mathrm{d}P^i
=\frac{k^i}{ck}\,\mathrm{d}\mathcal E
=-\frac{e^2 k^i}{4\pi^2c}\chi_j\chi^{j*}
\,k\,\mathrm{d}k\,\mathrm{d}\Omega.
$$

把 $k^0$ 暂作为独立积分变量。$\delta((k^0)^2-k^2)$ 在正根 $k^0=k$ 处的权重为 $1/(2k)$。结合 $\mathrm{d}^3k=k^2\,\mathrm{d}k\,\mathrm{d}\Omega$，对 $k^0$ 积分后便有

$$
\Theta(k^0)\delta(k_mk^m)\,\mathrm{d}^4k
\ \longrightarrow\
\frac{k}{2}\,\mathrm{d}k\,\mathrm{d}\Omega.
$$

因此四维谱为

$$
\boxed{
\mathrm{d}P^i
=-\frac{e^2}{2\pi^2c}\,k^i\,\chi_j\chi^{j*}\,
\Theta(k^0)\delta(k_mk^m)\,\mathrm{d}^4k,
\qquad
\chi^i=\int_{\text{世界线}}e^{-ik_lx^l}\,\mathrm{d}x^i.
}
$$

$\Theta(k^0)$ 选择未来光锥。若积分域已限定为 $k^0>0$，可省略这个因子。内积使用独立的缩并指标 $j$，并保留复共轭。按这里的度规，$-\chi_j\chi^{j*}\ge 0$，所以 $c\,\mathrm{d}P^0=\mathrm{d}\mathcal E\ge 0$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: Substituting (66.8) in (66.9), and using the fact that, because of the condition (62.1), $k\phi_{\omega} = k \cdot A_{\omega}$ , we find:

$$
\begin{array}{r l} d \mathcal {E} _ {n \omega} & = \frac {c}{2 \pi} (k ^ {2} | \mathbf {A} _ {\omega} | ^ {2} - | \mathbf {k} \cdot \mathbf {A} _ {\omega} | ^ {2}) R _ {0} ^ {2} d o \frac {d \omega}{2 \pi} \\ & = \frac {c k ^ {2}}{2 \pi} (| \mathbf {A} _ {\omega} | ^ {2} - | \phi_ {\omega} | ^ {2}) R _ {0} ^ {2} d o \frac {d \omega}{2 \pi} = - \frac {c k ^ {2}}{2 \pi} A _ {i \omega} A _ {\omega} ^ {i *} R _ {0} ^ {2} d o \frac {d \omega}{2 \pi}. \end{array}
$$

Representing the four-potential $A_{i\omega}$ in a form analogous to (66.12), we get:

$$
d \mathcal {E} _ {\mathbf {n} \omega} = - \frac {k ^ {2} e ^ {2}}{4 \pi^ {2}} \chi_ {i} \chi^ {i *} d o d k,
$$

where $\chi^i$ denotes the four-vector

$$
\chi^ {i} = \int \exp (- i k _ {l} x ^ {l}) d x ^ {i}
$$

and the integration is performed along the world line of the trajectory of the particle. Finally, changing to four-dimensional notation [including the four-dimensional “volume element” in k-space, as in (10.1a)], we find for the radiated four-momentum:

$$
d P ^ {i} = \frac {e ^ {2} k ^ {i}}{2 \pi^ {2} c} \chi_ {i} \chi^ {i *} \delta (k _ {m} k ^ {m}) d ^ {4} k.
$$

[Source: The Classical Theory of Fields, §66, Problem 1, English PDF p. 185.]

---
