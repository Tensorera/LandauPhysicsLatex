## 题面

> [中文第 7 卷 · §27 · 第 6 题 · 原书 PDF 第 145 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch04-ex-s27-problems.tex)

求位错环周围各向同性介质的弹性形变（J. M. Burgers，1939）。

## 解答

### 解题思路

把位错环看作一张位移间断面 $S_D$ 的边缘，面上两侧的位移差为伯格斯矢量 $\boldsymbol b$。将各向同性格林张量代入这个面的位移积分，再用斯托克斯定理把单值部分改写成沿位错环的积分。

### 从格林张量得到面积分

设介质无限大且无外加应力。以 $D$ 表示位错环，为它选取一张有向跨越面 $S_D$，以 $\mathrm d\boldsymbol f'$ 表示有向面积元，$\mathrm d\boldsymbol l'$ 按其右手定则定向。令

$$
\boldsymbol R=\boldsymbol r-\boldsymbol r',\qquad
R=|\boldsymbol R|,\qquad
\boldsymbol n=\frac{\boldsymbol R}{R}.
$$

这里 $\boldsymbol r'$ 是积分点，$\boldsymbol r$ 是观察点。设 $\nu$ 为泊松比，$\mu$ 为剪切模量。按切面两侧位移差为 $\boldsymbol b$ 的定向约定，位错面的格林表示为

$$
u_i(\boldsymbol r)=\int_{S_D}
\lambda_{jklm}\,b_l\,\partial'_k G_{ij}(\boldsymbol R)\,\mathrm df'_m.
$$

重复指标求和，$\partial'_k$ 对源点坐标求导。各向同性介质中

$$
\begin{aligned}
\lambda_{jklm}
&=\mu\left(
\frac{2\nu}{1-2\nu}\delta_{jk}\delta_{lm}
+\delta_{jl}\delta_{km}+\delta_{jm}\delta_{kl}
\right),\\
G_{ij}(\boldsymbol R)
&=\frac{(3-4\nu)\delta_{ij}+n_i n_j}{16\pi\mu(1-\nu)R}.
\end{aligned}
$$

用 $\partial'_k(1/R)=n_k/R^2$ 和 $\partial'_k n_i=-(\delta_{ik}-n_i n_k)/R$，得到

$$
\partial'_k G_{ij}=
\frac{(3-4\nu)\delta_{ij}n_k-\delta_{ik}n_j-\delta_{jk}n_i
+3n_i n_j n_k}{16\pi\mu(1-\nu)R^2}.
$$

