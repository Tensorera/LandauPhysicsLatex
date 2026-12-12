## 题面

> [中文第 6 卷 · §34 · 第 1 题 · 原书 PDF 第 175 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch03-ex-s34-problems.tex) / [英文第 6 卷 · §34 · 第 1 题 · 原书 PDF 第 157 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch03-ex-s34-problems.tex)

在均匀、各向同性的不可压缩湍流中，求惯性区纵向速度关联公式 (34.40) 的因子 $C$ 与能谱密度公式 (34.39) 的因子 $C_1$ 之间的关系。所用惯性区公式为

$$
B_{rr}(r)=C(\varepsilon r)^{2/3},
\qquad
E(k)=C_1\varepsilon^{2/3}k^{-5/3},
$$

其中 $B_{rr}$ 为沿分离方向的速度增量均方，$\varepsilon$ 为单位质量的平均能量耗散率。

## 解答

### 解题思路

先用不可压缩条件把纵向速度增量的均方换成增量张量的迹，再对迹作三维傅里叶变换。波数非零时，增量张量的迹与速度关联谱的迹只差一个固定因子，因而可直接比较谱的系数。

### 从纵向增量到能谱

设 $\Delta v_i=v_i(\boldsymbol x+\boldsymbol r)-v_i(\boldsymbol x)$，$B_{ij}(\boldsymbol r)=\langle\Delta v_i\Delta v_j\rangle$。令 $r=|\boldsymbol r|$，$n_i=r_i/r$。各向同性给出

$$
B_{ij}=B_{tt}(r)\delta_{ij}
+\bigl(B_{rr}(r)-B_{tt}(r)\bigr)n_i n_j,
$$

其中 $B_{tt}$ 是任一横向分量的增量均方。由均匀性和不可压缩条件，$\partial_{r_j}B_{ij}=0$，代入上式便有

$$
\frac{\mathrm d B_{rr}}{\mathrm dr}+\frac{2}{r}(B_{rr}-B_{tt})=0,
\qquad
B_{tt}=B_{rr}+\frac r2\frac{\mathrm d B_{rr}}{\mathrm dr}.
$$

惯性区内 $B_{rr}\propto r^{2/3}$，于是 $B_{tt}=(4/3)B_{rr}$，张量的迹为

$$
B_{ii}(r)=B_{rr}+2B_{tt}
=\frac{11}{3}C\varepsilon^{2/3}r^{2/3}.
$$

记 $b_{ii}(\boldsymbol r)=\langle \boldsymbol v(\boldsymbol x)\cdot\boldsymbol v(\boldsymbol x+\boldsymbol r)\rangle$。由增量的定义，$B_{ii}(\boldsymbol r)=2b_{ii}(\boldsymbol 0)-2b_{ii}(\boldsymbol r)$。采用正变换 $\widehat f(\boldsymbol k)=\int f(\boldsymbol r)\mathrm e^{-\mathrm i\boldsymbol k\cdot\boldsymbol r}\,\mathrm d^3r$，常数项只在 $\boldsymbol k=\boldsymbol 0$ 有贡献。对 $k=|\boldsymbol k|>0$，有 $\widehat B_{ii}(k)=-2\widehat b_{ii}(k)$。由逆变换及谱归一化 $\int_0^\infty E(k)\,\mathrm dk=b_{ii}(\boldsymbol 0)/2$，按波数球壳积分可得

$$
E(k)=\frac{4\pi k^2}{2(2\pi)^3}\widehat b_{ii}(k),
\qquad
\widehat B_{ii}(k)=-\frac{8\pi^2}{k^2}E(k).
$$

### 计算惯性区幂律的傅里叶系数

设 $l$ 和 $\lambda_0$ 分别为惯性区的大尺度和小尺度边界。对 $1/l\ll k\ll1/\lambda_0$，用惯性区幂律求中间波数范围的主项，并把幂律延拓到全空间作广义傅里叶变换。对同一个 $\boldsymbol k$，角积分给出 $4\pi\sin(kr)/(kr)$，故令 $\xi=kr$ 后有