收缩指标时，弹性张量的后两项各给一个 $-n_i(\boldsymbol b\cdot\mathrm d\boldsymbol f')$，第一项给 $4\nu n_i(\boldsymbol b\cdot\mathrm d\boldsymbol f')$，三者合并为 $-2(1-2\nu)n_i(\boldsymbol b\cdot\mathrm d\boldsymbol f')$。其余各项合并后为

$$
\begin{aligned}
\boldsymbol u(\boldsymbol r)
={}&\frac{1-2\nu}{8\pi(1-\nu)}
\int_{S_D}\frac{
\boldsymbol b(\boldsymbol n\cdot\mathrm d\boldsymbol f')
+(\boldsymbol b\cdot\boldsymbol n)\mathrm d\boldsymbol f'
-\boldsymbol n(\boldsymbol b\cdot\mathrm d\boldsymbol f')}{R^2}\\
&+\frac{3}{8\pi(1-\nu)}
\int_{S_D}\frac{
\boldsymbol n(\boldsymbol b\cdot\boldsymbol n)
(\boldsymbol n\cdot\mathrm d\boldsymbol f')}{R^2}.
\end{aligned}
$$

### 化成位错环的线积分

定义有向立体角

$$
\Omega(\boldsymbol r)=\int_{S_D}\frac{\boldsymbol n\cdot\mathrm d\boldsymbol f'}{R^2}.
$$

对 $R^{-1}\boldsymbol b\times\mathrm d\boldsymbol l'$ 逐分量使用斯托克斯定理，线元对应于作用在被积函数上的 $\mathrm d\boldsymbol f'\times\nabla'$，于是

$$
\oint_D\frac{\boldsymbol b\times\mathrm d\boldsymbol l'}{R}
=\int_{S_D}\frac{
(\boldsymbol b\cdot\boldsymbol n)\mathrm d\boldsymbol f'
-\boldsymbol n(\boldsymbol b\cdot\mathrm d\boldsymbol f')}{R^2}.
$$

对另一个积分，用旋度恒等式

$$
\nabla'\times(\boldsymbol b\times\boldsymbol n)
=-\frac{\boldsymbol b+\boldsymbol n(\boldsymbol b\cdot\boldsymbol n)}{R}
$$

得到

$$
\oint_D(\boldsymbol b\times\boldsymbol n)\cdot\mathrm d\boldsymbol l'
=-\int_{S_D}\frac{
\boldsymbol b\cdot\mathrm d\boldsymbol f'
+(\boldsymbol b\cdot\boldsymbol n)(\boldsymbol n\cdot\mathrm d\boldsymbol f')}{R}.
$$

这里线积分的点积决定了积分是标量。斯托克斯定理使用的是源点导数 $\nabla'$，换成观察点导数时须用 $\nabla'=-\nabla$。

对最后一个面积分式取观察点梯度。第二项可写成 $-(\boldsymbol b\cdot\boldsymbol R)(\boldsymbol R\cdot\mathrm d\boldsymbol f')/R^3$。微分 $R^{-3}$ 产生面积分中的三次方向余弦项，微分其分子与第一项则产生前面三个矢量项的相反数。合并得到

$$
\boxed{
\boldsymbol u(\boldsymbol r)
=\frac{\boldsymbol b\,\Omega}{4\pi}
+\frac{1}{4\pi}\oint_D\frac{\boldsymbol b\times\mathrm d\boldsymbol l'}{R}
+\frac{1}{8\pi(1-\nu)}
\nabla\oint_D(\boldsymbol b\times\boldsymbol n)\cdot\mathrm d\boldsymbol l'.
}
$$

沿与位错环相链一次的闭路延拓时，只有立体角项会改变分支。其变化为 $\pm4\pi$，对应位移增量 $\pm\boldsymbol b$，符号由绕行方向决定。切面与位错芯之外的应变由 $\varepsilon_{ij}=(\partial_i u_j+\partial_j u_i)/2$ 得到。

### 远离位错环的形变

令 $\boldsymbol S=\int_{S_D}\mathrm d\boldsymbol f'$ 为环的矢量面积。观察距离 $R_0$ 远大于环的尺寸时，可在面积分的最低阶中把 $\boldsymbol R$ 换成从环附近某一固定点指向观察点的 $\boldsymbol R_0$，记 $\boldsymbol n_0=\boldsymbol R_0/R_0$。于是

$$
\begin{aligned}
\boldsymbol u\simeq\frac{1}{8\pi(1-\nu)R_0^2}
\Big\{&
(1-2\nu)\big[
\boldsymbol b(\boldsymbol S\cdot\boldsymbol n_0)
+\boldsymbol S(\boldsymbol b\cdot\boldsymbol n_0)
-\boldsymbol n_0(\boldsymbol S\cdot\boldsymbol b)
\big]\\
&+3\boldsymbol n_0(\boldsymbol b\cdot\boldsymbol n_0)
(\boldsymbol S\cdot\boldsymbol n_0)
\Big\}.
\end{aligned}
$$

当该阶系数非零时，远场位移按 $R_0^{-2}$ 衰减，应变按 $R_0^{-3}$ 衰减。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解:从公式(27.10)出发.根据式(5.9)和(5.11),张量 $\lambda_{iklm}$ 可表示为

$$
\lambda_ {i k l m} = \mu \Bigl \{\frac {2 \sigma}{1 - 2 \sigma} \delta_ {i k} \delta_ {l m} + \delta_ {i l} \delta_ {k m} + \delta_ {i m} \delta_ {k l} \Bigr \}.
$$

在本卷 §8 习题中求得的各向同性介质格林函数可表示为

$$
G _ {i k} (\boldsymbol {R}) = \frac {1}{1 6 \pi \mu (1 - \sigma) R} \left\{\left(3 - 4 \sigma\right) \delta_ {i k} + \nu_ {i} \nu_ {k} \right\}.
$$

此处 $R = r - r'$ 为由线元 $\mathrm{d}f'(r'$ 点) 至形变观察点 (r 点) 的径矢； $\nu = \frac{R}{R}$ 为径矢方向的单位矢量。将这些表示式代入式 (27.10)，并在积分号内完成所要求的微分运算，计算结果为

$$
\begin{array}{l} \boldsymbol {u} (\boldsymbol {r}) = \frac {1 - 2 \sigma}{8 \pi (1 - \sigma)} \int_ {s _ {D}} \frac {1}{R ^ {2}} \left\{\boldsymbol {b} (\boldsymbol {\nu} \cdot \mathrm{d} \boldsymbol {f} ^ {\prime}) + (\boldsymbol {b} \cdot \boldsymbol {\nu}) \mathrm{d} \boldsymbol {f} ^ {\prime} - \boldsymbol {\nu} (\boldsymbol {b} \cdot \mathrm{d} \boldsymbol {f} ^ {\prime}) \right\} + \\ + \frac {3}{8 \pi (1 - \sigma)} \int_ {s _ {D}} \frac {1}{R ^ {2}} \boldsymbol {\nu} (\boldsymbol {b} \cdot \boldsymbol {\nu}) (\boldsymbol {\nu} \cdot \mathrm{d} \boldsymbol {f} ^ {\prime}). \end{array}\tag{1}
$$

上式中的积分应当通过沿回路 $D$ ，即沿位错环的积分来表示.为此，注意以下公式：

$$
\begin{array}{l} \oint_ {D} \frac {1}{R} \boldsymbol {b} \times \mathrm{d} \boldsymbol {l} ^ {\prime} = \int_ {S _ {D}} \frac {1}{R ^ {2}} \left\{\left(\boldsymbol {b} \cdot \boldsymbol {\nu}\right) \mathrm{d} \boldsymbol {f} ^ {\prime} - \boldsymbol {\nu} (\boldsymbol {b} \cdot \mathrm{d} \boldsymbol {f} ^ {\prime}) \right\}, \\ \oint_ {D} (\boldsymbol {b} \times \boldsymbol {\nu}) \mathrm{d} \boldsymbol {l} ^ {\prime} = - \int_ {S _ {D}} \frac {1}{R} \left\{\boldsymbol {b} \cdot \mathrm{d} \boldsymbol {f} ^ {\prime} + (\boldsymbol {b} \cdot \boldsymbol {\nu}) (\boldsymbol {\nu} \cdot \mathrm{d} \boldsymbol {f} ^ {\prime}) \right\}. \end{array}
$$

等式右端的面积分是利用斯托克斯定理由等式左端的回路积分得到的，其中根据斯托克斯定理实现了变量代换 $\mathrm{d}l' \to \mathrm{d}f \times \nabla'$ （其中 $\nabla' = \partial / \partial r'$ ）；由于被积函数只依赖于二矢量之差 $r - r'$ ，这个变换等价于代换 $\mathrm{d}l' \to \mathrm{d}f' \times \nabla$ （其中 $\nabla = \partial / \partial r$ ）。同样引入由观察点所观察到的位错环所张的立体角 $\Omega$ ，根据定义

$$
\Omega = \int \frac {1}{R ^ {2}} \boldsymbol {\nu} \cdot \mathrm{d} \boldsymbol {f} ^ {\prime}.
$$

此时位移场具有以下形式：

$$
\boldsymbol {u} (\boldsymbol {r}) = \boldsymbol {b} \frac {\Omega}{4 \pi} + \frac {1}{4 \pi} \oint_ {D} \frac {1}{R} \boldsymbol {b} \times \mathrm{d} \boldsymbol {l} ^ {\prime} + \frac {1}{8 \pi (1 - \sigma)} \nabla \oint_ {D} (\boldsymbol {b} \times \boldsymbol {\nu}) \cdot \mathrm{d} \boldsymbol {l} ^ {\prime}.
$$

这个函数的多值性在于第一项,绕位错环 D 转一圈后立体角改变 $4\pi$ .

远离位错环处(1)式成为

$$
\begin{array}{r l} \boldsymbol {u} (\boldsymbol {r}) & = \frac {1 - 2 \sigma}{8 \pi (1 - \sigma) R ^ {2}} \left\{\boldsymbol {S} (\boldsymbol {b} \cdot \boldsymbol {\nu}) + \boldsymbol {b} (\boldsymbol {S} \cdot \boldsymbol {\nu}) - \boldsymbol {\nu} (\boldsymbol {S} \cdot \boldsymbol {b}) \right\} + \\ & + \frac {3}{8 \pi (1 - \sigma) R ^ {2}} (\boldsymbol {S} \cdot \boldsymbol {\nu}) (\boldsymbol {b} \cdot \boldsymbol {\nu}) \boldsymbol {\nu}. \end{array}
$$

此公式也可直接由式(27.11)和(27.12)求得.

---