$$
I(k)=\int r^{2/3}\mathrm e^{-\mathrm i\boldsymbol k\cdot\boldsymbol r}\,\mathrm d^3r
=\frac{4\pi}{k^{11/3}}\operatorname{Im}
\int_0^\infty \xi^{5/3}\mathrm e^{\mathrm i\xi}\,\mathrm d\xi.
$$

末式须按阿贝尔极限理解。在积分内乘 $\mathrm e^{-\alpha\xi}$，$\alpha>0$，然后令 $\alpha\to0^+$。正则化积分为

$$
\int_0^\infty \xi^{5/3}\mathrm e^{-(\alpha-\mathrm i)\xi}\,\mathrm d\xi
=\Gamma(8/3)(\alpha-\mathrm i)^{-8/3}.
$$

其虚部在极限中为 $\Gamma(8/3)\sin(4\pi/3)$。利用 $\Gamma(8/3)=(10/9)\Gamma(2/3)$ 和 $\Gamma(1/3)\Gamma(2/3)=2\pi/\sqrt 3$，得到

$$
I(k)=-\frac{4\pi}{k^{11/3}}\frac{10\pi}{9\Gamma(1/3)}.
$$

英文材料在三维积分中出现的 $r^{3/2}$ 与题给惯性区幂律不符。正确的 $r^{2/3}$ 经角积分后才给出径向被积函数中的 $r^{5/3}$。这里的阿贝尔极限也说明，不能把振荡因子直接当成在 $r=1/k$ 处的硬截断来确定数值系数。

### 比较系数

由 $\widehat B_{ii}(k)=(11/3)C\varepsilon^{2/3}I(k)$ 和 $E(k)=C_1\varepsilon^{2/3}k^{-5/3}$，消去共同因子 $\varepsilon^{2/3}k^{-11/3}$，可得

$$
\boxed{C_1=\frac{55}{27\Gamma(1/3)}\,C\simeq0.76\,C}.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The functions

$$
B _ {i i} (r) = 2 B _ {i i} (r) + B _ {r r} (r) = (1 1 / 3) B _ {r r} (r)
$$

(from (34.6)) and

$$
B _ {i i} (k) = - 2 b _ {i i} (k) = - 4 F ^ {(2)} (k) = - 8 \pi^ {2} E (k) / k ^ {2}
$$

$(k \neq 0)$ are related through the Fourier integral

$$
B _ {i i} (k) = \int B _ {i i} (r) e ^ {- i k \cdot r} d ^ {3} x.
$$

If the wave number is in the inertial range $(1/l \ll k \ll 1/\lambda_{0})$ , the oscillatory factor cuts off the integral at an upper limit $r \sim 1/k \ll l$ . At small distances, the integral converges, since $B_{ii}(r) \to 0$ as $r \to 0$ . In practice, therefore, the integral is governed by distances that lie in the inertial range $(\lambda_{0} \ll r \ll l)$ , and we can substitute in it $B_{rr}(r)$ from (34.40), at the same time extending the integration to all space. In the integral

$$
I = \int r ^ {3 / 2} e ^ {- i \mathbf {k} \cdot \mathbf {r}} d ^ {3} x,
$$

we first integrate over the directions of r, obtaining

$$
I = \frac {4 \pi}{k} \mathrm{im} \int_ {0} ^ {\infty} r ^ {5 / 3} e ^ {i k r} \mathrm{d} r = \frac {4 \pi}{k ^ {1 1 / 3}} \int_ {0} ^ {\infty} \xi^ {5 / 3} e ^ {i \xi} \mathrm{d} \xi .
$$

The remaining integral is found by rotating the contour of integration in the complex $\xi$ -plane from the right-hand half of the real axis to the upper half of the imaginary axis. The result is

$$
I = - \frac {4 \pi}{k ^ {1 1 / 3}} \frac {1 0 \pi}{9 \Gamma (1 / 3)}.
$$

Combining these expressions, we have finally

$$
C _ {1} = \frac {5 5}{2 7 \Gamma (1 / 3)} C = 0. 7 6 C.
$$

---
